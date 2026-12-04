---
title: 'Tienda de reservas v2'
type: 'feature'
created: '2026-11-29'
status: 'review'
route: 'full'
review: 'thorough'
baseline_commit: 'develop'
---

# Tienda de reservas v2

Rediseño del asistente de reserva de la tienda con la propuesta del equipo.
Maqueta: https://claude.ai/artifact/Y4hdPqSeCJ2C73DZ7tY3Uy. Jean dio la orden
de construirla el 2026-11-29, después de la 12.4.

La **portada** de la tienda no cambia (plantillas Clásica, Esencia, Nocturna y
Galería, Story del 2026-11-22). Cambia el **asistente** que se abre al
reservar.

## Qué hace

Pantalla completa sobre la tienda, con la barra y la portada **del negocio**
(logo, nombre, sede, dirección, horario y banner de la sede). tivu queda solo
en el pie: «Reservas con tivu». Todo toma el color del negocio y el fondo de
su plantilla.

1. **Servicio.** Tarjetas con la foto del servicio (o su color con la inicial
   si no tiene), buscador y filtro por categoría. Se suma o se quita sin salir.
   Con varios servicios, «Todo seguido» o «Por separado»; si nadie hace todo en
   una cita, «Por separado» queda elegido solo. Si el cliente ya eligió en la
   tienda, el asistente abre en el paso 2.
2. **Profesional.** Tarjetas con foto, perfil y lo que hace; «Cualquier
   profesional» si hay más de uno; con uno solo, ya viene elegido. Etiqueta con
   su primera hora libre: «Hoy desde 3:00 pm» (verde) o «Mañana, 9:00 am»
   (ámbar). Por separado, una pestaña por servicio; al elegir, salta a la que
   falta.
3. **Fecha y hora.** Calendario del mes con los días sin horas en gris (hasta
   90 días) y las horas en Mañana, Tarde y Noche. Abre en el primer día con
   horas. Se mantiene el aviso de la hora que se llevó otro cliente (6.4) y la
   marca de descuento por horario (11.3).
4. **Tus datos.** Los campos de siempre, con validación en vivo: el botón se
   activa cuando están nombre, celular de 9 dígitos, correo y privacidad.
   «¿Tienes una gift card?» (12.4), pago con Yape o en el local (7.2) y
   Turnstile (6.10).
5. **Reserva hecha.** Código con botón de copiar, los datos de cada cita, la
   dirección, «Agregar a mi calendario» (un `.ics` armado en el navegador,
   hora de Lima), **«Cambiar o cancelar»** (abre Gestionar mi cita; con varias
   citas, un enlace en cada una) y el WhatsApp del negocio. El título dice
   «Revisa tu correo y confirma» cuando la reserva nace pendiente (6.7).
   **Con Yape** (7.2), aquí mismo: «Separamos tu hora. Falta el pago.», el QR,
   la cuenta atrás y la subida de la captura (el componente `PagoYape`, el
   mismo de la página de pago del correo P-1).

Resumen «Tu reserva» fijo a la derecha; en celular, una barra abajo con el
total y «Continuar».

## Backend

Dos lecturas nuevas en `HorariosPublicos`, del mismo motor que `/horarios`,
con el limitador `calendario` (20/min por IP, tienda y sede). Contrato en
`docs/api-contract.md`, § Tienda pública.

- `GET /publico/{slug}/sucursal/{sede}/dias?mes&servicios[]&profesional_id`
- `GET /publico/{slug}/sucursal/{sede}/primeras-horas?servicios[]`
- `POST …/reservar`: cada `citas[]` trae `gestionar_url`, un enlace nuevo de
  Gestionar mi cita (`EnlaceDeCita::crear`, como los correos).

## Lo que se queda fuera o cambia frente a la maqueta

- Las reseñas en la barra, los íconos por categoría, la zona horaria, el
  «Motivo de consulta» como lista y los términos de tivu (notas de la maqueta).
- «Te recordamos un día antes» no se promete: el negocio puede apagar el
  recordatorio. Dice «Si algo cambia en tu cita, te escribimos».

## Pruebas

- `tests/Feature/Publico/DisponibilidadTiendaV2Test.php` (8): días del mes,
  por profesional, rango de 90 días, 404 sin detalle, primeras horas.
- `HorariosPublicosTest`, `ReservarTest` y `MiCitaTest` siguen en verde.
- Navegador (tienda de ejemplo con mocks), escritorio y celular: el flujo
  completo en cita única y por separado.
