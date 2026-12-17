# Clasificación de órdenes de compra con clases desbalanceadas

Predice el rubro de un ítem de compra entre tres categorías, usando 106.522 ítems.

**Tecnologías:** Python, pandas, Parquet, CatBoost.

## Qué se hizo
- Conversión de CSV a Parquet: de 560,23 MB a 87,23 MB y lectura unas 10 veces más rápida.
- Partición por orden de compra, para que una misma orden no quede en entrenamiento y prueba.
- Comparación de CatBoost con y sin pesos de clase.

## Resultados en Test (CatBoost por defecto)
Accuracy 0,897 · F1 macro 0,849 · F1 weighted 0,894

Los datos no se incluyen por su tamaño.
