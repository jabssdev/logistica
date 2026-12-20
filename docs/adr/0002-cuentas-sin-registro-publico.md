# 0002. Cuentas creadas por un administrador

- Estado: Aceptado
- Fecha: 2026-12-19

## Contexto

Es un sistema interno que manejará información de clientes, operaciones y finanzas. Cada persona necesita un rol acorde con su trabajo, así que una cuenta abierta por cualquiera no tiene un caso de uso válido.

## Decisión

No habrá registro público. Un administrador creará las cuentas y asignará sus roles. Laravel Fortify seguirá gestionando el inicio de sesión, la recuperación de contraseña y la autenticación de dos factores.

## Alternativas consideradas

- **Registro público con aprobación:** reduce el trabajo inicial del administrador, pero añade un formulario expuesto y cuentas pendientes que gestionar.
- **Registro por invitación:** evita que el administrador defina contraseñas, pero requiere enlaces con caducidad y correo. Puede añadirse más adelante.

## Consecuencias

- Se reduce la superficie expuesta y cada cuenta tiene un responsable.
- El alta de usuarios depende de que haya un administrador disponible.
- El primer administrador debe crearse por otro medio, como un seeder o un comando.
- Falta definir cómo recibirá cada usuario su acceso inicial sin compartir una contraseña de forma insegura.
