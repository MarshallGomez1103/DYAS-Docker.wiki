# Publicación y uso de la imagen

Repositorio público: [marshallgomez1103/friendlyhello](https://hub.docker.com/r/marshallgomez1103/friendlyhello).

Se publicaron las etiquetas `0.1.0` y `latest` sobre la misma imagen. La vista pública de etiquetas muestra ambas disponibles para `linux/amd64`:
![Etiquetas 0.1.0 y latest publicadas en Docker Hub](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/28-dockerhub-etiquetas-publicadas.png)

Para descargar la versión concreta:
```bash
docker pull marshallgomez1103/friendlyhello:0.1.0
```

## Ejercicio 1: imagen propia publicada

En `friendlyhello/docker-compose.yaml`, `web` utiliza `image: marshallgomez1103/friendlyhello:0.1.0` en lugar de `build: .`.

Desde `friendlyhello/`:
```bash
docker compose pull web
docker compose up -d --no-build
docker compose ps
```

![Descarga y arranque de la imagen publicada; web y Redis saludables](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/30-compose-imagen-publicada-healthy.png)

![Aplicación funcionando con la imagen del registro](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/29-imagen-publicada-web-contador.png)

La aplicación respondió con hostname `169f459588a6` y contador 10. `pull` puede reutilizar capas locales: su ejecución no significa que se hayan descargado otra vez todos los bytes de la imagen.

## Ejercicio 2: imagen de un compañero

**Pendiente: no realizado.** No se dispone todavía de una imagen pública de un compañero para ejecutar este ejercicio. La prueba con la imagen propia no lo sustituye.

[Inicio](Home) · [Imágenes](Imagenes) · [Caché](Cache-de-capas) · [Compose](Compose) · [Balanceo](Balanceo-de-carga) · [Registro](Registro) · [Proyecto](Proyecto) · [Reflexión](Reflexion-final)
