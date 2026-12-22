# Decisión pendiente — Documentos KYC reales en el demo de RemesasVzla

Hoja de decisión de 1 página · Preparada el 2026-10-17
Procedimiento completo: `~/workspace/portafolio-360-audit/cierre-definitiva/carriles/PROCEDIMIENTO-PURGA-KYC-REMESAS.md` (preparado, **no ejecutado; ningún dato ha sido leído, tocado ni exportado**).

## El hecho (verificado por auditoría, 2026-10-17)

La base D1 del demo público de RemesasVzla guarda, en texto plano y sin cifrado, imágenes de documentos de identidad y selfies (`doc_front`, `doc_back`, `selfie` de la tabla `kyc_cases`) que la auditoría determinó que son **reales**. La UI del demo solo envía marcadores simulados, pero el endpoint acepta cualquier contenido — por eso pudieron entrar documentos reales. No hay finalidad operativa ni legal para conservarlos: el demo no mueve dinero real (dictamen NO-GO para dinero real sigue firme) y no existe obligación de retención vigente.

## Las opciones (del procedimiento, §3)

- **A — Purga total:** borrar todos los casos KYC y reiniciar `users.kyc_status` a `pendiente`. Corte limpio; máxima irreversibilidad; rompe la trazabilidad de auditoría.
- **B — Redacción (RECOMENDADA en el procedimiento):** poner a NULL solo las imágenes (`doc_front`, `doc_back`, `selfie`) y conservar la fila con metadatos. Elimina ya el material explotable (imágenes de identidad y selfie) sin romper el demo ni la trazabilidad. Los datos identificativos en texto (número de documento, fecha de nacimiento, dirección, teléfono) quedarían, inventariados, para una purga posterior si lo decides.
- **C — Cifrar y migrar a R2:** arquitectura correcta solo si algún día se opera con dinero real; hoy conservaría datos sin finalidad y exige una fase propia. No recomendada para este momento.

## Salvaguardas ya definidas en el procedimiento (§4)

1. Antes de tocar nada: **conteos agregados sin contenido** (cuántos casos, cuántos campos no nulos, tamaño total) — jamás se leen los documentos.
2. Respaldo completo **cifrado y fuera de la D1 operativa**, con fecha de destrucción definida en el acta (para no reintroducir el riesgo).
3. Ejecución registrada en `audit_events` con opción, actor y conteos.
4. Verificación posterior por agregados (conteos a 0) + smoke del demo.

## Lo que falta para ejecutar

1. **Tu decisión expresa: A, B o «esperar».** (La Orden Maestra Definitiva §6 reserva los datos personales sensibles a tu decisión; la purga no está ordenada.)
2. Credencial Cloudflare válida por la vía segura el día de la ejecución (hoy está BLOCKED-CREDENCIAL, igual que en los despliegues: token transitorio creado desde tu panel).

Con tu «B» (o «A»), el procedimiento se ejecuta tal cual está escrito y se cierra con acta de ejecución.
