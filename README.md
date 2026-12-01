# 📊 Arquitectura Híbrida (Econometría + Web Scraping + IA Generativa) para el Análisis de Brechas de Género e Informalidad en Trabajadores Independientes del Perú (2022–2025)

**Programa de Especialización en IA Generativa — Pontificia Universidad Católica del Perú (PUCP)**  
**Curso:** Fundamentos de Programación para IA Generativa  

### 👥 Integrantes del Equipo
* **Miguel Andre Chata Vilca** (`mchata@pucp.edu.pe`) — Sociología
* **Kathia Mercedes Ordoñez Porras** (`kathia.ordonez.porras@gmail.com`) — Economía
* **Waldo Morales Paredes** (`waldomp77@gmail.com`) — Economía

---

## 1. Planteamiento del Problema y Evidencia Previa (Tareas 1 y 2)
En el Perú, el autoempleo constituye el principal refugio laboral frente a la rigidez del sector formal, pero reproduce profundas desigualdades estructurales. A partir del procesamiento de **1,825,761 registros** de la **Encuesta Permanente de Empleo Nacional (EPEN 2022–2025)** del INEI (`n = 295,813` trabajadores independientes) y series macroeconómicas oficiales (BCRP, FMI y OIT), nuestro equipo demostró empíricamente:
1. **Brecha salarial de género:** Las mujeres independientes perciben ingresos **37.89% menores** que los hombres a igualdad de edad, nivel educativo, región y rama económica.
2. **Informalidad tributaria masiva:** El **86.3%** de los trabajadores independientes opera sin Registro Único de Contribuyentes (RUC).
3. **Erosión real y vulnerabilidad:** La inflación acumulada de **+10.48%** (2022–2025) exige deflactar los ingresos nominales (`INGTOT` a precios constantes de 2025), mientras que el **52.51%** de las mujeres ocupadas enfrenta empleo vulnerable frente al **43.44%** de los hombres (OIT).

---

## 2. Propuesta de Aplicación de NLP e IA Generativa (Trabajo Final)
Para escalar el diagnóstico econométrico hacia una herramienta accionable en **Ciencias Sociales y Gestión Pública**, proponemos desarrollar un sistema de **Procesamiento de Lenguaje Natural (NLP) y Generación Aumentada por Recuperación (RAG)** compuesto por tres módulos:

1. **Clasificación Semántica Ocupacional (Embeddings / NLP):** Agrupación semántica de las ocupaciones de independientes (`C309_COD` y glosas ocupacionales de la EPEN) según su nivel de digitalización, precariedad y potencial de formalización tributaria.
2. **Extracción Estructurada de Barreras Normativas (LLMs):** Procesamiento de dispositivos legales y regímenes tributarios peruanos (*Diario Oficial El Peruano* / SUNAT: NRUS, RER, RMT) para mapear requisitos y costos de cumplimiento.
3. **Copiloto de Política Pública y Formalización (Sistema RAG):** Asistente conversacional basado en LLM + base vectorial alimentado con nuestros resultados econométricos deflactados (EPEN 2022–2025) y normativa vigente, diseñado para responder consultas de gestores públicos (MTPE, PRODUCE, gobiernos locales) y generar recomendaciones focalizadas con cierre de brechas de género.

---

## 3. Estructura del Repositorio
```text
brechas-independientes-peru-ia/
├── README.md                                        # Propuesta metodológica del Trabajo Final
├── notebooks/
│   ├── 01_EDA_Econometria_EPEN_2022_2025.ipynb      # Tarea 1: Análisis estadístico y modelos MCO/Logit
│   ├── 02_WebScraping_APIs_EPEN_BCRP_OIT.ipynb      # Tarea 2: Scraping INEI/El Peruano + APIs FMI/OIT
│   └── 03_NLP_RAG_Copiloto_Politicas_Publicas.ipynb # Trabajo Final: Embeddings + RAG sobre independientes
├── data/
│   ├── 01_datos_abiertos_epen_links.csv             # 104 enlaces extraídos de Datos Abiertos (EPEN 2022-2025)
│   ├── 02_validacion_epen_tarea1.csv                # Validación de 1,825,761 registros y 11 variables clave
│   ├── 03_bcrp_ipc_deflactor.csv                    # Serie oficial IPC y Deflactor base 2025 = 1.0000
│   └── 04_datos_oficiales_empleo.csv                # Indicadores OIT por género y normativa El Peruano
└── docs/
    └── Presentacion_Tarea2_Beamer.pdf               # Presentación ejecutiva de la Tarea Calificada 2
```

---

## 4. Fuentes de Datos Oficiales Integradas
* **INEI / Plataforma Nacional de Datos Abiertos:** Microdatos anuales y diccionarios de la EPEN (2022–2025).
* **BCRP / FMI DataMapper API:** Índice de Precios al Consumidor (IPC), PBI real, tasa de desempleo y PBI per cápita del Perú.
* **OIT (ILOSTAT) / Banco Mundial API:** Tasas de empleo independiente y empleo vulnerable desagregadas por sexo.
* **Diario Oficial El Peruano:** Normativa laboral y tributaria aplicable al autoempleo y microempresas.
