# Infraestructura - Activity 6 (Docker Compose)

Este directorio contiene la orquestación de la arquitectura del proyecto utilizando **Docker Compose**, asegurando el correcto aislamiento de puertos y servicios.

## Arquitectura y Despliegue (Estructura Multirepo/SOA)

La plataforma está diseñada bajo un enfoque de **Aislamiento de Servicios (SOA)**. Utilizando Docker, garantizamos que la aplicación corra en su propio entorno virtualizado con dependencias exactas y sin conflictos con el sistema host. Se promueve el despliegue estructurado:

- **Aislamiento de Puertos:** El contenedor enruta el tráfico de forma segura, exponiendo únicamente los puertos necesarios hacia el local del cliente, de modo que toda comunicación sensible a APIs de terceros permanezca enrutada por la red privada interna.
- **Inyección de Variables de Entorno (`.env`):** Por el principio de buenas prácticas, los contenedores y *docker-compose.yml* exigen leer credenciales (API Keys de TMDB) directamente desde archivos `.env` locales e ignorados en git. Cero secretos *hardcodeados* y nula fuga de información.
- **Independencia Tecnológica:** Gracias a la multi-agrupación en carpetas independientes, podemos reiniciar la infraestructura (este directorio) sin afectar o tocar el código fuente (`front`).

## Instrucciones de Despliegue

Sitúate en la terminal dentro de esta carpeta (`infra/`) y ejecuta el siguiente comando para levantar toda la arquitectura:

```bash
docker compose up --build -d
```

Este comando descargará las imágenes, instalará todo, inyectará los entornos de los `.env` correspondientes, y dejará los servicios listos en segundo plano interactuando sin errores de CORS.

Para detener y limpiar la ejecución, utiliza:
```bash
docker compose down
```
