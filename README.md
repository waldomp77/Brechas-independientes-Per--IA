<div align="center">

# 📊 Brechas de Género e Informalidad en Trabajadores Independientes del Perú (2022–2025)
### *Arquitectura Híbrida: Econometría Aplicada, Web Scraping e IA Generativa (NLP + RAG)*

`🏛️ PUCP · Especialización en IA Generativa` &nbsp;·&nbsp; `🐍 Python 3.13` &nbsp;·&nbsp; `📓 Google Colab` &nbsp;·&nbsp; `📊 INEI EPEN · BCRPData · OIT · El Peruano`

**Programa de Especialización en IA Generativa — Pontificia Universidad Católica del Perú (PUCP)**  
**Curso:** Fundamentos de Programación para IA Generativa  

</div>

---

## 👥 Equipo de Investigación

| Integrante | Correo Electrónico | Especialidad | Rol en el Proyecto |
| :--- | :--- | :--- | :--- |
| **Miguel Andre Chata Vilca** | `mchata@pucp.edu.pe` | Sociología | Análisis sociolaboral, modelos econométricos (Tarea 1) y diseño de prompts |
| **Waldo Morales Paredes** | `waldomp77@gmail.com` | Economía | Web Scraping/APIs (Tarea 2), arquitectura NLP/RAG y gestión en GitHub |

---

## 1. Planteamiento del Problema y Evidencia Empírica (Tareas 1 y 2)

> [!IMPORTANT]
> **Hallazgo Central del Proyecto:** Tras procesar **1,825,761 registros** de la Encuesta Permanente de Empleo Nacional (**EPEN 2022–2025**, con $n = 295,813$ trabajadores independientes) e integrar series oficiales del **BCRP, OIT y Diario Oficial El Peruano**, demostramos que las mujeres independientes enfrentan una **brecha salarial ajustada de $-37.89\%$** y que el **$86.3\%$** del autoempleo opera en la informalidad tributaria (sin RUC).

| Dimensión Analizada | Hallazgo Empírico (Tareas 1 y 2) | Fuente Oficial Integrada |
| :--- | :--- | :--- |
| **Brecha Salarial de Género** | **$-37.89\%$** en ingresos laborales (`INGTOT`) controlando por educación, edad y sector | INEI — Microdatos EPEN (2022–2025) |
| **Informalidad Tributaria** | **$86.3\%$** de trabajadores independientes sin Registro Único de Contribuyentes (RUC) | INEI — Microdatos EPEN (2022–2025) |
| **Serie Mensual IPC (48 meses)** | Extracción granular mensual (`Ene.2022–Dic.2025`) para deflactar ingresos nominales | BCRPData API Oficial (`PN01270PM`) |
| **Vulnerabilidad y Normativa** | **$52.51\%$** empleo vulnerable femenino vs. **$43.44\%$** masculino + **19 normas legales** | OIT (ILOSTAT) + *El Peruano* (`pdfs_normas/`) |

---

## 2. Propuesta de Trabajo Final: NLP e IA Generativa Aplicada

Para transformar nuestro diagnóstico cuantitativo (Tarea 1) y nuestro corpus de datos y normas legales (Tarea 2) en una herramienta accionable de **Ciencias Sociales y Gestión Pública**, proponemos desarrollar un sistema híbrido de **Procesamiento de Lenguaje Natural (NLP)** y **Generación Aumentada por Recuperación (RAG)**:

* 🧠 **Módulo 1 · Clasificación Semántica de Ocupaciones (Embeddings + Clustering):** Uso de modelos de embeddings para agrupar las glosas ocupacionales y actividades económicas (`C309_COD` de la EPEN) según su nivel de digitalización, precariedad y potencial de formalización.
* 📜 **Módulo 2 · Extracción Estructurada de Barreras Legales (LLMs):** Procesamiento automatizado de las resoluciones del MTPE y decretos sobre RUC extraídos del *Diario Oficial El Peruano* (`data/pdfs_normas/`) para mapear requisitos y costos de cumplimiento.
* 🤖 **Módulo 3 · Copiloto de Política Pública y Formalización (Sistema RAG):** Asistente conversacional alimentado con nuestros resultados econométricos deflactados con el BCRP (2022–2025) y normativa vigente, capaz de generar recomendaciones focalizadas con enfoque de género para gestores públicos (MTPE, PRODUCE, gobiernos regionales).

---

## 3. Arquitectura y Organización del Repositorio

| Ruta / Archivo | Tipo | Descripción y Contenido |
| :--- | :---: | :--- |
| 📄 `README.md` | Documentación | Propuesta metodológica, hallazgos empíricos y guía del proyecto |
| 📁 `notebooks/01_EDA_Econometria_EPEN_2022_2025.ipynb` | Código (Tarea 1) | Limpieza de microdatos, análisis exploratorio y modelos MCO / Logit |
| 📁 `notebooks/02_WebScraping_APIs_EPEN_BCRP_OIT.ipynb` | Código (Tarea 2) | Web scraping (`Selenium` + `BeautifulSoup`) y APIs REST (`BCRPData` / `OIT`) |
| 📁 `notebooks/03_NLP_RAG_Copiloto_Politicas_Publicas.ipynb` | Código (Final) | Pipeline de embeddings ocupacionales, chunking normativo y sistema RAG |
| 📊 `data/01_datos_abiertos_epen_links.csv` | Dataset | Catálogo de **104 enlaces** extraídos de Datos Abiertos (EPEN 2022–2025) |
| 📊 `data/02_validacion_epen_tarea1.csv` | Dataset | Auditoría de **1,825,761 registros** y verificación de las 11 variables clave |
| 📊 `data/BCRP_IPC_TipoCambio_2022_2025.xlsx` | Dataset (Excel) | Libro oficial del BCRP con serie mensual (48 meses) y deflactor anual |
| 📊 `data/04_datos_oficiales_empleo_normas.csv` | Dataset | **35 registros** consolidados (16 indicadores OIT + 19 normas *El Peruano*) |
| 📂 `data/pdfs_normas/` | Corpus Legal | **12 documentos reales** descargados del *Diario Oficial El Peruano* |
| 📑 `docs/Presentacion_Tarea2_Beamer.pdf` | Presentación | Diapositivas ejecutivas de la Tarea Calificada 2 |

---

## 4. Hoja de Ruta de Ejecución (Trabajo Final)

> [!TIP]
> **Reproducibilidad:** Todos los notebooks están diseñados para ejecutarse directamente en **Google Colab** utilizando los insumos exportados en la carpeta `/data`.

1. **Fase 1 (Completada):** Diagnóstico econométrico y regresiones MCO/Logit en EPEN 2022–2025 ($n = 295,813$) — *Tarea Calificada 1*.
2. **Fase 2 (Completada):** Automatización mediante Web Scraping y APIs REST (EPEN, BCRPData, OIT y *El Peruano*) — *Tarea Calificada 2*.
3. **Fase 3 (En curso):** Implementación de embeddings semánticos sobre ocupaciones independientes e indexación vectorial de `data/pdfs_normas/`.
4. **Fase 4 (Entrega Final):** Despliegue del prototipo de Copiloto RAG para diseño de políticas públicas y evaluación de respuestas.
