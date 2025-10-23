# Sala-24-BK-F-Docker-GIT

# Laboratorio de Microservicios (Django + React)

## Día 1 — Fundamentos + Entorno Docker / Git

### Objetivo
Comprender qué es una arquitectura de microservicios y preparar el entorno de trabajo para los siguientes días.  
El objetivo es terminar con una base funcional usando Docker Compose, donde cada servicio se pueda levantar de forma independiente.

---

## Arquitectura inicial

```
microservices-lab/
│
├── auth-service/       # Servicio de autenticación (JWT)
├── blog-service/       # Gestión de publicaciones, autores y categorías
├── email-service/      # Envío de correos y formularios
├── frontend/           # Interfaz de usuario en React
├── reverse-proxy/      # Proxy inverso y gateway local
├── docker-compose.yml  # Orquestador de contenedores
├── .env.example        # Variables de entorno base
└── README.md           # Documentación del proyecto
```

---

## Crear estructura base del proyecto

Ejecuta los siguientes comandos en tu terminal:

```bash
mkdir microservices-lab
cd microservices-lab
mkdir auth-service blog-service email-service frontend reverse-proxy

# Crear README.md en cada carpeta de servicio
touch auth-service/README.md blog-service/README.md email-service/README.md frontend/README.md reverse-proxy/README.md
```

---

## Inicializar Git y subir al repositorio

```bash
git init
git branch -M main
git add .
git commit -m "Estructura inicial del laboratorio de microservicios"

# Enlazar con el repositorio remoto (reemplaza con tu URL si es diferente)
git remote add origin https://github.com/camananick-a11y/Sala-24-BK-F-Docker-GIT.git
git push -u origin main
```

**Nota**: Si prefieres trabajar en una rama diferente, usa `git checkout -b tu-rama` después de `git init`, y ajusta el push en consecuencia.

---

## Crear docker-compose.yml

Crea el archivo `docker-compose.yml` en la raíz del proyecto con el siguiente contenido:

```yaml
version: "3.9"
services:
  postgres:
    image: postgres:15
    container_name: db_postgres
    restart: always
    environment:
      POSTGRES_USER: devuser
      POSTGRES_PASSWORD: devpass
      POSTGRES_DB: main_db
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7
    container_name: cache_redis
    restart: always
    ports:
      - "6379:6379"

volumes:
  pgdata:
```

---

## Crear archivo .env.example

Crea el archivo `.env.example` en la raíz con el siguiente contenido (cópialo y renómbralo a `.env` para uso local, pero no lo subas a Git):

```env
POSTGRES_USER=devuser
POSTGRES_PASSWORD=devpass
POSTGRES_DB=main_db
REDIS_HOST=redis
REDIS_PORT=6379
```

---

## Verificación del entorno

Ejecuta los contenedores y verifica:

```bash
docker compose up -d
docker ps
```

Deberías ver los contenedores `db_postgres` y `cache_redis` corriendo. Para detenerlos: `docker compose down`.

---

🧭 **Día 2 — Ejercicio 2: BACKEND Microservicio Backend Auth (Django + DRF + JWT + PostgreSQL + Redis)**

### 🎯 Objetivo general
Construir un microservicio de autenticación completamente independiente, que maneje usuarios, login y tokens JWT, corriendo en su propio contenedor Docker y conectado a PostgreSQL y Redis.

### 🧩 Conceptos clave
- Autenticación basada en JWT (JSON Web Tokens)
- Estructura de un servicio Django aislado
- Configuración de variables de entorno y dependencias
- Cacheo y sesiones con Redis
- Comunicación segura entre servicios vía API

### 🕐 Video de referencia
🎥 “Microservicios con Django REST Framework, Next.js y Apache Kafka”  
👉 https://www.youtube.com/watch?v=wj766sxHZrM  
📍 Ver desde: minuto 26:13 hasta 2:54:00  
**(No ver ni implementar la parte de Kafka Producer — solo REST y Redis)**

### ⚙️ Pasos del ejercicio

1. **Crear el proyecto Django y app users**  
   ```bash
   cd auth-service
   django-admin startproject auth_service .
   python manage.py startapp users
   ```

2. **Configurar el Dockerfile**  
   Crea `Dockerfile` en `auth-service/` con:  
   ```dockerfile
   FROM python:3.11
   WORKDIR /app
   COPY requirements.txt .
   RUN pip install -r requirements.txt
   COPY . .
   CMD ["gunicorn", "auth_service.wsgi:application", "--bind", "0.0.0.0:8000"]
   ```

3. **Extender docker-compose.yml**  
   Agrega el servicio `auth` en la raíz del `docker-compose.yml`:  
   ```yaml
   auth:
     build: ./auth-service
     container_name: auth_service
     restart: always
     environment:
       - DEBUG=1
       - DB_HOST=postgres
       - DB_NAME=main_db
       - DB_USER=devuser
       - DB_PASS=devpass
       - REDIS_HOST=redis
       - REDIS_PORT=6379
     depends_on:
       - postgres
       - redis
     ports:
       - "8000:8000"
   ```

4. **Instalar dependencias (en requirements.txt)**  
   Crea `requirements.txt` en `auth-service/` con:  
   ```
   django==5.0
   djangorestframework==3.15
   djangorestframework-simplejwt==5.3
   psycopg2-binary
   redis
   django-cors-headers
   gunicorn
   ```

5. **Configurar settings.py**  
   En `auth-service/auth_service/settings.py`:  
   - Añade a `INSTALLED_APPS`: `'rest_framework'`, `'corsheaders'`, `'users'`.  
   - Configura `DATABASES` con variables de entorno (usa `os.environ.get()`).  
   - Configura `CACHES` para Redis.  
   - Añade middleware: `'corsheaders.middleware.CorsMiddleware'`.  
   - Define `REST_FRAMEWORK` con `'DEFAULT_AUTHENTICATION_CLASSES': ['rest_framework_simplejwt.authentication.JWTAuthentication']`.  
   - Establece `AUTH_USER_MODEL = 'users.User'`.

6. **Modelo de usuario personalizado**  
   En `users/models.py`:  
   ```python
   from django.contrib.auth.models import AbstractBaseUser, BaseUserManager
   from django.db import models

   class UserManager(BaseUserManager):
       def create_user(self, email, password=None):
           if not email:
               raise ValueError("Email obligatorio")
           user = self.model(email=self.normalize_email(email))
           user.set_password(password)
           user.save(using=self._db)
           return user

   class User(AbstractBaseUser):
       email = models.EmailField(unique=True)
       is_active = models.BooleanField(default=True)
       is_admin = models.BooleanField(default=False)
       USERNAME_FIELD = 'email'
       objects = UserManager()

       def __str__(self):
           return self.email
   ```

7. **Endpoints con JWT**  
   En `users/views.py` (o un archivo de views dedicado):  
   ```python
   from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView
   from django.urls import path
   # ... (crea RegisterView para registro)
   ```  
   En `auth_service/urls.py`:  
   ```python
   from django.urls import path, include
   from users.views import RegisterView  # Asume que creas esta view

   urlpatterns = [
       path('api/register/', RegisterView.as_view(), name='register'),
       path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
       path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
   ]
   ```

8. **Probar con Postman**  
   - POST `/api/register/` → Crea usuario (body: `{"email": "test@example.com", "password": "pass123"}`).  
   - POST `/api/token/` → Genera access/refresh token.  
   - POST `/api/token/refresh/` → Renueva token.  
   Verifica conexión:  
   ```bash
   docker compose up --build
   docker exec -it auth_service python manage.py migrate
   docker exec -it auth_service python manage.py shell
   ```

### 🧪 Reto adicional (opcional)
Implementar endpoint `/api/me/` que devuelva la información del usuario autenticado (usa `@permission_classes([IsAuthenticated])`).

### 📦 Entregables del Día 2

| Entregable                  | Descripción                                                                 |
|-----------------------------|-----------------------------------------------------------------------------|
| Código funcional del microservicio `auth-service/` | Proyecto Django con JWT, PostgreSQL y Redis                                 |
| Dockerfile y docker-compose.yml actualizados | Contenedor funcionando en puerto 8000                                       |
| Captura Postman             | Evidencia de login, refresh y verify exitosos                               |
| README actualizado          | Descripción del servicio y endpoints                                        |

### 🧠 Evaluación (0 – 20 pts)

| Criterio                          | Peso |
|-----------------------------------|------|
| Estructura y configuración del servicio | 5 pts |
| Modelos y endpoints funcionales   | 8 pts |
| JWT implementado correctamente    | 5 pts |
| Documentación y commits limpios   | 2 pts |

---

## Notas generales
- **Variables de entorno**: Copia `.env.example` a `.env` y ajústalo localmente. Añade `.env` a `.gitignore`.
- **Commits frecuentes**: Usa mensajes descriptivos, ej: `git commit -m "Agrega modelo User y JWT views"`.
- **Siguientes días**: En Día 3, integra el frontend React y el proxy. ¡Mantén los servicios independientes!
- **Problemas comunes**: Si Docker falla, verifica volúmenes y puertos. Usa `docker compose logs` para debug.

¡Éxito en el lab! Si necesitas más detalles, revisa el repo o el video. 🚀