# Ayuda

**Ruta:** `/ayuda` y `/ayuda/{guia}` (tivu v2)
**Estado:** ✅ Construida (2026-12-24, `tivu.v2` #156). Sin backend: el contenido va en el código.
**Archivos:** `tivu.v2/src/features/ayuda/` y `tivu.v2/public/images/ayuda/`

## Qué muestra

- **Portada:** las guías que le sirven a quien mira, con un buscador sobre guías y respuestas.
- **Guía:** pasos con capturas, preguntas frecuentes, «Verlo en la pantalla» (abre el
  recorrido de esa pantalla), compartir por WhatsApp y copiar enlace.
- Al final, el paso a Soporte (o al WhatsApp de tivu si Soporte está oculto).

| Guía | Módulo que hace falta | Función del plan |
|---|---|---|
| `primeros-pasos` | `configuracion` | — |
| `cobrar-un-adelanto` | `configuracion` | — (APROBAR por WhatsApp, Premium) |
| `citas` | `citas` | — |
| `caja` | `caja` | — |
| `whatsapp` | `whatsapp` | `whatsapp` |
| `promociones` | `clientes`, no con «solo lo suyo» | `promociones` |

Sin acceso, la guía no sale en la lista. Con el enlace directo se lee igual y avisa por qué
no puede abrir la pantalla.

## Endpoints

Ninguno propio. Usa `GET /capacidades`, que el panel ya pide.

## Cómo mantenerla

- **Si cambia un botón o un texto del panel, se cambia en `guias.ts`.** Las guías citan los
  textos tal como se leen en la pantalla.
- Las capturas son de un negocio inventado, nunca de una cuenta real.

## Pendientes

- Manual de usuario en PDF, a partir de estas guías.
- Guías de los demás módulos (gift cards, presupuestos, opiniones, reportes).
