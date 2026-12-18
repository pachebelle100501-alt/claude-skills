# El juez: apagar, mantener, escalar y aprender

Se corre en cada sesión de optimización y en la rutina diaria. Por defecto aplica **solo a la campaña de laboratorio**.

## Métricas

- Ventas: **CPA** y **CPM**. Leads: costo por lead. Otros objetivos: costo por resultado.
- Diagnóstico de apoyo: CTR (gancho débil), CPM alto (fatiga o subasta cara), ROAS contra el ROAS de equilibrio.
- Los umbrales salen de `negocio.md`. Si no están definidos, proponelos y pedí aprobación.

## Reglas por defecto (ajustables)

| Decisión | Condición |
|---|---|
| **Esperar** | Menos de ~24 h de entrega o gasto bajo: no se toca. |
| **Apagar** | Gasto ≥ umbral (≈1–1,5 × CPA objetivo) **sin conversiones**, o CPA > umbral con gasto suficiente. Apagar, nunca borrar. |
| **Mantener** | CPA dentro del objetivo con pocas conversiones: dejar acumulando datos. |
| **Escalar** | ≥2 conversiones con CPA < objetivo (o ROAS ≥ 2 × equilibrio) → pasar a la campaña de escala reutilizando el mismo post (post ID) para conservar la interacción social. |
| **Variar** | Ganador estable o con señales de fatiga (CPM y CPA subiendo) → encargar variaciones ([produccion.md](produccion.md)). |

No juzgues por una venta aislada: mirá el conjunto (CTR, CPM, tendencia).

## Aprender (lo que casi nadie hace)

En cada pasada, agregá a `aprendizajes.md` qué ganchos, títulos, ángulos, formatos y gráficos funcionaron y cuáles no, con el CPA y la hipótesis de por qué. Son aprendizajes, no reglas fijas: la próxima tanda de producción los lee primero. Sin esto, el testeo es azar.

## Reporte (`reportes/AAAA-MM-DD.md`)

Gasto, conversiones, CPA, CPM y ROAS por campaña; qué se apagó, mantuvo, escaló o mandó a variar (con IDs y motivo); qué se subió; aprendizajes del día; decisiones pendientes para el humano.

## Rutina diaria

Orden: 1) juez y aprendizajes → 2) producir la tanda leyendo `aprendizajes.md` → 3) subir en pausa → 4) publicar (automático o tras aprobación) → 5) reporte.

- **Con aprobación humana:** para marcas cuidadosas. Por ejemplo, se aprueba una tanda grande una vez por semana y el juez corre todos los días.
- **Automática:** solo con umbrales escritos y aprobados en `negocio.md`.
- Se programa con una tarea recurrente de Claude Code. Si es local, la computadora tiene que estar encendida. En la nube, el MCP y los tokens tienen que estar disponibles ahí.
