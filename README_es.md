# Clasificación multivista de mamografías con CNN (BI-RADS 2 vs 4-5)

Clasificación por paciente de **hallazgos benignos (BI-RADS 2)** frente a **hallazgos sospechosos (BI-RADS 4-5)** a partir de las cuatro vistas estándar (L-CC, L-MLO, R-CC, R-MLO). Se comparan tres arquitecturas CNN bajo un mismo protocolo fijo, con una **prueba externa en VinDr-Mammo**.

> **Código de investigación. No es un dispositivo médico ni sirve para uso clínico.** Las etiquetas son categorías BI-RADS del informe radiológico, no cáncer confirmado por histopatología. English: [README.md](README.md).

## Resumen

- **Tarea:** BI-RADS 2 (etiqueta 0) frente a BI-RADS 4-5 (etiqueta 1), una predicción por paciente con 4 vistas.
- **Datos:** cohorte local de 359 pacientes (293 BI-RADS 2 y 66 sospechosas, 21 de ellas BI-RADS 5; 1.436 imágenes, una sola institución, equipos GE). Cohorte externa: split de prueba de VinDr-Mammo, 415 pacientes (319 de baja y 96 de alta sospecha).
- **Modelos:** EfficientNet-B3, ResNet-50 y DenseNet-121 (pesos ImageNet de torchvision), cuerpo compartido para las 4 vistas y ajuste fino progresivo en 3 fases.
- **Diseño:** validación cruzada de 5 pliegues por paciente con predicciones fuera de pliegue (OOF). El pliegue de validación (k+1) se usa para parar el entrenamiento, elegir la época y fijar el umbral de Youden; el pliegue de prueba (k) nunca interviene en ninguna elección. Las tres arquitecturas usan **los mismos hiperparámetros** (lr 7e-5, dropout 0,3), sin búsqueda.
- **Estadística:** IC 95 % por bootstrap de pacientes (2.000 remuestreos); prueba de DeLong pareada entre arquitecturas con corrección de Bonferroni (m = 3).

## Resultados internos (fuera de pliegue, n = 359)

| Arquitectura | AUC (IC 95 %) | PR-AUC (IC 95 %) | Sensibilidad | Especificidad |
|---|---|---|---|---|
| EfficientNet-B3 | 0,819 (0,760-0,874) | 0,532 (0,414-0,664) | 0,545 | 0,860 |
| ResNet-50 | 0,772 (0,693-0,844) | 0,545 (0,415-0,682) | 0,682 | 0,778 |
| DenseNet-121 | 0,792 (0,724-0,856) | 0,515 (0,395-0,656) | 0,515 | 0,863 |

Sensibilidad y especificidad con el umbral de Youden fijado en la validación de cada ronda. Prevalencia de la clase positiva: 0,184.

**Comparación entre arquitecturas (DeLong, Bonferroni):** ninguna diferencia significativa (p ajustado 0,268; 1,000; 1,000). El estudio no tenía potencia para detectar diferencias del tamaño observado (0,02-0,05 de AUC) con 66 casos positivos; esto no significa que las arquitecturas sean equivalentes.

**Subgrupos BI-RADS (ResNet-50, post-hoc, exploratorio):** BI-RADS 2 vs 4: AUC 0,698 (0,602-0,785), sensibilidad 0,578; BI-RADS 2 vs 5: AUC 0,932 (0,878-0,973), sensibilidad 0,905. ResNet-50 se eligió por el mayor AUC de *validación* promedio, no por el AUC OOF; como el pliegue de validación de una ronda es el de prueba de otra, estas cifras pueden ser levemente optimistas.

## Resultados externos (VinDr-Mammo, prueba, n = 415)

| Arquitectura | AUC (IC 95 %) | PR-AUC (IC 95 %) | Sensibilidad | Especificidad |
|---|---|---|---|---|
| EfficientNet-B3 | 0,609 (0,541-0,674) | 0,392 (0,307-0,488) | 0,177 (0,104-0,259) | 0,950 (0,924-0,972) |
| ResNet-50 | 0,694 (0,633-0,755) | 0,441 (0,353-0,553) | 0,260 (0,179-0,352) | 0,940 (0,912-0,965) |
| DenseNet-121 | 0,672 (0,609-0,736) | 0,436 (0,343-0,541) | 0,208 (0,131-0,297) | 0,959 (0,936-0,981) |

La prevalencia de alta sospecha en la cohorte externa es 0,231. El AUC bajó de 0,819 a 0,609 (EfficientNet-B3), de 0,772 a 0,694 (ResNet-50) y de 0,792 a 0,672 (DenseNet-121). Con el umbral fijo, la sensibilidad cayó a 0,18-0,26: se dejaron sin detectar entre 71 y 79 de las 96 pacientes de alta sospecha (74-82 %). El orden de las arquitecturas observado en la cohorte interna no se mantuvo y ninguna puede considerarse superior. La discriminación sigue siendo modesta, así que estos modelos no están validados para usarse en otros centros sin recalibración local.

Protocolo externo: los modelos **no se reentrenan ni se recalibran**. El umbral de decisión es la media de los cinco umbrales de Youden de la cohorte local. La probabilidad es el promedio de 4 vistas × 5 modelos de pliegue. Las vistas derechas se voltean horizontalmente para dejar la pared torácica a la izquierda en las cuatro vistas, como en la cohorte local. Una comprobación anti-fuga confirma que ningún ID externo aparece en el archivo de partición local.

## Estructura del repositorio

```
notebooks/
  01_training_oof_evaluation.ipynb     entrenamiento (15 corridas), evaluación OOF, tablas y figuras
  02_external_validation_vindr.ipynb   prueba externa en VinDr-Mammo (sin entrenar)
results/
  tables/    solo tablas agregadas (sin archivos por paciente)
  figures/   ROC, matrices de confusión, distribución de puntajes, ROC/PR externas
docs/
  protocol.md      protocolo congelado y SHA-256
  data_access.md   cómo obtener los datos (no se incluyen)
data/              vacía; ver data/README.md para el formato esperado
```

## Cómo reproducirlo (Kaggle, GPU T4)

1. Consigue los datos (ver [docs/data_access.md](docs/data_access.md)). La cohorte local **no** se distribuye aquí.
2. Ejecuta completo `01_training_oof_evaluation.ipynb` (~15 entrenamientos). Genera la carpeta `resultados/`, con `protocolo.json` y la huella SHA-256 del protocolo congelado.
3. Agrega como Input la salida `resultados/` del paso 2, `splits_seed88.csv` y los PNG de VinDr-Mammo con `etiquetas_vindr_pacientes.csv`, y ejecuta `02_external_validation_vindr.ipynb`. Si se reentrena en el paso 2, hay que repetir el paso 3.

Entorno usado: Python 3.13, torch 2.11.0 (CUDA 13), Tesla T4. Semillas: 88 (partición), 123 (entrenamiento) y 42 (bootstrap). Los algoritmos deterministas están activados en modo advertencia, así que la reproducibilidad es parcial y puede haber pequeñas diferencias numéricas entre corridas.

## Limitaciones

- Cohorte pequeña de una sola institución (359 pacientes, 66 sospechosas); sin cálculo de tamaño de muestra a priori.
- Las etiquetas son categorías BI-RADS del informe, no histopatología; BI-RADS 4 no se separa en 4A/4B/4C.
- Una semilla de entrenamiento; sin búsqueda de hiperparámetros; la regla de descongelado de la fase 2 no iguala los parámetros entrenables entre arquitecturas y los pesos preentrenados difieren (ResNet-50 usa IMAGENET1K_V2; las otras dos, V1).
- Posibles atajos de dominio (resolución, sede, año) que no pudieron cuantificarse del todo.
- Las imágenes externas son PNG de 8 bits preparados por Mammo-CLIP y no pasaron por la misma conversión desde DICOM que la cohorte local.
- El protocolo no pasó por un comité de ética independiente.

## Datos y ética

No se incluyen datos de pacientes, imágenes, predicciones por paciente ni pesos entrenados. Los datos locales están seudonimizados, lo cual no equivale a una anonimización irreversible. VinDr-Mammo lo distribuye PhysioNet con su propia licencia de acceso con credenciales y no puede redistribuirse aquí.

## Cita y contacto

Autora: Amira Jimena Roman Juchani - amirajimenaromanj@gmail.com - Universidad del Valle, Ingeniería en Ciencia de Datos e Inteligencia de Negocios, 2026

Tesis: *Análisis comparativo de tres arquitecturas de redes neuronales convolucionales para clasificar mamografías benignas y de alta sospecha en el Hospital Univalle Norte y Sur, Cochabamba*. Universidad del Valle, 2026.

Si usas este código, cita la tesis, VinDr-Mammo (Nguyen et al., 2023) y Mammo-CLIP (Ghosh et al., 2024).

Licencia: ver [LICENSE](LICENSE).
