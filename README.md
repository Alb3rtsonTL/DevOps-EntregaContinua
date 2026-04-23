# DevOps · Entrega Continua con Docker [![web](https://img.shields.io/badge/repo-blue)](https://github.com/Alb3rtsonTL/DevOps-EntregaContinua)

![Info](https://img.shields.io/badge/type-Practice-white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Docker Hub](https://img.shields.io/badge/Docker%20Hub-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Versión](https://img.shields.io/badge/Versi%C3%B3n-1.0-brightgreen)](https://github.com/Alb3rtsonTL/DevOps-EntregaContinua)

---

## 📑 Descripción

Práctica académica de la Electiva DevOps que cubre el **ciclo completo de contenerización** con Docker:

1. App web **Hello World** (HTML + CSS + JS)
2. **Dockerfile** para construir la imagen usando `nginx:alpine`
3. Publicación de la imagen en **Docker Hub**

---

## 🛠 Tecnologías Utilizadas

| Herramienta | Rol |
|---|---|
| **HTML / CSS / JS** | App web estática Hello World |
| **Docker** | Contenerización de la app |
| **Dockerfile** | Instrucciones para construir la imagen |
| **nginx:alpine** | Servidor web base dentro del contenedor |
| **Docker Hub** | Registro público para almacenar y distribuir la imagen |

---

## 🐳 ¿Qué es Docker?

**Docker** es una plataforma de contenerización que permite empaquetar una aplicación junto con todas sus dependencias en una unidad llamada **contenedor**. Los contenedores son:

- **Portables**: corren igual en cualquier máquina que tenga Docker.
- **Ligeros**: comparten el kernel del sistema operativo anfitrión.
- **Reproducibles**: la misma imagen produce siempre el mismo entorno.

---

## 📄 Estructura del Proyecto

```
DevOps-EntregaContinua/
├── index.html       # App Hello World
├── styles.css       # Estilos de la app
├── scripts.js       # Lógica JS (theme toggle, año)
├── Dockerfile       # Instrucciones para construir la imagen
└── README.md
```

---

## 🚀 Pasos para reproducir

### 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/Alb3rtsonTL/DevOps-EntregaContinua.git
cd DevOps-EntregaContinua
```

---

### 2️⃣ Construir la imagen Docker

```bash
docker build -t devops-cd-helloworld .
```

| Flag | Descripción |
|---|---|
| `-t devops-cd-helloworld` | Nombre (tag) de la imagen |
| `.` | Ruta al Dockerfile (directorio actual) |

Verificar que la imagen fue creada:

```bash
docker images
```

---

### 3️⃣ Correr el contenedor localmente

```bash
docker run -d -p 8080:80 --name cd-helloworld devops-cd-helloworld
```

| Flag | Descripción |
|---|---|
| `-d` | Modo detached (segundo plano) |
| `-p 8080:80` | Mapea puerto 8080 del host → 80 del contenedor |
| `--name cd-helloworld` | Nombre del contenedor |

Abrir en el navegador: **http://localhost:8080**

---

### 4️⃣ Subir la imagen a Docker Hub

#### a) Iniciar sesión en Docker Hub

```bash
docker login
```

#### b) Etiquetar la imagen con tu usuario de Docker Hub

```bash
docker tag devops-cd-helloworld alb3rtsontl/devops-cd-helloworld:1.0
```

> Formato: `<usuario-dockerhub>/<nombre-imagen>:<tag>`

#### c) Hacer push al registro

```bash
docker push alb3rtsontl/devops-cd-helloworld:1.0
```

La imagen estará disponible en:  
👉 `https://hub.docker.com/r/alb3rtsontl/devops-cd-helloworld`

---

### 5️⃣ (Opcional) Descargar y correr desde Docker Hub

Cualquier persona puede correr la imagen con:

```bash
docker pull alb3rtsontl/devops-cd-helloworld:1.0
docker run -d -p 8080:80 alb3rtsontl/devops-cd-helloworld:1.0
```

---

## 🗒 Comandos útiles

```bash
# Ver contenedores corriendo
docker ps

# Ver todos los contenedores (incluyendo detenidos)
docker ps -a

# Detener el contenedor
docker stop cd-helloworld

# Eliminar el contenedor
docker rm cd-helloworld

# Eliminar la imagen
docker rmi devops-cd-helloworld

# Ver logs del contenedor
docker logs cd-helloworld
```

---

## 📝 Dockerfile explicado

```dockerfile
FROM nginx:alpine          # Imagen base: nginx ligero (~10 MB)
LABEL maintainer="Alb3rtsonTL"

COPY index.html  /usr/share/nginx/html/index.html   # Copia la app
COPY styles.css  /usr/share/nginx/html/styles.css
COPY scripts.js  /usr/share/nginx/html/scripts.js

EXPOSE 80                  # Documenta el puerto que usa la app
CMD ["nginx", "-g", "daemon off;"]  # Inicia nginx en primer plano
```

---

- **Autor:** [Alb3rtsonTL](https://github.com/Alb3rtsonTL) – Albertson Terrero López
- **Licencia:** MIT License
- **Versión:** 1.0