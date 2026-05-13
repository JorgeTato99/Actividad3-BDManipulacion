# Actividad 3 — Acceso a Bases de Datos y manipulación de datos

**Curso:** TC5053 — Ciencia y analítica de datos
**Programa:** Maestría en Inteligencia Artificial Aplicada (MNA), Tecnológico de Monterrey
**Profesora:** Grettel Barceló Alonso
**Autor:** Jorge Hernández Montero (A01733616)

## Descripción

Resolución de diez consultas sobre una base de datos relacional MySQL construida a partir de los informes de participación y la lista del top 10 de Netflix ([lerocha/netflixdb](https://github.com/lerocha/netflixdb)), más una lectura final a una colección de Firestore. Se cubren los siguientes objetivos: conexión a un motor MySQL mediante `SQLAlchemy` + `PyMySQL`, escritura de consultas SQL multilínea con `sqla.text()`, validación de hipótesis sobre datos sucios (manejo de `NULL`), agregaciones y *joins* entre cuatro tablas (`movie`, `tv_show`, `season`, `view_summary`), replicación de la misma lógica relacional usando operaciones de `Pandas`, y autenticación a Firestore mediante un archivo de credenciales JSON.

## Contenido del repositorio

```
Actividad3-BDManipulacion/
├── Actividad3BDManipulacion.ipynb   # Libreta resuelta
├── requirements.txt                 # Dependencias mínimas
├── .gitignore                       # Excluye consultancy.json y artefactos temporales
└── README.md
```

> **Nota:** el archivo `consultancy.json` con las credenciales de Firestore **NO se sube al repositorio** (está incluido en `.gitignore`). Para reproducir los resultados, descárgalo de Canvas y colócalo en la misma carpeta que la libreta.

## Cómo ejecutar

### Opción A — Google Colab (recomendada)

La base de datos MySQL del Tec acepta conexiones desde la red de Colab.

1. Sube la carpeta del proyecto a Google Drive.
2. Coloca `consultancy.json` junto al notebook (mismo directorio).
3. Abre `Actividad3BDManipulacion.ipynb` en Colab y ajusta, si fuera necesario, la variable `DIR` del bloque de Firestore.
4. Menú **Entorno de ejecución → Ejecutar todo**.

### Opción B — Local

Requiere acceso de red al servidor del Tec (`135.237.83.42:3306`).

1. (Opcional) Crear un entorno virtual:
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # Linux / macOS
   .venv\Scripts\activate         # Windows
   ```
2. Instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```
3. Colocar `consultancy.json` en la carpeta del proyecto.
4. Abrir la libreta:
   ```bash
   jupyter notebook Actividad3BDManipulacion.ipynb
   ```
   Y ejecutar todas las celdas en orden (`Cell ▸ Run All`).

## Estructura de la resolución

| # | Consulta | Operación principal |
|---|----------|--------------------|
| 1 | Películas con `runtime` > 5 horas | `WHERE runtime > 300` sobre `movie` |
| 2 | Porcentaje de películas disponibles sólo en EU | Agregación condicional con `CASE WHEN`, excluyendo `NULL` |
| 3 | Idiomas/regiones únicas + conteo de `locale` `NULL` | `SELECT DISTINCT` + `COUNT(*) WHERE … IS NULL` |
| 4 | Hipótesis `NULL`/títulos | Tabla cruzada `locale × (title=original_title)` + análisis de consistencia |
| 5 | Película con más semanas en top 10 | `MAX(cumulative_weeks_in_top10)` + `JOIN movie` |
| 6 | Top 5 series por número de temporadas | `COUNT(season)` agrupado por `tv_show` |
| 7 | Intervalos semestrales en `view_summary` | `DISTINCT start_date, end_date WHERE duration LIKE '%semi%'` |
| 8 | Temporadas de *Grey's Anatomy* en 1S 2024 | `JOIN` de las tres tablas + filtros de fecha y duración |
| 9 | Replicación de la consulta 8 con `Pandas` | Filtros booleanos + `merge` sin SQL |
| 10 | Lectura de la colección `EMPLOYEE` en Firestore | `db.collection().stream()` → `DataFrame` con `id` como índice |

## Resultados destacados

| # | Hallazgo |
|---|----------|
| 1 | La película más larga del catálogo supera las **64 horas** (`Nihontouitsu Series: Film Series`, una serie agrupada como película) |
| 2 | El **83.57 %** de las películas con flag definido están disponibles únicamente en EU |
| 3 | El campo `locale` solo registra dos valores en `movie`: `en` y `NULL` |
| 4 | La hipótesis "`locale = NULL` ⇒ idioma distinto del inglés" **no es válida**: hay registros con `locale` informado y títulos diferentes, y viceversa |
| 5 | *The Boss Baby* es la película con mayor permanencia en el top 10 (**22 semanas**) |
| 6 | *Grey's Anatomy* y *Naruto Shippuden* lideran con **20 temporadas** cada una |
| 7 | La tabla `view_summary` registra periodos `SEMI_ANNUALLY` para 2S 2023 y 1S 2024 |
| 8 | En 1S 2024, las temporadas iniciales de *Grey's Anatomy* (1–3) acumulan la mayor parte de las vistas — consumo *catch-up* sobre la temporada más reciente |

## Reflexión

Trabajar con `SQLAlchemy` + `Pandas` confirma que la lógica relacional puede vivir tanto en SQL como en el cliente Python; la decisión depende del volumen, la portabilidad del análisis y la capacidad del motor. Para datasets del orden de millones de filas, conviene dejar la agregación en SQL; para tamaños moderados o iteraciones rápidas durante exploración, `Pandas` da más expresividad. La autenticación a Firestore mediante un archivo JSON, frente a usuario/contraseña en MySQL, ejemplifica además que no todas las fuentes hablan el mismo idioma de conexión: el ecosistema de datos moderno obliga a moverse con soltura entre paradigmas relacional y NoSQL.

## Fuentes de datos

- **Netflix Sample Database**, repositorio público de Luis Rocha — [lerocha/netflixdb](https://github.com/lerocha/netflixdb).
- **Colección Firestore `EMPLOYEE`** facilitada por el curso TC5053 a través del archivo `consultancy.json`.

## Declaración de uso de IA

Anthropic. (2026). *Claude Opus 4.7 1M* [Modelo de lenguaje grande], utilizado para consultas del tema abordado, depuración de consultas y redacción de análisis. https://claude.ai/