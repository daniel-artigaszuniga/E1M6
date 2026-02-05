# Tu Primer Servidor Web con Node.js 🚀

Este proyecto consiste en la creación de un servidor web básico utilizando Node.js y su módulo nativo http, sin el uso de frameworks externos como Express.

El objetivo es comprender los fundamentos de Node.js, el manejo de módulos y el funcionamiento básico del protocolo HTTP.

---

## 📌 Tecnologías utilizadas

- Node.js
- Módulo nativo http

---

## 📂 Estructura del proyecto

E1M6/
│── app.js
│── README.md


---

## ⚙️ Cómo ejecutar el proyecto

### Requisitos
Tener Node.js instalado en el sistema.

Para verificar la instalación:
```bash
node -v
Ejecución del servidor
Desde la carpeta del proyecto, ejecutar el siguiente comando en la terminal:

node app.js
Si el servidor se inicia correctamente, se mostrará el mensaje:

Servidor escuchando en http://localhost:3000
Visualización en el navegador
Abrir el navegador web y acceder a la siguiente dirección:

http://localhost:3000
El servidor responderá con el mensaje:

¡Hola Mundo!

🧠 Descripción técnica

El servidor fue creado utilizando el método http.createServer(), el cual recibe una función callback que maneja las peticiones y respuestas HTTP mediante los objetos request y response.

La respuesta se envía con un código de estado 200 (OK) y un contenido de tipo texto plano.

✨ Autor

Proyecto desarrollado como parte de un ejercicio práctico del Bootcamp Full Stack JavaScript.

PD: RECONOZCO QUE PARA EL README SOLICITÉ AYUDA PARA BASICAMENTE CREAR EL PASO A PASO 
EN BASE A LAS INSTRUCCIONES DE LA TAREA