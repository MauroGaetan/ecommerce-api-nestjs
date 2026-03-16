<p align="center">
  <a href="https://nestjs.com" target="blank">
    <img src="https://nestjs.com/img/logo-small.svg" width="120" alt="NestJS Logo" />
  </a>
</p>

# 🛒 E-commerce API

API backend de comercio electrónico desarrollada con **Node.js** y **NestJS**.  
Permite gestionar usuarios, productos, categorías y órdenes de compra con autenticación segura y control de acceso por roles.

---

## 🚀 Tecnologías utilizadas

- Node.js
- NestJS
- TypeScript
- PostgreSQL
- TypeORM
- JWT (Autenticación)
- Swagger (Documentación de API)
- Cloudinary (almacenamiento de imágenes)

---

## ⚙️ Funcionalidades

- Registro y autenticación de usuarios
- Control de acceso mediante roles
- Gestión de productos
- Gestión de categorías
- Creación de órdenes de compra
- Subida de imágenes de productos con Cloudinary
- Documentación interactiva con Swagger

---

## 📂 Estructura del proyecto

```
src
├── Auth
├── Categories
├── Files
├── Orders
├── OrderDetails
├── Products
└── Users
```

---

## 📦 Instalación

Clonar el repositorio

```bash
git clone https://github.com/maurogaetan/ecommerce-api-nestjs.git
```

Entrar a la carpeta del proyecto

```bash
cd ecommerce-api-nestjs
```

Instalar dependencias

```bash
npm install
```

---

## 🔑 Variables de entorno

Crear un archivo `.env` basado en `.env.example` y completar las variables necesarias.

Ejemplo:

```env
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=password
DB_NAME=ecommerce
JWT_SECRET=your_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

---

## ▶️ Iniciar el servidor

```bash
npm run start
```

---

## 📚 Documentación de la API

Swagger disponible en:

```
http://localhost:3000/api
```

---

## 👨‍💻 Autor

**Mauro Francisco Gaetan**

Full Stack Developer especializado en Backend  
Node.js | NestJS | PostgreSQL
