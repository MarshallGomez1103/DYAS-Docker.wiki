# Reflexión final

## Imagen y contenedor

Una imagen es el paquete a partir del cual se crea y se ejecuta un contenedor. El contenedor es la instancia en ejecución de esa imagen. En el taller construimos una imagen de Minecraft2 y la usamos para ejecutar distintos contenedores.

## Volumen y capa de escritura

El mundo sobrevivió porque lo guardamos en un volumen, que mantiene los datos aunque eliminemos el contenedor. Esto nos permite reemplazar el contenedor y seguir usando lo que habíamos guardado. Si los datos hubieran quedado solamente en la capa de escritura del contenedor, se habrían eliminado junto con él.

El volumen conserva los datos frente a la eliminación del contenedor, pero no es una copia de seguridad independiente: borrar el volumen o perder el disco puede eliminar esos datos.

## Orden de las instrucciones

Me quedo con instalar las dependencias antes de copiar el código. Después de la primera construcción, la instalación queda en caché. Si solo cambio el código y mantengo los mismos requisitos, Docker reutiliza esa capa y no necesita instalar las librerías de nuevo. Si copio el código antes de instalar las dependencias, un cambio en ese código invalida la capa de instalación y obliga a ejecutarla otra vez. Por eso prefiero el primer orden, porque evita trabajo innecesario y hace más rápidas las reconstrucciones cuando solo cambia el código.

## Cinco réplicas y disponibilidad

Si mi computador se apaga, ninguna de las cinco réplicas puede seguir atendiendo porque todas están ejecutándose en el mismo equipo. Tener varias réplicas en una sola máquina permite repartir las peticiones, pero no evita perder el acceso al servicio si esa máquina falla. Según el tipo de servicio y la disponibilidad que necesite, conviene distribuir las réplicas entre varios equipos físicos para reducir la dependencia de un único dispositivo.

## Ejecución como root

Ejecutar como root es un riesgo porque un comando que no debería ejecutarse puede hacerlo con privilegios elevados. Si la imagen final conserva ese usuario, la aplicación también puede ejecutar comandos con esos privilegios.

## Herramientas de compilación en la imagen final

El diseño multi-etapa separa la construcción de la ejecución: Maven y el JDK se usan en la primera etapa y la segunda recibe el JAR sobre un JRE. Mantener herramientas de compilación que no necesita la aplicación aumenta el tamaño y los componentes que deben mantenerse y pueden ser aprovechados ante un compromiso. Esta separación no sustituye la revisión de vulnerabilidades ni el uso de un usuario sin privilegios. En la prueba del proyecto, el proceso se ejecutó como `app`, UID 999.

[Inicio](Home) · [Imágenes](Imagenes) · [Caché](Cache-de-capas) · [Compose](Compose) · [Balanceo](Balanceo-de-carga) · [Registro](Registro) · [Proyecto](Proyecto) · [Reflexión](Reflexion-final)
