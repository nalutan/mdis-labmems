FROM python:3.11-slim AS python-base
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1

FROM python-base AS api
WORKDIR /app/FASTAPI
RUN pip install --no-cache-dir fastapi==0.115.12 uvicorn==0.34.0 \
    SQLAlchemy==2.0.39 pydantic-settings==2.8.1 python-multipart==0.0.20 \
    python-jose[cryptography]==3.5.0 passlib==1.7.4 bcrypt==4.0.1
COPY FASTAPI/app ./app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

FROM python-base AS coleta
WORKDIR /app/ALGORITHMS_AND_DATA
RUN pip install --no-cache-dir httpx==0.28.1 python-snap7==2.0.2
COPY ALGORITHMS_AND_DATA/connection.py ALGORITHMS_AND_DATA/connection_clp.py ./
CMD ["python", "connection.py"]

FROM python-base AS algorithms_and_data
WORKDIR /app/ALGORITHMS_AND_DATA
ENV MPLBACKEND=Agg
RUN pip install --no-cache-dir httpx==0.28.1 numpy==2.2.4 \
    matplotlib==3.10.1 joblib==1.4.2 scikit-learn==1.6.1
COPY ALGORITHMS_AND_DATA/SOM.py ./
CMD ["python", "SOM.py"]

FROM node:22-alpine AS frontend-build
WORKDIR /app
COPY REACT/frontend/package*.json ./
RUN npm ci
COPY REACT/frontend/ ./
ENV VITE_API_BASE_URL=""
RUN npm run build

FROM nginx:stable-alpine AS frontend
COPY DOCKER/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=frontend-build /app/dist /usr/share/nginx/html
