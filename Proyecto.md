# Minecraft2: imagen multi-etapa y persistencia

[Repositorio del proyecto](https://github.com/MarshallGomez1103/Mc2). El Dockerfile y `.dockerignore` están en `Minecraft2/`, junto al POM.

Minecraft2 es un juego de escritorio Java 17/Maven/LibGDX con mundos JSON locales. Se utilizó el modo de consola existente para comprobar los casos de uso sin ventana ni GPU. No se añadió Spring Boot, API, servidor multijugador ni una base de datos ajena al proyecto.

## Dockerfile

```dockerfile
FROM maven:3.9.16-eclipse-temurin-17-noble AS build
WORKDIR /build

COPY pom.xml .
RUN mvn -B -ntp dependency:go-offline

COPY src ./src
COPY test ./test
RUN mvn -B -ntp package

FROM eclipse-temurin:17.0.20.1_1-jre-noble
WORKDIR /app

RUN useradd --system --create-home app \
    && mkdir -p /app/worlds \
    && chown app:app /app/worlds

COPY --from=build /build/target/minecraft2-0.1.0-SNAPSHOT.jar app.jar

USER app
ENTRYPOINT ["java", "-Dmc2.console=true", "-Dmc2.gpu=AUTO", "-Dmc2.worlds.dir=/app/worlds", "-jar", "/app/app.jar"]
```

![Dockerfile multi-etapa del proyecto](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/31-mc2-dockerfile-multietapa-consola.png)

La primera etapa descarga dependencias, compila y ejecuta las unitarias configuradas mediante `mvn package`. La verificación completa de integración corresponde a `mvn verify`; no se atribuye al build un conteo de integración que no muestra. La imagen final parte de un JRE y copia únicamente el JAR de la etapa de compilación.

Las primeras capturas utilizan el alias `17-jre-noble`; el runtime observado es 17.0.20.1. El Dockerfile final fija `17.0.20.1_1-jre-noble`, que corresponde al mismo contenido de imagen base comprobado. La revisión final sin advertencias y la reconstrucción con esa etiqueta terminaron correctamente; la reconstrucción reutilizó las capas existentes.

`.dockerignore` admite únicamente el Dockerfile, POM, fuentes y pruebas:
```text
**
!Dockerfile
!pom.xml
!src/
!src/**
!test/
!test/**
```

Esto excluye mundos personales, archivos del IDE, documentos, configuraciones locales y el directorio `target/` del contexto de construcción.

## Construcción y ejecución

Desde la raíz del proyecto:
```bash
cd Minecraft2
docker build --check .
docker build --progress=plain -t minecraft2:consola .
docker images minecraft2
docker run --rm -it --name minecraft2-consola minecraft2:consola
```

![Revisión del Dockerfile del proyecto sin advertencias](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/32-mc2-dockerignore-build-check.png)

![BUILD SUCCESS y exportación de minecraft2:consola](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/33-mc2-build-success-imagen-consola.png)

![Menú de consola y listado de mundos en el contenedor](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/34-mc2-consola-menu-listar-mundos.png)

Maven terminó en `BUILD SUCCESS` y la imagen se exportó correctamente. El listado de esa ejecución mostró 405 MB de uso de disco y 110 MB de contenido; son métricas distintas. Los avisos de Shade sobre archivos repetidos no impidieron el empaquetado.

Con el menú abierto, en otra terminal:
```bash
docker exec minecraft2-consola id
docker exec minecraft2-consola java -version
```

![Usuario app con UID 999 y OpenJDK 17.0.20.1](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/35-mc2-usuario-app-java17.png)

Se comprobó `uid=999(app)` y Java 17. El Java 26 visible en el prompt del host no es el JRE del contenedor. Para salir se elige `0`; la opción `6` abre el juego gráfico y no forma parte de esta prueba de consola.

## Persistencia entre contenedores

Después de salir de la instancia anterior:
```bash
docker run --rm -it --name minecraft2-consola --mount type=volume,source=minecraft2-taller-worlds,target=/app/worlds minecraft2:consola
```

En el primer contenedor se creó `Prueba-docker`, tamaño pequeño de cuatro chunks, se guardó con la opción `4` y se listó con la opción `2`:
![Creación del mundo Prueba-docker con volumen montado](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/36-mc2-volumen-crear-mundo.png)

![Confirmación de guardado y listado del mundo](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/37-mc2-volumen-guardar-listar.png)

Se salió con `0`, eliminando ese contenedor por `--rm`. Un nuevo `docker run` con el mismo volumen permitió listar el mundo y cargarlo con la opción `3`:
![Nuevo contenedor encuentra y carga el mundo guardado](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/38-mc2-persistencia-nuevo-contenedor.png)

Esto demuestra persistencia al reemplazar contenedores. No demuestra recuperación ante pérdida del disco ni sustituye una copia de seguridad. El volumen de la práctica está separado de los mundos personales del proyecto.

## Alcance respecto al Corte 3

Esta prueba verifica el empaquetado y la consola del proyecto. No acredita la ventana 3D dentro del contenedor, un servicio HTTP ni CI/CD. Como el juego no tiene componentes de servidor, el enunciado del Corte 3 exige acordar con el profesor qué se despliega y cómo se verifica el SLO antes de implementar esa adaptación. El plan correspondiente está en el README del proyecto.

[Inicio](Home) · [Imágenes](Imagenes) · [Caché](Cache-de-capas) · [Compose](Compose) · [Balanceo](Balanceo-de-carga) · [Registro](Registro) · [Proyecto](Proyecto) · [Reflexión](Reflexion-final)
