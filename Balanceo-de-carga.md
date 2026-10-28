# Balanceo con Traefik

La configuración `friendlyhello/docker-compose.traefik.yaml` construye el servicio web sin publicar un puerto fijo por réplica. Traefik recibe las peticiones y distribuye el tráfico entre las cinco instancias; todas utilizan el mismo servicio Redis.

Desde `friendlyhello/`, después de detener el Compose anterior:
```bash
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
docker compose -f docker-compose.traefik.yaml ps
```

La aplicación se consulta en `http://localhost:4000` y el dashboard en `http://localhost:8080/dashboard/`. La regla es ``Host(`localhost`)``; usar otro hostname no coincide con ese router.

![Cinco réplicas web saludables, Redis y Traefik en ejecución](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/16-traefik-cinco-replicas-healthy.png)

## Distribución observada

| Hostname | Visitas |
| --- | --- |
| `0fe6f47f5941` | 3 |
| `e5675e013bdc` | 4 |
| `b76b4f91ef46` | 5 |
| `4eb7e3e08dd0` | 6 |

![Primera réplica: visitas 3](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/20-traefik-web-hostname-1.png)

![Segunda réplica: visitas 4](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/22-traefik-hostname-2-visitas-4.png)

![Tercera réplica: visitas 5](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/23-traefik-hostname-3-visitas-5.png)

![Cuarta réplica: visitas 6](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/24-traefik-hostname-4-visitas-6.png)

Hay cuatro hostnames distintos capturados en el navegador y cinco réplicas saludables en el listado. Cada nueva petición puede llegar a una instancia diferente; el contador compartido aumenta aunque cambie el hostname. Esto no significa que las demás instancias se detengan ni garantiza una alternancia estricta en cualquier configuración.

## Dashboard y ajustes locales

![Dashboard de Traefik con entrypoints 4000 y 8080](https://raw.githubusercontent.com/wiki/MarshallGomez1103/DYAS-Docker/assets/21-traefik-dashboard.png)

El dashboard mostró Traefik 3.7.16 y los entrypoints 4000/8080. Los servicios internos del dashboard no representan el número de réplicas web.

Los puertos de Traefik están publicados solo en `127.0.0.1`. Para la práctica local con SELinux se aplicó `security_opt: [label=disable]` únicamente a Traefik para acceder al socket Docker; SELinux del host siguió activo. El socket se monta con `:ro`, pero esto no restringe por sí solo las operaciones de su API. El acceso al socket y el dashboard sin autenticación requieren controles adicionales antes de un despliegue de producción.

## Disponibilidad

Si mi computador se apaga, ninguna de las cinco réplicas puede seguir atendiendo porque todas están ejecutándose en el mismo equipo. Tener varias réplicas en una sola máquina permite repartir las peticiones, pero no evita perder el acceso al servicio si esa máquina falla. Según el tipo de servicio y la disponibilidad que necesite, conviene distribuir las réplicas entre varios equipos físicos para reducir la dependencia de un único dispositivo.

El límite es usar un único host físico. Una instalación on-premise también puede tener varios nodos; para alta disponibilidad deben considerarse además el balanceador y los datos compartidos.

[Inicio](Home) · [Imágenes](Imagenes) · [Caché](Cache-de-capas) · [Compose](Compose) · [Balanceo](Balanceo-de-carga) · [Registro](Registro) · [Proyecto](Proyecto) · [Reflexión](Reflexion-final)
