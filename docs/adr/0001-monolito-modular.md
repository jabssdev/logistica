# 0001. Monolito modular organizado por dominios

- Estado: Aceptado
- Fecha: 2026-12-19

## Contexto

El sistema abarca operaciones, flota, almacén, comercial y finanzas, y lo desarrolla una sola persona.

Estos dominios están muy relacionados. Por ejemplo, cuando un envío sale a ruta, su vehículo y su conductor dejan de estar disponibles; lo mismo ocurre cuando sale un despacho. Si cada controlador actualiza por su cuenta esas tablas, la misma regla queda repetida en varios sitios y puede divergir.

## Decisión

Usaremos una sola aplicación Laravel, con una sola base de datos y un solo despliegue, organizada por dominios.

- Los controladores reciben la petición y devuelven la respuesta.
- Los Form Requests validan los datos y las Policies autorizan.
- Las Actions ejecutan un caso de uso. Los Services agrupan lógica que comparten varias.
- Los Enums representan los estados.
- Los Events comunican hechos a otros dominios y los Jobs ejecutan trabajo en segundo plano.
- Un dominio no escribe directamente en las tablas de otro: usa sus Actions o reacciona a sus eventos.

Cada pieza se añade cuando resuelve un problema; un CRUD sencillo no necesita todas.

## Alternativas consideradas

- **MVC sin división por dominios:** es más simple al inicio, pero facilita que las reglas de un dominio se dispersen por los controladores de otros.
- **Microservicios:** permiten desplegar y escalar por separado, pero exigen comunicación por red, consistencia entre bases de datos y más infraestructura. Hoy no hay una necesidad que lo justifique.

## Consecuencias

- Una operación que afecta a varios dominios puede usar una transacción local.
- Hay un solo proyecto que probar y desplegar.
- Todos los módulos se despliegan juntos, y un fallo grave puede afectar a toda la aplicación.
- Laravel no impone los límites entre dominios: dependen de la revisión y, más adelante, de pruebas de arquitectura.
- La estructura de carpetas se decidirá en otro ADR, tras el análisis de dominios.
- Extraer un servicio, como el asistente de IA, requerirá su propio ADR.
