# BANCO DE SONIDO — Catálogo vivo · TRATAMIENTO DE SILENCIO — La Serie

**Decisión del autor (2026-12-18):** la identidad musical y sonora de la serie se crea **una sola vez**, se **guarda aquí** y se **reutiliza** para editar episodios, shorts, clips y cualquier producción futura. Este catálogo es el índice vivo de la biblioteca: toda pieza que entra se registra con su uso, sus versiones y su estado.

**Ruta raíz:** `serie/banco-de-sonido/`

---

## 1. Estándar de archivos y nombres

### Formatos
- **Máster:** WAV 48 kHz (estéreo salvo indicación contraria) — es la copia de la que derivan todas las versiones.
- **Copia de trabajo / entrega:** MP3 (320 kbps) con el mismo nombre base y extensión `.mp3`, junto al máster o en la carpeta de la versión.
- Ninguna pieza se considera «en biblioteca» si solo existe el MP3: el máster WAV es obligatorio.

### Convención de nombres
Patrón: `<pieza>_<versión>[_vN].<ext>` — todo en minúsculas, sin espacios ni acentos, guion bajo como separador.

| Tipo | Patrón | Ejemplos |
|---|---|---|
| Tema principal | `tema-principal_<versión>` | `tema-principal_master.wav` · `tema-principal_completa.wav` · `tema-principal_loop.wav` · `tema-principal_cortina3s.wav` · `tema-principal_apertura.wav` · `tema-principal_cierre.wav` |
| Stems del tema | `tema-principal_stem-<instrumento>` | `tema-principal_stem-piano.wav` · `tema-principal_stem-cuerdas.wav` |
| Motivo de personaje | `motivo-<slug>_<versión>` | `motivo-andres_master.wav` · `motivo-andres_cortina3s.wav` · `motivo-dra-fuentes_loop.wav` · `motivo-rosa_completa.wav` |
| Efecto diseñado | `fx-<nombre>_<versión>` | `fx-reloj-tratado_loop.wav` · `fx-timbre-camila.wav` · `fx-stinger-castigo.wav` · `fx-stinger-reparacion.wav` |
| Cortina / transición | `cortina-<nombre>` / `transicion-<nombre>` | `cortina-apertura.wav` · `transicion-frio-calido.wav` |
| Corte para shorts/clips | `<pieza>_corte-<15s\|30s\|60s>[_vertical]` | `tema-principal_corte-30s.wav` · `motivo-sofia_corte-15s_vertical.wav` |

- `<slug>` de personaje = el de su carpeta en `motivos-personajes/` (andres, camila, sofia, carmen, elena, ricardo, paula, diego, marcos, samuel, miriam, laura, dra-fuentes, cesar, rosa).
- Si una pieza se rehace, sube la versión (`_v2`, `_v3`…); la anterior **no se borra**: pasa a estado «sustituida» en este catálogo.

### Versiones estándar por pieza musical
Toda pieza musical aprobada debe existir, como mínimo, en: **completa** (versión íntegra), **loop** (fragmento en bucle limpio para fondos largos), **cortina 3 s** (golpe breve de entrada/salida) y, cuando aplique, **corte 15/30/60 s** en `versiones-shorts-clips/`. El tema principal además: **apertura** y **cierre** de episodio.

---

## 2. Reglas de reutilización (obligatorias)

1. **Lo aprobado se reutiliza, no se regenera.** Toda pieza en estado **aprobada por el autor** se toma de esta biblioteca tal cual. Está prohibido regenerar o recomponer una pieza aprobada salvo orden expresa del autor.
2. **Fuente única.** Ningún episodio, short o clip toma música o efectos de fuera del banco de sonido (ni de la generación del momento, ni de bancos externos) sin registrar aquí la pieza y su origen.
3. **Shorts y clips** toman sus cortes de `versiones-shorts-clips/`; si el corte no existe, se deriva del máster de la biblioteca y se guarda aquí antes de usarlo.
4. **Doctrina de la serie: silencio primero.** La música y los efectos sirven al silencio que castiga y al silencio que protege; ninguna pieza aprobada puede tapar diálogo ni rellenar por rellenar. (Acta de deliberación del Ep. 1, 2026-12-18.)
5. **Estados:** `pendiente de composición` → `borrador` → `presentada al autor` → `aprobada por el autor` (o `rechazada` / `sustituida`). Solo lo **aprobado** es reutilizable como definitivo; lo demás es material de trabajo.
6. Toda pieza nueva o modificada se asienta en este catálogo **el mismo día** que entra a la biblioteca (nombre, uso, duración, tonalidad/tempo si aplica, versiones, origen y estado).

---

## 3. Índice de la biblioteca

### 3.1 Tema principal — `tema-principal/`
| Pieza | Uso previsto | Duración | Tonalidad / Tempo | Versiones | Origen | Fecha | Estado |
|---|---|---|---|---|---|---|---|
| Tema principal de la serie | Identidad musical de la serie: apertura y cierre de cada episodio, tráileres y piezas madre | 2:02,5 | — | máster WAV 48 kHz + MP3 de trabajo · **apertura** 15,0 s · **cierre** 20,0 s · **cortina 3 s** 3,0 s (declaración del motivo en el cierre, 109,25–112,25 s del máster) · **loop** 30,0 s (tramo central 28–58 s, crossfade de 500 ms) — en `tema-principal/versiones/`, cada una con su MP3 192k · **cortes 15/30/60 s** en `versiones-shorts-clips/` | Flow Music / Lyria 4 (cuenta SHEGIÁ); derivaciones locales con ffmpeg | 2026-12-18 | **APROBADA por el autor (2026-12-18)** |

### 3.2 Motivos de personaje — `motivos-personajes/<slug>/`
Un motivo breve y reconocible por personaje; entra en sus escenas y en sus clips de presentación.
| Personaje | Carpeta | Uso previsto | Duración | Tonalidad / Tempo | Versiones | Origen | Fecha | Estado |
|---|---|---|---|---|---|---|---|---|
| Andrés | `andres/` | Motivo del que ruega | 32,7 s | — | máster WAV 48 kHz (`motivo-andres_master.wav`) + MP3 de trabajo · loop y cortina 3 s pendientes de derivar tras aprobación | Flow Music / Lyria 4 (cuenta SHEGIÁ; referencia: tema principal como ingrediente de sonido de la biblioteca de Flow Music) | 2026-12-18 | borrador v1 — pendiente de aprobación del autor |
| Camila | `camila/` | Motivo del silencio selectivo (en Flow Music la pieza se titula «Silencio Selectivo») | 37,8 s | — | máster WAV 48 kHz (`motivo-camila_master.wav`) + MP3 de trabajo · loop y cortina 3 s pendientes de derivar tras aprobación | Flow Music / Lyria 4 (cuenta SHEGIÁ; referencia: tema principal como ingrediente de sonido de la biblioteca de Flow Music) | 2026-12-18 | borrador v1 — pendiente de aprobación del autor |
| Sofía | `sofia/` | Motivo de la que copia el patrón | 37,2 s | — | máster WAV 48 kHz (`motivo-sofia_master.wav`) + MP3 de trabajo · loop y cortina 3 s pendientes de derivar tras aprobación | Flow Music / Lyria 4 (cuenta SHEGIÁ; referencia: tema principal como ingrediente de sonido de la biblioteca de Flow Music) | 2026-12-18 | borrador v1 — pendiente de aprobación del autor |
| Carmen | `carmen/` | Motivo de la raíz | 38,2 s | — | máster WAV 48 kHz (`motivo-carmen_master.wav`) + MP3 de trabajo · loop y cortina 3 s pendientes de derivar tras aprobación | Flow Music / Lyria 4 (cuenta SHEGIÁ; referencia: tema principal como ingrediente de sonido de la biblioteca de Flow Music) | 2026-12-18 | borrador v1 — pendiente de aprobación del autor |
| Elena | `elena/` | Motivo de Elena | — | — | completa · loop · cortina 3 s | Flow Music / Lyria 4 | — | pendiente de composición |
| Ricardo | `ricardo/` | Motivo de la dilación (su reloj sin agujas) | — | — | completa · loop · cortina 3 s | Flow Music / Lyria 4 | — | pendiente de composición |
| Paula | `paula/` | Motivo de la que lo anota todo | — | — | completa · loop · cortina 3 s | Flow Music / Lyria 4 | — | pendiente de composición |
| Diego | `diego/` | Motivo de Diego | — | — | completa · loop · cortina 3 s | Flow Music / Lyria 4 | — | pendiente de composición |
| Marcos | `marcos/` | Motivo de Marcos | — | — | completa · loop · cortina 3 s | Flow Music / Lyria 4 | — | pendiente de composición |
| Pastor Samuel | `samuel/` | Motivo del pastor | — | — | completa · loop · cortina 3 s | Flow Music / Lyria 4 | — | pendiente de composición |
| Miriam | `miriam/` | Motivo de Miriam | — | — | completa · loop · cortina 3 s | Flow Music / Lyria 4 | — | pendiente de composición |
| Laura | `laura/` | Motivo del patrón invertido | — | — | completa · loop · cortina 3 s | Flow Music / Lyria 4 | — | pendiente de composición |
| Dra. Isabel Fuentes | `dra-fuentes/` | Motivo de la terapeuta (consultas «El Espejo») | — | — | completa · loop · cortina 3 s | Flow Music / Lyria 4 | — | pendiente de composición |
| César (autor-personaje) | `cesar/` | Motivo del presentador/narrador y de sus cierres a cámara | — | — | completa · loop · cortina 3 s | Flow Music / Lyria 4 | — | pendiente de composición |
| Rosa (maestra) | `rosa/` | Motivo de la maestra (función narrativa propuesta, pendiente de aprobación expresa del autor) | — | — | completa · loop · cortina 3 s | Flow Music / Lyria 4 | — | pendiente de composición |

### 3.3 Efectos diseñados — `efectos-disenados/`
| Pieza | Carpeta | Uso previsto | Duración | Versiones | Origen | Fecha | Estado |
|---|---|---|---|---|---|---|---|
| Reloj tratado (tic-tac único de la serie) | `reloj/` | Reloj de pared de las escenas de silencio; nivel de referencia −38/−40 dBFS en mezcla | — | loop · golpe único | Diseño local sobre nativo | — | pendiente de diseño |
| Timbres y teléfonos argumentales | `telefonos-y-timbres/` | Timbre de Camila (Esc. 3), teléfono de Diego (hilo H5) y demás timbres de la serie | — | por aparato | Diseño local / nativo Veo tratado | — | pendiente de diseño |
| Ambientes de lugar | `ambientes-de-lugar/` | Tono de cuarto y ambiente nativo recuperado por escenario (casa, consultorio, oficina, escuela) a −45/−55 dBFS | — | loop por escenario | Diseño local sobre nativo | — | pendiente de diseño |
| Stinger del silencio que castiga | `stingers/` | Golpe sonoro breve del silencio-castigo (luz fría) | — | golpe único · variante suave | Flow Music / Lyria 4 o diseño local | — | pendiente de composición |
| Stinger de reparación | `stingers/` | Golpe sonoro breve de la reparación (luz cálida) | — | golpe único · variante suave | Flow Music / Lyria 4 o diseño local | — | pendiente de composición |
| Transiciones sonoras | `transiciones/` | Pasos entre escenas y entre temperaturas (frío↔cálido) | — | por transición | Diseño local | — | pendiente de diseño |

### 3.4 Cortinas y transiciones — `cortinas-y-transiciones/`
| Pieza | Uso previsto | Duración | Versiones | Origen | Fecha | Estado |
|---|---|---|---|---|---|---|
| Cortinas de apertura/cierre y entre escenas | Derivadas del tema principal (2–3 s, a −28/−30 dB bajo diálogo cuando convivan) | 2–3 s | por uso | Derivadas del tema principal | 2026-12-18 | **cortina 3 s del tema principal: APROBADA por el autor (2026-12-18)** (`tema-principal/versiones/tema-principal_cortina3s.wav`); cortinas por uso, pendientes |

### 3.5 Versiones para shorts y clips — `versiones-shorts-clips/`
| Pieza | Uso previsto | Duración | Formato | Origen | Fecha | Estado |
|---|---|---|---|---|---|---|
| Cortes del tema y de los motivos | Cortes de 15/30/60 s y variantes verticales derivados de los másters aprobados, listos para shorts, clips y redes | 15/30/60 s | horizontal y vertical | Derivados de la biblioteca | 2026-12-18 | **tema principal: cortes listos** — `tema-principal_corte-15s.wav` (80–95 s del máster, meseta del clímax) · `tema-principal_corte-30s.wav` (68–98 s) · `tema-principal_corte-60s.wav` (55–115 s, crecimiento→clímax→resolución), cada uno con MP3 192k; cortes de los motivos, pendientes de sus piezas madre |

---

## 4. Registro de cambios del catálogo
- **2026-12-18** — Se crea la biblioteca y este catálogo por orden del autor. Estructura completa; todas las piezas en estado «pendiente de composición/diseño». La composición del tema y los motivos arranca cuando se confirme el acceso a Flow Music / Lyria 4; el tema se presenta al autor para aprobación **antes** de mezclarse en cualquier episodio (Fase 2 del plan de mejora del Ep. 1).
- **2026-12-18** — **Tema principal v1 APROBADO por el autor.** Derivaciones locales hechas y verificadas el mismo día (WAV 48 kHz estéreo + MP3 192k de cada una): apertura 15,0 s (0–15 s del máster) · cierre 20,0 s (102,52–122,52 s) · cortina 3 s (109,25–112,25 s, declaración del motivo con ataque y caída limpios) · loop 30,0 s (tramo central 28–58 s con crossfade de 500 ms fin→inicio; salto máximo en la costura 0,0024, sin clic) · cortes para shorts/clips de 15/30/60 s desde el crecimiento y la resolución. RMS de todas las versiones entre −12,9 y −31,9 dBFS (ninguna es silencio digital; la apertura incluye la cabeza casi en silencio del propio tema, con RMS activo −29,3 dBFS). De este tema se derivan las cortinas y los motivos de personaje (en composición vía Flow Music / Lyria 4).
- **2026-12-18** — **Cortina de 3 s del tema principal APROBADA por el autor** (la escuchó y respondió «Sí», ~10:32 EST): `tema-principal/versiones/tema-principal_cortina3s.wav` queda como firma sonora aprobada de la serie.
- **2026-12-18** — **Primera tanda de motivos de personaje compuesta y archivada** (Flow Music / Lyria 4, cuenta SHEGIÁ, 5 créditos por pieza; saldo de la cuenta: 505): Andrés 32,7 s · Camila 37,8 s (pieza titulada «Silencio Selectivo» en Flow Music) · Sofía 37,2 s · Carmen 38,2 s — cada uno en máster WAV 48 kHz + MP3 de trabajo, con el tema principal como referencia (ingrediente de sonido de la biblioteca de Flow Music; la subida directa de archivo no abrió selector en el navegador). Los cuatro quedan en estado «borrador v1 — pendiente de aprobación del autor».
