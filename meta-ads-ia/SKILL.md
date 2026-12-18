---
name: meta-ads-ia
description: Planifica, crea y gestiona campañas de Meta Ads (Facebook/Instagram) con Claude conectado a la cuenta por el MCP de Meta - economía del cliente (CPA máximo, LTV), estrategia creativa para el algoritmo Andrómeda (buyer personas, dolores, ángulos), estructura de laboratorio/escala/remarketing, producción modular de creativos, reglas de apagado y escalado con registro de aprendizajes y rutina diaria. Usar cuando el usuario quiere lanzar, subir, analizar u optimizar anuncios de Meta o armar su estrategia creativa. No usar para Google Ads ni para anuncios orgánicos.
---

# Meta Ads con IA

Método reconstruido de tres videos de anunciantes que operan Meta Ads desde Claude. Idea central: **el creativo es la segmentación**. Meta muestra cada anuncio a quien reacciona, así que se gana con volumen y variedad de creativos, buenas reglas para matarlos o escalarlos, y aprendizaje acumulado.

## Elegí la tarea

| Pedido | Referencia |
|---|---|
| Conectar la cuenta, darle contexto del negocio, calcular CPA máximo | [setup-y-numeros.md](references/setup-y-numeros.md) |
| Estrategia creativa: personas, dolores, ángulos, mapa de producción | [estrategia-creativa.md](references/estrategia-creativa.md) |
| Crear campañas, conjuntos y anuncios; subir creativos | [estructura.md](references/estructura.md) |
| Producir creativos: videos modulares, gráficos, reciclar material, copys | [produccion.md](references/produccion.md) |
| Analizar resultados, apagar, escalar, reporte, rutina diaria | [juez.md](references/juez.md) |

Si falta información del negocio (oferta, precio, LTV, costo variable, URL, píxel, cuenta publicitaria), pedila antes de crear nada.

## Reglas de seguridad (siempre)

1. **Plan antes de actuar.** Antes de cada cambio en la cuenta, mostrá qué vas a hacer: cuenta, campaña, nombres, presupuesto, estado.
2. **Todo se crea en pausa.** Publicar o subir presupuesto solo con confirmación explícita del usuario o una regla que él aprobó.
3. **Nunca borrar campañas, conjuntos ni anuncios.** Apagalos: se conserva el historial y el aprendizaje. Borrar solo si el usuario lo pide expresamente, nombrando el ID, y es algo vacío o creado por error.
4. **No inventar configuración.** Píxel, evento, página de Facebook/Instagram, URL y país: usá lo que diga el usuario o copiá la configuración de un conjunto activo existente y decilo.
5. **Verificá después de escribir.** Releé lo creado (IDs, estado, presupuesto) y reportalo. Si Meta rechaza algo, explicá el motivo, corregilo y anotalo para no repetirlo.
6. **Plata real.** Presupuestos en la moneda de la cuenta. Ante la duda sobre un monto, preguntá.
7. **Secretos.** Si hace falta un token, que el usuario lo pegue en un archivo o variable de entorno local, nunca en el chat ni en archivos versionados. Recomendá rotarlo.

## Memoria del proyecto

Mantené en la carpeta de trabajo: `negocio.md` (oferta, números, reglas), `aprendizajes.md` (qué funcionó y por qué) y `reportes/AAAA-MM-DD.md`. Leelos al empezar cada sesión.
