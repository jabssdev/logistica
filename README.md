# Logística

Sistema de gestión para una empresa de transporte y logística. Abarcará envíos, despachos, flota, almacén, gestión comercial y finanzas.

> **En desarrollo.** Hoy incluye la base técnica: inicio de sesión, recuperación de contraseña, autenticación de dos factores y ajustes de la cuenta. Los módulos de logística se irán añadiendo según la [hoja de ruta](docs/roadmap.md).

## Objetivo

En una empresa de transporte, las áreas dependen unas de otras: el avance de un envío cambia la disponibilidad del vehículo y del conductor, y la entrega da paso a la facturación. El proyecto busca reunir esos procesos en un solo sistema, con límites claros entre dominios, un esquema versionado y pruebas automatizadas.

## Tecnologías

- **Backend:** PHP 8.5, Laravel 13 y Fortify
- **Frontend:** React 19, TypeScript, Inertia 3 y Tailwind CSS 4
- **Base de datos:** MySQL
- **Calidad:** Pest, Larastan, Pint y Vite+

## Arquitectura

La aplicación será un monolito modular organizado por dominios. El [mapa de dominios](docs/domains/README.md) define sus límites, y las decisiones y alternativas están en los [registros de arquitectura](docs/adr/README.md).

## Instalación

Necesitas PHP 8.5, Composer 2, Node 26, pnpm 12 y MySQL.

1. Clona el repositorio y entra en su carpeta.
2. Crea una base de datos MySQL vacía llamada `logistica`.
3. Copia `.env.example` como `.env` y ajusta las credenciales `DB_*`.
4. Instala las dependencias, ejecuta las migraciones y compila el frontend:

    ```bash
    composer setup
    ```

5. Crea el usuario de prueba, solo en tu entorno local:

    ```bash
    php artisan db:seed
    ```

6. Inicia la aplicación:

    ```bash
    composer run dev
    ```

Abre <http://localhost:8000> e ingresa con `test@example.com` y la contraseña `password`.

## Pruebas y calidad

```bash
php artisan test     # solo las pruebas
composer ci:check    # formato, tipos, análisis estático y pruebas
```

## Forma de trabajo

Cada tarea se desarrolla en su propia rama, con [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/), y se integra en `main` mediante un Pull Request.

Uso asistentes de IA como apoyo para documentar y programar. Reviso y entiendo cada cambio antes de integrarlo.

## Licencia

Distribuido bajo la [licencia MIT](LICENSE).
