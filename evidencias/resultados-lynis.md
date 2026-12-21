# Resultados históricos de Lynis (11/12/2026)

Resumen del registro de auditoría del laboratorio Debian 13. El [informe HTML saneado](informe-lynis-2026-12-11.html) recoge las decisiones documentadas entonces. Se conserva el dato cuantitativo de la auditoría a partir del informe histórico; los registros brutos de Lynis y las capturas de consola quedan fuera de esta publicación.

## Métricas

| Métrica histórica | Valor |
|---|---:|
| Índice observado en revisiones sucesivas | 65 → 68 → 79 |
| Índice en la sesión del 11/12 (antes y después) | 79 → 79 |
| Sugerencias (antes → después) | 34 → 31 |
| Reducción | 3 sugerencias |
| Pruebas registradas | 272 |
| Avisos registrados | 0 |

El valor 0 corresponde al contador de avisos de aquella ejecución y el índice sirve como referencia de priorización; ambos requieren interpretación dentro del alcance de la auditoría.

## Acciones documentadas

| Código | Actuación | Estado |
|---|---|---|
| PKGS-7346 | Purgar paquete residual del kernel antiguo | Resuelta según registro |
| ACCT-9622 | Activar contabilidad con acct | Resuelta según registro |
| ACCT-9626 | Instalar y habilitar sysstat | Resuelta según registro |
| CRYP-7902 | Revisar certificado de ejemplo de una dependencia | Revisada en aquel contexto |
| LOGG-2190 | Evaluar ficheros temporales borrados aún en uso | Revisada en aquel contexto |
| BANN-7126 / BANN-7130 | Configurar aviso de acceso | Aplicada; pendiente otra pasada de Lynis |

El informe contiene además sugerencias aplazadas, candidatas y descartadas por impacto operativo. Se conservan como decisiones históricas de un laboratorio.

## Límites y seguimiento

Falta ejecutar una nueva auditoría en el servidor, verificar la configuración DNS y probar la restauración de copias. La documentación de esta preparación se ha revisado sin conectarse al servidor ni reproducir las operaciones. El objetivo es mostrar un procedimiento de diagnóstico y mejora con resultados registrados y pendientes identificados.