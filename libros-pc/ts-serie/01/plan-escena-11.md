# ESCENA 11 — CIERRE DEL AUTOR A CÁMARA · PLAN · 2026-12-16

Orden: coordinador de producción (orden expresa del autor). Cupo declarado para esta sub-tarea: **máx. 6 generaciones** (previsiblemente basta 1).
Estado 2026-12-16: **PREPARADA, sin producir** — doble motivo, ambos registrados:
1. El proveedor de video devuelve HTTP 429 `video_daily_budget_exhausted` (confirmado el 2026-12-16 ~06:45 EST): la generación del personaje 3D no es posible hoy.
2. La vía de la figura REAL del autor tampoco está disponible: se cotejó el audio real existente de César (`serie/video-autor/audio-original.wav` y su transcripción `asr-v1-final.json`) y la frase literal del libro **no está grabada en su voz** (0 ocurrencias de «protegen» en la transcripción). Fabricarla con otra voz violaría la regla de la casa: la palabra del autor en pantalla es suya.

## Lo que manda el guion v2 (Esc. 11)
Corte a negro breve. CÉSAR VILERA, el autor, a cámara, luz cálida, rostro completo, sereno. Una sola frase, sin vender nada en cámara:
**«Hay silencios que protegen y silencios que castigan».** [FRASE LITERAL DEL LIBRO]
Corte a negro. En créditos: «Basada en el libro Tratamiento de silencio, de César Vilera». Duración ~0:15–0:20. Es el cierre fijo de los 6 episodios.

## Material ya en esta carpeta
- `cesar-personaje-serie.webp` (busto 3D aprobado por el autor) y `cesar-personaje-cuerpo-entero.webp` — su figura oficial de la serie (chaqueta acolchada negra, franela azul marino, pantalón oscuro), para la ruta de generación.
- Su foto/selfie real y el video personal v2 viven en `serie/video-autor/` y `~/workspace/your_files/video-autor-editado-final-v2.mp4` (figura real, medio cuerpo, fondo difuminado: mismo lenguaje visual aprobado para sus piezas).

## Rutas listas para ejecutar (en orden de preferencia de la casa)
- **Ruta A (generación, al restablecerse el cupo):** 1 clip con su personaje 3D aprobado, fondo sobrio cálido, él a cámara diciendo SOLO la frase literal; conversión de la línea a su voz — OJO: no existe referencia larga de la voz de César en el banco; se extrae de `serie/video-autor/audio-original.wav` (su voz real, ~55 s) y se guarda como `referencia-oficial-larga-cesar.wav` en banco-de-voces antes de convertir. Verificación: ASR palabra por palabra (la frase exacta, ni una palabra más) + fotograma de rostro idéntico a su personaje aprobado.
- **Ruta B (figura real, sin generación):** si César graba la frase en su teléfono (15 s, vertical u horizontal), se monta su figura real sobre fondo difuminado con marco del lenguaje aprobado y su voz real sin convertir. Es la ruta más fiel a «el autor a cámara» y no depende del cupo.

## Montaje
1920×1080, SIN subtítulo quemado sobre su rostro (la frase puede ir como texto en pantalla solo si el autor lo pide), loudnorm −17 LUFS, H.264 CRF 26 / AAC 128k / faststart → `~/workspace/your_files/episodio-1-escena-11.mp4`.

## Registro
- 2026-12-16: preparada y registrada; sin intentos de generación (429) y sin frase grabada en su voz real (verificado en su material existente).
