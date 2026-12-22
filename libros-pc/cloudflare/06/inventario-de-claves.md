# Inventario de claves, tokens y accesos — SOLO INVENTARIO (levantado el 2026-12-21)

REGLA: aquí va el nombre de cada clave, para qué sirve, dónde está guardada, su estado y vigencia. NUNCA el valor. Si un valor no tiene copia fuera de la bóveda, se anota «valor en la bóveda segura de César».

| Clave / acceso | Para qué sirve | Dónde está guardada | Estado |
|---|---|---|---|
| Sesión OAuth de wrangler (VM de Moose) | Despliegues Pages/Workers y consultas D1 | Sesión guardada en la VM (~/.wrangler), se renueva con refresh token | Activa, verificada el 2026-12-21 |
| Llave «medi-deploy-20261101» (API Token) | Despliegues de MediCerca | Valor en la bóveda segura de César | Creada el 2026-11-01 vía panel con Google |
| Token de la ruta D1 (Agente Central) | Acceso D1 del Agente Central / MUSE Live Control | Valor en la bóveda segura de César | Creado el 2026-12-20 |
| Service Token «Moose-service.voz» | Acceso con llave a voz.shegia-creatividadcongracia.com (VoiceStudio) | Valores SOLO en la bóveda de César (los creó él en el panel Zero Trust) | Activo; el lado «con llave» no se ha probado desde fuera |
| Credencial Cloudflare (correo + contraseña) en bóveda | (Era para el panel) | Bóveda segura | RECHAZADA por el panel: no usar; la entrada válida es Google |
| Tokens históricos de despliegue GuáricoGo (cfat_/cfut_) | Despliegues Pages de GuáricoGo (2026-09) | Bóveda / entregados para uso transitorio | Históricos; varios nacieron con vigencia futura (not_before) y daban error 10002 hasta su fecha |
| Token R2 (Account API Token) | Creado por error el 2026-12-21 en «Account API tokens» | Bóveda | Sin uso; pendiente borrarlo cuando César lo diga |
| Sesión GitHub (gh, cuenta CesarVilerag) | Repos y despliegues de páginas del equipo (musica-live) | Sesión guardada en la VM (~/.config/gh) | Activa, verificada el 2026-12-21 |

Plataformas en conjunto: Cloudflare (esta carpeta), GitHub (CesarVilerag), Google (cuentas de los canales y de Flow), Meta (Business Manager de las marcas). Cada plataforma guarda sus valores en su propia bóveda/sesión; ningún valor se copia a documentos.
