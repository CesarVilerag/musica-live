# AUDITORÍA FORENSE DE AUDIO — Episodio 1 «Tres días sin una palabra»
## TRATAMIENTO DE SILENCIO — La Serie · 2026-12-18

**Motivo:** el autor vio el montaje parcial de 8 escenas (`episodio-1-montaje-parcial-8-escenas.mp4`) y reportó cuatro defectos: (1) el audio no sintoniza con los labios, (2) hay ruido, (3) no tiene efectos de sonido, (4) la musicalización falla.
**Alcance:** diagnóstico con mediciones, escena por escena. **No se corrigió nada.**
**Archivos auditados:** las escenas definitivas que componen el montaje — Esc. 1, 2, 3, 4, 5, 6, 7 y 10 — contra sus actuaciones nativas/crudas y contra el guion v2.

### Método
- Extracción de audio (WAV 44,1 kHz) de cada escena definitiva, de los crudos (clips Flow de la Esc. 3, generados bancados de la Esc. 5, bloques de la Esc. 2, beats de la Esc. 10, clips v1/v2 de las Esc. 6–7, mezcla v3 de la Esc. 1) y del montaje parcial.
- Sincronía: correlación cruzada de envolvente de energía (global y por ventanas de 1,5 s) entre audio final y actuación nativa; duraciones por archivo de línea (src vs. convertido); ASR con marcas de palabra (faster-whisper, modelo *small*) en Esc. 4, 5 y 10; muestreo visual de fotogramas en la Esc. 1 (la zona de la boca no se pudo medir con landmarks: MediaPipe no es importable en ningún Python actual de la VM — limitación declarada).
- Ruido: piso de ruido (percentil 10 de la envolvente), RMS de tramos sin diálogo, SNR estimado, sonoridad integrada (LUFS), carácter espectral de los tramos silenciosos.
- Efectos/música: contraste entre lo prescrito en `guion-episodio-1-v2.md` y lo medido en cada pista final (detección de impulsos periódicos para tic-tac, energía en banda 0,9–2,4 kHz para timbres, proxy de contenido tonal sostenido no-voz para música).

---

## RESUMEN EJECUTIVO

**El autor tiene razón en los cuatro frentes, pero las causas son distintas de lo que parece:**

1. **Sincronía:** las conversiones de voz (OpenVoice) **preservan el tiempo** — medido 0 ms de desfase en Esc. 2, 3, 6, 7 y 10 (palabra por palabra en la Esc. 10: ±0–80 ms). Los desfases reales son **dos, puntuales y medidos**: la **Escena 1** (su audio se diseñó para el montaje de video v3 y el video entregado es el remontaje v4, con otros cortes entre 17,8 s y 35,9 s: hay líneas sonando sobre planos donde nadie mueve la boca) y el **beat 3b de la Escena 5** (la voz convertida entra **429 ms antes** que la actuación; confirmado por dos métodos independientes).
2. **Ruido:** real y desigual. Peor: **Escena 7** (piso de ruido −43,6 dBFS; RMS en silencios −35,8 dBFS: un lecho audible de zumbido/siseo bajo todo) y **Escena 3** (peor SNR del episodio: 23,4 dB; la cadena de ganancia hasta −17 LUFS levantó el piso **+11,6 dB**). La Escena 2 es la referencia limpia (SNR 40,4 dB). Además hay **3,5 dB de dispersión de sonoridad entre escenas** (−16,5 a −20,2 LUFS): en el montaje el volumen salta de escena en escena.
3. **Efectos:** los efectos *puntuales* prescritos **sí están** (tic-tac de la Esc. 3 presente y hasta sobreamplificado; timbre de la Esc. 3 presente; tic-tac de la Esc. 10 presente al nivel nativo; reloj de cierre de la Esc. 2 presente; timbres del teléfono de la Esc. 7 en su sitio). Lo que **no existe es el sonido de lugar**: la Escena 1 descartó el ambiente nativo de sus clips y lo sustituyó por ruido marrón sintético casi inaudible + 7 tics sintéticos + 1 golpe; la Escena 4 tiene **silencio digital** (−120 dBFS) entre bloques. Y el montaje parcial **borró el tono de sala** de las escenas 1, 2 y 5 (piso → −120 dBFS): en la versión que vio el autor, las escenas callan de forma muerta y el contraste con las ruidosas 6 y 7 se agrava.
4. **Música:** **no hay musicalización alguna en el episodio.** No existe ni un solo tema/stem musical en el proyecto; el contenido tonal sostenido no-voz medido es ≈0 % en todas las escenas (salvo relleno incidental del generador en la Esc. 4). El guion del Ep. 1 tampoco prescribe cues musicales (solo la regla de la Esc. 1: «sin música dramática»). Es una **ausencia por diseño no declarado**: nadie definió tema, cortinas ni niveles.

---

## DIAGNÓSTICO 1 — SINCRONÍA LABIAL

### Tabla global (envolvente, audio final vs. actuación nativa)

| Escena | Desfase global | Detalle | Veredicto |
|---|---|---|---|
| 1 | n/a (ver nota) | El audio final ES `audio-final-v3.wav` (correlación 0,997, desfase 0) colocado según el diseño v3; el **video es el montaje v4** con cortes distintos | **DESFASADA (estructural)** |
| 2 | 0 ms (bloques BA/BB/BC, corr 0,88–0,91) | Líneas por archivo: ratios de duración 1,00–1,06, inicios ±30 ms | OK |
| 3 | 0 ms (P2 corr 0,83 · P3 0,78 · P4 0,93) | Líneas: ratios 1,01–1,06 | OK |
| 4 | +20 ms (corr 0,96) | Despreciable; el ASR no extrajo diálogo inteligible de ninguna de las dos versiones (alucinó sobre los bloques del generador) | OK en tiempo / contenido pobre |
| 5 | beat 3a: 0 ms · **beat 3b: −429 ms** · beat 4b: 0 ms | ASR palabra a palabra confirma beat 3b: **todas** las palabras entre −340 y −460 ms | **DESFASADA en beat 3b (L8)** |
| 6 | 0 ms (corr 0,94); las 23 líneas a 0 ms por ventanas (corr 0,91–0,98) | | OK |
| 7 | Clips localizados en su posición exacta (curso @0,00 · caja @9,10 · teléfono @19,13 · paula-correo @29,15; corr 0,90–0,98) | | OK |
| 10 | 0 ms en los 8 beats; ASR palabra a palabra: beats 2, 4, 5, 7, 8 dentro de ±60 ms; beat 6 con dos arranques a −120/−200 ms; beat 3 con artefacto de segmentación en la primera palabra | | OK |

### Escena 1 — el hallazgo estructural (evidencia)
- Cortes de video medidos en el archivo definitivo: 4,5 · 6,47 · 10,23 · 14,37 · 19,67 · 23,67 · 29,53 · 35,93 · 40,1 s → es el **montaje v4**.
- Las 13 líneas del audio final caen exactamente donde las colocó `escena-1/mezcla3.py` (constantes PLACES), diseñado para la línea de tiempo **v3** (con corte en 17,83 s que v4 no tiene; v4 añade cortes en 23,67 y 29,53 que v3 no tiene).
- Muestreo visual de fotogramas: la línea de **Camila @18,47 s** suena sobre un plano de Carmen con una niña donde **nadie mueve la boca**; la de **Marcos @21,57 s** suena sobre el plano de la camioneta mirando/escribiendo en el teléfono, **boca cerrada** (esto último ocurre en ambos montajes: es la actuación misma). Controles sanos: Elena @7,47 s con la boca a media frase ✓ y Samuel @30,37 s con la boca abierta a media línea ✓ — la ventana divergente (17,8–35,9 s) es irregular por plano, no uniformemente mala.
- **Causa raíz:** se firmó el video v4 sin re-colocar el audio, que seguía diseñado para v3.
- **Corrección propuesta:** re-colocar las 13 líneas contra el video v4 (medir el inicio de boca de cada plano v4 y re-timing línea por línea; trabajo mínimo imprescindible: la ventana 17,8–35,9 s, empezando por Camila @18,47).

### Escena 5 — beat 3b
- La línea L8 de Andrés («¿Hablar de lo del domingo…?») suena **429 ms antes** de que la boca actúe. Medido por correlación de envolvente (−429 ms, corr 0,88) y por ASR palabra a palabra (las 9 palabras entre −340 y −460 ms). Los beats 3a y 4b miden 0 ms por ambos métodos.
- **Causa raíz probable:** al bancar el beat 3b se recortó la cabeza del video (o se colocó la pista convertida) con ~0,43 s de diferencia respecto al generado.
- **Corrección propuesta:** desplazar la pista convertida del beat 3b **+429 ms** (retrasarla) y re-verificar con los dos métodos. Coste: minutos; no requiere regenerar nada.

### Nota sobre la percepción general de desfase
Fuera de esos dos puntos, la conversión **no** desfasa. La sensación extendida de «no sintoniza» se explica por la suma de: Esc. 1 (ventana reeditada) + Esc. 5 beat 3b + planos cuya actuación generada no articula visiblemente (teléfonos, perfiles) + el ruido enmascarando los ataques de las palabras en Esc. 3, 6 y 7.

---

## DIAGNÓSTICO 2 — RUIDO

### Tabla por escena (pista final de cada escena definitiva)

| Escena | Piso de ruido (p10) | RMS en silencios | SNR est. | LUFS | Carácter |
|---|---|---|---|---|---|
| 1 | −58,5 dBFS | −78,6 | 30,0 dB | −19,8 | Casi muerto: lecho sintético muy bajo (ver Diagnóstico 3) |
| 2 | −69,8 | −84,4 | **40,4** | −20,0 | **La más limpia — referencia** |
| 3 | −53,9 | −46,7 | **23,4 (peor)** | −17,1 | Siseo de banda ancha levantado por la ganancia |
| 4 | −120,0 | −120,0 | n/a | −20,0 | Silencio digital entre bloques (aire muerto) |
| 5 | −70,1 | −84,0 | 37,4 | −20,2 | Limpia |
| 6 | −50,2 | −51,2 | 30,9 | −17,2 | Lecho grave (retumbo/zumbido de sala del generador, convertido entero) |
| 7 | **−43,6** | **−35,8** | 27,0 | −16,5 | **El más ruidoso en absoluto: lecho audible constante** |
| 10 | −55,6 | −51,7 | 34,1 | −19,6 | Lecho moderado |

### Escena 3 — la ganancia, probada por etapas
- Pista cruda ensamblada: piso −65,5 dBFS / RMS en tramos quietos −58,3 / SNR 23,4.
- Tras la cadena de ganancia + limitador hasta −17 LUFS: piso −53,9 / RMS quieto −46,7 → **el piso subió +11,6 dB**; el SNR **no cambió** (23,4 dB en todas las etapas): la ganancia levantó voz y ruido por igual, pero el ruido cruzó el umbral de audibilidad (y el tic-tac subió con la misma ganancia: ver Diagnóstico 3).
- Los clips Flow crudos ya traen piso propio (−54 a −67 dBFS según el plano, con siseo): el material nace ruidoso y la cadena lo hizo audible.
- **Corrección propuesta:** rehacer la cadena: reducción de ruido primero (puerta espectral/`afftdn` sobre las pistas convertidas), normalizar después a la sonoridad común del episodio con el piso resultante ≤ −60 dBFS; bajar el tic-tac al nivel de diseño (ver abajo). El timbre de P4 conviene tomarlo del clip crudo y ponerlo bajo la voz convertida (la conversión de pista completa lo dejó con la envolvente «borrosa», aunque sin desfase medible: el primer evento tonal cae a 0,00 s en crudo y en convertida, y el diálogo de P4 mide 0 ms).

### Escenas 6 y 7 — conversión de pista completa
- Ambas se convirtieron con OpenVoice **la pista entera** del clip generado (voz + ambiente + lecho). OpenVoice re-sintetiza también el fondo: el resultado es un lecho grave continuo que en la Esc. 7 llega a −35,8 dBFS RMS en los silencios — se oye. La Esc. 6 concentra la energía del tramo silencioso en graves (<250 Hz) y medios bajos: retumbo de sala/aire acondicionado del generador.
- **Corrección propuesta:** re-hacer desde los clips: convertir **solo los tallos de diálogo**, denoiser suave, y reconstruir un tono de oficina limpio a −50 dBFS bajo las líneas; llevar ambas a la sonoridad común.

### El montaje parcial agravó el contraste
- El montaje **no desplazó** ningún inicio (0–5 ms por escena; duración total reconcilia: 471,1 s = 471,1 s).
- Pero su cadena **eliminó el contenido bajo** en varios tramos: dentro del montaje, los segmentos de Esc. 1, 2 y 5 tienen piso −120 dBFS (tono de sala borrado → aire muerto entre líneas) y el de Esc. 10 bajó −16,4 dB; Esc. 3 bajó −4,0 dB (umbral efectivo ≈ −50 dBFS). Las escenas ruidosas (6 y 7) quedaron intactas. Resultado en la versión vista por el autor: escenas muertas junto a escenas con lecho audible — el «hay ruido» y el «no tiene vida» se refuerzan mutuamente.
- **Corrección propuesta:** re-armar el montaje sin puerta de ruido agresiva y con **una sola sonoridad objetivo para las 8 escenas** (p. ej. −19 LUFS ±0,5, la zona de las escenas limpias; o −17 LUFS solo tras denoise de 3, 6 y 7).

---

## DIAGNÓSTICO 3 — EFECTOS DE SONIDO (prescrito vs. real)

| Escena | Prescrito (guion v2) | Medido en la pista final | Veredicto |
|---|---|---|---|
| 1 | «Sin música dramática: **solo el sonido real de cada lugar**»; puerta que se cierra suave (Andrés); reloj del pasillo suena fuerte | El ambiente nativo de los clips generados se **descartó entero**. La mezcla (`mezcla3.py`) es ruido marrón sintético a nivel muy bajo + **7 impulsos sintéticos de tic-tac** (solo 33,9–39,5 s) + **1 golpe de puerta** sintético @1,45 s. En el montaje, hasta ese lecho quedó borrado (−120 dBFS) | **AUSENTE** (el sonido real de lugar no existe) |
| 2 | «El reloj del pasillo suena demasiado fuerte» (×2: tras salir Camila y al cierre); sonidos de cocina (servir/verter el café) | Tic-tac de cierre **presente**: impulsos a −32,5 dBFS, espaciamiento 0,78 s ✓. Ambiente de cocina muy bajo (piso −69,8); el vertido del café no se verificó como evento separado | Reloj **PRESENTE** · cocina **ENTERRADO/no verificado** |
| 3 | Reloj de pared fuerte + tic-tac; «Suena el teléfono de Camila» (P4) | Tic-tac **presente y más fuerte que en el crudo**: −33,5 dBFS en P1 y −25,2 dBFS en P5b (la ganancia lo subió +11,6 dB junto con el ruido). Timbre de P4 presente desde el mismo instante que en el crudo (0,00 s), con energía tonal ≥ crudo | **PRESENTES** (el reloj, sobreamplificado) |
| 4 | Sonidos del teléfono (teclear, enviar, palomitas), clic de la lámpara | Fuera de dos bloques de ~10 s del generador, la pista es **silencio digital** (−120 dBFS): no hay ambiente ni micro-sonidos verificables por separado | Ambiente **AUSENTE** · efectos **ENTERRADOS** en los bloques del generador |
| 5 | Puerta de la calle al salir Camila; ambiente de casa día 3 | Pista limpia (piso −70,1); el cierre de puerta no se verificó como evento separado; ambiente retenido por beat desde los generados, muy bajo | **NO VERIFICADO / bajo** |
| 6 | Ambiente de oficina (área de descanso: máquina de café, risas lejanas, pasos) | El ambiente **es** el lecho medido en el Diagnóstico 2 (piso −50,2, grave): está, pero llega como ruido, no como diseño | **PRESENTE pero degradado** (se percibe como ruido) |
| 7 | **El teléfono de Diego suena y lo deja sonar** hasta que se corta | El clip del teléfono está en su sitio (@19,13 s, corr 0,94) y su perfil en banda de timbre se preserva evento a evento, a nivel igual o mayor que el nativo | **PRESENTE** ✓ |
| 10 | Tic-tac **suave y regular** del reloj con agujas («el tiempo sano») | Tic-tac **presente al nivel nativo** (−28,6 vs. −28,2 dBFS de mediana): el efecto prescrito mejor conservado del episodio | **PRESENTE** ✓ |

**Causa raíz del «no tiene efectos»:** no faltan los efectos *nombrados* (reloj, timbres) — falta la **capa de ambiente y foley** que hace creer cada lugar: la Esc. 1 la sustituyó por síntesis casi inaudible, la Esc. 4 no tiene ninguna, y el montaje borró la poca que quedaba en 1, 2 y 5.
**Corrección propuesta (con niveles objetivo):**
- Esc. 1: recuperar el ambiente nativo de cada clip v4 (tramos sin diálogo de los propios clips) y tenderlo bajo las líneas a **−45/−50 dBFS**; puerta real al nivel del gesto (−30 dBFS aprox.); mantener la regla «sin música dramática».
- Esc. 2: subir el ambiente de cocina a −50 dBFS y reforzar el vertido del café en su momento (−35 dBFS).
- Esc. 3: bajar el tic-tac a **−38/−40 dBFS** en P1 (fuerte *respecto a un lecho limpio*, no en absoluto) tras el denoise.
- Esc. 4: construir tono de cuarto a −55 dBFS continuo + micro-foley del teléfono (teclas/envío a −35 dBFS en sus momentos).
- Esc. 5: verificar y, si falta, añadir el cierre de puerta de la calle (−32 dBFS) en la salida de Camila.
- Montaje: sin puerta que borre <−50 dBFS; el tono de sala de cada escena debe sobrevivir al armado.

---

## DIAGNÓSTICO 4 — MUSICALIZACIÓN

- **Diseño:** el guion del Ep. 1 **no prescribe ningún cue musical** en ninguna escena (la única regla es la de la Esc. 1: «sin música dramática»). En la biblia y los planes **no hay temas por escena/personaje definidos**, y en todo el proyecto **no existe ni un solo archivo de música** (la búsqueda de activos solo encuentra referencias de voz).
- **Medido:** el proxy de contenido tonal sostenido no-voz da ≈0 % en las 8 escenas. Lo único con cuerpo musical es **incidental del generador**: los dos bloques de ~10 s de la Esc. 4 (que el ASR no logra transcribir como diálogo: alucina texto de créditos sobre ellos) y restos dentro de los lechos convertidos de Esc. 6 y 7. No hay tema de apertura, ni cortinas entre escenas, ni motivo de cierre: el episodio pasa de escena a escena en seco.
- **Veredicto por escena:** música **AUSENTE** en 1, 2, 3, 5, 6, 7 y 10; **incidental/no diseñada** en 4. No es un fallo de mezcla: es que **la musicalización nunca se diseñó ni se produjo** para este episodio.
- **Corrección propuesta (decisión del autor primero):**
  - **Opción A (fiel al guion):** confirmar la regla «solo sonido real» para todo el episodio e invertir el esfuerzo en la capa de efectos/ambiente del Diagnóstico 3. La queja del autor sugiere que esta opción, sola, no le basta.
  - **Opción B (recomendada):** encargar un diseño mínimo: un motivo corto (piano/cuerda, 4–6 notas) para apertura y cierre del episodio + cortinas de 2–3 s entre escenas, tendidas a **−28/−30 dB bajo el diálogo** cuando coincidan y a −22 dB en las cortinas sin diálogo; nada de música bajo las escenas de silencio-castigo salvo un pulso casi subliminal si el autor lo aprueba. Definir el tema en la biblia para que sea constante de la temporada.

---

## TABLA DE CORRECCIONES POR ESCENA (resumen operativo)

| Escena | Sincronía | Ruido | Efectos | Música | Corrección concreta |
|---|---|---|---|---|---|
| 1 | **Re-colocar líneas contra video v4** (ventana 17,8–35,9 s) | OK | **Reconstruir ambiente real** (−45/−50 dBFS) | Ausente | Re-timing + ambiente nativo recuperado |
| 2 | OK | OK (referencia) | Reloj ✓; subir cocina | Ausente | Solo mezcla/montaje |
| 3 | OK | **Denoise antes de ganar**; piso ≤ −60 dBFS | Bajar tic-tac a −38/−40 dBFS; timbre desde el crudo | Ausente | Rehacer cadena de loudness |
| 4 | OK (+20 ms) | Aire muerto | **Crear tono de cuarto + foley teléfono** | Incidental | Reconstruir capa sonora |
| 5 | **Desplazar beat 3b +429 ms** | OK | Verificar puerta | Ausente | Desplazamiento puntual + verificación |
| 6 | OK | **Denoise del lecho grave** | Ambiente degradado → tono limpio −50 dBFS | Ausente | Convertir solo diálogo / limpiar lecho |
| 7 | OK | **El peor: rehacer** (lecho −35,8 → −50 dBFS) | Teléfono ✓ | Ausente | Rehacer desde clips, diálogo solo |
| 10 | OK | Denoise leve | Tic-tac ✓ al nivel nativo | Ausente | Solo mezcla/montaje |
| Montaje | Sin desplazos ✓ | **Quitar la puerta** que borró el tono de sala; **una sola sonoridad** (−19 LUFS ±0,5) | Que el ambiente sobreviva al armado | Cortinas si se aprueba la Opción B | Re-armar tras corregir escenas |

## Limitaciones de esta auditoría
- La medición de boca por landmarks (MediaPipe) no pudo ejecutarse: el entorno que la tenía ya no existe en la VM y MediaPipe no es importable en los Python actuales. La sincronía se midió por envolvente + ASR por palabra + muestreo visual de fotogramas (Esc. 1), que es el mínimo que pedía el encargo; para la corrección de la Esc. 1 conviene reinstalar la medición de boca o hacer el re-timing con muestreo visual denso plano a plano.
- El ASR (whisper *small*) produjo marcas no fiables en la Esc. 3 P2/P4 (marcas fuera de la duración del archivo) y en la Esc. 4 (alucinación sobre bloques no-dialogados); en esos puntos el informe se apoya en la envolvente, que es consistente entre métodos.
- Los beats 1, 2 y 4a de la Esc. 5 no conservan su generado original suelto; su sincronía se acepta por la evidencia de pista (0 ms en 3a/4b por dos métodos) y queda como verificación pendiente si se reabre esa escena.

*Fin del informe. Sin correcciones aplicadas: todo lo anterior es diagnóstico.*
