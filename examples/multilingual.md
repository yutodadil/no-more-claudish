# Examples across languages

Examples are illustrative, not replacement rules. Keep the source language unless translation is requested.

| Language | Before | After | When to keep the detail |
| --- | --- | --- | --- |
| English | The gateway enforces 64 connections, a 1 MB body limit, and a 10-second read deadline. Configure HTTPS before exposing it. | Configure HTTPS before exposing the gateway. See “Request limits” in the operator guide. | In a capacity guide or a timeout runbook, retain the relevant exact limits. The rewrite assumes the operator guide already gives them. |
| Español | Se procedió a efectuar una verificación general. | Las pruebas unitarias pasaron en CI. No se probó en un dispositivo Android. | Si no consta qué pruebas se ejecutaron, no atribuyas resultados a CI ni al dispositivo. |
| Español | Esta herramienta no se limita a un solo modelo. | Omitir si no afecta a la instalación ni al uso. | Si la compatibilidad determina qué instalar, indica qué modelos admite y las diferencias pertinentes. |

## State the uncertainty that matters

- **English:** “The error rate rose, so we paused the rollout. We don't know the cause yet; we'll check the logs before restarting.” Keep the uncertainty because it explains what happens next.
- **Español:** «Las pruebas unitarias pasaron. Antes de publicar, falta probarlo en un dispositivo Android». No añadas una advertencia genérica sobre todos los escenarios posibles; indica qué falta comprobar para decidir si se publica.

See also [Japanese examples](ja.md).
