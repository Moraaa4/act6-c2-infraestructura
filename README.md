# Infraestructura - Activity 6 (Docker Compose)

Este directorio contiene la orquestación de contenedores del proyecto utilizando **Docker Compose**.

## Arquitectura
La plataforma se despliega como 2 microservicios:
- **`backend`**: Servidor Node.js expuesto en el puerto 3000. (Se alimenta del archivo `back/.env`).
- **`frontend`**: Aplicación de Next.js. El contenedor intercepta las rutas `/api` y las redirige dentro de la red privada de Docker hacia el backend. Se expone en el puerto 80 del Host local.

## Instrucciones de Despliegue con un Solo Comando

Para levantar toda la arquitectura de la aplicación al mismo tiempo, sitúate en la terminal dentro de esta carpeta (`infra/`) y ejecuta:

```bash
docker compose up --build
```

**Notas de configuración:**
Asegúrese de haber poblado primero el archivo secreto `back/.env` con sus credenciales de la API de TMDB antes de correr el comando de Compose, ya que el contenedor de backend monta las variables directamente de ese archivo. No hay ninguna credencial "hardcodeada" en los archivos YAML.
