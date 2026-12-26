# Mi Primer Proyecto — Laravel Rust

Proyecto desarrollado con **Laravel Rust**, utilizando **MySQL** como motor de base de datos.

## Tecnologías

- Rust
- Laravel Rust 0.4
- MySQL / MariaDB
- Cargo
- Node.js y npm

## Requisitos

Antes de instalar el proyecto, necesitas:

- [Rust](https://www.rust-lang.org/tools/install) 1.99 o superior.
- [Node.js](https://nodejs.org/) y npm.
- [Git](https://git-scm.com/).
- [Laravel CLI](https://laravel.com/install).
- [XAMPP](https://www.apachefriends.org/) con el servicio de base de datos activo.

## Instalación

### 1. Clonar el repositorio

```bash
git clone URL_DE_TU_REPOSITORIO
cd mi-primer-proyecto
```

### 2. Configurar las variables de entorno

Copia el archivo de ejemplo:

En Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Edita `.env` y configura tu conexión:

```env
DB_CONNECTION=mysql
DATABASE_URL=mariadb://root@127.0.0.1:3306/laravel
```

Esta configuración supone que el usuario `root` no tiene contraseña. Si tu instalación utiliza otra contraseña, actualiza la URL.

### 3. Crear la base de datos

1. Inicia el servicio MySQL de XAMPP.
2. Abre phpMyAdmin: http://localhost/phpmyadmin
3. Crea una base de datos llamada `laravel`.

### 4. Generar la clave de la aplicación

```bash
cargo run -- key:generate
```

### 5. Instalar dependencias y comprobar el proyecto

```bash
npm install
cargo check
```

### 6. Ejecutar las migraciones

```bash
laravel migrate
```

### 7. Iniciar el proyecto

```bash
laravel dev
```

Abre en el navegador:

http://127.0.0.1:8000

## Configuración de la base de datos

El proyecto utiliza el controlador MySQL habilitado en `Cargo.toml`:

```toml
laravel-rust = { version = "0.4", features = ["database-mysql", "redis", "sqs"] }
```

La conexión se define en:

```text
src/config/database.rs
```

## Seguridad

- No subir el archivo `.env` al repositorio.
- No publicar contraseñas ni claves privadas.
- Cada desarrollador debe configurar su propio archivo `.env`.
- Mantener `.env.example` actualizado con valores de ejemplo.

## Autor

Christian Dennys Quispe Lima

## Estado del proyecto

En desarrollo.