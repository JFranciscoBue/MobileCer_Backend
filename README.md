# MobileCer – Backend de Gestión de Reparaciones

API REST desarrollada para un sistema de gestión y seguimiento de reparaciones de dispositivos electrónicos.

El backend permite administrar usuarios, órdenes de reparación, evidencias fotográficas y notificaciones, centralizando las operaciones del sistema mediante una arquitectura modular.

Proyecto académico colaborativo. Mi participación se centró principalmente en el desarrollo Backend.

## Funcionalidades

### Autenticación y usuarios
- Registro de usuarios.
- Inicio de sesión.
- Autenticación mediante Google OAuth.
- Gestión y consulta de usuarios.
- Administración de roles y credenciales.

### Gestión de órdenes
- Creación de órdenes de reparación.
- Consulta de órdenes registradas.
- Búsqueda por identificador.
- Consulta de órdenes por cliente y técnico.
- Actualización de órdenes.
- Inactivación y reactivación de registros.

### Gestión de evidencias
- Carga de imágenes asociadas a órdenes.
- Almacenamiento de imágenes mediante Cloudinary.
- Consulta de evidencias.
- Eliminación de evidencias y archivos asociados.

### Notificaciones
- Creación y consulta de notificaciones.
- Búsqueda por orden o usuario.
- Reenvío de notificaciones.
- Eliminación de registros.

### Correos electrónicos
- Integración con servicio de correo.
- Envío de notificaciones relacionadas con las órdenes.

## Tecnologías utilizadas

- Node.js
- NestJS
- TypeScript
- PostgreSQL
- TypeORM
- JWT
- Passport
- Google OAuth
- Cloudinary
- Nodemailer / NestJS Mailer
- Swagger

## Arquitectura

El backend utiliza una arquitectura modular con separación de responsabilidades mediante controladores, servicios, DTOs, entidades y módulos.

Principales módulos:

- `UsersModule`: gestión de usuarios.
- `OrdersModule`: operaciones sobre órdenes de reparación.
- `EvidencesModule`: administración de evidencias fotográficas.
- `AuthModule`: registro, inicio de sesión y autenticación con Google.
- `NotificationsModule`: gestión y reenvío de notificaciones.
- `MailModule`: envío de correos electrónicos.
- `DatabaseModule`: configuración y operaciones de base de datos.

## Documentación de la API

El proyecto incorpora Swagger para visualizar y probar los endpoints disponibles.

Con el servidor iniciado, acceder a:

`http://localhost:3000/api`

## Instalación y ejecución

### Requisitos previos

- Node.js
- npm
- PostgreSQL
- Cuenta de Cloudinary para la gestión de imágenes.
- Credenciales de Google OAuth si se desea habilitar ese método de autenticación.
- Configuración de un servicio SMTP para el envío de correos.

### 1. Clonar el repositorio

```bash
git clone https://github.com/JFranciscoBue/MobileCer_Backend.git

cd MobileCer_Backend
```

### 2. Instalar dependencias

```bash
npm install
```

### 3. Configurar variables de entorno

Crear un archivo `.env` a partir de `.env-example`.

Completar las variables con credenciales propias y válidas:

```env
PORT=3000

# PostgreSQL
DB_DATABASE=nombre_de_base_de_datos
DB_HOST=localhost
DB_USER=postgres
DB_PASSWORD=tu_password
DB_PORT=5432

# JWT
JWT_SECRET=replace_with_a_secure_secret

# Cloudinary
CLOUD_NAME=your_cloud_name
API_KEY=your_api_key
API_SECRET=your_api_secret

# Email
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=465
EMAIL_SECURE=true
EMAIL_USER=your_email
EMAIL_PASS=your_app_password

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

### 4. Iniciar el servidor

```bash
npm run start:dev
```

El servidor estará disponible en:

`http://localhost:3000`

## Pruebas

Ejecutar pruebas unitarias:

```bash
npm run test
```

Ejecutar pruebas end-to-end:

```bash
npm run test:e2e
```

Generar reporte de cobertura:

```bash
npm run test:cov
```

## Autor

Juan Francisco Bue y Oscar Padilla como PRINCIPALES.

GitHub: https://github.com/JFranciscoBue
