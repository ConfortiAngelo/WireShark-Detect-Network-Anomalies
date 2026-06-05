# Análisis Comparativo: Seguridad en Tráfico HTTP vs HTTPS

Este proyecto de laboratorio tiene como objetivo demostrar la diferencia en la confidencialidad de la información transmitida a través de protocolos HTTP (texto plano) e HTTPS (cifrado) mediante el uso de Wireshark y contenedores Docker.

## 🛠 Requisitos previos
Para ejecutar este laboratorio, necesitas tener instalado:
- **Docker** y **Docker Compose**.
- **Wireshark** (para la captura y análisis de tráfico).

## 🚀 Cómo ejecutar el laboratorio

1. **Clona el repositorio:**
   ```bash
   git clone [https://github.com/tu-usuario/nombre-del-repo.git](https://github.com/tu-usuario/nombre-del-repo.git)
   cd nombre-del-repo
2. **Crear carpeta certs y certificados**
   Crear una carpeta **certs** dentro de **https_server**
   Para el servidor HTTPS, necesitamos generar nuestros propios certificados autofirmados
   Ejecutar :
   ```bash
   openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout server.key -out server.crt
3. **Levantar los contenedores**
   ```bash
   docker-compose up -d --build
   Acceder a la web con http://localhost:8080 - https://localhost:8443
5. **Realizar analisis con Wireshark**
   Utilizar un filtro por http , para que aparezcan todos los resultado referidos a este protocolo
   Luego utilizar un filtrado por tls para recibir los resultados de la web con https

6. **Limpieza del entorno**
   ```bash
   docker-compose down
