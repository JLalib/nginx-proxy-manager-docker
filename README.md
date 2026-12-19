# 🌐 Nginx Proxy Manager Docker

[![GitHub](https://img.shields.io/badge/GitHub-nginx--proxy--manager--docker-181717?logo=github)](https://github.com/JLalib/nginx-proxy-manager-docker)
[![Docker](https://img.shields.io/badge/Docker-jc21%2Fnginx--proxy--manager-2496ED?logo=docker)](https://hub.docker.com/r/jc21/nginx-proxy-manager)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Descripción general

**Nginx Proxy Manager** es un proyecto open source que proporciona un contenedor Docker preconstruido para gestionar hosts proxy Nginx mediante una interfaz de administración sencilla y potente. El objetivo del proyecto es permitir el proxy inverso con terminación SSL de forma tan simple que cualquier usuario pueda configurarlo sin conocimientos profundos de Nginx o Let's Encrypt.

Incluye una interfaz de administración basada en Tabler, gestión de certificados SSL gratuitos mediante Let's Encrypt, listas de acceso, autenticación HTTP básica, configuración avanzada de Nginx para usuarios expertos, gestión de usuarios, permisos y registro de auditoría.

## ✨ Características principales

- **Interfaz de administración segura y atractiva**: Panel de control basado en Tabler que permite crear y gestionar hosts proxy, redirecciones, streams y hosts 404 de forma visual.
- **SSL gratuito con Let's Encrypt**: Obtención y renovación automática de certificados SSL válidos para dominios públicos, con opción de usar certificados personalizados.
- **Listas de acceso y autenticación HTTP básica**: Control de acceso a los hosts mediante listas de IP permitidas/denegadas y autenticación básica de usuario/contraseña.
- **Configuración avanzada de Nginx**: Posibilidad de inyectar directivas Nginx personalizadas para usuarios que necesitan control granular sobre el comportamiento del proxy.
- **Gestión de usuarios y auditoría**: Sistema de usuarios con permisos y registro de auditoría para trazabilidad de cambios en la configuración.
- **Despliegue sencillo con Docker Compose**: Configuración mínima mediante un archivo `docker-compose.yml` con volúmenes persistentes para datos y certificados.

## 📋 Requisitos del sistema

- Docker Engine instalado
- Docker Compose (v2 o superior)
- Puertos 80 y 443 accesibles desde Internet para validación Let's Encrypt y tráfico HTTP/HTTPS
- Puerto 81 accesible para la interfaz de administración
- Dominio público apuntando a la IP del servidor (para certificados Let's Encrypt)

## 🐳 Instalación

### Crear archivo `docker-compose.yml`

Configuración mínima recomendada por la documentación oficial. Los volúmenes `./data` y `./letsencrypt` persisten la base de datos, configuración y certificados SSL.

```yaml
services:
  app:
    image: docker.io/jc21/nginx-proxy-manager:latest
    restart: unless-stopped
    ports:
      - 80:80
      - 81:81
      - 443:443
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

### Levantar la pila

Ejecuta el contenedor en segundo plano. La primera inicialización puede tardar unos segundos por la generación de claves.

```bash
docker compose up -d
```

## ⚙️ Configuración

1. **Crear directorios de persistencia**: Los volúmenes `./data` y `./letsencrypt` se crearán automáticamente al levantar la pila.
2. **Configurar DNS**: Asegúrate de que tu dominio público apunte a la IP pública del servidor donde se ejecuta el contenedor.
3. **Abrir puertos en firewall/router**: Los puertos 80, 443 y 81 deben ser accesibles desde Internet (80 y 443 para validación ACME y tráfico web, 81 para la UI de administración).
4. **Acceder a la interfaz**: Navega a `http://<IP_DEL_SERVIDOR>:81` para acceder al panel de administración.
5. **Primer inicio de sesión**: Consulta la documentación oficial para las credenciales iniciales y el proceso de configuración del usuario administrador.

## 🚀 Primeros pasos

1. Clona este repositorio o crea el archivo `docker-compose.yml` con el contenido anterior.
2. Ejecuta `docker compose up -d` para levantar el contenedor.
3. Accede a la interfaz de administración en `http://<IP_DEL_SERVIDOR>:81`.
4. Completa la configuración inicial del usuario administrador.
5. Añade tu primer host proxy configurando el dominio, la IP/puerto del servicio interno y habilitando SSL con Let's Encrypt.
6. Verifica que el certificado se genera correctamente y que el sitio es accesible vía HTTPS.

## 💡 Casos de uso

- Exponer servicios caseros (Home Assistant, Plex, Nextcloud, etc.) de forma segura con HTTPS válido.
- Centralizar la terminación SSL para múltiples aplicaciones internas.
- Gestionar redirecciones de dominios y subdominios sin tocar configuración de Nginx manualmente.
- Proteger servicios internos con listas de acceso IP o autenticación básica.
- Utilizar como puerta de entrada única para una red doméstica o de pequeña empresa.

## 🔒 Acceso remoto seguro

Para acceder a la interfaz de administración de forma segura desde Internet:

- **Opción A (Recomendada)**: Configura un host proxy en Nginx Proxy Manager para el propio panel de administración (puerto 81) con SSL de Let's Encrypt y autenticación básica o lista de acceso IP.
- **Opción B**: Usa una VPN (WireGuard, Tailscale) para acceder a la red local y luego a `http://<IP_LOCAL>:81`.
- **Opción C**: Expón el puerto 81 solo a IPs de confianza mediante reglas de firewall en el router/servidor.

## 🛠️ Gestión y mantenimiento

### Actualizar a la última versión

Descarga la imagen más reciente y recrea el contenedor manteniendo los volúmenes.

```bash
docker compose pull
docker compose up -d
```

### Copias de seguridad

Realiza backup de los directorios `./data` (base de datos SQLite, configuración) y `./letsencrypt` (certificados y claves).

```bash
tar -czf npm-backup-$(date +%F).tar.gz ./data ./letsencrypt
```

### Consultar logs

Revisa los logs del contenedor para diagnosticar problemas de renovación de certificados o errores de proxy.

```bash
docker compose logs -f app
```

## 📝 Licencia

Este proyecto se distribuye bajo licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.

---

> 📖 **Artículo original**: [Nginx Proxy Manager: Gestión de proxies inversos con interfaz gráfica](https://genbyte.blogspot.com/2026/11/nginx-proxy-manager-gestion-de-proxies.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)