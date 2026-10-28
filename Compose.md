# Web y Redis con Docker Compose

La configuración actual utiliza la imagen propia publicada. Desde la raíz del repositorio del taller:
```bash
cd friendlyhello
docker compose pull web
docker compose up -d --no-build
docker compose ps
```

Contenido de `docker-compose.yaml`:
```yaml
services:
  web:
    image: marshallgomez1103/friendlyhello:0.1.0
    ports:
      - "4000:8000"
    depends_on:
      redis:
        condition: service_healthy

  redis:
    image: redis:8.8
    command: redis-server --appendonly yes
    volumes:
      - ./data:/data:Z
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
```

Compose crea una red en la que la aplicación encuentra Redis por el nombre `redis`. El healthcheck de Redis usa `redis-cli ping`; `depends_on` espera a que esté saludable antes de arrancar la web. La salud de la web procede de su imagen y de la ruta `/health`.

`--appendonly yes` habilita persistencia de Redis y el bind mount conserva sus datos en `data/`. Esta carpeta está excluida de Git. En el equipo con SELinux, el montaje necesitó `:Z`: antes Redis salía con `Permission denied`; después del ajuste ambos servicios quedaron saludables. No se cambiaron permisos globales ni se desactivó SELinux.

## Evidencias del primer escenario Compose

![Web y Redis saludables en Compose](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/13-compose-ambos-healthy.png)

![Contador de visitas conectado a Redis](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/14-compose-contador-visitas-2.png)

El contador mostró un valor numérico, sin error de conexión. El incremento entre peticiones se observa también en las capturas sucesivas del [balanceo](Balanceo-de-carga).

Las capturas anteriores usaban la imagen construida localmente. La configuración final usa `marshallgomez1103/friendlyhello:0.1.0`; su descarga y ejecución están en [Registro](Registro).

Para detener este escenario antes de usar el puerto 4000 con Traefik:
```bash
docker compose down
```

Este comando conserva la carpeta montada `data/`.

[Inicio](Home) · [Imágenes](Imagenes) · [Caché](Cache-de-capas) · [Compose](Compose) · [Balanceo](Balanceo-de-carga) · [Registro](Registro) · [Proyecto](Proyecto) · [Reflexión](Reflexion-final)
