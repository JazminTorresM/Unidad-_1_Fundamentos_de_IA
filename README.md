<div align="center">

# 🤖 Fundamentos de Inteligencia Artificial — Unidad 1

**Portafolio de prácticas, investigaciones, ETL en Bash y talleres introductorios de IA**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-ETL%20Unix-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Deep%20Learning-013243?style=for-the-badge&logo=numpy&logoColor=white)

*Autora: **Melissa Jazmín Torres Martínez** · Asesor: **Dr. Said Polanco Martagón***

</div>

---

## 📌 Descripción general

Este repositorio reúne los proyectos, reportes de investigación y talleres prácticos desarrollados durante la **Unidad 1** de la materia **Fundamentos de Inteligencia Artificial**. Abarca desde fundamentos teóricos e historia de la IA, hasta extracción y limpieza de datos, búsqueda en grafos, lógica difusa, algoritmos evolutivos, procesamiento de lenguaje natural, visión por computadora y una red neuronal multicapa implementada desde cero.

---

## 🗂️ Contenido rápido

| Módulo | Tema principal | Tecnologías / Herramientas | Entregable destacado |
| :--- | :--- | :--- | :--- |
| [🕸️ `Anime_Crawler_Jazmin/`](#-anime_crawler_jazmin) | Web Scraping & GUI | Python, `customtkinter`, `BeautifulSoup`, `pandas` | Dataset de **1,622** animes en CSV |
| [🐚 `Bash/`](#-bash) | ETL puro en consola Unix | `bash`, `unzip`, `awk`, `sort`, `join`, `sed` | Cruce OCDE + PIB FMI (`merged_data.csv`) |
| [📚 `Investigaciones/`](#-investigaciones) | Historia de la IA y Agentes | PDF (15 págs.) + Mapa mental | *De los Algoritmos a los Transformers* |
| [🧬 `Talleres/Algoritmos Evolutivos/`](#-1-algoritmos-evolutivos) | Optimización con Algoritmos Genéticos | Python, Jupyter, `matplotlib` | Agente que resuelve un laberinto $10 \times 10$ |
| [🧠 `Talleres/FFN/`](#-2-ffn-redes-neuronales-y-búsqueda) | MLP desde cero (MNIST) y Búsqueda | Python, `NumPy`, `pygame`, Jupyter | Clasificador MNIST + Simulador BFS/DFS |
| [🌫️ `Talleres/Fuzzy Logic/`](#-3-fuzzy-logic-lógica-difusa) | Inferencia difusa | Python, `scikit-fuzzy`, `matplotlib` | Sistema de cálculo de propina + gráfica |
| [💬 `Talleres/Procesamiento Lenguaje Natural/`](#-4-procesamiento-de-lenguaje-natural-nlp) | Análisis de sentimiento | Python estándar | Clasificador léxico por consola |
| [👁️ `Talleres/Vision por computadora/`](#-5-visión-por-computadora) | Clasificación de imágenes | Dataset propio (53 imágenes) | 3 clases (`limon`, `naranja`, `fondo`) + pruebas |

---

## 📁 Estructura del repositorio

```text
Unidad-_1_Fundamentos_de_IA/
├── Anime_Crawler_Jazmin/
│   ├── anime_crawler.py                          # Crawler con interfaz gráfica (CustomTkinter)
│   └── animes_dataset.csv                        # 1,622 registros extraídos (Título, Géneros, Reseña, URL)
├── Bash/
│   ├── script.sh                                 # Pipeline ETL XLSX -> TSV -> CSV sin Python
│   ├── oecd_bli_2015.xlsx                        # Índice para una Vida Mejor (OCDE 2015)
│   ├── gdp_per_capita.xlsx                       # PIB per cápita (FMI 2015)
│   └── resultados/
│       ├── merged_data.csv                       # 36 países fusionados (Pais, Satisfaccion_Vida, PIB_Capita)
│       ├── X.csv                                 # Vector de características (PIB per cápita)
│       └── y.csv                                 # Vector objetivo (Satisfacción de vida)
├── Investigaciones/
│   ├── Antecedentes.pdf                          # Reporte: "De los Algoritmos a los Transformers"
│   └── Investigacion.jpeg                        # Mapa mental: "Agentes Inteligentes en la Industria"
└── Talleres/
    ├── Algoritmos Evolutivos/
    │   ├── taller_algoritmos_evolutivos_laberinto.ipynb
    │   └── Taller-Difuso.md                      # Guía práctica de apoyo del taller de lógica difusa
    ├── FFN/
    │   ├── Untitled.ipynb                        # Red neuronal Feedforward en NumPy sobre MNIST
    │   ├── untitled.py                           # Script de descarga y carga de MNIST
    │   ├── main.py                               # AntPath Simulator (visualizador BFS / DFS en Pygame)
    │   ├── TUTORIAL_RESUMIDO.md                  # Guía paso a paso de la red neuronal en NumPy
    │   ├── SETUP.md                              # Guía de instalación de entorno virtual
    │   └── *.gz                                  # Archivos comprimidos del dataset MNIST
    ├── Fuzzy Logic/
    │   ├── taller_difuso.py                      # Operaciones difusas y sistema de propinas
    │   └── propina.png                           # Gráfica generada por scikit-fuzzy
    ├── Procesamiento Lenguaje Natural/
    │   └── pin.py                                # Analizador de sentimiento interactivo en español
    └── Vision por computadora/
        ├── entrenamiento/                        # 47 imágenes (fondo: 15, limon: 15, naranja: 17)
        └── pruebas/                              # 6 imágenes de prueba (original, sin luz, otro fondo)
```

---

## 🔍 Detalle por módulo

### 🕸️ `Anime_Crawler_Jazmin/`

Crawler web con interfaz gráfica construido con **CustomTkinter** para recolectar información de animes desde `https://tioanime.com/` y exportarla a CSV (`utf-8-sig`).

- **Arquitectura en `anime_crawler.py`:**
  - `AnimeParser`: extrae **Título**, **Géneros** y **Reseña** (con respaldo en metadatos `og:description`), además de normalizar URLs y filtrar enlaces de detalle (`/anime/`) y listado (`/directorio`).
  - `CrawlerEngine`: ejecuta el rastreo en un hilo separado con cola BFS, control de visitados, reintentos y pausa entre peticiones (`0.8 s`).
  - `App`: interfaz gráfica no bloqueante conectada mediante `queue.Queue`.
- **Dataset incluido:** `animes_dataset.csv` con **1,622 registros** listos para análisis o proyectos de NLP.

<details>
<summary><b>▶️ Cómo ejecutar el crawler</b></summary>

```bash
cd Anime_Crawler_Jazmin
pip install requests beautifulsoup4 pandas customtkinter
python anime_crawler.py
```

</details>

---

### 🐚 `Bash/`

Pipeline **ETL completo en Bash puro** (sin Python ni librerías externas), usando exclusivamente utilidades estándar de Unix (`unzip`, `awk`, `sort`, `join`, `cut`, `sed`, `tr`, `uniq`).

- **Qué hace `script.sh`:**
  1. **Conversión `.xlsx` → `.tsv`:** descomprime `xl/sharedStrings.xml` y `xl/worksheets/sheet1.xml` directamente con `unzip` + `awk`.
  2. **Análisis exploratorio:** contabiliza líneas, columnas y tabuladores.
  3. **Limpieza OCDE (`oecd_bli_2015.xlsx`):** filtra el indicador `SW_LIFS` (satisfacción de vida) con desigualdad `TOT` y decodifica números seriales de fecha que Excel convirtió erróneamente.
  4. **Normalización FMI (`gdp_per_capita.xlsx`):** selecciona la columna `2015`, limpia comas de miles y descarta valores inválidos o `n/a`.
  5. **Fusión y exportación:** realiza un *inner join* por país y genera `merged_data.csv` (**36 países**), `X.csv` (PIB per cápita) y `y.csv` (satisfacción de vida).

<details>
<summary><b>▶️ Cómo ejecutar el script ETL</b></summary>

```bash
cd Bash
chmod +x script.sh
./script.sh oecd_bli_2015.xlsx gdp_per_capita.xlsx ./resultados
```

</details>

---

### 📚 `Investigaciones/`

Material teórico de investigación sobre los orígenes, evolución y aplicaciones de la Inteligencia Artificial:

- **`Antecedentes.pdf`** — *De los Algoritmos a los Transformers: Un recorrido por la historia de la Inteligencia Artificial*:
  - Repaso cronológico desde los primeros pasos (1940–1970, Test de Turing, Dartmouth, Perceptrón, ELIZA) hasta la era moderna (Deep Blue, AlexNet, Transformers y modelos de lenguaje como GPT, LLaMA y Gemini).
  - Análisis del primer y segundo invierno de la IA, sistemas expertos (DENDRAL, MYCIN), evolución de lenguajes (LISP, Prolog, C/C++, Python) y el papel de las GPU y el **TinyML**.
  - Incluye línea del tiempo ilustrada, resúmenes escritos a mano y bibliografía.
- **`Investigacion.jpeg`** — Mapa mental *Agentes Inteligentes en la Industria*, clasificando sensores, actuadores, problemática y tipo de agente en tres sectores:
  - **Salud:** monitoreo y diagnóstico (agentes de aprendizaje y basados en utilidad).
  - **Logística:** robots de almacén Kiva/Proteus (agentes basados en metas).
  - **Transporte:** semaforización adaptativa (agentes basados en utilidad).

---

### 🧪 `Talleres/`

#### 🧬 1. Algoritmos Evolutivos
- **`taller_algoritmos_evolutivos_laberinto.ipynb`**: notebook interactivo donde se implementa un **Algoritmo Genético** desde cero en Python (`random`, `collections.deque`, `matplotlib`) para evolucionar secuencias de movimientos (`U`, `D`, `L`, `R`) capaces de resolver un laberinto de $10 \times 10$.
- Desarrolla paso a paso los conceptos de **individuo**, **población**, **función de fitness**, **selección**, **crossover**, **mutación** y **generaciones**.
- Incluye también **`Taller-Difuso.md`** como documento de apoyo de taller en Markdown.

#### 🧠 2. FFN (Redes Neuronales y Búsqueda)
> [!NOTE]
> Actualmente la carpeta `FFN/` aparece en `.gitignore`, por lo que existe en local pero no se sube automáticamente a GitHub salvo que se retire de `.gitignore`.

- **`Untitled.ipynb` y `TUTORIAL_RESUMIDO.md`**: implementación desde cero con **NumPy** de una red neuronal *Feedforward* (MLP) para clasificar dígitos manuscritos del dataset **MNIST** (60,000 imágenes de entrenamiento y 10,000 de prueba de $28 \times 28 = 784$ píxeles):
  - Arquitectura: `784 (entrada) → 100 neuronas (ReLU + Dropout p=0.5) → 10 neuronas (salida)`.
  - Incluye `SETUP.md` con la guía de configuración del entorno virtual.
- **`main.py`**: *AntPath Simulator*, simulador interactivo en `pygame` sobre una cuadrícula de $20 \times 20$ que permite dibujar obstáculos y visualizar paso a paso los algoritmos de búsqueda **BFS** y **DFS**.

#### 🌫️ 3. Fuzzy Logic (Lógica Difusa)
- **`taller_difuso.py`**: implementación práctica con `numpy`, `scikit-fuzzy` y `matplotlib`:
  - **Ejercicio 1:** operaciones difusas básicas (`OR` = máximo, `AND` = mínimo, `NOT` = complemento).
  - **Ejercicio 2:** sistema de inferencia difusa que calcula el porcentaje de **propina** ($0\text{--}25\%$) a partir de la calidad de la **comida** y el **servicio** ($0\text{--}10$), evaluando 4 casos de prueba y generando la gráfica `propina.png`.

<details>
<summary><b>▶️ Cómo ejecutar el taller de lógica difusa</b></summary>

```bash
cd "Talleres/Fuzzy Logic"
pip install scikit-fuzzy numpy scipy networkx matplotlib
python taller_difuso.py
```

</details>

#### 💬 4. Procesamiento de Lenguaje Natural (NLP)
- **`pin.py`**: analizador de sentimiento interactivo por consola para frases en español basado en diccionarios de palabras positivas/negativas y **conectores de contraste** (`pero`, `aunque`, `sin embargo`), los cuales duplican el peso del sentimiento posterior al conector para clasificar la frase en `Positivo`, `Negativo` o `Neutral`.

```bash
cd "Talleres/Procesamiento Lenguaje Natural"
python pin.py
```

#### 👁️ 5. Visión por Computadora
Conjunto de imágenes propias capturadas para clasificación visual en 3 categorías, evaluando también condiciones adversas de iluminación y fondo:
- **`entrenamiento/` (47 imágenes):** `fondo/` (15), `limon/` (15) y `naranja/` (17).
- **`pruebas/` (6 imágenes):** escenarios *Original*, *No_Luz* y *Fondo_Diferente* para limón y naranja.

---

<div align="center">

✨ *Repositorio académico — Fundamentos de Inteligencia Artificial (Unidad 1)* ✨

</div>
