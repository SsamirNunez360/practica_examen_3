# API de Personas — ISC-305

En esta práctica hice una API con Laravel y MySQL para registrar, consultar, actualizar y eliminar personas. Usé Postman para probar las peticiones y revisar las respuestas en JSON.

## Cómo ejecutar el proyecto

Desde la carpeta principal del repositorio, entra a `backend`, instala las dependencias y crea tu archivo `.env` si todavía no existe:

```bash
cd backend
composer install
cp -n .env.example .env
```

Crea una base de datos llamada `isc305_unidad3` en MySQL. En el archivo `.env`, selecciona `mysql` en `DB_CONNECTION`, coloca `isc305_unidad3` en `DB_DATABASE` y escribe tu usuario y contraseña de MySQL. Si `APP_KEY` está vacío, ejecuta `php artisan key:generate`.

Después, desde `backend`, ejecuta:

```bash
php artisan config:clear
php artisan migrate
php artisan serve --port=8002
```

## Rutas que probé en Postman

La dirección de la API es `http://localhost:8002`. Si el servidor muestra otro puerto, usa ese en Postman.

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/hola` | Comprueba que la API esté funcionando. |
| GET | `/api/personas` | Lista las personas registradas. |
| GET | `/api/personas/{id}` | Busca una persona por su ID. |
| POST | `/api/personas` | Registra una persona. |
| PUT | `/api/personas/{id}` | Actualiza los datos de una persona. |
| DELETE | `/api/personas/{id}` | Elimina una persona. |

Para crear o actualizar una persona, envié `dni`, `nombre` y `fecha_nacimiento` en el cuerpo JSON. El DNI va entre comillas para conservar los ceros iniciales. En las rutas con `{id}`, usé el número que devolvió la API al crear el registro.

La colección de Postman está en la carpeta `postman/`.