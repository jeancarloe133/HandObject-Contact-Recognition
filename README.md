# Reconocimiento de contacto en la transferencia de objetos

Pipeline de visión por computador para el reconocimiento de estados de contacto durante la transferencia de objetos.

## Estructura del repositorio
* `dataset_features.csv`: Características extraídas y etiquetas (*ground truth*).
* `splits/`: División por sujetos (`train_subjects.txt`, `val_subjects.txt`, `test_subjects.txt`).
* `weights/`: Pesos entrenados del modelo.
* `pipeline_contacto.ipynb` / `.py`: Código principal de entrenamiento y evaluación.

## Dataset (Frames originales)
Los frames y videos crudos están alojados en Google Drive: [Carpeta del dataset](PEGAR_AQUI_TU_LINK_DE_DRIVE)

## Uso en Google Colab
```bash
git clone [https://github.com/jeancarloe133/ObjectTransfer-Contact-Recognition.git](https://github.com/jeancarloe133/ObjectTransfer-Contact-Recognition.git)
cd ObjectTransfer-Contact-Recognition
```
