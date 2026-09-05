# Mapeo a Data Safety (Google Play Console)

Cuando llegue el momento de publicar la ficha en Play Console, el formulario de "Seguridad de
los datos" pide declarar, por cada tipo de dato, si se recolecta, si se comparte, si es
opcional, y el propósito. Esta tabla es el borrador de esas respuestas según lo construido
hasta ahora — **hay que verificarla contra el formulario real al momento de publicar**, porque
Google ajusta las categorías de tanto en tanto y esto no reemplaza revisar el Console
directamente.

| Categoría (Play) | Dato | ¿Se recolecta? | ¿Se comparte con terceros? | ¿Opcional? | Propósito declarado |
|---|---|---|---|---|---|
| Información personal | Nombre | Sí (vía Google Sign-In) | No | No (requerido para crear cuenta) | Funcionalidad de la app / gestión de cuenta |
| Información personal | Correo electrónico | Sí (vía Google Sign-In) | No | No | Funcionalidad de la app / gestión de cuenta |
| Información personal | Número de teléfono | Sí — pero **no del usuario**: números reportados por la comunidad (terceros que llaman) | No (Supabase actúa como encargado del tratamiento, no como "tercero" en el sentido de Play) | N/A (no es un dato que el usuario "decide" compartir de sí mismo) | Prevención de fraude / seguridad, funcionalidad principal de la app |
| Actividad en la app | Otro contenido generado por el usuario | Sí (categoría del reporte: estafa, robocall, etc.) | No | No, si el usuario decide reportar | Funcionalidad de la app |
| Identificadores | ID de usuario | Sí (`auth.users.id` de Supabase) | No | No | Funcionalidad de la app / gestión de cuenta |
| Información del dispositivo o app | Ninguno declarado por ahora | No (no hay SDK de analítica/crash reporting integrado todavía) | — | — | — |

## Puntos a decidir antes de publicar (no resueltos por este documento)

- **Analítica / crash reporting:** si más adelante se integra Firebase Analytics, Crashlytics,
  o similar, esta tabla cambia — hay que agregar "Identificadores de dispositivo",
  "Diagnóstico" y declarar el proveedor como "compartido con terceros".
- **"Compartido" vs. "procesado por encargado":** Play distingue entre compartir datos con un
  tercero independiente (sí cuenta como "compartir") y usar un proveedor de infraestructura que
  procesa datos únicamente en nombre de TrueGuard bajo contrato (no cuenta como "compartir" en
  la definición de Play). Supabase y Google (Sign-In) entran en la segunda categoría — pero
  esto conviene confirmarlo leyendo la definición vigente de Play al momento de llenar el
  formulario, no asumirlo de este documento.
- **Declaración de seguridad de datos en tránsito y en reposo:** la app cumple ("datos cifrados
  en tránsito", ver `docs/privacy-policy.html`), falta confirmar cifrado en reposo del lado de
  Supabase (Postgres administrado — típicamente cifrado en reposo por defecto en la
  infraestructura del proveedor, verificar en la documentación de Supabase antes de marcarlo).
- **Mecanismo de borrado de datos:** Play pregunta explícitamente si la app ofrece un
  mecanismo de borrado — responder "sí", enlazando a la sección correspondiente de la política
  de privacidad (`web/privacy-policy.html#eliminar-cuenta`).

## Nota

Esta tabla, igual que la política de privacidad, es un borrador de trabajo pensado para
avanzar el diseño del producto — no reemplaza una revisión legal antes de publicar la app,
especialmente en lo referente a si Santiago (como responsable del tratamiento) necesita
registrar la base de datos en el RNBD (Registro Nacional de Bases de Datos) de la SIC según
la Ley 1581 de 2012, lo cual depende de umbrales que cambian y conviene confirmar
puntualmente en ese momento.
