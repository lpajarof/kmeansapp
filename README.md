# Aplicación Flask de clasificación de clientes

Esta aplicación recibe ingresos y gastos de un cliente y devuelve el grupo asignado usando un modelo KMeans entrenado con datos de ejemplo.

Instalación (recomendado en virtualenv):

```bash
python -m venv .venv
.venv\Scripts\activate    # Windows PowerShell
pip install -r requirements.txt
```

Ejecutar:

```bash
python app.py
```

Probar la API JSON:

```bash
curl -X POST -H "Content-Type: application/json" -d '{"ingresos":3500, "gastos":1200}' http://127.0.0.1:5000/api/predict
```
