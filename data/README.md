# data/

Esta carpeta va **vacía** en el repositorio. No se publican imágenes ni tablas por paciente.

## Formato esperado

**Cohorte local (no distribuida):**
- `dataset_final_v2.csv`: una fila por imagen con ruta, lado, vista, etiqueta y categoría BI-RADS.
- `splits_seed88.csv`: partición por paciente en 5 pliegues (semilla 88).
- Imágenes PNG de 8 bits por paciente, con 4 vistas (L-CC, L-MLO, R-CC, R-MLO).

**Cohorte externa (VinDr-Mammo):**
- `etiquetas_vindr_pacientes.csv`: columnas `paciente_id`, `etiqueta` (0 = BI-RADS 2, 1 = BI-RADS 4-5), `birads_examen`, `split_original`, y las rutas `L_CC`, `L_MLO`, `R_CC`, `R_MLO`.
- Imágenes PNG de 8 bits según Mammo-CLIP. Ver `docs/data_access.md`.
