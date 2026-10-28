# Caché de capas

Se compararon dos órdenes del Dockerfile manteniendo los mismos requisitos y la misma base Python. En cada orden se preparó primero una construcción y luego se cambió únicamente el saludo de `Hola` a `Hola,`.

## Orden de las instrucciones

Dependencias antes del código:
```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

Orden alternativo probado:
```dockerfile
COPY requirements.txt .
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
```

La medición se realizó desde `friendlyhello/` con `time docker build --progress=plain -t friendlyhello .`; el orden alternativo se etiquetó `friendlyhello:orden-alternativo`.

## Resultados observados

| Orden | Paso de instalación | Tiempo total | Consulta de metadatos de la base |
| --- | --- | --- | --- |
| Dependencias antes del código | `CACHED` | 1,35 s | 0,4 s |
| Código antes de instalar dependencias | Instalación ejecutada: 2,9 s | 10,46 s | 5,5 s |

En el primer orden se ejecutó la copia del código, pero se reutilizó la instalación de dependencias. En el alternativo, la modificación del código invalidó también la capa posterior de instalación. El Dockerfile quedó restaurado al orden dependencias → código.

Se hizo una medición por orden. Los 9,11 s de diferencia total no se atribuyen exclusivamente al orden de capas: la consulta de metadatos tardó más en la segunda medición. La evidencia directa del efecto es que `pip install` estuvo en caché en un orden y se ejecutó en el otro. La construcción anterior de 22,90 s descargaba la base e instalaba dependencias; no se usa como comparación aislada del orden.

## Reflexión

Me quedo con instalar las dependencias antes de copiar el código. Después de la primera construcción, la instalación queda en caché. Si solo cambio el código y mantengo los mismos requisitos, Docker reutiliza esa capa y no necesita instalar las librerías de nuevo. Si copio el código antes de instalar las dependencias, un cambio en ese código invalida la capa de instalación y obliga a ejecutarla otra vez. Por eso prefiero el primer orden, porque evita trabajo innecesario y hace más rápidas las reconstrucciones cuando solo cambia el código.

[Inicio](Home) · [Imágenes](Imagenes) · [Caché](Cache-de-capas) · [Compose](Compose) · [Balanceo](Balanceo-de-carga) · [Registro](Registro) · [Proyecto](Proyecto) · [Reflexión](Reflexion-final)
