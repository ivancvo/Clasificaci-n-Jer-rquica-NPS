# Motor de Clasificación Jerárquica de Texto (NPS Analysis Engine)

Este repositorio contiene la implementación de un **Motor de Machine Learning Jerárquico** diseñado para automatizar el análisis y clasificación de comentarios de clientes (NPS/Feedback).

El sistema transforma datos no estructurados (texto libre) en insights accionables, reduciendo el tiempo de procesamiento manual de **días a segundos**.

## Arquitectura del Modelo: "Divide y Vencerás"

Para lograr alta precisión en múltiples temas, el sistema utiliza una estrategia de **Clasificación en Cascada (Cascade Classifier)**:

1.  **Nivel 1 (El Generalista):** Un modelo `LinearSVC` recibe el comentario crudo y predice la **Categoría Principal** (Ej: *Funcionamiento*, *Facturación*, *Atención*).
    * *Accuracy Promedio:* ~91%
2.  **Nivel 2 (Los Especialistas):** Basado en la predicción del Nivel 1, se activa dinámicamente un **Sub-modelo Especialista** entrenado exclusivamente para ese dominio.
    * *Ejemplo:* Si el tema es "Funcionamiento", se activa el especialista que distingue granularidades finas como "Inestabilidad", "Lentitud" o "Fallas de Cobertura".

> **Ventaja Técnica:** Esta arquitectura mitiga el desbalance de clases y permite una profundidad de análisis imposible de lograr con un modelo plano tradicional.

## Escalabilidad y Casos de Uso

Aunque el notebook de ejemplo demuestra la implementación con un dataset del segmento **Hogares**, la arquitectura es agnóstica al dominio.

Actualmente, este mismo motor lógico se utiliza para procesar múltiples líneas de negocio, simplemente re-entrenando los especialistas con sus respectivos datasets:
*  **Móviles:** Clasificación de PQR sobre señal, datos y roaming.
*  **Hogares:** Análisis de fibra óptica, televisión e instalación.
*  **Pymes:** Soporte especializado B2B.

##  Stack Tecnológico

* **Python** & **Pandas:** Procesamiento y limpieza de datos.
* **Scikit-Learn:** Implementación de algoritmos (LinearSVC) y vectorización (TF-IDF con n-grams).
* **Joblib:** Serialización y persistencia eficiente de modelos.
* **XlsxWriter:** Generación de reportes ejecutivos en Excel con formato condicional.

##  Resultados de Rendimiento

El modelo ha sido validado con datos históricos reales, obteniendo métricas robustas en las categorías de mayor impacto para el negocio:

| Modelo | Accuracy | F1-Score (Weighted) |
| :--- | :---: | :---: |
| **Modelo Principal (Router)** | **91%** | **0.91** |
| Especialista: Compras | 89% | 0.86 |
| Especialista: Funcionamiento | 81% | 0.75 |
| Especialista: Facturación | 82% | 0.71 |

##  Estructura del Proyecto

```text
├── NPS_model                                      # Código fuente del motor (Entrenamiento + Inferencia)
├── requirements.txt                              # Dependencias necesarias
└── README.md                                     # Documentación técnica
