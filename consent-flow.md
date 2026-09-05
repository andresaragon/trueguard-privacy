# Flujo de consentimiento — Diseño

## Por qué esto es su propio paso (y no solo "poner un checkbox")

Google Play exige **"prominent disclosure and consent"** para cualquier app que acceda a
capacidades sensibles: la explicación debe aparecer *dentro de la app, justo antes* de pedir el
permiso o rol — no en la descripción de la Play Store, no enterrada en Ajustes. Debe explicar
**por qué** se necesita, **qué** datos se recolectan y **cómo** se usan, en lenguaje simple, y
el usuario debe poder decir que no sin que la app se rompa. Además, desde diciembre de 2023,
toda app con creación de cuenta debe ofrecer una vía de borrado **dentro de la app** y un
**recurso web** de borrado que funcione sin tener la app instalada.

Esto afecta directamente a TrueGuard en tres momentos distintos, no en uno solo.

## Momento 1 — Antes de pedir ROLE_CALL_SCREENING

Justo antes de lanzar `RoleManagerHelper.requestCallScreeningRole(...)` (ver
`docs/call-screening-flow.md`), se muestra una pantalla propia de la app — no el diálogo del
sistema todavía — que explica:

- **Por qué:** "TrueGuard necesita este permiso para identificar y bloquear llamadas de spam."
- **Qué:** "Vamos a revisar el número de cada llamada entrante contra nuestra base de números
  reportados. No accedemos a tu registro de llamadas ni a tus contactos."
- **Cómo se usa:** "Si el número tiene muchos reportes recientes, la llamada se silencia o se
  bloquea automáticamente."

Botón primario: **"Activar identificación de llamadas"** (acción específica, no "Aceptar" ni
"Entendido" genérico — Play recomienda que el texto del botón describa la acción real). Botón
secundario: **"Ahora no"** — cancela el flujo sin pedir el rol; el usuario sigue pudiendo usar
la app en modo manual (buscar un número a mano).

Solo si el usuario toca el botón primario se dispara el Intent real de `RoleManager`, que ahí sí
muestra el diálogo nativo de Android (ese diálogo es del sistema operativo, no reemplaza esta
pantalla — la pantalla propia es la que cumple con "prominent disclosure").

## Momento 2 — Antes de enviar el primer reporte

La primera vez que el usuario va a reportar un número (antes de llamar a la RPC
`report_phone_number`, ver `docs/spam-score-algorithm.md`), se muestra un aviso corto,
una sola vez (con checkbox "no volver a mostrar" persistido localmente):

> "Al reportar un número, ese número y la categoría que elijas se agregan a la base
> compartida de TrueGuard, sin tu nombre asociado — solo se guarda que tú lo reportaste, para
> evitar reportes duplicados. Ver [política de privacidad]."

Botón: **"Reportar"**. Cancelar cierra el flujo sin enviar el reporte.

## Momento 3 — Al crear la cuenta (Google Sign-In)

El SDK de Google Sign-In ya tiene su propio consentimiento de OAuth (qué datos de Google se
comparten con la app), pero eso no reemplaza la aceptación de la política de privacidad y
términos de TrueGuard. Antes de completar el login por primera vez:

- Pantalla con el resumen de qué se recolecta (igual que la sección "Qué datos recolectamos"
  de la política) y enlace a la política completa.
- Checkbox obligatorio: "He leído y acepto la Política de Privacidad de TrueGuard."
- Botón primario deshabilitado hasta marcar el checkbox.

## Borrado de cuenta (requisito de Play, no opcional)

Dos vías, ambas ya redactadas en la política de privacidad publicada:

1. **In-app:** `Ajustes → Cuenta → Eliminar mi cuenta`. Debe: (a) pedir confirmación explícita
   (diálogo con el texto exacto de qué se borra), (b) revocar la sesión de Google, (c) borrar el
   perfil y desvincular al usuario de sus reportes vía una RPC dedicada `delete_account()`
   (pendiente de implementar — no confundir con simplemente cerrar sesión), (d) mostrar
   confirmación de que se completó.
2. **Web, sin la app instalada:** la sección "Eliminar tu cuenta y tus datos" de
   `web/privacy-policy.html` (ya publicada), con instrucciones de contacto por correo. Cumple
   el requisito de Play de un "recurso web funcional, relevante y que identifique la app" —
   para la v1 es un proceso manual por correo; si el volumen de solicitudes lo justifica más
   adelante, vale la pena convertirlo en un formulario de autoservicio.

### Pendiente de implementar (fuera del alcance de este paso de diseño)

- RPC `delete_account()` en Supabase — borra `auth.users` (cascada a `user_reports` vía
  `reporter_id`, pero **sin borrar** el `reported_number_id` asociado, que debe sobrevivir
  desvinculado — ver "Cuánto tiempo se conservan" en la política). Esto es trabajo de
  backend para el próximo ciclo, no de este documento de flujo.
- Las tres pantallas de Compose en sí (esqueleto abajo, implementación completa depende del
  módulo de UI que se arma en el paso de "estructura del proyecto").

## Esqueleto de la pantalla de disclosure (Compose)

Placeholder mínimo — implementación completa depende de que exista el módulo de UI (paso
"estructura del proyecto Android"). Se deja acá para que el flujo quede trazable a código,
no solo a prosa.

```kotlin
package com.trueguard.consent

// TODO(estructura de proyecto): mover a su propio módulo :feature:consent cuando exista.

data class DisclosureContent(
    val title: String,
    val why: String,
    val what: String,
    val howUsed: String,
    val primaryActionLabel: String,
    val secondaryActionLabel: String = "Ahora no",
)

val CallScreeningDisclosure = DisclosureContent(
    title = "Identificar y bloquear llamadas de spam",
    why = "TrueGuard necesita este permiso para identificar y bloquear llamadas de spam.",
    what = "Revisamos el número de cada llamada entrante contra nuestra base de números " +
        "reportados. No accedemos a tu registro de llamadas ni a tus contactos.",
    howUsed = "Si el número tiene muchos reportes recientes, la llamada se silencia o se " +
        "bloquea automáticamente.",
    primaryActionLabel = "Activar identificación de llamadas",
)

// @Composable
// fun DisclosureScreen(
//     content: DisclosureContent,
//     onAccept: () -> Unit,
//     onDecline: () -> Unit,
// ) {
//     // Column con content.why / content.what / content.howUsed, luego dos botones:
//     // Button(onClick = onAccept) { Text(content.primaryActionLabel) }
//     // TextButton(onClick = onDecline) { Text(content.secondaryActionLabel) }
//     // onAccept es lo único que debe disparar RoleManagerHelper.requestCallScreeningRole(...)
// }
```

## Referencias

- Política de privacidad publicada:
  https://claude.ai/code/artifact/1721f7c6-336f-408f-978d-c51284993d74
- Google Play — Prominent disclosure and consent:
  https://support.google.com/googleplay/android-developer/answer/11150561
- Google Play — Política de borrado de cuenta:
  https://support.google.com/googleplay/android-developer/answer/13327111
