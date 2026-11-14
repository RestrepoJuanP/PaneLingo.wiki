> Anexo de [Sprint 3 › Despliegue de la aplicación](Sprint-3#despliegue-de-la-aplicación). Documenta cómo está desplegado PaneLingo, cómo repetir el despliegue desde cero, cómo actualizarlo y cómo recuperarlo ante fallos.

## 1. Resumen

| Campo | Valor |
|---|---|
| **URL pública** | [https://13-185-1-92.sslip.io](https://13-185-1-92.sslip.io) |
| Proveedor | Amazon Web Services (nube pública), región `us-east-2` (Ohio) |
| Instancia | EC2 `t3.small` (2 vCPU, 2 GB de RAM), Ubuntu Server 24.04 LTS, disco gp3 de 20 GB, IP elástica |
| Tipo de despliegue | Manual con Docker Compose, reproducible con los archivos versionados en el repositorio |
| Versión desplegada | `main` con los cambios de cierre del Sprint 3 (Docker, correcciones U1 a U5 y fondo del texto) |
| Fecha y responsable | 13 de noviembre de 2026 · Andrés Vélez (Tech Lead) |
| Última verificación | 13 de noviembre de 2026: certificado válido de Let's Encrypt, HTTP → HTTPS (308), HSTS, 146 pantallas recorridas sin errores, exportación PNG descargada y copia de seguridad generada |

## 2. Arquitectura

```
                 ┌──────────────────────── EC2 t3.small (Docker) ───────────────────────┐
 Navegador ─HTTPS─▶ caddy :443 ──▶ web (Gunicorn + Django) :8000 ──▶ volumen panelingo-data
            :80 ──▶ (redirige)        │                                  ├─ db.sqlite3
                     │ /static/ ◀─────┘ volumen panelingo-static        ├─ huey.sqlite3
                     │                                                    └─ media/ (imágenes privadas)
                     │                  worker (Huey) ──▶ Azure AI Vision (OCR)
                     │                                └─▶ Google Gemini (traducción)
                     └─ certificado Let's Encrypt (volumen caddy-data)
```

| Contenedor | Imagen | Función |
|---|---|---|
| `web` | `panelingo:latest` (este repositorio) | Django servido por Gunicorn con tres procesos. Al arrancar aplica las migraciones y publica los archivos estáticos. |
| `worker` | `panelingo:latest` | Trabajador de Huey: procesar páginas (OCR), traducir, limpiar y exportar en segundo plano. |
| `caddy` | `caddy:2.10-alpine` | Proxy inverso: HTTPS automático con Let's Encrypt, redirección de HTTP a HTTPS, compresión y archivos estáticos. |

**Archivos del repositorio que definen el despliegue:**

| Archivo | Contenido |
|---|---|
| [`Dockerfile`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/Dockerfile) | Imagen de Python 3.12 con las dependencias de producción, estáticos recopilados y un usuario sin privilegios |
| [`docker-compose.yml`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docker-compose.yml) | Los tres servicios, sus volúmenes, la comprobación de salud y la política de reinicio |
| [`deploy/Caddyfile`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/deploy/Caddyfile) | Proxy inverso, HTTPS y cabeceras de seguridad |
| [`deploy/entrypoint.sh`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/deploy/entrypoint.sh) | Migraciones y estáticos al arrancar |
| [`deploy/.env.production.example`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/deploy/.env.production.example) | Plantilla de las variables de entorno, sin secretos |
| [`deploy/backup.sh`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/deploy/backup.sh) | Copia de seguridad diaria |
| [`deploy/cloud-init.yml`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/deploy/cloud-init.yml) | Preparación de la instancia: Docker, 2 GB de swap y cron de copias |
| [`deploy/healthcheck.py`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/deploy/healthcheck.py) | Comprobación de salud del contenedor web |
| [`requirements-prod.txt`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/requirements-prod.txt) | Dependencias de ejecución más Gunicorn |

## 3. Seguridad

| Control | Cómo se aplica |
|---|---|
| Secretos | `DJANGO_SECRET_KEY` y las claves de Azure y Gemini están solo en `/opt/panelingo/.env` del servidor, con permisos `600`. No entran al repositorio ni a la imagen (`.dockerignore`). |
| HTTPS | Obligatorio. Caddy obtiene y renueva el certificado; Django marca las cookies de sesión y CSRF como seguras (`DJANGO_SECURE_PROXY=True`) y el navegador recibe HSTS. |
| Modo depuración | `DJANGO_DEBUG=False`: los errores muestran las páginas 404 y 500 propias, sin detalles internos. |
| Red | Grupo de seguridad con 80 y 443 abiertos a internet y 22 (SSH) solo desde la IP del administrador. Gunicorn no se expone: solo Caddy lo alcanza por la red interna de Docker. |
| Acceso al servidor | Par de claves SSH propio de PaneLingo; sin contraseña. |
| Procesos | Los contenedores de la aplicación corren con un usuario sin privilegios (`panelingo`, UID 1000). |
| Datos privados | Las imágenes no se sirven como estáticos: pasan por Django, que comprueba la sesión y el propietario. |

## 4. Despliegue desde cero

**Requisitos:** una cuenta de AWS con permisos de EC2, la AWS CLI configurada y las claves de Azure AI Vision y Google Gemini.

### 4.1 Infraestructura (AWS CLI)

```bash
# Par de claves para SSH
aws ec2 create-key-pair --key-name panelingo-key --key-type ed25519 \
  --query KeyMaterial --output text > panelingo-key.pem

# Grupo de seguridad: web abierta, SSH solo desde mi IP
SG=$(aws ec2 create-security-group --group-name panelingo-web \
  --description "PaneLingo: HTTP, HTTPS y SSH restringido" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 80  --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 443 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 22  --cidr <MI_IP>/32

# Instancia Ubuntu 24.04 con disco de 20 GB e instalación de Docker al arrancar
AMI=$(aws ssm get-parameter --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id --query Parameter.Value --output text)
aws ec2 run-instances --image-id $AMI --instance-type t3.small --key-name panelingo-key \
  --security-group-ids $SG \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=20,VolumeType=gp3}' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=panelingo-prod},{Key=Project,Value=PaneLingo}]' \
  --user-data file://deploy/cloud-init.yml

# IP fija
aws ec2 allocate-address --domain vpc
aws ec2 associate-address --instance-id <ID_INSTANCIA> --allocation-id <ID_ASIGNACION>
```

El dominio público es `<ip-con-guiones>.sslip.io`, un servicio de DNS gratuito que resuelve ese nombre a la IP elástica. Así Let's Encrypt puede emitir el certificado sin comprar un dominio. Con un dominio propio basta con crear un registro `A` hacia la IP elástica y cambiar `SITE_ADDRESS`.

### 4.2 Aplicación

```bash
ssh -i panelingo-key.pem ubuntu@<IP_ELÁSTICA>
sudo git clone https://github.com/RestrepoJuanP/PaneLingo.git /opt/panelingo
cd /opt/panelingo
sudo cp deploy/.env.production.example .env && sudo chmod 600 .env
sudo nano .env        # SITE_ADDRESS, DJANGO_SECRET_KEY, hosts y claves de Azure y Gemini
sudo docker compose up -d --build
sudo docker compose ps   # web (healthy), worker y caddy en "Up"
```

Variables obligatorias de `.env`:

| Variable | Ejemplo | Para qué |
|---|---|---|
| `SITE_ADDRESS` | `13-185-1-92.sslip.io` | Dominio del certificado HTTPS |
| `DJANGO_SECRET_KEY` | 50 caracteres aleatorios | Firma de sesiones y enlaces |
| `DJANGO_DEBUG` | `False` | Nunca `True` en producción |
| `DJANGO_ALLOWED_HOSTS` | `13-185-1-92.sslip.io` | Hosts aceptados |
| `DJANGO_CSRF_TRUSTED_ORIGINS` | `https://13-185-1-92.sslip.io` | Formularios POST detrás del proxy |
| `DJANGO_SECURE_PROXY` | `True` | Cookies seguras y detección de HTTPS |
| `OCR_PROVIDER`, `AZURE_VISION_ENDPOINT`, `AZURE_VISION_KEY` | `azure`, … | OCR real |
| `TRANSLATION_PROVIDER`, `GEMINI_API_KEY`, `GEMINI_MODEL` | `gemini`, … | Traducción real |

### 4.3 Crear el administrador

```bash
sudo docker compose exec web python manage.py createsuperuser
```

## 5. Actualizar a una nueva versión

```bash
cd /opt/panelingo
sudo git pull origin main
sudo docker compose up -d --build
```

La imagen se reconstruye, el contenedor `web` aplica las migraciones al arrancar y los datos se conservan en los volúmenes. Solo se despliega lo que está en `main`, es decir, código que ya pasó la CI y la revisión de pares. **Volver a la versión anterior:** `sudo git checkout <commit-anterior> && sudo docker compose up -d --build`.

## 6. Copias de seguridad y restauración

`deploy/backup.sh` corre cada día a las 03:00 (cron del servidor). Copia la base de datos en caliente con la API de copia de SQLite, empaqueta las imágenes y guarda el resultado en `/opt/panelingo-backups`, con siete días de retención.

```bash
# Restaurar la copia de una fecha
cd /opt/panelingo && sudo docker compose stop web worker
sudo docker run --rm -v panelingo_panelingo-data:/data -v /opt/panelingo-backups:/b alpine \
  sh -c "tar xzf /b/panelingo-AAAA-MM-DD.tar.gz -C /data"
sudo docker compose start web worker
```

## 7. Supervisión y solución de problemas

| Síntoma | Comprobación | Solución |
|---|---|---|
| La URL no responde | `sudo docker compose ps` | `sudo docker compose up -d`; los contenedores también se reinician solos (`restart: unless-stopped`) |
| Error de certificado | `sudo docker compose logs caddy` | Verificar que los puertos 80 y 443 estén abiertos y que `SITE_ADDRESS` resuelva a la IP elástica |
| «Bad Request (400)» | `DJANGO_ALLOWED_HOSTS` | Añadir el dominio y reiniciar con `sudo docker compose up -d` |
| «Verificación CSRF fallida» al enviar un formulario | `DJANGO_CSRF_TRUSTED_ORIGINS` | Debe incluir `https://` y el dominio exacto |
| Las páginas se quedan «Procesando» | `sudo docker compose logs worker` | Reiniciar el trabajador: `sudo docker compose restart worker` |
| OCR o traducción fallan | Registros del `worker` | Revisar las claves y la cuota de Azure o Gemini en `.env` |
| Disco lleno | `df -h` y `sudo docker system df` | `sudo docker image prune -f` y revisar las copias antiguas |

Registros de cada servicio: `sudo docker compose logs -f web` (o `worker`, `caddy`).

## 8. Costos

| Recurso | USD al mes |
|---|---:|
| EC2 `t3.small` bajo demanda (us-east-2) | 15,18 |
| EBS gp3 de 20 GB | 1,60 |
| IPv4 pública (IP elástica asociada) | 3,65 |
| Certificado (Let's Encrypt) y DNS (sslip.io) | 0 |
| **Total** | **20,43** |

El análisis frente al presupuesto de la Sección 4.2 está en [Sprint 3 › 6.3](Sprint-3#63-análisis-costo-beneficio).

## 9. Evolución prevista

El despliegue manual es seguro y repetible para el piloto. Para la operación a escala, la Sección 6.3 del caso de negocio prevé: base de datos PostgreSQL administrada (Amazon RDS), imágenes en Amazon S3, imagen publicada en un registro (Amazon ECR) y despliegue automático desde GitHub Actions al fusionar en `main`, una vez la CI esté en verde.
