# ETL Empleo IA Spain

Primera versión del ETL de [JobScore](https://github.com/antonio-capel-dev/JobScore-Dashboard): consulta la API de Adzuna para obtener ofertas de empleo tecnológico en España, transforma los registros y genera un CSV con pandas. Es un proyecto de portfolio, no un servicio en producción. El ETL consulta ocho términos en las categorías IA y WEB; no importa candidaturas.

## Flujo y ficheros

| Fichero | Función |
|---|---|
| `src/extractor.py` | Consulta Adzuna por término y página y construye una lista de diccionarios. Lee las credenciales del entorno. |
| `src/transformer.py` | Normaliza la fecha, detecta modalidad, inglés y tecnologías con reglas de texto; elimina la descripción original. |
| `src/loader.py` | Escribe `output/ofertas_YYYY-MM-DD.csv` con pandas en UTF-8 con BOM. |
| `src/pipeline.py` | Encadena la extracción, transformación y escritura. Si no obtiene ofertas, no sobrescribe el CSV. |
| `src/integrador.py` | Esbozo de segunda ingesta: pretende importar un CSV histórico de Tecnoempleo a una tabla `ofertas` de SQLite. No forma parte del pipeline y no está operativo; véanse las limitaciones. |
| `samples/ofertas_muestra.csv` | Diez registros históricos de la salida de Adzuna del 01/07/2026, con parámetros de seguimiento de los enlaces eliminados. No son ofertas vigentes ni una validación de la calidad del etiquetado. |

## Ejecutar el ETL

Desde la raíz del repositorio, con Python 3.12:

```bash
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell, en lugar del comando anterior:
# .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Crea un archivo local `.env` con tus propias credenciales de Adzuna (los valores de ejemplo no son claves reales):

```dotenv
ADZUNA_APP_ID=tu_app_id
ADZUNA_APP_KEY=tu_app_key
```

```bash
python src/pipeline.py
```

Este comando realiza solicitudes reales a Adzuna. Si hay resultados, genera un CSV en `output/` con la fecha de ejecución; una ejecución sin ofertas no lo sobrescribe. La API puede aplicar cuotas y devolver errores.

Sin credenciales puedes examinar la muestra, sin contactar con la API:

```bash
python -c "import pandas as pd; print(pd.read_csv('samples/ofertas_muestra.csv').head())"
```

## Esquema de salida

- Fechas: `fecha_scrape`, `fecha_publicacion`.
- Oferta: `empresa`, `titulo_puesto`, `categoria` (IA/WEB), `ubicacion`, `url_oferta`.
- Datos derivados: `modalidad`, `stack_tecnologico`, `nivel_ingles`.
- Opcionales: `salario_min`, `salario_max`, `experiencia_requerida` (este último se inicializa a nulo).

Los campos derivados son heurísticas, no datos confirmados por la empresa. Los importes se conservan como los devuelve la fuente.

## Datos de trabajo

Los CSV completos y la base SQLite se excluyen del árbol activo del repositorio y se ignoran en Git. La muestra pública no contiene datos de candidatura, contactos personales ni credenciales. Para regenerar los CSV de Adzuna, ejecuta el pipeline con tus credenciales; los resultados actuales pueden ser distintos de los históricos. El CSV manual de Tecnoempleo no se obtiene del pipeline. Consérvalo localmente en `data/empleos_tech_ia_web.csv` si dispones de él y puedes usarlo. La base SQLite no se regenera automáticamente: su integración queda pendiente.

## Limitaciones y siguientes pasos

- El extractor no controla todavía errores HTTP ni tiempo máximo de espera.
- Las reglas de modalidad, inglés y tecnologías pueden dar falsos positivos o repetidos.
- `integrador.py` no ejecuta la integración al invocarlo directamente, contiene una llamada incorrecta a pandas y presupone una tabla SQLite y columnas concretas. Existe además una discrepancia entre el formato de fecha esperado y el CSV histórico. Requiere correcciones y pruebas antes de utilizarlo.
- No hay tests automatizados en el repositorio ni un verificador de tipos configurado; las correcciones anteriores quedan pendientes del autor.

## Autor

Antonio Capel. Proyecto de aprendizaje en Python, datos y automatización.
