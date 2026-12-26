# 4Dex.CoinMarketCap

Agente de investigación diaria de meme coins recientes ubicado en CoinMarketCap DEX. El objetivo es priorizar candidatos para revisión humana mediante datos on-chain, señales de seguridad y evidencia de comunidad, con atención especial a proyectos de origen chino debidamente documentado.

## Arquitectura prevista

1. Un **Schedule** inicia el análisis cada día a las 09:00 (`Europe/Madrid`).
2. Un **Workflow** consulta la API oficial de CoinMarketCap DEX y aplica filtros deterministas de antigüedad, liquidez, concentración y seguridad.
3. Un **Agent** investiga la comunidad y el origen público del proyecto con herramientas de solo lectura.
4. El resultado se publica como informe en Mistral Studio.

El sistema no conectará wallets ni ejecutará compras o ventas. Las señales de seguridad y comunidad pueden ser incompletas o manipuladas: una priorización no garantiza ninguna revalorización y una meme coin puede perder todo su valor.

## Conceptos básicos

- **PR (pull request)**: propuesta de cambios que se revisa antes de incorporarlos a la rama principal.
- **Workflow**: proceso durable que ejecuta pasos y reintentos de forma controlada.
- **Agent**: componente de IA que investiga y decide los siguientes pasos dentro de herramientas y permisos definidos.
- **Schedule**: programación que inicia el Workflow periódicamente.
- **Despliegue gestionado**: Mistral ejecuta los workers; requiere activar pago por uso en el plan actual.
- **Despliegue autoalojado**: los workers se ejecutan en infraestructura propia, como una VM o Kubernetes.

## Estado

Repositorio inicializado. La implementación se realizará en una rama `vibe/...` y se revisará mediante una PR antes de incorporarla a `main`.
