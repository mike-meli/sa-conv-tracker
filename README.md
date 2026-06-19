# SA Conv Tracker — Catálogo BU

Herramienta de revisión colaborativa para el seguimiento semanal de conversaciones del **Seller Assistant** en la BU Catálogo de MercadoLibre.

## ¿Para qué sirve?

Cada semana el [Reporte SA](https://grid.adminml.com/d/01KSN73K036748M6RNP4B8DDCF/view) genera un análisis de calidad de las conversaciones del SA por BU, identificando insights (patrones de falla) y capacidades que el vendedor demanda. Este tracker permite que el equipo de Catálogo **distribuya y haga seguimiento de la revisión** de esas conversaciones de forma colaborativa y en tiempo real.

## Funcionalidades

- **Semanas automáticas** — los tabs de semana se calculan a partir de la fecha actual, sin intervención manual
- **Asignación de conversaciones** — cada revisor toma las convs que va a analizar con un clic
- **Estados de revisión** — Libre / En revisión / Revisada / Discusión
- **Tags SA** — etiquetar cada conv: `correct`, `bug`, `bug-routing`, `improvement`, `improvement contenido`, `bug-eval-attribution`
- **Sincronización en tiempo real** — el estado se persiste en Grid y se actualiza cada 8 segundos para todos los usuarios con el link abierto
- **Links a Maxwell** — cada Conv ID es un link directo al visor de conversaciones interno
- **Capacidades** — sección para gestionar las capacidades que pide el vendedor por semana

## Arquitectura

```
sa-conv-tracker.html          ← archivo único, sin dependencias externas
      │
      ├── UI (HTML + CSS inline + Tailwind via Grid CDN)
      ├── Estado colaborativo (window.GRID.state — backend Grid)
      └── Seed de convs (hardcodeado por semana en constante SEED)
```

El tracker vive como documento HTML en **Grid** (`01KVG26GJPAXC8QZZ18CN90Q33`). El estado colaborativo (asignaciones, estados, tags) se persiste en el backend de Grid y es compartido entre todos los usuarios que abran el link.

## Cómo agregar una nueva semana

1. Esperar a que salga el reporte SA de la semana nueva
2. Extraer los Conv IDs por insight del reporte
3. Agregar un bloque en la constante `SEED` del HTML:

```js
'WK-XX': {
  convs: [
    { id: 'xxxxxxxx', insight: 1 },
    // ...
  ],
  caps: [],
},
```

4. Agregar los UUIDs completos en el mapa `CONV_UUID` (necesarios para los links a Maxwell)
5. Subir a Grid con el script de deploy

## Deploy a Grid

```bash
curl -s -X POST "https://grid.melioffice.com/api/v1/engine/run" \
  -F 'config={"skill_version":"3.6.3","doc_id":"01KVG26GJPAXC8QZZ18CN90Q33","file_new_version":true}' \
  -F "file=@sa-conv-tracker.html"
```

## Referencias

| Recurso | Link |
|---|---|
| Tracker en Grid | https://grid.adminml.com/d/01KVG26GJPAXC8QZZ18CN90Q33/view |
| Reporte SA (fuente) | https://grid.adminml.com/d/01KSN73K036748M6RNP4B8DDCF/view |
| Maxwell (visor convs) | https://maxwell.adminml.com/flavors/seller-assistant/conversations |
