FROM python:3.11-slim

# Evita buffers para logs en tiempo real
ENV PYTHONUNBUFFERED=1

WORKDIR /app

# Copia e instala dependencias
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copia todo el código
COPY . .

# Expone puerto
EXPOSE 8000

# Ejecuta con gunicorn para Django
CMD ["gunicorn", "auth_service.wsgi:application", "--bind", "0.0.0.0:8000", "--workers=3"]