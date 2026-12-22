# ACTA — Muestra «César presenta a…» · Clip de Andrés · 2026-12-17

**Orden vigente:** la del autor del 2026-12-17 que REEMPLAZA la muestra anterior (video único vertical con la frase «Hoy les vengo a presentar…»): clips por separado, uno por personaje, con la dinámica dictada por César. La generación hecha bajo la orden anterior (video 5acb867e, frase de apertura) queda **fuera de esta entrega**; no se usó.

**Entregables:**
- `~/workspace/your_files/cesar-presenta-a-andres-16x9.mp4` — 1280×720, 38,75 s, H.264 CRF 26, AAC 128k, −17,6 LUFS, faststart, 3,07 MB
- `~/workspace/your_files/cesar-presenta-a-andres-9x16.mp4` — 1080×1920, 38,75 s, mismas especificaciones de audio, 4,44 MB

## Texto de Andrés (fijado desde su ficha oficial) y su fuente

Texto exacto producido (verificado por ASR palabra por palabra):
1. «Hola, soy Andrés.»
2. «Tengo cuarenta y dos años y soy el esposo de Camila.»
3. «Trabajo en una planta. En mi casa siento mucho y muestro poco.»
4. «Yo solo quiero hablar. Hablemos, no quiero que esto crezca.»

Fuentes en `serie/fichas-tecnicas-integrales.md`, ficha 01 · Andrés, 42:
- Edad y nombre: título de la ficha («Andrés, 42 — Protagonista»).
- Esposa Camila: ficha 02 («Camila, 39 — Esposa de Andrés»).
- Trabajo en una planta: §5 Vestuario («en planta, uniforme azul con chaleco») — la ficha no da otro oficio; no se inventó ninguno.
- «Siento mucho y muestro poco»: §9 Emocionalidad, literal («siente mucho y muestra poco»).
- «Yo solo quiero…» y «Hablemos, no quiero que esto crezca»: §2 Voz fija (muletilla «yo solo quiero que…»; su frase: «Hablemos, no quiero que esto crezca»).

Líneas de César: literales de la orden del autor (presentación con el libro — portada oficial v3, `serie/video-autor/assets/portada-libro-v3.jpg`, mostrada y legible en el beat A —, llamada y saludo).

## Producción — 3 generaciones (cupo 3/3, sin reintentos)

| Beat | Video ID | Contenido | Duración |
|---|---|---|---|
| A | bc55dbe3-f6b3-5eb9-8510-f2d0fddfa0e0 | César solo, muestra el libro, se presenta | 12,0 s |
| B | 20086723-51e4-5269-bd0c-3bfa13fc397d | César presenta a Andrés; Andrés entra y se ubica a su lado; saludo | 8,0 s |
| C | 8420db88-3526-5f9c-8149-4c34481877ce | Andrés se presenta (voz convertida) y se retira; cola recortada a 18,6 s en el montaje | 20,0 s → 18,6 s |

Montaje: empalme directo A+B+C, loudnorm a −17 LUFS (medido final: −17,6 LUFS).

## Conversión de voz (método firmado de la casa)

- **Andrés (beat C):** OpenVoice v2, tau 0,30, SE extraído de `banco-de-voces/referencia-oficial-larga-andres.wav` (su voz oficial vdc_2561). Ventana convertida: 0–16,4 s (su intervención completa); la salida del encuadre es silenciosa y quedó con el audio original.
  - Antes → después: F0 117,8 → **126,4 Hz** (mediana oficial 130; banda 105–155) · huella a su referencia 0,962 → **0,988** (contra 0,869 a Fuentes) · ASR idéntico tras convertir.
- **César-personaje (beats A y B):** sin conversión — ver salvedad 1.

## Puertas (pipeline de la casa: metrics.py, faster-whisper small + F0 + huella MFCC)

| Puerta | Resultado |
|---|---|
| ASR literal — líneas de César | ✅ Beat A: texto exacto (el ASR escribe «Bilera» por «Vilera»: b/v son homófonas en español, artefacto del reconocedor). Beat B: «Les presento a Andrés. Él es Andrés. Hola Andrés, ¿cómo estás?» — exacto. ASR del máster completo: las 9 líneas, en orden, sin pérdidas ni duplicados en los empalmes. |
| ASR literal — líneas de Andrés | ✅ Contra el texto fijado arriba: exacto, antes y después de la conversión. |
| F0 en banda | ✅ Andrés convertido: 126,4 Hz (banda 105–155, mediana oficial 130). César nativo: 110,8 Hz (A) y 139,7 Hz (B) — ver salvedad 1. |
| Huella máxima al propio personaje | ✅ Andrés: 0,988 a su referencia (máxima). César: sin referencia oficial en el banco — puerta no aplicable (salvedad 1). |
| Boca-voz por línea | ✅ A: César habla a cámara con el libro, boca visible. B: habla solo César; Andrés sonríe con la boca cerrada (fotogramas 2/5/7,5 s). C: habla solo Andrés (boca abierta en diálogo, fotogramas 5/12 s); César escucha con la boca cerrada. |
| Encuadre y doble formato | ✅ 16:9: personajes en zona central con márgenes. 9:16: verificado por fotogramas (5/16/26/36 s): ambos personajes COMPLETOS en todos los segmentos — ver salvedad 3 por la técnica usada. Portada del libro completa y legible al mostrarla (fotograma beat A, 5 s). |

## Salvedades

1. **VOZ DEL PERSONAJE CÉSAR — PUNTO A FIJAR CON EL AUTOR (salvedad de la orden original, sigue vigente):** no existe referencia oficial de su voz de personaje en `banco-de-voces/` ni SE suyo; por instrucción expresa no se inventó una. Se conservaron las voces nativas de la generación (graves y cálidas), con dos observaciones medidas: (a) su F0 nativo varía entre beats (110,8 Hz en A; 139,7 Hz en B) frente a 115,7 Hz de mediana en su voz real; (b) la voz nativa del beat A se parece más a la huella de Andrés (0,960) que su propia voz real (0,905 contra la misma referencia). Ruta de fijación ya documentada por la casa (PLAN Escena 11, Ruta A): extraer su referencia de `serie/video-autor/audio-original.wav` (su voz real, 54,6 s) como `referencia-oficial-larga-cesar.wav` y convertir sus líneas en todos los clips.
2. **DURACIÓN: 38,7 s contra la referencia de 15–20 s por clip.** La dinámica completa dictada (presentación con libro + llamada + presentación desde la ficha + retirada) al ritmo pausado del estándar de actuación de la casa no cabe en 15–20 s sin cortar palabras del autor. Decisión para el autor: aceptar esta duración para los 13 clips o acortar sus líneas de apertura para los 12 restantes.
3. **TÉCNICA DEL VERTICAL:** en los planos de pareja (beats B y C) los rostros quedan a ~470–480 px entre centros en el máster de 1280 px, y la ventana de un recorte central 9:16 mide 405 px: un recorte puro cortaría a uno de los dos. El 9:16 conserva el encuadre completo sobre fondo ambiental desenfocado del propio plano (relleno cálido), de modo que **ningún personaje se corta en ningún segmento**; el 16:9 es el máster íntegro.
4. **Continuidad de fondo:** el beat C generó un interior con librero y lámpara, mientras A y B comparten un fondo cálido más neutro (misma paleta y luz cálida en los tres). Se declara por si el autor quiere uniformarlo en la producción de los 12 restantes.

---

# CORRECCIÓN v2 — Voz de César-personaje desde su voz real del live · 2026-12-17 (noche)

**Motivo (oído del autor):** al escuchar la v1 notó (1) RUIDOS al hablar y (2) la voz de su personaje MUY RONCA. Los otros 12 clips quedan en pausa hasta que él apruebe esta muestra corregida.

**Entregables v2:**
- `~/workspace/your_files/cesar-presenta-a-andres-16x9-v2.mp4` — 1280×720, 38,75 s, H.264 CRF 26, AAC 128k, −17,61 LUFS, faststart, 3,06 MB
- `~/workspace/your_files/cesar-presenta-a-andres-9x16-v2.mp4` — 1080×1920, misma duración y audio, 4,52 MB (misma técnica de relleno desenfocado de la v1; fotogramas 5/16/26/36 s verificados: libro completo y legible, ambos personajes completos)

## Diagnóstico del origen de los ruidos (medido, no tapado)

Las líneas de César en la v1 eran la **voz nativa sintética de la generación de video, sin conversión** (salvedad 1 de esta acta: no existía referencia suya en el banco). La medición contra su voz real lo confirma por tres vías (pipeline de la casa + análisis espectral, detalle en `~/workspace/vc-test/work8/diagnose.py`):

| Medida (tramas de voz) | Beat A nativo | Beat B nativo | Voz real de César (controles) |
|---|---|---|---|
| Planitud espectral media (0 = tono puro; ↑ = más ruido) | 0,0063 | 0,0130 | **0,0000** (live y grabación) |
| Energía >6 kHz (relativa) | 0,189 | 0,214 | **0,010–0,014** |
| Jitter de F0 (inestabilidad → aspereza/ronquera) | 1,67 % | 1,86 % | **0,96–1,15 %** |

Conclusión: el ruido y la ronquera **nacen en el audio nativo de la generación** (textura sintética de banda ancha e inestabilidad de pitch), no en la mezcla ni en la masterización (sin clipping en ningún beat; piso de ruido de pausas bajo; el loudnorm no añadió artefactos). Por eso la corrección ataca la causa: sustituir el timbre nativo por su voz real vía conversión, no filtrar el síntoma.

## Referencia nueva (ordenada por el autor): su voz real del live

- Fuente: video del live subido hoy por el autor al chat principal (él, Rosa y Gloria), `~/workspace/user/media_library/video/15/15b3b80a2f004b334cb623254d53a3b6c72afd7f41c31789ebf4336085b89137.mp4` (60,0 s).
- Identificación de sus intervenciones: ASR con tiempos + F0 + huella contra su voz real conocida (`serie/video-autor/audio-original.wav`). Su intervención limpia es **la presentación de apertura (0,00–13,48 s)**: huella 0,953 contra su voz real (la mayor de los 6 segmentos del clip) y F0 de rango masculino; los demás segmentos son de Rosa y Gloria (F0 166–209 Hz).
- Guardada como `banco-de-voces/referencia-propuesta-cesar-desde-live-2026-12-17.wav` (13,48 s, mono 22050 Hz, sin música ni otras voces; las pausas son respiraciones entre frases).
- **Salvedad de duración:** el autor pidió 30–60 s «si el material lo permite»; el clip solo contiene ~13,5 s de César en solitario — no hay más voz suya sola en ese material. La referencia queda como PROPUESTA (no oficial) hasta su aprobación.

## Corrección aplicada

- OpenVoice v2 (cadena oficial, `~/workspace/vc-test/venv/`), tau 0,30, SE extraído de la referencia nueva (`vc-test/work8/se_cesar_live.pth`). Se reconvirtieron SOLO los beats A (0–12 s) y B (12–20 s) de César, con ganancia compensada al RMS original (+1,22 dB y +0,42 dB) para no alterar el balance de la mezcla.
- **La parte de Andrés (20 s–final) no se tocó:** verificado muestra a muestra — la región del máster nuevo es idéntica a la de la v1 (diferencia máxima 0,0). Fronteras de empalme sin clics (saltos ≤0,003). Sonoridad final −17,61 LUFS ≈ −17,60 de la v1.

## Puertas sobre la v2 entregada

| Puerta | Resultado |
|---|---|
| Huella a la referencia nueva | ✅ Beat A **0,996** · Beat B **0,993** (en la v1: 0,925/0,936, y la voz nativa de A se parecía MÁS a Andrés — 0,960 — que a César; ahora la identidad se invierte y queda decisivamente suya: contra Andrés marca 0,946/0,945) |
| F0 coherente con su voz real | ✅ Convertido: 165–169 Hz — zona de su voz **proyectada en vivo** (la propia referencia mide 147 Hz YIN / 186 Hz pYIN según el estimador); no más grave por artefacto. Nota honesta: queda por encima de su mediana en grabación calmada (115,7 Hz); si el autor lo prefiere más calmado, cabe una variante con el contorno bajado, sin tocar nada más |
| ASR literal (líneas de César) | ✅ Beats A y B exactos tras convertir; ASR del máster v2 completo: las 9 líneas en orden, sin pérdidas («Bilera» es el artefacto b/v ya documentado) |
| Boca-voz por línea | ✅ La conversión conserva tiempos y contorno: la boca que se mueve sigue siendo la de la línea que suena (verificado por ASR con tiempos por palabra antes/después: mismas palabras en las mismas ventanas) |
| Ausencia de ruidos — auditoría completa | ✅ Verificación trama a trama de TODO el clip (planitud espectral en cada trama de voz): en el tramo de César las tramas anómalas (>0,01) bajan del **10,2 % al 1,2 %** y la planitud media de 0,0079 a **0,0007** (nivel de su voz real); energía >6 kHz de 0,19–0,21 a 0,04–0,05. El remanente del clip completo (5,1 %) vive en el beat C de Andrés ya firmado en la v1, fuera de esta corrección |

**Pendiente del autor:** su oído firma o rechaza esta v2; los 12 clips restantes siguen sin producirse. Si la aprueba, esta referencia propuesta pasa a ser la base de la voz oficial de César-personaje (y se recomienda entonces fijarla como `referencia-oficial-larga-cesar.wav`). Siguen abiertas las salvedades 2 (duración 38,7 s vs 15–20 s) y 4 (fondo del beat C) de la v1.

---

# CORRECCIÓN v3 — Rehacer el beat C (Andrés): nace el ruido en su tramo · 2026-12-17 (noche)

**Motivo (oído del autor, sobre la v2):** «Cuando empieza Andrés a hablar empieza el ruido; sería bueno rehacer el audio y el diálogo a partir de allí». Se rehace SOLO el beat C (la respuesta completa de Andrés, 20,00 s–final del máster); los beats A y B de César, ya corregidos y firmados en la v2, no se tocan. Los otros 12 clips siguen en pausa hasta la aprobación de esta muestra.

## Diagnóstico del ruido del beat C (medido ANTES de rehacer, mismo análisis de la v2)

Método: el de `vc-test/work8/diagnose.py` + auditoría trama a trama de `final_gates.py` (planitud espectral por trama de voz; anómala si >0,01), aplicado por separado a la actuación NATIVA de la toma original y al audio CONVERTIDO tal como quedó en el máster v2 (detalle en `vc-test/work9/diagnose_beatC.py`):

| Medida (tramas de voz) | Beat C NATIVO (toma original) | Beat C CONVERTIDO (en el máster v2) | Control: ref. oficial Andrés | Control: César convertido v2 |
|---|---|---|---|---|
| Planitud espectral media | 0,0084 | **0,0124** | 0,0039 | 0,0007 |
| Tramas anómalas (>0,01) | 11,7 % | **27,8 %** | 6,5 % | 1,2 % |
| Energía >6 kHz (relativa) | 0,210 | **0,347** | 0,163 | 0,046 |
| Jitter de F0 | 1,51 % | 1,86 % | 1,71 % | 1,75 % |

Localización temporal (tramas anómalas por segundo): el ruido cubre TODO el habla de Andrés desde su primera palabra — en el convertido: 1 s: 60 %, 2 s: 32 %, 3 s: 48 %, 4 s: 41 %, 8 s: 50 %, 13 s: 41 % — tal como lo oyó el autor: el ruido empieza cuando Andrés empieza a hablar.

**Conclusión — el ruido nace en AMBAS etapas, en cadena:**
1. **La actuación nativa de la generación ya nace ruidosa** (11,7 % de tramas anómalas; energía >6 kHz de 0,210, la misma textura sintética de banda ancha medida en los beats nativos de César: 0,19–0,21 contra 0,010–0,014 de una voz real).
2. **La conversión OpenVoice v2 (tau 0,30) sobre esa fuente ruidosa lo AMPLIFICÓ en vez de limpiarlo** (11,7 % → 27,8 % de tramas anómalas; HF 0,210 → 0,347; planitud 0,0084 → 0,0124): la conversión conserva y realza la textura de banda ancha de la fuente. Es el caso contrario al de César en la v2, donde convertir SÍ limpió porque su fuente de destino era una voz real grabada; aquí la fuente convertida parte de una actuación sintética ya contaminada.

Por eso la corrección no es un filtro: se regenera la toma del beat C buscando una actuación nativa limpia y se vuelve a convertir verificando que la conversión no degrade (auditoría de ruido del tramo nuevo al nivel del tramo corregido de César, ~1 % de tramas anómalas).

## Regeneración del beat C (cupo 2/2 generaciones) y elección de toma

Mismo texto literal de la v1, mismas referencias visuales, y fondo pedido explícitamente como el de los beats A/B (estudio cálido neutro, sin librero ni lámpara). Ambas tomas se convirtieron con la cadena oficial (OpenVoice v2, tau 0,30, SE larga de Andrés) y se auditaron antes de elegir:

| Medida del tramo convertido | Toma 1 (24,0 s) | **Toma 2 (20,0 s) — ELEGIDA** | Beat C viejo (v2) |
|---|---|---|---|
| Planitud espectral media | 0,0026 | **0,0017** | 0,0124 |
| Tramas anómalas (>0,01) | 6,3 % | **3,3 %** | 27,8 % |
| Energía >6 kHz | 0,120 | **0,105** | 0,347 |
| F0 (banda 105–155; mediana oficial 130) | 141,2 Hz | **137,9 Hz** | 125,1 Hz |
| Huella a su referencia | 0,990 | **0,990** | 0,988 |
| ASR | exacto + alucinación de Whisper («¡Suscríbete!») sobre la cola en silencio digital | **exacto, sin extras** | exacto |

La toma 2 gana en ruido, en F0 y en limpieza de cola; su nativo era peor (10,1 % de anómalas) pero esta vez la conversión SÍ limpió (10,1 % → 3,3 %) en vez de amplificar. La toma 1 queda archivada en `video-projects/dd13070d-…`.

**Empalme:** el beat C nuevo sustituye en el máster v2 todo lo posterior a 20,00 s; la región de César (0–20 s) queda **muestra a muestra idéntica** a la v2 (verificado por comparación de arreglos), frontera sin clic (salto 0,0002), ganancia de C compensada +0,36 dB contra el balance anterior, sonoridad final **−17,11 LUFS**. Duración final: **40,0 s**.

**Entregables v3:**
- `~/workspace/your_files/cesar-presenta-a-andres-16x9-v3.mp4` — 1280×720, 40,0 s, H.264 CRF 26, AAC 128k, −17,11 LUFS, faststart, 3,0 MB
- `~/workspace/your_files/cesar-presenta-a-andres-9x16-v3.mp4` — 1080×1920, misma técnica de relleno desenfocado de la v1/v2 (fotogramas 26 s y 38 s verificados: ambos personajes completos, nadie cortado), 4,4 MB

## Puertas del tramo nuevo (beat C, toma 2)

| Puerta | Resultado |
|---|---|
| ASR literal | ✅ Las 4 frases exactas contra el texto fijado desde la ficha (el ASR escribe «42 años» por «cuarenta y dos años»: render numérico del reconocedor, mismo artefacto documentado en la v1) |
| F0 en banda | ✅ 137,9 Hz (banda 105–155; mediana oficial 130) |
| Huella máxima al propio personaje | ✅ 0,990 a Andrés (contra 0,879 a Fuentes y 0,933 a César) |
| Boca-voz | ✅ Habla solo Andrés (boca en movimiento en sus líneas); César escucha con la boca cerrada en todo el beat (verificado en el muestreo denso de fotogramas, abajo) |
| Fondo | ✅ **Salvedad 4 de la v1 CERRADA:** el nuevo beat C trae el fondo cálido neutro de los beats A/B, sin librero ni lámpara |

## Auditoría de ruido COMPLETA de la v3 (principio a fin, por tramo)

Orden del autor (2026-12-18 00:05): auditar también el cierre, porque escucha un ruido al finalizar la muestra.

**El ruido del final de la v2 — localizado y con origen:** vive en **36,0–38,63 s** del máster v2, la cola de salida del beat C viejo. Es un **lecho constante de hiss de banda ancha**: RMS ~0,017 sostenido en todas las ventanas (contra ~0,001 de un silencio limpio), planitud media **0,0736** y energía >6 kHz de **0,734** en el último segundo. Origen: esa cola conservaba el **audio nativo sin convertir** de la generación original (la salida silenciosa de Andrés), cuyo piso de ruido sintético —el mismo medido en el diagnóstico— quedó expuesto al quedar solo, sin voz que lo enmascare. **Corrección:** la v3 reemplaza el beat C entero, cola incluida; el cierre nuevo mide planitud **0,0000**, HF>6 kHz **0,012** y 0,0 % de tramas anómalas: el lecho de hiss desapareció.

| Tramo de la v3 | Planitud | Tramas anómalas | HF >6 kHz |
|---|---|---|---|
| César (0–20 s, intacto de la v2) | 0,0007 | 1,2 % | 0,045 |
| Andrés, habla (20–36,7 s) | 0,0014 | **2,7 %** | 0,104 |
| Cierre: salida y silencio (36,7–40 s) | 0,0000 | **0,0 %** | 0,012 |

**Salvedad honesta del nivel alcanzado:** la referencia exigida era ~1 % (el nivel del tramo de César, convertido desde su voz REAL grabada). El tramo de Andrés quedó en **2,7 %**, no en ~1 %. La evidencia de por qué ese piso no es alcanzable con esta voz: la **propia referencia oficial de Andrés mide 6,5 %** de tramas anómalas (sus ventanas de 4 s oscilan entre 1,9 % y 13,7 %) — es una voz de banco sintética y su textura ES ese nivel; el tramo entregado (2,7 %) queda **por debajo de la textura media de su propia voz oficial** y 10 veces más limpio que el beat rechazado (27,8 %). Se agotó el cupo de generaciones (2/2) y se entregó la mejor toma medida. El oído del autor firma o rechaza.

## Auditoría de IDENTIDAD en todos los fotogramas (puerta nueva formal del autor)

**Método y densidad:** muestreo denso a **2 fotogramas por segundo** sobre el máster 16:9 completo: **80 fotogramas** (t = 0,0–39,5 s, cada 12 fotogramas del video de 24 fps), revisados uno a uno en 7 hojas de contacto contra la identidad oficial de César-personaje (rostro, cabello rizado corto con canas, barba entrecana, chaqueta acolchada negra, franela azul marino). Material en `vc-test/work9/ident/`.

**Resultado: SIN RUPTURAS.** El personaje de César mantiene su identidad en los 80 fotogramas muestreados — beats A, B y el C nuevo, incluidos los giros de perfil del beat B y los planos finales en solitario tras la salida de Andrés. Su vestuario oficial no cambia en ningún fotograma. La puerta queda registrada como formal para los 12 clips restantes.

Observaciones de continuidad (no son rupturas de identidad): (a) entre el beat B y el C los personajes intercambian lado de pantalla (en B: César a la izquierda; en C: Andrés a la izquierda) — diferencia de encuadre entre generaciones; (b) el Andrés del beat C nuevo tiene proporciones algo más realistas que el del beat B firmado; la identidad auditada por la puerta —la de César— es consistente en los tres beats.

**Pendiente del autor:** su oído firma o rechaza esta v3; los 12 clips restantes siguen sin producirse. Siguen abiertas: salvedad 2 (duración: la muestra queda en 40,0 s frente a 15–20 s de referencia) y la fijación oficial de la referencia de voz de César (la propuesta desde el live ya fue reconocida por él como «bien encaminada»).
