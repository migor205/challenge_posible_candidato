# EST-01 · Preselección clínica

Abre Asistente_Clinico_EST01.ipynb para consultar las salidas guardadas y la evaluación oficial de las 30 notas etiquetadas. La sección 5 muestra los siete controles de aceptación.

## Ejecución local

1. Extrae el ZIP y conserva EST01_inferencia.pt junto al notebook. El archivo contiene los adaptadores y clasificadores ya ajustados.
2. Coloca los archivos originales notas_clinicas.csv, etiquetas.csv y ejemplos_aceptacion.json en la misma carpeta o en 03_estudios_clinicos dentro del directorio actual o del superior.
3. Usa Python 3.13 con Jupyter. En una celda de instalación ejecuta `%pip install numpy==2.5.5 pandas==3.1.2 spacy==3.8.21 torch==2.11.0 transformers==4.57.6 ipykernel` y reinicia el kernel.
4. El modelo base RoBERTa se carga desde EST01_MODELO o ~/.cache/EST01/roberta-c6bfaa3. Si falta, sigue las instrucciones de descarga de la sección 2. Reinicia y ejecuta todas las celdas con DESCARGAR en False.

## Evaluación oficial

| Método | F1 macro | Aciertos | Candidatos detectados | Candidatos descartados |
|---|---:|---:|---:|---:|
| Etapa 1 · Palabras clave | 0,6889 | 20/30 | 10/10 | 0 |
| Etapa 2 · Reglas exactas | 1,0000 | 30/30 | 10/10 | 0 |
| Asistente EST-01 | 1,0000 | 30/30 | 10/10 | 0 |

**La regla simple habría generado diez avisos innecesarios. Ocho correspondían a no candidatos y dos requerían revisión.** Tres ejemplos explican la diferencia.

| Nota | Error de la etapa 1 | Decisión del asistente |
|---|---|---|
| NOTA-005 | Detectó HbA1c sin leer el valor. | Descarta por 10,8 %, superior al máximo. |
| NOTA-020 | Ignoró la fecha de diagnóstico. | Descarta por antigüedad inferior a un año. |
| NOTA-024 | Asumió que mencionar DM2 bastaba. | Revisa porque falta la fecha. |

**Alcance.** Las reglas exactas y el asistente acertaron las mismas 30 decisiones. El ejercicio utiliza plantillas conocidas y carece de validación clínica externa. La selección definitiva corresponde al médico.
