# SICOFO · Sistema de Control de Folios · SPyAP

Sistema de foliado y seguimiento de correspondencia (HTML + Bootstrap + JS). **Prototipo**: los datos viven en `localStorage`, es decir, por navegador. Para uso real con varios usuarios se necesita un backend.

## Cuentas de prueba
`ADM-001` (Admin) · `SEC-001` (Visor) · `LS-001` (Foliador de Secretaría) · `LD-001`, `LD-002`, `SOL-001..003` (Foliadores de área).

## Inicio de sesión
El modo de pruebas permite ingresar con un número de empleado activo y dejar vacía la contraseña. Para exigir la contraseña registrada, cambiar `LOGIN_SIN_PASSWORD_TEMPORAL` a `false` en `js/main.js`. Las cuentas incluidas en una instalación de demostración nueva usan `1234` cuando se exige contraseña.

## Reglas de folios
- Formato `SIGLA/NNN/AÑO`; serie independiente por área y por tipo de documento.
- La numeración **reinicia en 001 cada año**.
- Cancelados y rechazados **conservan su número** (no se reutiliza) y quedan en el historial del folio.
- Un foliador solo cancela/reasigna/asigna folios de la serie de **su** área.
- Las solicitudes ("Solicitar folio a otra Área") van al área elegida en **Seleccionar Área**, entre las que el administrador designó al usuario en *Nuevo usuario*; sin áreas designadas no se solicita. Usuarios anteriores sin designación conservan su superior inmediato.

## Seguimiento de folios
- El área que registra directamente un folio o envía la solicitud es responsable del seguimiento. Sus foliadores pueden actualizarlo cuando el folio está asignado y abierto. El área que recibe una solicitud puede asignarla o rechazarla y consultar su seguimiento.
- Los folios cancelados y cerrados se consultan en modo de lectura. Solo puede reasignarse el último folio directo de la serie del área, tipo y año mientras siga en «Folio generado». Si un folio asignado y abierto no admite reasignación, puede cancelarse conservando su número.
- La corrección administrativa conserva el área y el año del número. Puede corregir número y tipo cuando estén disponibles en la serie de destino.
- Estados: Folio generado → Documentado sellado de recibido → Respuesta recibida → Respuesta turnada a → Documento cerrado.
- **Incidencias** y **Memorandum de Comisión** no llevan "Respuesta turnada a" (`TIPOS_SIN_TURNADO` en `js/main.js`).

## Visor
- El selector de años va en orden creciente (el más reciente a la derecha) y muestra 3 a la vez; con más de 3 aparecen flechas para recorrerlos.
- Filtros de *Consultar oficios*: búsqueda, tipo, área (texto), estatus y **Seleccionar área** (lista de todas las áreas; "Todas" no filtra).

## Pruebas
`node tests/folios.test.js` (sin dependencias).

## Identidad visual (SICOFO · Gobierno de Chiapas)
- Logos: `img/logo-sicofo.png` (encabezado y favicon) e `img/banner-login.png` (banner del login).
- Grecas y textura tomadas del manual de marca: `img/greca-rombos.svg` (cenefa), `img/greca-zigzag.svg` (disponible) y `img/textura-beige.svg` (fondo).
- Paleta en `:root` de `css/style.css`: magenta `#D80069`, verde `#009884`, rojo `#DC0000`, vino `#801828`, azul `#283870`, beige `#EFE7E0`.
