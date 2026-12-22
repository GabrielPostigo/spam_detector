# Clasificación de spam

Este proyecto utiliza un cuaderno de Jupyter para clasificar mensajes SMS en inglés como **spam** o **no spam** con TF-IDF y modelos de scikit-learn.

## Cuaderno

El análisis está en [`detect_spam.ipynb`](detect_spam.ipynb), con una explicación breve antes de cada paso. Las celdas deben ejecutarse en orden. El cuaderno:

1. Carga los datos y elimina los 415 mensajes duplicados, que podrían caer a la vez en train y en test.
2. Divide los datos 70/30 de forma estratificada y comprueba con un `assert` que no hay mensajes compartidos entre train y test.
3. Convierte el texto en características con TF-IDF, ajustado solo con los datos de entrenamiento.
4. Entrena y evalúa tres modelos con la misma función, que muestra la matriz de confusión y el `classification_report` de cada uno.
5. Compara el F1 de la clase spam de los tres modelos.
6. Muestra las palabras en las que más se fijan la regresión logística y el árbol de decisión.

## Resultados

Sobre los 1548 mensajes de test, de los que 192 son spam:

| Modelo | F1 spam | Spam no detectado | Mensajes buenos marcados como spam |
|---|---|---|---|
| Baseline (`DummyClassifier`, "todo es no spam") | 0.00 | 192 | 0 |
| `LogisticRegression(class_weight="balanced")` | **0.93** | 7 | 21 |
| `DecisionTreeClassifier` | 0.82 | 36 | 33 |

El baseline acierta el 88 % de los mensajes sin detectar ningún spam, por eso los modelos se comparan por F1 y no por accuracy.

## Datos

El conjunto de datos es SMS Spam Collection, [descargable en Kaggle](https://www.kaggle.com/datasets/mfaisalqureshi/spam-email): 5572 mensajes, 5157 tras quitar duplicados. **No está incluido en el repositorio**, así que hay que guardarlo en `data/spam.csv` antes de ejecutar el cuaderno, con estas columnas:

- `Category`: `spam` o `ham` (no spam).
- `Message`: texto del mensaje.

## Instalación y ejecución

Desde la raíz del repositorio, instala las dependencias, preferiblemente en un entorno virtual:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Abre el cuaderno con un editor que admita Jupyter, como Visual Studio Code con su extensión de Jupyter, y ejecuta las celdas en orden. Es importante abrirlo desde la raíz del repositorio para que la ruta `data/spam.csv` se resuelva correctamente.
