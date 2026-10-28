# Imágenes y ejecución inicial

## hello-world

En `hello-world/`, el archivo `hello` contiene `hello` y el Dockerfile es:
```dockerfile
FROM busybox:1.37
COPY hello /
RUN cat /hello
```

Desde esa carpeta se ejecutó:
```bash
docker build --progress=plain -t helloapp:v1 .
docker images helloapp
```

La instrucción `RUN cat /hello` imprimió `hello` durante la construcción. El listado mostró `helloapp:v1`. Este resultado pertenece al build: `RUN` se ejecuta al construir la imagen, mientras que `CMD` define el comando por defecto de un contenedor.

## friendlyhello

La aplicación Flask muestra saludo, hostname y visitas. Usa Python 3.14, Flask 3.1.3, redis-py 8.1.0 y Gunicorn 26.2.0. Redis se resuelve por el nombre de servicio `redis` cuando ambos contenedores comparten la red de Compose.

Dockerfile final en `friendlyhello/`:
```dockerfile
FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt
COPY . .

RUN useradd --system --no-create-home app
USER app

ENV NAME=World
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --start-interval=2s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)"

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

Las dependencias se instalan antes de copiar el código para reutilizar esa capa. `.dockerignore` excluye datos, archivos de Compose, metadatos Git y bytecode de Python. Gunicorn escucha en el puerto 8000; el puerto 4000 del host se publica al ejecutar el contenedor.

La revisión `docker build --check .` terminó sin advertencias. En la ejecución inicial, `docker ps` mostró estado `healthy` y `docker exec friendlyhello-web id` mostró `uid=999(app)`. La ruta `/health` responde sin depender del contador de Redis.

El primer escenario no tenía Redis, por lo que el saludo se mostró con el aviso de contador deshabilitado:
![Aplicación inicial funcionando sin Redis](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/04-friendlyhello-web-sin-redis.png)

El aviso de Redis corresponde únicamente al escenario de un contenedor. La comunicación entre servicios se comprobó después en [Compose](Compose).

[Inicio](Home) · [Imágenes](Imagenes) · [Caché](Cache-de-capas) · [Compose](Compose) · [Balanceo](Balanceo-de-carga) · [Registro](Registro) · [Proyecto](Proyecto) · [Reflexión](Reflexion-final)
