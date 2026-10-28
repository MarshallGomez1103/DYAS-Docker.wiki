# Taller de Docker

**Elioth Gomez** · eliothgomo@unisabana.edu.co

Diseño y Arquitectura de Software. Desarrollo y evidencias del 26 y 27 de octubre de 2026.

El taller aplica imágenes, contenedores, caché, persistencia, Docker Compose, balanceo con Traefik y publicación en Docker Hub. La parte Java se adapta al proyecto real Minecraft2, un juego de escritorio con modo de consola y archivos JSON locales.

## Repositorios y registro

- [Código del taller](https://github.com/MarshallGomez1103/DYAS-Docker).
- [Proyecto Minecraft2](https://github.com/MarshallGomez1103/Mc2), módulo `Minecraft2/`.
- [Imagen pública friendlyhello](https://hub.docker.com/r/marshallgomez1103/friendlyhello): etiquetas `0.1.0` y `latest`.
- [Consigna original](https://github.com/CesarAVegaF312/DYAS-Docker).

## Resultados y alcance

| Parte | Resultado documentado |
| --- | --- |
| Imágenes | helloapp construida y friendlyhello ejecutada; revisión del Dockerfile sin advertencias, usuario app y healthcheck |
| Caché | Dependencias reutilizadas al cambiar código; comparación de dos órdenes de instrucciones |
| Compose | Web y Redis saludables, contador de visitas funcional y persistencia de Redis |
| Balanceo | Cinco réplicas web y cuatro hostnames capturados tras Traefik; dashboard funcional |
| Registro | Imagen propia publicada y utilizada por Compose |
| Proyecto | Dockerfile multi-etapa Java 17, ejecución de consola sin root y persistencia entre contenedores |
| Ejercicio con imagen de un compañero | **Pendiente: no realizado** |

La imagen de un compañero es un requisito de la Parte 3 que todavía no está resuelto. La publicación y ejecución de la imagen propia corresponden únicamente al primer ejercicio.

El proyecto se comprobó mediante su consola. Estas pruebas no acreditan ejecución gráfica dentro del contenedor, despliegue continuo ni cumplimiento completo del Proyecto del Corte 3. No se ejecutaron el escaneo opcional, la generación de SBOM ni la firma de imágenes.

Las páginas separan los resultados de cada ejecución. Un build correcto, un contenedor saludable y la persistencia son comprobaciones distintas.

[Inicio](Home) · [Imágenes](Imagenes) · [Caché](Cache-de-capas) · [Compose](Compose) · [Balanceo](Balanceo-de-carga) · [Registro](Registro) · [Proyecto](Proyecto) · [Reflexión](Reflexion-final)
