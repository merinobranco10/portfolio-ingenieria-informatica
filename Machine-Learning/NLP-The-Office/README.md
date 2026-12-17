# Análisis de texto con NLP: guiones de The Office

Análisis de sentimientos, emociones y temas sobre una muestra de 3.000 líneas de diálogo en inglés.

![Nube de palabras](nube_palabras.png)

**Tecnologías:** Python, Hugging Face Transformers, Sentence Transformers, BERTopic.

## Resultados
- Sentimiento promedio: neutral 0,420, negativo 0,323, positivo 0,257.
- Emoción predominante: neutral (0,406), seguida de sorpresa (0,188).
- El 39,3 % de las líneas quedó sin un tema claro (outliers de BERTopic).

## Datos
No se incluyen en el repositorio. Descargar `The_Office_lines.csv` desde [Kaggle](https://www.kaggle.com/datasets/lillitarhea/the-office-script-lines) y dejarlo junto al notebook.
