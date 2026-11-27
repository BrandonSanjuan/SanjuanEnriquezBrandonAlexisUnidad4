# SanjuanEnriquezBrandonAlexisUnidad4

## FinanTrack — Sistema de Control de Gastos y Publicación en la Nube
Proyecto desarrollado para la materia **Desarrollo Web Integral**, correspondiente a la **Unidad 4: Publicación de Aplicaciones Web**.

**FinanTrack** es una aplicación web de administración financiera personal desarrollada con Django y desplegada en un entorno de producción en la nube (**Render**). Permite registrar ingresos y gastos, clasificarlos por categorías, calcular automáticamente el saldo disponible, consultar el tipo de cambio USD/MXN en tiempo real mediante Frankfurter API y exponer movimientos financieros a través de una API REST protegida en `/api/movimientos/`, respaldada por una base de datos relacional **PostgreSQL**, servidor de aplicaciones **Gunicorn**, entrega optimizada de archivos estáticos con **WhiteNoise** y conexión cifrada **HTTPS (SSL/TLS)**.

---

## Enlaces del Proyecto (Producción y Repositorio)
* **Aplicación Web en Producción:** [https://sanjuanenriquezbrandonalexisunidad4.onrender.com/](https://sanjuanenriquezbrandonalexisunidad4.onrender.com/)
* **Endpoint de Monitoreo (`/health/`):** [https://sanjuanenriquezbrandonalexisunidad4.onrender.com/health/](https://sanjuanenriquezbrandonalexisunidad4.onrender.com/health/)
* **Repositorio Oficial en GitHub:** [https://github.com/BrandonSanjuan/SanjuanEnriquezBrandonAlexisUnidad4](https://github.com/BrandonSanjuan/SanjuanEnriquezBrandonAlexisUnidad4)

---

## Arquitectura de Despliegue y Tecnologías Utilizadas
* **Backend y Framework:** Python 3.14 y Django 6.1.1
* **Servidor de Aplicaciones (WSGI):** Gunicorn (`config.wsgi:application`)
* **Servidor de Base de Datos:** PostgreSQL 18 gestionado en Render (`dj-database-url` y `psycopg`)
* **Gestión de Archivos Estáticos:** WhiteNoise (`CompressedManifestStaticFilesStorage`)
* **Infraestructura Cloud, Dominio y Seguridad:** Render PaaS con dominio `.onrender.com`, enrutamiento inverso automatizado y certificado SSL/TLS emitido por Google Trust Services (`SECURE_SSL_REDIRECT=True`, HSTS y cookies seguras)
* **Servicios Web Integrados:** Frankfurter API (`requests`) y API REST propia en `/api/movimientos/`
* **Control de Versiones:** Git y GitHub con despliegue continuo desde la rama `main` mediante `build.sh`

---

## Automatización de Construcción (`build.sh`)
Durante cada despliegue en Render se ejecuta automáticamente el script `build.sh` para instalar las dependencias de producción desde `requirements.txt`, recolectar y comprimir los archivos estáticos mediante `python manage.py collectstatic --no-input` y aplicar las migraciones de esquema en PostgreSQL con `python manage.py migrate`.

---

## Acceso en Producción e Instalación Local
La aplicación requiere inicio de sesión (`@login_required`) para consultar el panel financiero y los datos privados de cada usuario, siendo **`BrandonSanjuan`** el usuario administrador registrado en producción (por seguridad las credenciales no se publican en texto plano en el repositorio).

Para ejecutar el proyecto de manera local en **Git Bash**, sigue estos pasos:

1. **Clonar el repositorio y entrar al directorio:**
```bash
git clone [https://github.com/BrandonSanjuan/SanjuanEnriquezBrandonAlexisUnidad4.git](https://github.com/BrandonSanjuan/SanjuanEnriquezBrandonAlexisUnidad4.git)
cd SanjuanEnriquezBrandonAlexisUnidad4
```

2. **Crear y activar el entorno virtual:**
```bash
python -m venv .venv
source .venv/Scripts/activate
```

3. **Instalar las dependencias:**
```bash
pip install -r requirements.txt
```

4. **Ejecutar migraciones y crear superusuario:**
```bash
python manage.py migrate
python manage.py createsuperuser
```

5. **Iniciar el servidor de desarrollo:**
```bash
python manage.py runserver
```

6. **Abrir en el navegador:** [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

---

## Referencias (Formato APA)
* Django Software Foundation. (s. f.). *Documentación de Django (Versión 6.1)*. https://docs.djangoproject.com/es/
* Frankfurter API. (s. f.). *Frankfurter API Documentation — Foreign exchange rates API*. https://www.frankfurter.app/docs/
* Render. (s. f.). *Deploy a Django App on Render — Production Deployment Guide*. https://render.com/docs/deploy-django