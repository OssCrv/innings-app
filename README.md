# innings-app — Shift Scheduling Web App (Node.js & EJS)

Full-stack shift and appointment scheduling web application built with **Node.js** and **EJS** server-side rendering.

## Overview

Initial Node.js/EJS implementation of the Innings shift-management workflow. For the decoupled Java/Spring and Angular architecture, see the related repositories below.

## Tech Stack

- **Runtime & Backend:** Node.js, JavaScript
- **Templating:** EJS (Embedded JavaScript), HTML, CSS

## Related Repositories

- **Backend REST API (Java 17 / Spring):** [innings-app-java](https://github.com/OssCrv/innings-app-java)
- **Frontend Application (Angular / TypeScript):** [innings-app-angular](https://github.com/OssCrv/innings-app-angular)

## Getting Started (Local Setup)

1. **Clone the repository:**

```bash
git clone [https://github.com/OssCrv/innings-app.git](https://github.com/OssCrv/innings-app.git)
cd innings-app
```

2. **Install dependencies and run:**

```bash
npm install
npm start
```

## Author

**Ossman Carvajal** — [LinkedIn](https://linkedin.com/in/carvajalossman) · `carvajalossman@gmail.com`


##Español

# Inning App

Aplicación web en Node.js para gestionar turnos ("innings") por dependencia y categoría.

## Características
- Express como framework HTTP con vistas renderizadas en EJS.
- Gestión de sesiones y autenticación básica con contraseñas cifradas en bcryptjs.
- Administración de dependencias y categorías vinculadas a turnos.
- Registro de turnos diarios y visualización filtrada por dependencia/categoría.
- Archivos SQL de ejemplo para inicializar la base de datos MySQL.

## Requisitos previos
- [Node.js](https://nodejs.org/) 16 o superior.
- Servidor MySQL accesible y credenciales con permisos de lectura/escritura.

## Configuración
1. Clona el repositorio y entra en el directorio del proyecto.
2. Instala las dependencias:
   ```bash
   npm install
   ```
3. Crea un archivo `.env` en la raíz del proyecto con las siguientes variables:
   ```env
   APP_PORT=7070
   DB_HOST=localhost
   DB_USER=tu_usuario
   DB_PASS=tu_contraseña
   DB_NAME=innings_app
   ```
   Ajusta los valores según tu entorno. `APP_PORT` es opcional y por defecto se usa `7070`.
4. Inicializa la base de datos ejecutando el script SQL de `src/sql/db.v1.sql` en tu servidor MySQL.

## Scripts disponibles
- `npm run start`: inicia el servidor en modo producción (usa `src/app.js`).
- `npm run dev`: inicia el servidor con recarga automática usando Nodemon.

## Estructura principal
```
src/
├── app/
│   ├── controller/       # Controladores de dependencias, categorías, innings y auth.
│   ├── model/            # Modelos MySQL para acceder a la base de datos.
│   ├── routes/           # Definición de rutas Express.
│   ├── views/            # Plantillas EJS.
│   ├── public/           # Recursos estáticos (sirve bajo /resources).
│   └── server.config.js  # Configuración principal de Express y sesiones.
├── public/               # Recursos compartidos fuera de app/.
└── sql/                  # Scripts SQL de inicialización.
```

## Uso básico
1. Inicia el servidor (`npm run dev` o `npm run start`).
2. Abre `http://localhost:<APP_PORT>` en tu navegador.
3. Inicia sesión con un usuario presente en la tabla `users` (el script SQL crea un usuario administrador de ejemplo).
4. Gestiona dependencias, categorías y turnos desde las vistas disponibles.

## Desarrollo
- El servidor sirve archivos estáticos desde `src/public` bajo la ruta `/resources`.
- Las funciones de acceso a datos usan un pool MySQL definido en `src/app/db.js` y requieren las variables de entorno configuradas.
- Para modificar la lógica de negocio revisa los controladores dentro de `src/app/controller`.

## Licencia
Proyecto con licencia ISC (ver `package.json`).
