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

## Fuentes de datos

- **Netflix Sample Database**, repositorio público de Luis Rocha — [lerocha/netflixdb](https://github.com/lerocha/netflixdb).
- **Colección Firestore `EMPLOYEE`** facilitada por el curso TC5053 a través del archivo `consultancy.json`.

## Declaración de uso de IA

Anthropic. (2026). *Claude Opus 4.7 1M* [Modelo de lenguaje grande], utilizado para consultas del tema abordado, depuración de consultas y redacción de análisis. https://claude.ai/