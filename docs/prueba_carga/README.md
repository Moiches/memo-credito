# Evidencia de la prueba de carga

Registro crudo de las corridas del 2026-11-25 en dev (`us-east-1`), las que resume [`docs/escalamiento.md`](../escalamiento.md). Se exportó de AWS el 2026-12-25, porque `scripts/carga.py` solo imprime el resumen en pantalla y Step Functions borra el historial a los 90 días.

| Archivo | Contenido |
|---|---|
| [`ejecuciones.csv`](ejecuciones.csv) | Una fila por expediente, 308 en 4 corridas: inicio, momento en que el borrador quedó listo, rechazos de Lambda, error y cierre |
| [`lambda_cada_5_min.csv`](lambda_cada_5_min.csv) | Concurrencia, rechazos, invocaciones y segundos de cómputo de Lambda en toda la cuenta |
| [`memo_con_modelo_real.json`](memo_con_modelo_real.json) | SOL-0006 con Bedrock: llamadas, tokens, costo y reglas del verificador que no pasó |

## Resultado

| Corrida | Expedientes | Borrador listo | Error | p50 | p95 | Máximo | Rechazos de Lambda |
|---|---|---|---|---|---|---|---|
| E1 humo | 8 | 8 | 0 | 8.1 s | 10.9 s | 13.2 s | 23 |
| E2 ráfaga, 1.ª corrida | 100 | 85 | 15 | 25.9 s | 35.1 s | 49.4 s | 473 |
| E2 ráfaga, 2.ª corrida | 100 | 87 | 13 | 26.1 s | 40.7 s | 62.1 s | 365 |
| E2 ráfaga, 3.ª corrida | 100 | 100 | 0 | 24.7 s | 36.5 s | 41.7 s | 304 |

Los tiempos van desde que arrancó la primera ejecución de la corrida hasta que cada borrador quedó listo para revisión. Solo cuentan los que llegaron.

## Cómo leerla

- **En la consola de Step Functions todas aparecen como «Failed».** Nadie revisó esos memos sintéticos y la espera vence a las 2 horas (`RevisionVencida`). Los errores de la prueba son los 28 que cierran con `ProcesamientoFallido`.
- **Los 28 errores tienen la misma causa:** `Lambda.TooManyRequestsException` en `EsperarRevision`, la única tarea que no lo reintentaba. En la 3.ª corrida, ya con el reintento, hubo 304 rechazos y ninguno terminó en error.
- **Los tiempos son unos 5 segundos menores que los de `escalamiento.md`**, porque el script empieza a contar cuando sube los archivos. En las dos primeras corridas el p95 de ese documento es bastante mayor (86.7 y 75.5 s): el script midió a los que fallaron con la hora en que los consultó.
- **La ráfaga usó el LLM simulado.** Prueba la orquestación, no a Bedrock. Con el modelo real solo hay un memo.
- **SOL-0006 costó USD 0.0458 porque necesitó dos llamadas.** El primer borrador citó el código de la alerta, S01, y el verificador tomó el 01 como una cifra sin respaldo. La regla se ajustó después (`docs/registro_proceso.md`).

## Cómo se obtuvo

Solo con lecturas: `ListExecutions` y `GetExecutionHistory` de la máquina `memo-credito-dev-flujo` para los folios `LT-*`, `GetMetricData` de `AWS/Lambda` con periodo de 5 minutos y la parte `03_redaccion.json` de la auditoría. Los archivos no incluyen contenido de los expedientes, ARN ni el número de cuenta.
