# Frases sintéticas para EST-01

El archivo Ejemplos_sinteticos_EST01.csv contiene 600 frases ficticias en español, generadas a partir de 120 plantillas con cinco variantes por plantilla. Se diseñaron para ensayar la interpretación de menciones de embarazo y uso de insulina. No representan 600 historias independientes. Las etiquetas se asignaron al redactar las plantillas y carecen de revisión clínica independiente.

| Criterio | Estado | Entrenamiento | Validación |
|---|---|---:|---:|
| Embarazo | cumple | 80 | 20 |
| Embarazo | no_cumple | 80 | 20 |
| Embarazo | sin_info | 80 | 20 |
| Insulina | cumple | 80 | 20 |
| Insulina | no_cumple | 80 | 20 |
| Insulina | sin_info | 80 | 20 |

## Interpretación

- cumple indica que la exclusión está presente en la persona evaluada en el momento actual.
- no_cumple indica que la exclusión está ausente según la frase.
- sin_info indica que la frase no permite decidir, por ejemplo, porque alude a un familiar, un plan futuro, una contradicción o un antecedente sin actualización.

La aplicabilidad del criterio de embarazo por edad y sexo se resuelve por separado. Las frases no determinan por sí solas la elegibilidad de un paciente.

## Uso con el asistente

Usa solo texto como entrada del modelo y estado como etiqueta para el clasificador del criterio correspondiente. Los identificadores y el grupo revelan información de la etiqueta. Exclúyelos de las entradas. Respeta particion para mantener cada grupo de variantes en un único conjunto. La validación sintética sirve para comparar experimentos y no sustituye la evaluación sobre las notas originales.

El ajuste binario actual de LoRA usa cumple y no_cumple. Para usar sin_info se necesita evaluar la abstención o adaptar el entrenamiento a tres clases. No conviertas sin_info en una negación.

## Comprobaciones realizadas

El preprocesamiento del notebook reconoce cada ejemplo como una sola frase y detecta el criterio esperado. Las frases normalizadas son únicas y ninguna coincide exactamente con las frases de las 60 notas del paquete. Algunas expresiones y estructuras pueden ser similares. El archivo se lee con pandas.read_csv y está codificado en UTF-8 con BOM.
