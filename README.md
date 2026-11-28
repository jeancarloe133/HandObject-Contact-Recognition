# Reconocimiento de contacto en la transferencia de objetos

Pipeline de visión por computador para el reconocimiento de estados de contacto durante la transferencia de objetos.

## Estructura del repositorio
* `dataset_features.csv`: Características extraídas y etiquetas (*ground truth*).
* `splits/`: División por sujetos (`train_subjects.txt`, `val_subjects.txt`, `test_subjects.txt`).
* `weights/`: Pesos entrenados del modelo (`mlp_contact.pt`, `xgb_contact.json`).
* `pipeline_contacto.ipynb` / `.py`: Código principal de entrenamiento y evaluación.
* `prueba_preliminar_resultado.jpg`: Visualización preliminar de inferencia.

## Dataset (Frames originales)
Los videos crudos (`Train` y `Test` en `.zip`) y el respaldo del `.csv` están alojados en Google Drive: [Carpeta del dataset](https://drive.google.com/drive/folders/1LCCB2BHa87UqEjNhKdrtVaiEtsTA_Nhq?usp=sharing)

## Cómo reproducir

1. Abrir `pipeline_contacto.ipynb` en Google Colab.
2. Subir a `/content/` los zips de videos `Train` y `Test` (enlace de Drive arriba).
3. Ejecutar todas las celdas. Las librerías se instalan en la primera celda:

```bash
pip install ultralytics mediapipe xgboost scikit-learn scipy opencv-python-headless
```

Para clonar el repo:

```bash
git clone https://github.com/jeancarloe133/Reconocimiento-de-contacto-en-la-transferencia-de-objetos.git
```
