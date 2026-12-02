<div align="center">

<img src="https://demolab.com" alt="Typing SVG" />

# :bar_chart: Brechas de Género e Informalidad en Trabajadores Independientes del Perú (2022–2025)
### *Arquitectura Híbrida: Econometría Aplicada, Ingeniería de Datos e IA Generativa (NLP + RAG)*

[![PUCP](https://shields.io)](https://pucp.edu.pe)
[![Python](https://shields.io)](https://python.org)
[![Google Colab](https://shields.io)](https://google.com)
[![Econometria](https://shields.io)](https://statsmodels.org)
[![Scraping](https://shields.io)](https://selenium.dev)

**Programa de Especialización en IA Generativa — Pontificia Universidad Católica del Perú (PUCP)**  
**Curso:** Fundamentos de Programación para IA Generativa  

</div>

---

## :busts_in_silhouette: Equipo de Investigación

| Integrante | Correo Electrónico | Especialidad | Rol en el Proyecto |
| :--- | :--- | :---: | :--- |
| **Miguel Andre Chata Vilca** | `mchata@pucp.edu.pe` | ![Sociologia](https://shields.io) | Análisis sociolaboral, modelado econométrico y diseño de prompts |
| **Waldo Morales Paredes** | `waldomp77@gmail.com` | ![Economia](https://shields.io) | Web Scraping, integración de APIs, arquitectura NLP/RAG y GitHub |

---

## 1. Síntesis Empírica Integrada

> [!IMPORTANT]
> **Hallazgo Central:** Tras auditar **1,825,761 registros** de la Encuesta Permanente de Empleo Nacional (**EPEN 2022–2025**, con $n = 295,813$ trabajadores independientes) e integrar series oficiales del **BCRP, OIT y Diario Oficial El Peruano**, demostramos que las mujeres independientes enfrentan una **penalización salarial ajustada de $-37.89\%$** y que el **$86.3\%$** del autoempleo opera en la informalidad tributaria (sin RUC).

| Dimensión Analizada | Indicador Clave | Evidencia Cuantitativa | Fuente Oficial |
| :--- | :---: | :--- | :--- |
| **Brecha Salarial Ajustada** | ![Brecha](https://shields.io) | Penalización condicional ($\beta = -0.4762, p < 0.001$) a igualdad de capital humano y sector | INEI — EPEN (2022–2025) |
| **Techo de Cristal Educativo** | ![Posgrado](https://shields.io) | La brecha escala de **$1.87\%$** (sin nivel) a **$34.18\%$** (universitaria) y **$34.38\%$** (posgrado) | INEI — EPEN (2022–2025) |
| **Informalidad Tributaria** | ![Sin RUC](https://shields.io) | Formalizarse como Persona Jurídica eleva el log-ingreso en **$+0.9822$** | INEI — EPEN (2022–2025) |
| **Deflactor Macroeconómico** | ![IPC](https://shields.io) | Extracción mensual (`Ene.2022–Dic.2025`, base 2025) para expresar `INGTOT` en soles reales | BCRPData (`PN01270PM`) |
| **Vulnerabilidad y Marco Legal** | ![OIT](https://shields.io) | **$52.51\%$** empleo vulnerable femenino vs. **$43.44\%$** masculino + **19 normas legales** | OIT + *El Peruano* (`data/`) |

---

## 2. Especificación Econométrica del Modelo Principal

Para corregir la fuerte asimetría derecha de los ingresos laborales (mediana de **S/ 803** frente a media de **S/ 1,064.81**) y aislar la brecha condicional de género, se especificó una **ecuación de Mincer log-lineal** estimada por Mínimos Cuadrados Ordinarios con errores estándar robustos a heterocedasticidad (**HC1**):

$$\ln(\text{Ingreso}_{i}) = \beta_0 + \beta_1 \text{Mujer}_i + \beta_2 \text{Edad}_i + \beta_3 \text{Edad}_i^2 + \sum \gamma_k \text{Educación}_{ik} + \sum \delta_j \text{Sector}_{ij} + \sum \theta_m \text{SUNAT}_{im} + \lambda \text{Urbano}_i + \mu_d + \tau_t + \varepsilon_i$$

### :chart_with_upwards_trend: Ecuación Estimada (Modelo 4 — Especificación Completa)

$$\widehat{\ln(\text{Ingreso})} = 5.0790 - \mathbf{0.4762}\,(\text{Mujer}) + 0.0668\,(\text{Edad}) - 0.0007\,(\text{Edad}^2) + \text{Controles}_{\text{Educ, Sector, RUC, Área, Dpto, Año}}$$

* **Interpretación Exacta de Género:** Aplicando la transformación exponencial $(e^{-0.4762} - 1) \times 100$, se obtiene una brecha condicional de **$-37.89\%$** ($z = -112.51, p < 0.001$).
* **Perfil de Capital Humano (Mincer):** Los retornos de la experiencia crecen a tasas decrecientes hasta alcanzar un máximo a los **47.7 años** $\left(-\frac{0.0668}{2 \times (-0.0007)}\right)$.
* **Validación Cruzada:** $N = 295,813$ | $R^2 = 0.3158$ ($R^2_{\text{test}} = 0.3209$ en partición 80/20) | $F(50, 295762) = 2,667$ ($p < 0.001$).

### :clipboard: Evolución Comparativa de Especificaciones Econométricas

| Especificación del Modelo | Variables Incorporadas | Coef. Mujer ($\beta_1$) | Brecha Exacta | Ajuste ($R^2$) | Criterio AIC |
| :--- | :--- | :---: | :---: | :---: | :---: |
| :blue_square: **M1 · Línea Base** | `mujer` (brecha bruta sin controles) | $-0.4510^{***}$ | ![M1](https://shields.io) | `0.0436` | `871,822` |
| :yellow_square: **M2 · Capital Humano** | `+ edad + edad² + nivel_educativo` | $-0.4066^{***}$ | ![M2](https://shields.io) | `0.1606` | `833,261` |
| :orange_square: **M3 · Estructura Productiva** | `+ sector_economico + registro_sunat` | $-0.4856^{***}$ | ![M3](https://shields.io) | `0.2865` | `785,204` |
| :green_square: **M4 · Especificación Completa** | `+ area + departamento + anio` | $\mathbf{-0.4762^{***}}$ | ![M4](https://shields.io) | **`0.3158`** | **`772,863`** |

> *Nota: Errores estándar robustos HC1. $^{***}p < 0.001$. Categorías base: Hombre, Sin nivel educativo, Agropecuario/Pesca, Sin RUC, Rural, Amazonas, Año 2022.*

---

## 3. Arquitectura del Pipeline (De los Microdatos al Sistema RAG)

```mermaid
flowchart LR
    classDef econ fill:#1e3a8a,stroke:#3b82f6,stroke-width:2px,color:#ffffff;
    classDef scrap fill:#065f46,stroke:#10b981,stroke-width:2px,color:#ffffff;
    classDef rag fill:#581c87,stroke:#a855f7,stroke-width:2px,color:#ffffff;

    subgraph F1[Fase 1: Modelado Econometrico]
        A[INEI EPEN 2022-2025<br/>n = 295,813]:::econ --> B[EDA + Mapas GeoPandas<br/>+ Regresion Mincer HC1]:::econ
    end
    subgraph F2[Fase 2: Ingenieria de Datos]
        C[Selenium + BS4<br/>Catalogo y ZIP INEI]:::scrap --> D[Dataset Consolidado<br/>+ Deflactor IPC BCRP]:::scrap
        E[API OIT + El Peruano<br/>19 Normas / 12 Docs]:::scrap --> D
    end
    subgraph F3[Fases 3 y 4: IA Generativa]
        B --> F[Embeddings Ocupacionales<br/>e Indexacion Vectorial]:::rag
        D --> F
        F --> G[Copiloto RAG<br/>Politicas Publicas de Genero]:::rag
    end
```

### :gear: Arquitectura de Módulos de IA Generativa (Propuesta Final)

* :brain: **Módulo 1 · Clasificación Semántica de Ocupaciones (Embeddings + Clustering):** Agrupación mediante embeddings de las glosas ocupacionales y actividades económicas (`C309_COD` de la EPEN) según su nivel de digitalización, precariedad y potencial de formalización.
* :scroll: **Módulo 2 · Extracción Estructurada de Barreras Legales (LLMs):** Procesamiento automatizado de resoluciones del MTPE y decretos sobre RUC extraídos del *Diario Oficial El Peruano* (`data/*.txt`) para mapear requisitos y costos de cumplimiento.
* :robot: **Módulo 3 · Copiloto de Política Pública y Formalización (Sistema RAG):** Asistente conversacional alimentado con nuestros resultados econométricos deflactados con el BCRP (2022–2025) y normativa vigente, capaz de generar recomendaciones focalizadas para gestores públicos (MTPE, PRODUCE, gobiernos regionales).

---

## 4. Organización del Repositorio y Acceso Directo

| Ruta / Archivo | Módulo | Ejecución Rápida | Contenido Principal |
| :--- | :---: | :---: | :--- |
| :page_facing_up: [`README.md`](./README.md) | Docs | — | Propuesta metodológica, ecuación econométrica, hallazgos y arquitectura |
| :notebook: `notebooks/Tarea_1_Brecha...ipynb` | Econometría | [![Open In Colab](https://google.comassets/colab-badge.svg)](https://google.comgithub/waldomp77/Brechas-independientes-Per--IA) | Limpieza de microdatos EPEN, análisis exploratorio, mapas y regresiones MCO (`HC1`) |
| :notebook: [`notebooks/Tarea_02.ipynb`](./notebooks/Tarea_02.ipynb) | Scraping/APIs | [![Open In Colab](https://google.comassets/colab-badge.svg)](https://google.comgithub/waldomp77/Brechas-independientes-Per--IA/blob/main/notebooks/Tarea_02.ipynb) | Web scraping (`Selenium` + `BeautifulSoup`) y APIs REST (`BCRPData` / `OIT`) |
| :notebook: `notebooks/03_NLP_RAG...ipynb` | IA Generativa | [![Open In Colab](https://google.comassets/colab-badge.svg)](https://google.comgithub/waldomp77/Brechas-independientes-Per--IA) | Pipeline de embeddings ocupacionales, chunking normativo y sistema RAG |
| :bar_chart: [`data/`](./data) | Datasets | — | Catálogos EPEN (`104` enlaces), validaciones (`1,825,761` reg.), IPC BCRP (`48` meses), OIT y `12` normas |
