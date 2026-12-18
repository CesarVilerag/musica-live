# Panel de Agentes — escena «AGENTES» de OBS

Página viva del equipo MUSE LIVE CONTROL. OBS la muestra como fuente de
navegador (`PANEL AGENTES`, 1280×720) en la escena **AGENTES** de la
colección «promocion».

- **URL pública:** https://cesarvilerag.github.io/musica-live/agentes/panel.html
- **`panel.html`** — la página. No tiene dependencias externas: lee
  `agentes.json` (archivo hermano) cada 4 segundos y se repinta sola.
  Si el JSON no carga, muestra los datos de respaldo internos.
- **`agentes.json`** — los datos. **Esto es lo único que hay que escribir**
  para actualizar el panel: el puente de agentes (o cualquier proceso)
  reescribe este archivo en el repo, GitHub Pages lo sirve y el panel
  se actualiza solo en ≤ ~1 min (propagación de Pages) + 4 s de refresco.

## Formato de `agentes.json`

```json
{
  "titulo": "EQUIPO EN VIVO",
  "actualizado": "2026-12-18T01:46:00-05:00",
  "agentes": [
    {
      "id": "moose",
      "nombre": "Moose",
      "rol": "Director",
      "iniciales": "M",
      "estado": "En escena",
      "piensa": "En qué está trabajando ahora (1 línea).",
      "sugiere": "Su propuesta del momento (1 línea).",
      "dice": "Su último mensaje (1 línea, se muestra entre comillas)."
    }
  ]
}
```

Reglas prácticas:

- La muestra trae **4 agentes**; el panel pinta los primeros 4 de la lista.
  Para la versión completa (17 agentes) habrá que paginar o rotar tarjetas.
- Textos cortos: cada línea se lee de un vistazo a 1280×720
  (máx. recomendado ≈ 110 caracteres por línea).
- `actualizado` en ISO 8601 con zona; el panel lo muestra como hora.
- El chip «MUESTRA» del encabezado se quita en `panel.html` cuando el
  panel pase a producción con datos reales del puente.
