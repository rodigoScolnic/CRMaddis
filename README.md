# CRMaddis

CRM multiusuario para administrar clientes, tareas y fechas de entrega. Stack: Node.js, Express y PostgreSQL; frontend responsive en HTML/CSS/JavaScript.

## Funcionalidades
- Registro público e inicio de sesión con email y contraseña.
- Espacio privado por usuario: cada cuenta accede exclusivamente a sus clientes, tareas y métricas.
- Panel con métricas, tareas pendientes, vencidas y próximas entregas.
- Clientes: alta, edición, búsqueda y eliminación protegida ante tareas vinculadas.
- Tareas: alta, edición, asignación a cliente, prioridad, estado, vencimiento y marcado rápido como completada.
- Contraseñas hasheadas con bcrypt y sesiones JWT.

## Requisitos y configuración
1. Copiar `.env.example` a `.env` y completar `DATABASE_URL` y `JWT_SECRET`.
2. Ejecutar `npm install`.
3. Crear la base PostgreSQL y ejecutar `npm run db:init`.
4. Ejecutar `npm run dev` y abrir http://localhost:3000.
5. Cualquier persona puede crear su cuenta desde la pantalla de acceso.

## API
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `GET|POST|PUT|DELETE /api/clients`
- `GET|POST|PUT|PATCH|DELETE /api/tasks`
- `GET /api/dashboard`

Todas las rutas salvo health y autenticación requieren Bearer JWT. Las consultas de clientes, tareas y dashboard están limitadas al usuario autenticado.

## Deploy en Render
Crear un Web Service desde este repositorio y configurar `DATABASE_URL` y `JWT_SECRET`. Build: `npm install`; Start: `npm start`. Al iniciar, el servidor agrega las columnas de propiedad y asigna los registros existentes al primer usuario, conservando sus datos.

## Seguridad
No subir el archivo `.env`. Usar secretos largos y únicos. El registro valida email y contraseña, aplica hash bcrypt y evita emails duplicados.
