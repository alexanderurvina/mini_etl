# Mini ETL: consolidación de ventas con Python, pandas y MySQL

Proceso ETL (Extract, Transform, Load) de principio a fin que simula un problema común en las empresas: **consolidar datos que llegan de varias fuentes**, limpiarlos y dejarlos en una base de datos lista para generar reportes confiables.

Para simular esas fuentes, una base de ventas (88,475 registros de equipo outdoor, 2012–2014) se dividió en **21 archivos CSV, uno por país**, y a 3 de ellos se les agregaron errores de captura a propósito. Después los archivos se vuelven a unir, se limpian, se cargan a MySQL y se consultan con SQL.

**Herramientas:** Python 3.13 · pandas · SQLAlchemy · PyMySQL · MySQL 8.0 · Jupyter (VS Code)

---

## Flujo del proceso

```
21 CSV por país ──► Unir (concat) ──► Limpiar ──► Cargar a MySQL ──► Reportes SQL
   data/raw          + archivo_origen    data/clean     tabla ventas
```

| Paso | Qué se hace | Validación |
|---|---|---|
| 1. Extraer | Separar la hoja de datos en 21 CSV (uno por país) | Suma de filas de los CSV = filas originales (88,475) |
| 1.3 Simular errores | Insertar 3 tipos de error en 3 fuentes | Conteo de errores insertados |
| 2. Unir | Consolidar los 21 CSV y agregar la columna `archivo_origen` (trazabilidad) | Suma de filas de las fuentes = filas del consolidado (88,525) |
| 3. Limpiar | Corregir cada error midiendo antes y después | Regresar exactamente a las 88,475 filas originales |
| 4. Cargar | Renombrar columnas a formato SQL y cargar a MySQL | Filas y suma de ventas en MySQL = pandas |
| 5. Reportar | 4 consultas SQL de negocio | — |

## Errores simulados y corregidos

| Fuente | Error simulado | Antes | Después | Cómo se corrigió |
|---|---|---|---|---|
| Canadá | Espacios invisibles (`\xa0`) al inicio y espacio al final en `Producto` | 40 | 0 | `.str.strip()` |
| España | País mal escrito ("Spian") | 30 filas (22 países únicos) | 0 (21 países) | Diccionario de correcciones con `.replace()` |
| México | Filas duplicadas | 50 | 0 | `.drop_duplicates()` |

El orden importa: primero se corrige el texto y al final se quitan los duplicados. Si se hiciera al revés, una fila duplicada con un error de escritura no se detectaría como duplicada.

## Validaciones

- **Entrada = salida en cada paso:** 88,475 → 88,525 (con los 50 duplicados) → 88,475 después de limpiar.
- **MySQL vs pandas:** mismo número de filas (88,475) y misma suma de ventas (diferencia menor a 0.01).

## Hallazgos al construir los reportes

1. **`margen_bruto` es un porcentaje por fila, no dinero.** Se comprobó que `margen_bruto = ingresos_netos / ventas` en todos los registros, así que sumarlo no tiene sentido. El margen por grupo se calcula como margen ponderado: `SUM(ingresos_netos) / SUM(ventas)`.
2. **2014 solo tiene 3 trimestres (Q1–Q3).** Comparando totales parece que las ventas cayeron alrededor de 25% contra 2013; con el promedio por trimestre, 2013 y 2014 están prácticamente iguales (~372–374 millones por trimestre).

## Reportes SQL (paso 5)

| Reporte | Resultado principal |
|---|---|
| 5.1 Top 10 países por ventas y margen | United States lidera con ~650.8 millones en ventas; el margen ronda 41% en todos los países |
| 5.2 Ventas por año, ajustadas por trimestre | Ver hallazgo 2 |
| 5.3 Top 5 productos por utilidad | Hailstorm Titanium Woods Set (Golf Equipment) con ~45.2 millones |
| 5.4 Participación por método de pedido | Web concentra el 85.8% de las ventas |

## Estructura del repositorio

```
truper_etl/
├── etl.ipynb          # Notebook con todo el proceso, paso a paso
├── data/
│   ├── raw/           # 21 CSV por país (ya con los errores simulados)
│   └── clean/         # ventas_limpio.csv (resultado del paso 3)
└── README.md
```

El archivo Excel de origen no se incluye en el repositorio. Para reproducir el proceso sin él, empieza en el **paso 2**: los 21 CSV de `data/raw` ya contienen los datos con los errores simulados.

## Cómo ejecutarlo

1. Instalar las librerías: `pip install pandas sqlalchemy pymysql`
2. Tener MySQL 8.0 corriendo en `localhost:3306`.
3. Abrir `etl.ipynb` y ejecutar desde el paso 2. La celda de conexión pide la contraseña de MySQL con `getpass` (no se guarda en el código) y crea la base `truper_etl` si no existe.
