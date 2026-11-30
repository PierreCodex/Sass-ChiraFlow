---
title: 'Story 12.4 — Gift cards'
type: 'feature'
created: '2026-11-29'
status: 'in-progress'
route: 'full'
review: 'thorough'
baseline_commit: 'develop'
---

# Story 12.4 — Gift cards

Épica 12 (lo que Premium promete y aún no existe). Función de plan
`giftcard`, que ya está en `CatalogoFunciones::PREMIUM_EXTRA`. Decisiones y
textos aprobados por Jean el 2026-11-29. Maqueta:
https://claude.ai/artifact/Afdt29eHUcomqncAJaoCSw

## Decisiones (2026-11-29)

1. **Se venden solo desde el panel** (Caja → Gift cards). Comprarlas en línea
   queda para cuando haya pago en línea (Épica 7 o 10).
2. **Vigencia: 12 meses por defecto**; al venderla se elige 3, 6 o 12.
3. **El código se anota al reservar y el saldo baja al cobrar.** En la tienda
   el cliente escribe el código, ve que es válido y su saldo; nada se descuenta
   hasta que recepción cobra la cita en caja. Una cita que no se hace no gasta
   saldo.
4. **Se anula solo si no se usó**, con motivo, por quien gestiona la
   configuración (dueño o admin). La devolución queda como egreso en la caja.
5. **Diseño:** la tarjeta sale con la marca de la tienda (logo, colores y
   fuente de Apariencia) y, al venderla, se elige la ocasión: Clásico,
   Cumpleaños, Día de la Madre, Navidad o San Valentín. La imagen propia queda
   para después.
6. **Textos aprobados:** GC-1 (a quien la recibe) y GC-2 (recordatorio antes
   de vencer), abajo.
7. **Quien la recibe queda como cliente del negocio** (se elige o se crea al
   venderla). Así el WhatsApp respeta su consentimiento (AD-22) y en caja su
   tarjeta aparece sola.

## Qué hace

### Venderla (panel)

- **Caja → Gift cards** (módulo `caja`, función `giftcard`): la lista con
  filtros (Activa, Usada, Vencida, Anulada) y búsqueda por código o nombre,
  con el resumen arriba (vendidas, canjeadas, saldo por usar).
- **Vender:** tipo **por monto** (S/ 10 a S/ 5,000) o **por servicio** (uno del
  catálogo; se cobra su precio, editable); **para** quién (un cliente, que se
  puede crear ahí mismo); **de** parte de quién (texto, y opcionalmente quien la
  compra como cliente); mensaje (hasta 140 caracteres); ocasión; vigencia; y el
  método de cobro (los de la caja).
- La venta entra a la caja como **ingreso** (`origen = giftcard`), igual que un
  paquete: en la caja abierta de la sede, o «sin caja».
- Se genera un **código** `XXXX-XXXX-XXXX`: 4 letras del negocio y 8 al azar
  sin caracteres que se confundan (sin 0/O, 1/I/L).
- Se envía **GC-1** por correo y por WhatsApp (si aceptó). «Reenviar» y
  «Copiar enlace» para mandarla a mano.

### Recibirla (página pública, sin cuenta)

- `{slug}.tivuapp.store/gift/{secreto}`: la tarjeta con la marca del negocio y
  la ocasión, para quién y de quién, el mensaje, el código, el saldo (o el
  servicio que incluye), la vigencia y «Reservar mi cita».
- El enlace es como el de la encuesta y el presupuesto: 40 caracteres al azar,
  en la base solo su sha256 (`accesos_gift_card`), uno nuevo por mensaje.
- Vencida, usada o anulada: la página lo dice, sin culpar al cliente.

### Usarla

- **Al reservar en la tienda:** campo opcional «¿Tienes una gift card?». Se
  valida al escribirla (válida, saldo o servicio) y queda anotada en la cita
  (`citas.gift_card_id`). Una de servicio solo vale si la reserva lleva ese
  servicio. Si la reserva pedía adelanto (Épica 7), con una gift card que
  paga toda la reserva no se pide. Si no alcanza (decisión del 2026-11-30):
  con Yape opcional el resto va en el local; con Yape obligatorio no se puede
  usar en esa reserva.
- **Al cobrar en caja:** método «Gift card». Si la cita tiene una anotada sale
  ya puesta; si no, se escribe el código.
  - **Por monto:** usa el saldo de la cita hasta donde alcance la tarjeta (o
    menos, si recepción lo baja). Lo que falte se cobra con otro método.
  - **Por servicio:** cubre la línea de ese servicio en la cita, una vez.
  - El canje **no es un movimiento de caja**: no suma ingresos ni efectivo
    (los soles entraron al venderla). Queda en `gift_card_usos` y el saldo de
    la cita lo descuenta (`cubierto_giftcard`, como `cubierto_paquete`).
- **Rechazos** (422, en español y sin culpar al cliente): «Esta gift card
  venció el 29/11/2027.», «Esta gift card ya se usó por completo.», «Esta gift
  card fue anulada por el negocio.», «Esta gift card es para Masaje relajante y
  la cita no lo incluye.», «No encontramos esa gift card. Revisa el código.».

### Estados

`activa` → `usada` (saldo 0, o el servicio canjeado) · `anulada`.
**`vencida`** se calcula (activa con `vence_el` antes de hoy), no se guarda.

### Reportes

- En Gift cards y en Reportes (si el plan tiene la función): **vendidas**
  (cantidad y soles en el rango), **canjeadas** (soles usados en el rango) y
  **saldo por usar** (hoy, de las activas sin vencer). También **vencieron sin
  usar** (soles).
- Los ingresos de Reportes siguen siendo las citas atendidas: la cita pagada
  con gift card cuenta una vez, como servicio; la venta de la tarjeta está en
  la caja.

### Avisos

- **GC-1** (al cliente que la recibe, al venderla o reenviarla): correo con la
  tarjeta y «Ver mi gift card»; WhatsApp si lo aceptó. Esencial.

  > ¡Hola, Rosa! 🎁 *Carlos* te regaló una gift card de *S/ 150.00* en
  > *Spa Lumière*.
  > «¡Feliz día, mamá! ❤️»
  > Mírala y reserva aquí 👉 {enlace}
  > Código: *LUMI-7K4P-Q9DX* · vale hasta el 29 de noviembre de 2027.

  Por servicio: «por *1 masaje relajante*» en vez de «de *S/ 150.00*». Sin
  mensaje, esa línea no va.

- **GC-2** (recordatorio, 30 días antes de vencer, una vez, solo si le queda
  saldo o el servicio sin usar; a las 10:00 am del negocio): correo y
  WhatsApp si lo aceptó. Esencial.

  > ¡Hola, Rosa! ⏰ Tu gift card de *Spa Lumière* vence el *29 de noviembre*.
  > Aún tienes *S/ 60.00* para usar.
  > Reserva aquí 👉 {enlace}

  Por servicio: «Aún tienes *1 masaje relajante* para usar.»

## Tablas (tenant)

`gift_cards` (codigo único, tipo, valor, saldo, servicio_id/_nombre,
para_cliente_id, comprador_cliente_id, de_nombre, mensaje, diseno, vence_el,
precio, metodo, local_id, caja_movimiento_id, anulada_el/_motivo/_por_nombre,
recordatorio_el, vendida_por/_nombre), `gift_card_usos` (gift_card_id,
cita_id, monto, usuario_nombre), `accesos_gift_card`, `citas.gift_card_id`.

## Contrato

`docs/api-contract.md` § «Gift cards — Story 12.4».

## Pruebas

`tests/Feature/GiftCards/GiftCardTest.php`: vender (caja, código, GC-1),
página pública, cobrar por monto en dos visitas y por servicio una vez, los
rechazos, anotarla al reservar (y sin adelanto), anular con y sin usos,
resumen sin doble conteo, GC-2 una vez, y plan sin la función.

## Fuera de alcance

- Comprarla en línea (decisión 1).
- Imagen propia de fondo (decisión 5).
- Recargar saldo a una tarjeta ya vendida.
- Transferir saldo entre tarjetas.
