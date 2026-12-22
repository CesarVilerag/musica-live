# Cloudflare — Túneles y Access (levantado el 2026-12-21)

## Túnel «obs-pc» (cloudflared en la PC de César)
- Estado: Healthy, conector instalado y conectado como servicio en la PC (verificado el 2026-12-19).
- Rutas públicas:
  - obs.shegia-creatividadcongracia.com → http://localhost:4455 (WebSocket de OBS) — RUTA PRINCIPAL a su OBS por orden de César (2026-12-19); Tailscale queda de respaldo.
  - voz.shegia-creatividadcongracia.com → http://localhost:3900 (VoiceStudio, la voz clon de César) — protegido con Access ANTES de llegar a la app.
- OJO en la PC hay dos cloudflared: el bueno es el de «C:\Program Files (x86)\cloudflared»; el de System32 no sirve («This app can't run on your PC»).

## Access (Zero Trust, equipo morning-hill-0813)
- App Access «VoiceStudio voz»: política Service Auth solo-token. Service Token «Moose-service.voz» (valores solo en la bóveda de César). Prueba externa sin llave: 403 de Access, VoiceStudio no visible. ✔
- PENDIENTE DE SEGURIDAD CRÍTICA: el WebSocket de OBS no tiene contraseña y la ruta obs.* no tiene app Access: quien conozca la URL podría controlar OBS. Cerrar esto requiere el gesto/token de César. La fuente de verdad de Access es el panel nuevo (dash «one»); la API clásica lista 0 apps aunque existan.
