# Ciencias-de-datos
## Ejecución del proyecto

1. Clonar el repositorio y entrar a la carpeta del proyecto.
2. Crear un entorno virtual e instalar las dependencias:

```bash
python -m venv .venv
activate
pip install -r requirements.txt
```
3. En la raíz del proyecto crear un archivo .env con la conexión a PostgreSQL:
```.env
DATABASE_URL=postgresql+psycopg2://usuario:password@localhost:5432/nombre_base
```
4. Iniciar Jupyter:
```bash
jupyter notebook
```

5. Ejecuta los notebooks en este orden:
- fase_b_etl.ipynb
- fase_c_ad.ipynb
- fase_d_visualizaciones.ipynb

6. Cuando termine la ejecución, verificar que los DataFrames y tablas se hayan cargado correctamente en la base de datos.


Aqui se trabajaran solo los laboratorios de las diferentes clases 

## Entrega 4 - análisis final

El paquete reproducible se encuentra en `entrega4/`:

- `notebook_final.ipynb`: ejecutable de principio a fin; aplica las fases 1 a 6 de CRISP-DM.
- `articulo_con_resumen_y_conclusiones.docx`: artículo técnico sintetizado.
- `graficas/`: figuras utilizadas por el análisis.

### Ejecución

1. Instalar las dependencias:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

2. Mantener el archivo `siniestralidad_2016_2024.csv` en la raíz del repositorio.
3. Abrir Jupyter y ejecutar todas las celdas:

```bash
jupyter notebook entrega4/notebook_final.ipynb
```

El notebook usa `random_state=42`, validación cruzada estratificada con cinco pliegues y pipelines de scikit-learn para evitar fuga de datos. Las figuras se guardan en `entrega4/graficas/`.