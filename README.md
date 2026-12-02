<div align="center">

# 📊 Brechas de Género e Informalidad en Trabajadores Independientes del Perú (2022–2025)
### *Arquitectura Híbrida: Econometría Aplicada, Web Scraping e IA Generativa (NLP + RAG)*

[![PUCP](https://shields.io)](https://pucp.edu.pe)
[![Python](https://shields.io)](https://python.org)
[![Google Colab](https://shields.io)](https://google.com)
[![Statsmodels](https://shields.io)](https://statsmodels.org)
[![Selenium](https://shields.io)](https://selenium.dev)

**Programa de Especialización en IA Generativa — Pontificia Universidad Católica del Perú (PUCP)**  
**Curso:** Fundamentos de Programación para IA Generativa  

</div>

---

## 👥 Equipo de Investigación

| Integrante | Correo Electrónico | Especialidad | Rol en el Proyecto |
| :--- | :--- | :--- | :--- |
| **Miguel Andre Chata Vilca** | `mchata@pucp.edu.pe` | Sociología | Análisis sociolaboral, modelado econométrico (Tarea 1) y diseño de prompts |
| **Waldo Morales Paredes** | `waldomp77@gmail.com` | Economía | Web Scraping/APIs (Tarea 2), arquitectura NLP/RAG y gestión en GitHub |

---

## 1. Síntesis Empírica Integrada (Tareas Calificadas 1 y 2)

> [!IMPORTANT]
> **Hallazgo Central:** Tras auditar **1,825,761 registros** de la Encuesta Permanente de Empleo Nacional (**EPEN 2022–2025**, con $n = 295,813$ trabajadores independientes) e integrar series oficiales del **BCRP, OIT y Diario Oficial El Peruano**, demostramos que las mujeres independientes enfrentan una **penalización salarial ajustada de $-37.89\%$** y que el **$86.3\%$** del autoempleo opera en la informalidad tributaria (sin RUC).

| Dimensión Analizada | Evidencia Cuantitativa (Tareas 1 y 2) | Fuente Oficial Integrada |
| :--- | :--- | :--- |
| **Brecha Salarial Ajustada** | **$-37.89\%$** en ingresos laborales ($\beta = -0.4762, p < 0.001$) a igualdad de capital humano y sector | INEI — Microdatos EPEN (2022–2025) |
| **Techo de Cristal Educativo** | La brecha pasa de **$1.87\%$** (sin nivel) a **$34.18\%$** (universitaria) y **$34.38\%$** (posgrado) | INEI — Microdatos EPEN (2022–2025) |
| **Informalidad Tributaria** | **$86.3\%$** opera sin RUC; formalizarse como Persona Jurídica eleva el log-ingreso en **$+0.9822$** | INEI — Microdatos EPEN (2022–2025) |
| **Deflactor Macroeconómico** | **48 meses** de IPC (`Ene.2022–Dic.2025`, deflactor base 2025) para expresar `INGTOT` en soles reales | BCRPData API (`PN01270PM`) |
| **Vulnerabilidad y Marco Legal** | **$52.51\%$** empleo vulnerable femenino vs. **$43.44\%$** masculino (2025) + **19 normas legales** | OIT (ILOSTAT) + *El Peruano* (`data/`) |

---

## 2. Especificación Econométrica del Modelo Principal (Tarea 1)

Para corregir la fuerte asimetría derecha de los ingresos laborales (mediana de **S/ 803** frente a media de **S/ 1,064.81**) y estimar la brecha condicional de género, se especificó una **ecuación de Mincer log-lineal** estimada por Mínimos Cuadrados Ordinarios con errores estándar robustos a heterocedasticidad (**HC1**):

$$\ln(\text{Ingreso}_{i}) = \beta_0 + \beta_1 \text{Mujer}_i + \beta_2 \text{Edad}_i + \beta_3 \text{Edad}_i^2 + \sum \gamma_k \text{Educación}_{ik} + \sum \delta_j \text{Sector}_{ij} + \sum \theta_m \text{SUNAT}_{im} + \lambda \text{Urbano}_i + \mu_d + \tau_t + \varepsilon_i$$

### 📊 Ecuación Estimada (Modelo 4 — Especificación Completa)

$$\widehat{\ln(\text{Ingreso})} = 5.0790 - \mathbf{0.4762}\,(\text{Mujer}) + 0.0668\,(\text{Edad}) - 0.0007\,(\text{Edad}^2) + \text{Controles}_{\text{Educ, Sector, RUC, Área, Dpto, Año}}$$

* **Interpretación Exacta de Género:** Dado el tamaño del parámetro, aplicando la transformación exacta $(e^{-0.4762} - 1) \times 100$, se obtiene una brecha condicional de **$-37.89\%$** ($z = -112.51, p < 0.001$).
* **Perfil de Capital Humano (Mincer):** Los retornos de la experiencia crecen a tasas decrecientes hasta alcanzar un máximo a los **47.7 años** $\left(-\frac{0.0668}{2 \times (-0.0007)}\right)$.
* **Validación y Ajuste:** $N = 295,813$ | $R^2 = 0.3158$ ($R^2_{\text{test}} = 0.3209$ en validación 80/20) | $F(50, 295762) = 2,667$ ($p < 0.001$).

### Evolución Comparativa de Especificaciones

| Especificación Econométrica | Coef. Mujer ($\beta$) | Brecha Exacta (%) | $R^2$ | AIC |
| :--- | :---: | :---: | :---: | :---: |
| **M1:** Brecha bruta (`log_ingreso ~ mujer`) | $-0.4510^{***}$ | $-36.30\%$ | $0.0436$ | $871,822$ |
| **M2:** + Capital humano (`edad`, `edad²`, `educación`) | $-0.4066^{***}$ | $-33.41\%$ | $0.1606$ | $833,261$ |
| **M3:** + Estructura productiva (`sector`, `registro_sunat`) | $-0.4856^{***}$ | $-38.47\%$ | $0.2865$ | $785,204$ |
| **M4:** Modelo completo (`+ área`, `departamento`, `año`) | **$-0.4762^{***}$** | **$-37.89\%$** | **$0.3158$** | **$772,863$** |

---

## 3. Arquitectura del Pipeline (De los Microdatos al Sistema RAG)

```mermaid
flowchart LR
    subgraph F1[Fase 1: Econometría EPEN]
        A[INEI EPEN 2022-2025<br/>n = 295,813] --> B[EDA + Mapas GeoPandas<br/>+ Regresión Mincer HC1]
    end
    subgraph F2[Fase 2: Extracción Automatizada]
        C[Selenium + BS4<br/>Catálogo & ZIP INEI] --> D[Dataset Consolidado<br/>+ Deflactor IPC BCRP]
        E[API OIT + El Peruano<br/>19 Normas / 12 Docs] --> D
    end
    subgraph F3[Fase 3 y 4: IA Generativa - Trabajo Final]
        B --> F[Embeddings Ocupacionales<br/>& Indexación Vectorial]
        D --> F
        F --> G[🤖 Copiloto RAG<br/>Políticas Públicas con Enfoque de Género]
    end
```

### Propuesta de Trabajo Final: NLP e IA Generativa Aplicada

* 🧠 **Módulo 1 · Clasificación Semántica de Ocupaciones (Embeddings + Clustering):** Agrupación mediante embeddings de las glosas ocupacionales y actividades económicas (`C309_COD` de la EPEN) según su nivel de digitalización, precariedad y potencial de formalización.
* 📜 **Módulo 2 · Extracción Estructurada de Barreras Legales (LLMs):** Procesamiento automatizado de las resoluciones del MTPE y decretos sobre RUC extraídos del *Diario Oficial El Peruano* (`data/*.txt`) para mapear requisitos y costos de cumplimiento.
* 🤖 **Módulo 3 · Copiloto de Política Pública y Formalización (Sistema RAG):** Asistente conversacional alimentado con nuestros resultados econométricos deflactados con el BCRP (2022–2025) y normativa vigente, capaz de generar recomendaciones focalizadas para gestores públicos (MTPE, PRODUCE, gobiernos regionales).

---

## 4. Organización del Repositorio

| Ruta / Archivo | Tipo | Descripción y Contenido |
| :--- | :---: | :--- |
| 📄 `README.md` | Documentación | Propuesta metodológica, ecuación econométrica, hallazgos y arquitectura |
| 📁 `notebooks/Tarea_1_Brecha de Género_Independientes_EPEN_2022_2025.ipynb` | Código (Tarea 1) | Limpieza de microdatos, análisis exploratorio, mapas y regresiones MCO (`HC1`) |
| 📁 `notebooks/Tarea_02.ipynb` | Código (Tarea 2) | Web scraping (`Selenium` + `BeautifulSoup`) y APIs REST (`BCRPData` / `OIT`) |
| 📁 `notebooks/03_NLP_RAG_Copiloto_Politicas_Publicas.ipynb` | Código (Final) | Pipeline de embeddings ocupacionales, chunking normativo y sistema RAG |
| 📊 `data/` | Datasets y Corpus | Catálogos de enlaces EPEN (`104`), validaciones (`1,825,761` reg.), series BCRP (`48` meses), indicadores OIT y `12` normas legales en `.txt`/`.pdf` |
| 📑 `docs/Tarea_02.pdf` | Presentación | Diapositivas ejecutivas de la Tarea Calificada 2 (Beamer) |

---

## 5. Hoja de Ruta de Ejecución

> [!TIP]
> **Reproducibilidad:** Todos los notebooks están diseñados para ejecutarse directamente en **Google Colab** utilizando los insumos exportados en la carpeta `/data`.

- [x] **Fase 1 (Completada):** Diagnóstico econométrico y regresiones MCO en EPEN 2022–2025 ($n = 295,813$) — *Tarea Calificada 1*.
- [x] **Fase 2 (Completada):** Automatización mediante Web Scraping y APIs REST (EPEN, BCRPData, OIT y *El Peruano*) — *Tarea Calificada 2*.
- [ ] **Fase 3 (En curso):** Implementación de embeddings semánticos sobre ocupaciones independientes e indexación vectorial de las normas en `/data`.
- [ ] **Fase 4 (Entrega Final):** Despliegue del prototipo de Copiloto RAG para diseño de políticas públicas y evaluación de respuestas.

