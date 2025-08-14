# 📚 Librería Online - Backend (Node.js + Express)

Este repositorio contiene el **backend** para la aplicación web **Librería Online**.  
Está desarrollado con **Node.js** y **Express**, y expone una API REST que provee la información que consume el frontend.

El **frontend** se encuentra en otro repositorio:  
🔗 [Repositorio Frontend - React](https://github.com/joansalcedo1/ejercicio_front_libreria_react/) *(coloca aquí el enlace real)*

---

## 📦 Funcionalidades principales
- Proveer datos de libros (título, autor, precio, imagen, etc.).
- Responder a solicitudes HTTP desde el frontend.
- Manejo de rutas para diferentes recursos.
- Conexión con base de datos *(especificar: MongoDB, MySQL, etc.)*.

---

## 🚀 Tecnologías utilizadas
- **Node.js**
- **Express**
- **Base de datos:** *(colocar aquí la que uses: MongoDB, MySQL, etc.)*
- **Cors** (para permitir peticiones desde el frontend)
- **Dotenv** (manejo de variables de entorno)

---

## 🛠 Cómo ejecutar el backend

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/usuario/backend-libreria.git
2. Entrar en la carpeta

cd backend-libreria


3.0Instalar dependencias

npm install


4.Configurar variables de entorno

Crear un archivo .env en la raíz del proyecto con el siguiente contenido:

PORT=3005
DB_URI=mongodb+srv://joan:joan123456789@cluster0.lihrld.mongodb.net/libros


(Reemplaza los valores con los que correspondan a tu configuración.)

6. Iniciar el servidor

npm start


El backend estará disponible en:

http://localhost:3005

🔗 Conexión con el frontend
--
Para que el frontend funcione, este backend debe estar en ejecución.
El frontend realiza peticiones a las rutas definidas en este servidor.

Ejemplo de rutas:

GET /api/libros → Obtiene todos los libros.

GET /api/libros/:id → Obtiene un libro específico.

🎯 Objetivo del proyecto
--
Servir datos al frontend de la librería online.

Practicar la creación de APIs REST con Node.js y Express.

Implementar comunicación entre frontend y backend.
