# FROM python:3.10
# ENV PYTHONUNBUFFERED 1
# WORKDIR /app
# COPY requirements.txt ./app/requirements.txt
# RUN pip install -r requirements.txt
# COPY . /app
# CMD python manage.py runserver 0.0.0.0:8000

FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["gunicorn", "auth_service.wsgi:application", "--bind", "0.0.0.0:8000", "--workers=3"]