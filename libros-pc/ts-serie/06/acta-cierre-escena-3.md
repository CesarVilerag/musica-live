# ACTA DE CIERRE — ESCENA 3 «LA MESA» · EPISODIO 1
**TRATAMIENTO DE SILENCIO — La Serie** · Cierre de postproducción y montaje · 2026-12-18

**Archivo definitivo:** `~/workspace/your_files/episodio-1-escena-3-definitiva.mp4`
**Ficha:** 54,00 s · 1280×720 · 24 fps · H.264 CRF 26 · AAC 128k 48 kHz · faststart · 5.142.419 bytes
**Mezcla final medida sobre el archivo entregado:** **−17,07 LUFS integrado** · TP −1,29 dB · LRA 17,8
**Carpeta de trabajo:** `serie/escena-3-cierre/` (configs `cfg-P3/P4/VO.json`, métricas `metrics-cierre.json`, `metrics-p4-variants.jsonl`, pista `esc3-track-final-22k.wav`, subtítulos `subs-esc3.ass`)

Autorización del pipeline de voces: expresa del autor, 2026-12-18 01:01 («Sí, autorizo el pipeline de voces para la Escena 3»).

---

## 1. Estructura montada (orden y duraciones)

| Beat | Fuente | Duración | Contenido |
|---|---|---|---|
| P1 | `produccion-flow/descargas/b1-p1/esc3-p1-flow.mp4` | 8,00 s | Ambiental, sin diálogo. Rótulo en montaje «Día 2 sin hablarle» (0,50–3,80 s) |
| P2 | `escena-3-produccion/beat-P2-bancado.mp4` | 14,00 s | Bancado firmado, voces ya convertidas — usado tal cual |
| P3 | `produccion-flow/descargas/b1-p3/esc3-p3-flow.mp4` | 8,00 s | Línea de Andrés convertida en esta postproducción |
| P4 | `produccion-flow/descargas/b1-p4/esc3-p4-flow.mp4` | 8,00 s | Línea de Camila convertida en esta postproducción |
| P5a | `produccion-flow/descargas/b1-p5a/esc3-p5a-flow.mp4` | 8,00 s | Primer plano quieto; VO montada encima; marca «Bonn» eliminada |
| P5b | `produccion-flow/descargas/b1-p5b/esc3-p5b-flow.mp4` | 8,00 s | La silla vacía, cierre mudo |

## 2. Puertas de voz por línea (conversión OpenVoice v2, tau 0,30, referencias oficiales largas)

### P3 · ANDRÉS — «Gracias, hija.»
- **ASR palabra por palabra:** «Gracias, hija.» — literal ✓
- **F0 mediana:** 124,8 Hz — dentro de su banda oficial 105–155 Hz ✓
- **Huella MFCC:** sim. Andrés (larga) **0,963** (máxima) · sim. referencia «de la mesa» (`ref-andres-02`) **0,952** ✓
- **Boca-voz:** la línea suena sobre el primer plano de Andrés hablando; nadie más mueve la boca ✓
- **FIRMADA**

### P4 · CAMILA — «¡Hola! Sí, claro, mañana nos vemos. ¡Yo también te quiero!»
Convertida en dos frases (L1: 0,0–2,3 s · L2: 3,8–5,9 s del clip).
- **ASR palabra por palabra:** L1 «¡Hola! Sí, claro, mañana nos vemos.» ✓ · L2 «Yo también te quiero.» ✓ — literal completa
- **F0 mediana:** L1 **182,3 Hz** · L2 **232,2 Hz**. La distribución F0 de la referencia larga oficial de Camila es p10 161,6 / mediana 233,6 / p90 336,9 Hz: ambas frases caen dentro de su distribución (L2 ≈ su mediana exacta). El F0 de L1 queda **por debajo del p10 de Sofía (218,3 Hz)**: el F0 discrimina a favor de Camila y contra Sofía ✓
- **Huella MFCC:** L1 sim. Camila 0,966 / sim. Sofía 0,973 · L2 sim. Camila 0,952 / sim. Sofía 0,956. Similitud absoluta con Camila muy alta, pero el orden frente a Sofía **no discrimina** (Δ ≤ 0,007). Se reintentó con tau 0,25, tau 0,40 y conversión de tramo completo: el orden se mantuvo idéntico en las 7 mediciones.
- **Prueba de cordura de la puerta:** la propia actuación aprobada de Camila en la muestra (`ref-camila-01-llamada-hola.wav`, esta misma línea) puntúa contra las referencias largas: Camila 0,795 / Andrés 0,903 / Sofía 0,902 — es decir, **ni la referencia aprobada supera la puerta de huella-máxima**: la huella MFCC no discrimina entre las voces femeninas de la misma familia en líneas cortas (limitación documentada de la casa; el discriminante decisivo es el F0). Sim. de las frases convertidas contra la actuación «de la mesa» de Camila: 0,889 / 0,876.
- **Boca-voz:** en el beat solo Camila mueve la boca (verificado en fotogramas del archivo final: al teléfono y sonriendo en su línea; Andrés y Sofía con la boca cerrada) ✓
- **FIRMADA POR CONJUNTO** (ASR literal + F0 discriminante + boca-voz), con la salvedad de huella asentada arriba. Precedente idéntico: Escena 2, línea B-A de Camila, firmada por conjunto con F0 244,9 Hz.

### P5 · VOZ EN OFF DE ANDRÉS — «No es que no pueda hablar… es que no quiere hablar conmigo.»
Fuente: la actuación aprobada de la muestra (`ref-andres-03-voz-en-off-no-es-que-no-pueda.wav`), convertida a la voz oficial larga de Andrés y montada sobre P5a (entra a +0,8 s; el ambiente del plano se atenúa a 0,45 durante la VO).
- **ASR palabra por palabra:** las 12 palabras literales ✓
- **F0 mediana:** 118,4 Hz — su zona calmada, dentro de 105–155 Hz ✓
- **Huella MFCC:** sim. Andrés (larga) **0,984** (máxima) · sim. referencia «de la mesa» **0,960** ✓
- **Boca-voz (invertida):** Andrés NO mueve la boca en P5a — primer plano quieto verificado en el archivo final ✓
- **FIRMADA**

### P2 (bancado, firmado en su producción)
- L1 Andrés «¿Me pasas el agua?»: F0 107,0 Hz · huella 0,973 — L2 Sofía «Yo te la paso, papá.»: F0 252,2 Hz · huella 0,966 (registro en `metrics-P2-convertido.json`).

## 3. Limpieza de la marca «Bonn» (P5a)
La marca ocupa x≈1170–1255, y≈630–715 (medido sobre fotograma ampliado): un recorte del 5 % (ventana 1216×684) **no puede excluirla geométricamente** con ningún anclaje. Se aplicó en su lugar interpolación `delogo` (x=1158, y=616, w=120, h=102) solo sobre P5a: la pared es un degradado liso y el resultado es invisible; el encuadre de Andrés queda intacto (0 % de recorte). Verificado en fotogramas del archivo final (t=42 s y esquina ampliada). Esquinas de P1/P3/P4/P5b revisadas: sin marcas.

## 4. Subtítulos y rótulo
Estándar medido de la Escena 2 escalado a 720p: DejaVu Sans 61, contorno 4, MarginV 48 (rótulo: 36/3/24). Solo líneas de diálogo y la VO. Tiempos cotejados contra el ASR del archivo final (todas las líneas literales y en orden en la transcripción completa del entregable).

## 5. Normalización de audio (nota técnica)
La pista cruda medía −26,07 LUFS con LRA 21,3 (mitad de la escena es silencio y tic-tac por diseño): el loudnorm dinámico por sí solo convergía a ≈−18,5. Cadena aplicada: ganancia +11,3 dB → limitador lookahead con sobremuestreo 4× (umbral −1,9 dB, release 25 ms) → ajuste fino +0,35 dB. Resultado en WAV: −17,16 LUFS / TP −1,52; tras la codificación AAC, el archivo final mide **−17,07 LUFS / TP −1,29**.

## 6. Salvedades conocidas (heredadas, declaradas)
1. **P2 bancado:** Andrés aparece CON plato servido, contra el emblema del puesto sin plato — salvedad ya declarada en el acta de producción del 2026-12-18; la retoma de Flow no pasó las puertas y se conservó el bancado firmado.
2. **P1:** se asoma el borde de un plato pequeño tras la fuente central (aceptada en la verificación del ítem 1.1).
3. **P4:** en el último segundo la sonrisa de Camila se suaviza sin desaparecer del todo (salvedad de la toma aceptada en el ítem 1.4).
4. **P4 huella MFCC:** firmada por conjunto (ver §2) — la puerta de huella-máxima no discrimina entre Camila y Sofía en líneas cortas, probado contra las propias referencias aprobadas.

**Estado: ESCENA 3 CERRADA Y DEFINITIVA** — las cinco líneas y la VO firmadas, montaje verificado sobre el archivo final (ASR completo, loudness, fotogramas de cada beat).
