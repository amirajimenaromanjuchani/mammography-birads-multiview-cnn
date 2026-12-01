# Protocolo experimental congelado

El protocolo se congela antes del primer entrenamiento: `protocolo.json` guarda los hiperparámetros fijos, la rejilla, la regla de elección, la lista de modelos y el pipeline, junto con su huella SHA-256. Cada ronda guarda la huella de su experimento y se revalida al reanudar y al predecir la prueba, de modo que no se mezclan ejecuciones con protocolos distintos.

**SHA-256 del protocolo de la corrida publicada:** `3e56583aa6048c5c9a9894fa98039ad34a0bc3242b33055213fd7fe1ca27159a`

> Si vuelves a entrenar, actualiza esta huella con la de tu nuevo `protocolo.json`.

## Decisiones principales

| Decisión | Qué se hace |
|---|---|
| Comparación | Mismos hiperparámetros (lr 7e-5, dropout 0,3) y mismo protocolo para las tres redes; sin búsqueda. |
| Dónde se elige | En cada ronda k, con el pliegue de validación (k+1). La prueba (pliegue k) no interviene en ninguna elección. |
| Qué estima el OOF | El rendimiento del procedimiento completo (entrenar con parada y elección de época por validación), no el de un modelo concreto. |
| Qué no se hace | No se elige una configuración global con todos los pliegues; no se repite la corrida si el resultado no gusta. |
| Umbral | Youden en validación, fijo en prueba. En validación externa: media de los 5 umbrales de la cohorte local, sin reajuste con VinDr. |
| Modelo "MEJOR" | Se elige por AUC de validación medio, no por AUC OOF; los análisis por subgrupo BI-RADS y de distribución de puntajes son post-hoc exploratorios. |
| Aumento de datos | Afín (±10°, ±5 %, escala 0,9-1,1) y brillo/contraste ±10 %; sin volteo aleatorio. |
| Incertidumbre | IC por bootstrap de pacientes (2.000); DeLong con Bonferroni entre arquitecturas. |
| Semillas | 88 (partición), 123 (entrenamiento), 42 (bootstrap). Una sola semilla de entrenamiento. |

## Hiperparámetros fijos (iguales en las tres arquitecturas)

Lienzo 896 × 448; lote de 2 pacientes con lote efectivo de 8; Adam con weight decay 1e-4; recorte de gradiente 1,0; fase 1 de 5 épocas (solo cabeza, lr 1e-3); fase 2 de 4 épocas (último tercio de bloques del cuerpo, lr de la cabeza 3e-4); fase 3 con todo el cuerpo hasta 40 épocas en total; warmup de 3 épocas desde el 10 %; paciencia de 8 épocas por AUC de validación; lr ×0,5 cada 3 épocas sin mejora; lr del cuerpo 7e-5 (y ×0,5 para el resto del cuerpo); dropout 0,3.
