# ACTA DE DELIBERACIÓN DEL EQUIPO — Montaje parcial del Episodio 1
**TRATAMIENTO DE SILENCIO — La Serie** · 2026-12-18
Convocada por orden expresa del autor, tras su visionado de `episodio-1-montaje-parcial-8-escenas.mp4` (8 escenas: 1–7 y 10; 471,8 s) y sus cuatro reportes: (1) el audio no sintoniza con los labios, (2) se escucha ruido, (3) no tiene efectos de sonido, (4) la musicalización falla.

**Roles convocados y presentes:** Productor Audiovisual (preside) · Director de la serie · Productor ejecutivo de tiempos · Guionista supervisor · Director de casting y consistencia · Diseñador de producción · Director de animación y actuación · Director de diálogo nativo · Director de fotografía · Ingeniero de prompts · Editor de montaje · Ingeniero de sonido · Subtitulador · Musicalizador · Colorista · Supervisor de Identidad Vocal · Continuista · Especialista en Sincronización Labial y Montaje de Diálogo · Jefe de Control de Calidad · Mesa de Calidad (2 revisores) · Archivista.

**Evidencia sobre la mesa (medida, no opinada):**
- `serie/deliberacion-ep1/MEDICION-AUDIO.md` — medición forense propia de esta deliberación: correlación de envolventes nativo→convertido en 60+ pares de líneas, loudness por escena dentro y fuera del montaje, pisos de ruido y SNR por escena, detección de eventos y de camas musicales.
- `serie/deliberacion-ep1/REVISION-VISUAL.md` — revisión visual con 38 fotogramas de evidencia: formato, identidad, boca-voz visual, luz, continuidad, subtítulos.
- `serie/deliberacion-ep1/PRESCRIPCION-Y-CUMPLIMIENTO.md` — prescripción de efectos y música según guion v2, planes y biblia, contrastada con la pista real; estado del activo musical de la serie.
- Mediciones base de la coordinación: duraciones y loudness integrado por archivo suelto.
- La auditoría por alineación de palabras/ASR (`AUDITORIA-AUDIO-EP1-2026-12-18.md`) **aún no existe** al deliberar; esta acta se apoya en las mediciones anteriores y la auditoría, cuando aterrice, la complementa (en particular la sincronía intra-línea fonema a fonema, que la correlación de envolventes no puede medir).

---

## 1. LOS CUATRO DEFECTOS DEL AUTOR — VEREDICTO CON EVIDENCIA

### Defecto 1 — «El audio no sintoniza con los labios» → **CONFIRMADO, con origen distinto del sospechado**
- **La conversión de voces NO desfasa** (Ingeniero de sonido + Supervisor de Identidad Vocal, con medición): correlación cruzada de envolventes nativo→convertido en Esc. 2 (7 líneas + 3 bloques), Esc. 3 (9 pares), Esc. 4, Esc. 5 (13 líneas + 3 pistas), Esc. 6 (14 líneas + pista), Esc. 7 (26 líneas) y Esc. 10 (8 beats): **lag global 0 ms en todos los pares; Δ de duración −11…0 ms; Δ de onset típico 0±30 ms.** En la Esc. 3, las líneas convertidas entran a +50/+70 ms del instante nominal — dentro de la resolución del método. El pipeline de voces queda absuelto con cifras.
- **El desfase que el autor ve está en la ACTUACIÓN NATIVA de los clips** (Especialista en Sincronización Labial + Director de fotografía, con fotogramas): subtítulo presente y voz sonando con la **boca del hablante cerrada** en Esc. 1 (Sofía a los 5 s y Marcos a los 22 s — justo en la frase insignia «¿Podemos hablar?»), Esc. 3 (Andrés a los 12 s, en el P2 bancado), Esc. 6 (Ricardo a los 3 s) y Esc. 7 (Diego a los 25 s). La conversión reprodujo fielmente una boca que ya no se movía en el clip de origen. Correctos, como contraste: Esc. 5 a los 30,7 s y Esc. 7 a los 3 s.
- **Excepciones de arranque** (sí son de post): la primera sílaba convertida arranca con energía muy distinta en la VO de la Esc. 3 (+460 ms por umbral), la L13 de la Esc. 6 (+240 ms), la L18 de la Esc. 7 (+460 ms) y el beat 7 de la Esc. 10 (−110 ms): la línea no se movió, pero su ataque sí — se percibe como «entra tarde/temprano». Corregible en post por realineado de ataque.
- **Desacuerdo registrado:** Sonido sostuvo al inicio que, con lag 0 ms, «no hay problema de sincronía». Sincronización Labial y Fotografía lo refutaron con los fotogramas: la puerta boca-voz no mide dónde cae la pista, mide si la boca se mueve cuando la voz suena. **Resolución:** el defecto se confirma; su causa raíz es de generación (actuación nativa sin movimiento de boca en líneas concretas), no de conversión ni de montaje. La corrección se reparte: realineado de ataques en post (4 líneas) y regeneración o cobertura editorial de las líneas con boca muerta (ver Plan, fases 1 y 3).

### Defecto 2 — «Se escucha ruido» → **CONFIRMADO, con culpables medidos por escena**
Piso de ruido sin diálogo (mediana) y SNR estimado por escena:
| Escena | Piso | SNR | Carácter |
|---|---|---|---|
| 2 | **−73,4 dBFS** | **52,6 dB** | La referencia limpia: prueba que la cadena no es la culpable |
| 5 | −67,6 dBFS | 46,4 dB | Limpia |
| 1 | −56,5 dBFS | — | Retumbo grave (94 % de la energía <120 Hz) |
| 10 | −54,2 dBFS | 34,4 dB | Tono de sala |
| 6 | ≈−50,9 dBFS | 33,7 dB | Tono de sala continuo: el piso **nunca** baja de ≈−48 dBFS |
| 3 | p90 −38,9 dBFS | 30,9 dB | **Siseo de banda ancha** de los clips Flow (centroide 3.707 Hz, 20 % de energía >6 kHz) |
| 7 | **−36,8 dBFS** | **20,5 dB** | La peor: ruido de sala de banda media (centroide 1.048 Hz), 36,6 dB sobre el fondo de la Esc. 2 |
| 4 | — | — | Zumbidos 60/50 Hz a nivel absoluto bajo, pero **41–51 % de la escena es silencio digital** (ver Defecto 3) |

- **La cola de la Esc. 3 (46–54 s)** merece acta propia: ambiente pulsado de banda ancha a **−24…−30 dBFS** (a solo 6–12 dB bajo el diálogo) — el contenido no vocal más fuerte del episodio. Deliberación: es el reloj nativo del clip Flow P5b (la prescripción detectó el tic-tac con autocorrelación 0,768 a 1,00 s), pero llega **sin tratar**: suena a ruido pulsado, no a reloj. El autor escucha «ruido» exactamente donde el guion pedía el efecto firma. **Resolución:** el efecto existe y está mal mezclado; se reconstruye como capa diseñada (ver Plan).
- **Desacuerdo registrado:** el Ingeniero de sonido propuso limpieza espectral global; el Director de la serie objetó que una limpieza agresiva sobre las voces convertidas degrada el timbre (ya hubo deriva histórica). **Resolución:** limpieza por escena y por capas (ambiente separado de voz donde sea posible), con la Esc. 2 como patrón de piso objetivo (≤ −60 dBFS sin diálogo) y veto de Identidad Vocal sobre cada voz limpiada.

### Defecto 3 — «No tiene efectos de sonidos» → **CONFIRMADO; es el incumplimiento más grave**
- Medición: **cero eventos transitorios no vocales diseñados** en las Escs. 1, 2, 4, 5, 6 y 7; 1 aislado en la Esc. 10; los 15 de la Esc. 3 son el tren de pulsos de su ambiente nativo. No hay capa de efectos que medir: nunca se construyó.
- Contra la prescripción del guion v2 (fuente: PRESCRIPCION-Y-CUMPLIMIENTO.md): el reloj «demasiado fuerte» (Escs. 1, 2, 3 y regla general) solo cumple en **1 beat de 8 escenas** (cierre de la Esc. 3); **ninguno de los dos teléfonos argumentales suena** — ni el de Camila (Esc. 3, P4: el beat abre directo con su voz, sin timbre) ni el de Diego (Esc. 7, hilo H5: suena hasta cortarse y no hay patrón de timbre en todo el barrido espectral); la **Esc. 4**, la escena que vive del teléfono, no tiene ni notificaciones ni tecleo ni ambiente, y el **51,5 % de sus ventanas están bajo −45 dB**, con silencios digitales continuos de 7,08 s y 7,22 s.
- Causa raíz (Producción ejecutiva, sin objeción): **ninguna cadena de producción de ninguna escena incluyó una etapa de sonido diseñado.** Las actas de cierre firmaron audio nativo → conversión → concatenación → loudnorm. Las puertas que se firmaron no incluían efectos ni música; el equipo firmó lo que midió, y no midió esto.
- Lo prescrito que SÍ se cumplió es lo que no exigía trabajo de sonido: la pantalla muda de la Esc. 1 y el silencio cómodo de la Esc. 10.

### Defecto 4 — «La musicalización falla» → **CONFIRMADO el síntoma; el diagnóstico es otro: no hay música ni puede haberla todavía**
- Medición: **cama musical ausente en las 8 escenas** (ningún tramo sin diálogo contiene energía tonal sostenida; los fondos son silencio digital, tono de sala, siseo o retumbo).
- Papel: el guion v2 **no prescribe música en ninguna escena** del Ep. 1; su única indicación musical es negativa (Esc. 1: «Sin música dramática: solo el sonido real de cada lugar»). El rol 17 (Musicalizador) manda «tema de la serie, fondos por escena», pero **nunca se escribió la hoja de musicalización del Ep. 1** (las hojas ampliadas de los Eps. 2–6 sí la tienen) y **el tema principal de la serie nunca se compuso**: en todo el workspace solo existen tres camas sintéticas por script ajenas a las escenas (video del autor, tráiler —cuyo fondo el autor ya rechazó una vez: «ese sonido de fondo maluco», 2026-12-16— y la escena de la escuela de Rosa).
- **Conclusión de la mesa:** no es un fallo de mezcla, es un **vacío de producción y de composición**. No hay activo que mezclar. La orden del autor tras el tráiler v1 («voces originales + efectos + música, sin conflicto entre ellos») nunca se trasladó al episodio.
- **Desacuerdo registrado:** el Musicalizador propuso componer tema + fondos por escena de inmediato; el Director de la serie frenó: la identidad sonora de esta serie es el silencio que castiga — la música debe ser **escasa, motívica y nunca de relleno**, o destruye el concepto. Guionista supervisor añadió que las hojas de los Eps. 2–6 ya presuponen un «tema principal»: componerlo ahora desbloquea la temporada entera. **Resolución:** se compone el tema y se escribe la hoja del Ep. 1 bajo doctrina «silencio primero» (motivos cortos en aperturas, cierres y transiciones; fondos solo donde el guion respira), y el tema lo aprueba el autor antes de mezclarse (decisión D2).

---

## 2. VEREDICTO POR ESCENA Y POR OFICIO

Oficios: DIR Dirección · FOT Fotografía/Color · SON Sonido y mezcla · MUS Musicalización · MON Montaje · G/C Guion y Continuidad · VOC Voces e Identidad Vocal · SYNC Sincronización labial · SUB Subtítulos · CC Mesa de Calidad.

| Esc. | DIR | FOT | SON | MUS | MON | G/C | VOC | SYNC | SUB | CC |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 Apertura coral (43,7 s) | ⚠️ | ✅ luz fría ✔ | ❌ sin reloj ni ambientes | ⚠️ sin música **por diseño** | ⚠️ dura la mitad de su guion (~90 s) | ⚠️ | ✅ | ❌ boca muerta en la frase insignia (5 s y 22 s) | ⚠️ caja pequeña, otro sistema | ⚠️ |
| 2 Cocina día 2 (59,9 s) | ❌ | ❌ **tramo fotorrealista 30–57 s** y luz cálida en pleno castigo | ✅ la más limpia (−73,4 dBFS) pero sin efectos prescritos (café al fregadero, puerta) | ❌ ausente | ⚠️ | ❌ dos parejas distintas en una escena | ✅ | ✅ (lag 0 en 7 líneas) | ❌ subtítulos gigantes, otro sistema | ❌ |
| 3 La mesa (54,0 s) | ❌ | ⚠️ | ❌ siseo Flow + cola pulsada a −24 dBFS | ❌ ausente | ⚠️ | ❌ **el P2 bancado se contradice**: intercambio de posiciones a los 12 s, Andrés CON plato lleno, reloj de péndulo→reloj redondo, peinado de Camila y edad de Sofía cambiados | ✅ líneas firmadas | ❌ Andrés boca cerrada a los 12 s | ✅ estándar de la casa | ❌ |
| 4 Los mensajes (34,2 s) | ❌ | ❌ 42 % pantallas negras/gráficas; **fotograma roto a los ±13 s** (burbujas sobre negro con rectángulo cortado) | ❌ la más muda: 51,5 % bajo −45 dB, huecos de 7 s, sin notificaciones | ❌ ausente | ❌ estructura rota | ❌ el teléfono no existe sonoramente | ⚠️ solo queda 1 par comparable | ⚠️ sin evidencia suficiente | ⚠️ | ❌ |
| 5 Día 3 (52,8 s) | ⚠️ | ❌ «mañana del Día 3» que se ve de noche (3 s); cierre con cabeza cortada (50 s) | ✅ limpia (SNR 46,4) pero sin llaves/nevera prescritos | ❌ ausente | ⚠️ | ⚠️ L12 «Compré el pan» sigue sin decisión del autor | ✅ 13/13 | ✅ | ❌ hueco sin subtítulo en diálogo a los 18,6 s | ⚠️ la más cercana al estándar |
| 6 Oficina de Ricardo (70,0 s) | ⚠️ | ⚠️ | ❌ tono de sala continuo (piso ≥ −48 dBFS) | ❌ ausente | ⚠️ | ❌ **«PIXAR» legible ×2** en el vidrio (marca ajena); correo en galimatías | ✅ 14 líneas, lag 0 | ❌ Ricardo boca cerrada a los 3 s; ataque L13 +240 ms | ⚠️ | ❌ |
| 7 Paula/Diego (49,2 s) | ⚠️ | ⚠️ máquina de café cambiada | ❌ **el peor ruido del episodio** (−36,8 dBFS, SNR 20,5) | ❌ ausente | ⚠️ | ❌ el teléfono de Diego (H5) no suena | ✅ 26 líneas, lag 0 | ❌ Diego boca cerrada a los 25 s; ataque L18 +460 ms | ❌ con/sin caja mezclados en la misma escena | ❌ |
| 10 El espejo (104,9 s) | ❌ | ❌ **fotorrealista completa** contra el estándar oficial de animación 3D; es la tercera cara de Andrés del episodio | ⚠️ tono de sala; tic-tac prescrito «suave y regular» no detectable (autocorr. 0,009–0,17) | ❌ ausente | ⚠️ | ❌ consultorio correcto en espacio, pero estilo ajeno a la serie | ✅ 8 beats, lag 0 | ⚠️ ataque del beat 7 −110 ms | ❌ **cero subtítulos quemados en 104,9 s de diálogo** | ❌ |

**Veredicto de la Mesa de Calidad (con veto ejercido):** el montaje parcial **no está en condición de presentarse como episodio** fuera de esta deliberación. Y consta el mea culpa institucional: varias de estas escenas fueron «cerradas y definitivas» por este mismo equipo con puertas que no incluían estilo visual unificado, subtítulos, efectos, música ni boca-voz fotograma a fotograma. Las puertas estaban incompletas; el autor detectó lo que las puertas no medían. Eso no vuelve a pasar: el Plan incluye la ampliación permanente de la lista de puertas (ver §5).


---

## 3. DEFECTOS ADICIONALES HALLADOS POR EL EQUIPO (más allá de las cuatro quejas)

**De sistema (afectan a todo el episodio):**
- **S1. No existe sistema de subtítulos:** 5+ tratamientos distintos entre escenas (gigantes en la Esc. 2, caja pequeña en la 1, con/sin caja mezclados dentro de la Esc. 7), un hueco sin subtítulo en diálogo de la Esc. 5 (18,6 s) y ausencia total en la Esc. 10.
- **S2. Niveles que se dispersan DENTRO del montaje:** los archivos sueltos están igualados a ≈−17 LUFS-I (±0,4), pero dentro del montaje las escenas se dispersan **4,04 LU** (Esc. 7 a −15,06; Esc. 4 a −19,10), con saltos adyacentes de +2,75 LU (2→3), −3,23 LU (3→4), +2,64 LU (5→6) y −3,08 LU (7→10): el montaje se normalizó como conjunto, no por escena, y el LRA dispar (5,5 en la Esc. 6 frente a 17,8 en la Esc. 3) hace que el diálogo no se entienda igual de una escena a otra. Además hay un **hueco de ≈3,1 s antes de la Esc. 10** (2,2 s de silencio digital).
- **S3. El montaje homogeneizó a la baja:** salida 1280×720/24 fps desde fuentes mezcladas (1080p a 30/29,4/24 fps en las Escs. 1, 2, 4, 5, 6, 7; 720p/24 nativas en la 3 y la 10) y **audio mono en las Escs. 3, 6 y 7**. Se perdió resolución que las fuentes sí tenían.
- **S4. Tres caras de Andrés en un episodio** (animado joven en la Esc. 2 → animado canoso en las Escs. 6/7 → fotorrealista en la Esc. 10) y deriva de edad de Sofía entre escenas. El vestuario emblema (terracota/azul marino/crema) sí se respeta en el bloque de la casa; la Esc. 4 muestra al único Andrés con vestuario distinto (celeste, con morral).
- **S5. El «reloj» son cuatro objetos distintos** entre escenas, y el de la Esc. 10 salta de ≈4:05 a ≈10:10 entre planos: el símbolo central de la serie no tiene continuidad ni visual ni sonora.
- **S6. La tarjeta de las escenas 8 y 9 es un parche:** sans blanca genérica contra la serif dorada del título del episodio. O se diseña como pieza de la identidad o se elimina del montaje de revisión.

**Por escena (no listados en §1–2):**
- **Esc. 2:** el tramo 30–57 s es **fotorrealista** en plena escena de animación 3D: Andrés y Camila son literalmente otras personas durante 27 s. Es, junto con la Esc. 10, el defecto visual más grave del episodio.
- **Esc. 3:** la contradicción interna del P2 bancado es mayor que la salvedad declarada al cerrarla: no es solo el plato — hay intercambio de posiciones en la mesa, cambio de reloj, de peinado de Camila y de edad de Sofía. La salvedad quedó corta.
- **Esc. 4:** fotograma roto a los ±13 s (burbujas de chat flotando sobre negro con un rectángulo cortado en la esquina) con 7,27 s de silencio encima; el 42 % de la escena son pantallas negras/gráficas; artefactos: nube de pensamiento vacía y dos teléfonos en un mismo plano (22 s).
- **Esc. 5:** la luz contradice el guion («mañana del Día 3» rodada de noche) y el cierre corta una cabeza a los 50 s.
- **Esc. 6:** «PIXAR» legible dos veces en el vidrio de la oficina — marca real de terceros dentro del episodio (riesgo de derechos, rol 20) — y un correo en galimatías a los 68 s.
- **Esc. 7:** la máquina de café cambia entre planos; café vertido a través de la tapa de un termo a los 3 s.
- **Esc. 10:** carpeta de Andrés beige→gris y sillón cambiado entre planos (continuidad interna), además del estilo y los subtítulos ya asentados.

**Positivos que la mesa deja constando (para no romperlos al corregir):** el rótulo «Día 2 sin hablarle» está bien puesto y no tapa rostros; el título dorado del episodio es correcto; la cocina es reconocible entre las Escs. 2 y 5; el consultorio es espacialmente estable y su luz cálida de reparación es correcta; la Esc. 2 es la referencia de limpieza de audio y la Esc. 5 la escena más cercana al estándar global.

---

## 4. PLAN DE MEJORA — concreto, ordenado y con costos

Principio de orden deliberado: **no se diseña sonido sobre planos que se van a regenerar** (objeción de Montaje, aceptada), y **no se regenera nada sin agotar la corrección en post** (objeción de Producción ejecutiva, aceptada). El plan corre en cuatro fases; las fases 1 y 2 arrancan en paralelo, la 3 depende de los créditos Flow, la 4 es la re-verificación completa.

### FASE 1 — Corrección en postproducción (sin créditos; escenas que sobreviven como están)
1. **Capa de efectos diseñada** (Ingeniero de sonido + Diseñador de producción), según la tabla de prescripción: sistema de reloj único y limpio (tic-tac tratado, nivel controlado) en las Escs. 1, 2 y 3 y «suave y regular» en la 10; timbre del teléfono de Camila antes de su línea (Esc. 3, P4); notificaciones, tecleo y ambiente de sala para reconstruir el cuerpo sonoro de la Esc. 4 (sin tocar aún su fotograma roto); llaves, puerta y nevera con imán (Esc. 5); carpeta y correo que no llega (Esc. 6); café al fregadero y puerta (Esc. 2); TV bajito y puerta suave (Esc. 1). La Esc. 7 espera su capa hasta la Fase 3 (su plano del teléfono depende de la regeneración).
2. **Limpieza de ruido por escena** con patrón Esc. 2: reemplazo/reducción del piso de la Esc. 7 (−36,8 → objetivo ≤ −60 dBFS sin diálogo), tono de sala de la Esc. 6, siseo Flow de la Esc. 3 y reconstrucción de su cola (fuera el ambiente pulsado nativo a −24 dBFS; entra el tic-tac diseñado a nivel de mezcla). Veto de Identidad Vocal sobre cada voz tras la limpieza.
3. **Realineado de ataques** en las 4 líneas con excepción medida (VO Esc. 3, L13 Esc. 6, L18 Esc. 7, beat 7 Esc. 10).
4. **Sistema único de subtítulos** (Subtitulador): una sola plantilla (la del estándar firmado en la Esc. 2, escalada), re-render en las 8 escenas, cierre del hueco de la Esc. 5 y subtitulado completo de la Esc. 10 si esta sobrevive a la decisión D1.
5. **Retiro de la marca «PIXAR»** (Esc. 6) por desenfoque/delogo localizado, verificado fotograma a fotograma en el tramo afectado — la misma técnica que limpió la marca «Bonn» de la Esc. 3.
6. **Color** (Colorista): corrección de la luz de la Esc. 5 hacia mañana real y atenuación cálida de la Esc. 2 en sus tramos animados (el tramo fotorrealista no se «arregla» en color: se regenera, Fase 3).
7. **Montaje reconstruido** (Editor de montaje): máster a **1920×1080** (las Escs. 3 y 10 se escalan; no se vuelve a bajar lo que nació en 1080p), loudness conformado **por escena** (integrado y, sobre todo, nivel de diálogo equivalente entre escenas; sin saltos >1 LU entre adyacentes), eliminación del hueco de 3,1 s, audio estéreo homogéneo, y tarjeta 8/9 rediseñada con la identidad del título o eliminada.

### FASE 2 — Música (en paralelo; desbloquea la temporada)
8. **Composición del tema principal de la serie** y de la **hoja de musicalización del Ep. 1** (Musicalizador + Director de la serie), doctrina «silencio primero»: motivo breve de apertura y cierre, fondos solo donde el guion respira, ningún relleno. El tema se presenta al autor para su aprobación (D2) **antes** de mezclarlo.
9. Con el tema aprobado: mezcla musical del Ep. 1 según su hoja, en conflicto cero con voces y efectos (la orden del autor tras el tráiler v1, ahora sí trasladada al episodio).

### FASE 3 — Regeneración en Flow (con créditos; en orden de prioridad)
Costo de referencia medido en esta producción: **10 créditos por generación** (Veo 3.1 Lite). Las cuentas se reponen a diario (Colombia 14:24 · GuáricoGo 14:58 · SHEGIÁ 22:57 · Canadá, última en el orden del autor). Estimaciones con 1 generación + 1 regeneración de reserva por plano crítico:
10. **Esc. 10 completa en animación 3D** (si el autor decide D1-A): 8 beats ≈ 8–16 generaciones ≈ **80–160 créditos**. Es el costo mayor y el bloqueo estructural del episodio.
11. **Esc. 2, tramo fotorrealista (30–57 s):** ≈4 generaciones ≈ **40 créditos**, con la plantilla de prompt de animación 3D y las láminas de la escena como ingredientes.
12. **Esc. 4, segmento del fotograma roto (±13 s)** y refuerzo de sus pantallas: ≈2 generaciones ≈ **20 créditos**.
13. **Líneas con boca muerta** (una generación por plano): Esc. 1 (los dos planos de la frase insignia), Esc. 6 (plano de Ricardo a los 3 s), Esc. 7 (plano de Diego a los 25 s): ≈3–6 generaciones ≈ **30–60 créditos**. Donde el guion lo permita sin forzarlo, Montaje podrá cubrir una línea con el plano de reacción del que escucha (técnica clásica, costo cero); la frase insignia de la Esc. 1 no admite cobertura: se regenera.
14. **Esc. 3, retoma del P2** con la referencia limpia del comedor (la lección de la mochila y el plato ya aprendida): 1–2 generaciones ≈ **10–20 créditos**. Sustituye al bancado y retira la salvedad completa, no solo el plato.
**Total estimado Fase 3: ≈180–300 créditos**, repartidos en varios días de reposición y en el orden de cuentas del autor. Ninguna regeneración se lanza sin su plantilla probada y sus puertas de salida (identidad en todos los fotogramas, boca-voz por línea, sin texto en pantalla).

### FASE 4 — Re-verificación y re-entrega
15. Mesa de Calidad completa sobre el episodio reconstruido con la **lista de puertas ampliada** (§5). Solo con las seis puertas clásicas **más** las tres nuevas firmadas, el episodio vuelve al autor — completo, no en parciales.

---

## 5. PUERTAS NUEVAS QUE QUEDAN FIJAS (aprendizaje de esta deliberación)
- **Puerta de sonido diseñado:** ninguna escena se firma sin su hoja de efectos cumplida y medida (prescripción vs. pista, efecto por efecto).
- **Puerta de musicalización:** ninguna escena se firma sin hoja de musicalización — aunque la hoja diga «sin música en esta escena», tiene que decirlo por escrito y por decisión, no por omisión.
- **Puerta de boca-voz fotograma a fotograma:** el lag de envolvente no basta; cada línea se verifica con fotogramas en su arranque y su desarrollo (la boca se mueve cuando la voz suena, y es la boca de quien habla).
- **Puerta de estilo único:** estilo visual, sistema de subtítulos, máster de formato y piso de ruido máximo (≤ −60 dBFS sin diálogo) se verifican como conjunto antes de firmar cualquier escena como «definitiva».

---

## 6. DECISIONES QUE SOLO PUEDE TOMAR EL AUTOR (preguntas cerradas)

**D1 — La Escena 10 es fotorrealista y la serie es animación 3D. ¿Qué hacemos?**
- **A)** Regenerarla completa en animación 3D ahora (≈80–160 créditos Flow, repartidos en días de reposición; el Ep. 1 completo espera a esa regeneración). — *La mesa la recomienda: es la ley de estilo que el propio autor fijó.*
- **B)** Aparcarla: cerrar el Ep. 1 sin la escena del consultorio por ahora y regenerarla más adelante, cuando sobren créditos.
- **C)** Aceptar el fotorrealismo como excepción para el consultorio. — *La mesa la desaconseja expresamente: rompe la identidad de la serie y crea la «tercera cara» de Andrés.*

**D2 — El tema musical de la serie no existe. ¿Quién lo compone?**
- **A)** El equipo lo compone con herramientas de IA musical y se lo presenta para aprobación antes de mezclar.
- **B)** Se produce bajo su sello César Bendito, con su dirección musical.
- **C)** Se pospone la música del Ep. 1 y el episodio sale solo con sonido diseñado (efectos y ambientes), componiendo el tema con calma para la temporada.

**D3 — La Escena 1 dura 43,7 s y su guion pide ≈90 s. Al regenerar sus planos de la frase insignia:**
- **A)** Se deja la duración actual (apertura tensa y breve).
- **B)** Se extiende con pantallas adicionales de los personajes hasta acercarse a la duración del guion (costo extra estimado: ≈20–30 créditos).

**D4 — La línea 12 de la Escena 5 sigue diciendo «Compré el pan» donde el guion dice «Compra el pan»** (bloqueo ya documentado: las cuatro vías de corrección se agotaron y la escena quedó intacta).
- **A)** Acepta la línea tal cual (el subtítulo lleva el texto del guion) y la escena se firma.
- **B)** No la acepta: la escena espera a que proponga otra ruta.

**D5 — El P2 de la Escena 3:** la salvedad declarada al cerrarlo resultó mayor de lo asentado (posiciones intercambiadas, reloj cambiado, peinado y edad cambiados, además del plato).
- **A)** Retoma en Flow con la referencia limpia cuando repongan los créditos (≈10–20 créditos; la mesa la recomienda).
- **B)** Se queda el P2 bancado tal cual, con la salvedad ampliada asentada en el acta.

---

**Firma la deliberación:** el Productor Audiovisual, con el veto de la Mesa de Calidad ejercido sobre el montaje parcial y el plan anterior aprobado por unanimidad de los oficios, con los desacuerdos y sus resoluciones asentados en §1 y §4. La ejecución de las fases 1 y 2 no requiere más autorización que la ya vigente; la Fase 3 se ejecuta dentro de la orden permanente de producción en Flow del autor, en el orden de cuentas fijado por él; las decisiones D1–D5 quedan en manos del autor y condicionan los puntos indicados del plan.

---

**Adenda (2026-12-18, posterior a la firma):** por orden del autor, la identidad musical y sonora que nazca de la Fase 2 (tema, motivos de personaje y efectos diseñados) se guarda y se reutiliza desde el **Banco de Sonido** de la serie — infraestructura y catálogo creados hoy en `serie/banco-de-sonido/CATALOGO.md`; decisión asentada en `serie/decisiones.md` (2026-12-18, «Banco de Sonido»). Las piezas aprobadas no se regeneran: se reutilizan para episodios, shorts, clips y futuras producciones.
