# Detector de fuego y humo con YOLO26

Detecta fuego y humo en fotos y videos, como apoyo para alertas tempranas de incendios.

**Tecnologías:** Python, Ultralytics YOLO26n, Google Colab (GPU T4).

## Qué se hizo
- Limpieza de fuga de datos: se quitaron de Train 396 imágenes que repetían escenas de Validation o Test.
- Transfer learning y fine tuning, con el modelo elegido según mAP50-95 en Validation.

## Resultados en Test
| Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|
| 0,564 | 0,504 | 0,503 | 0,241 |

## Limitaciones
Se pierde cerca de la mitad de los objetos reales y el humo cuesta más que el fuego. Sirve como apoyo, no como sistema autónomo.

## Datos
[Fire and Smoke Detection v1](https://universe.roboflow.com/flugunfallerkennung/fire-and-smoke-detection-zpsha/dataset/1), Roboflow Universe, licencia CC BY 4.0.
