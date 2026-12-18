# Setup y números

## Conexión

1. Proyecto de Claude Code en una carpeta propia (por ejemplo `marketing-machine/`).
2. Conectar el MCP de Meta (conector "Meta Ads"/Facebook): el usuario inicia sesión y elige permisos. Al principio conviene pedir aprobación por acción.
3. Elegir la cuenta publicitaria a usar y anotarla en `negocio.md`.
4. Verificar con una consulta de solo lectura: gasto de los últimos 30 días, ventas, CPA, ROAS y top países.
5. **Subida de videos:** algunas cuentas no permiten subirlos por el MCP. Alternativa: usuario del sistema en Business Settings → generar token con `ads_read` y `ads_management` (60 días). El token lo guarda el usuario localmente. La Graph API es para desarrollo: no hace falta para operar.
6. Para medir: píxel y API de conversiones instalados en la web. Si faltan, proponé instalarlos antes de optimizar por compras.

## Contexto del negocio (`negocio.md`)

Oferta y promesa, precio, modelo (venta única o suscripción), público, ángulos que ya funcionaron, URL de destino, países, moneda, objetivo (ventas, leads, mensajes, agendas).

## Números

- **Tasa de conversión (CR):** compras / visitas. Se mantiene bastante estable, así que más tráfico con el mismo CR = más ventas de forma predecible.
- **LTV:** lo que deja un cliente en toda su vida (en suscripciones: ticket × meses promedio).
- **CPA máximo teórico = LTV − costo variable por unidad.** Los costos fijos no entran. Arriba de eso se pierde plata.
- **CPA objetivo:** bastante por debajo del máximo, para dejar margen.
- **Golden ratio = LTV / CPA.** Cuanto más alto, mejor (ejemplo de la fuente: 370 / 100 = 3,7).
- **ROAS de equilibrio = 1 / margen.** Por ejemplo, con 40 % de margen el ROAS de equilibrio es 2,5.
- **Presupuesto → ventas esperadas:** presupuesto / CPA.

Guardá estos valores en `negocio.md`: el juez los usa como umbrales.

## Primer reporte

Con historial: gasto, ventas, CPA y ROAS por campaña y país, dónde se va la plata y oportunidades. Sin historial: un plan de arranque con la estructura de [estructura.md](estructura.md).
