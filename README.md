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
2. **Levantar los contenedores**
   docker-compose up -d --build
   Acceder a la web con http://localhost:8080 - https://localhost:8443
3. **Realizar analisis con Wireshark**
   Utilizar un filtro por http , para que aparezcan todos los resultado referidos a este protocolo
   Luego utilizar un filtrado por tls para recibir los resultados de la web con https

4. **Limpieza del entorno**
   docker-compose down
