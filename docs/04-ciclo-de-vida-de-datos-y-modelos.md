# 04. Relación entre el ciclo de vida de los datos y el ciclo de vida del modelo

## 1. Propósito

Un sistema de Machine Learning depende tanto de los datos como del modelo que se construye a partir de ellos. Por eso, el flujo de trabajo debe considerar dos ciclos relacionados:

- El **ciclo de vida de los datos**, que cubre su obtención, preparación, transformación, almacenamiento y consumo.
- El **ciclo de vida del modelo**, que cubre su entrenamiento, evaluación, registro, despliegue, inferencia y mantenimiento.

El laboratorio permite observar la conexión entre ambos ciclos en una implementación pequeña y contenerizada.

## 2. Ciclo de vida de los datos

| Etapa | Descripción | Aplicación en el laboratorio |
|---|---|---|
| Ingesta | Obtención de los datos desde una fuente. | Se carga el dataset Breast Cancer incluido en Scikit-learn. |
| Exploración | Comprensión de atributos, etiquetas y distribución. | Se trabaja con las características y la variable objetivo del dataset. |
| Preparación | Organización de los datos para el entrenamiento. | Se separan las características (`X`) y la etiqueta (`y`). |
| Transformación | Conversión de los datos al formato adecuado para el modelo. | El pipeline aplica `StandardScaler` antes del clasificador. |
| División | Separación de datos para entrenar y evaluar. | Se utiliza una división de entrenamiento y prueba de 80/20, con `random_state=123` y estratificación. |
| Consumo | Entrega de datos a un proceso que los utiliza. | El archivo `test.csv` se envía al endpoint de inferencia. |

## 3. Ciclo de vida del modelo

| Etapa | Descripción | Aplicación en el laboratorio |
|---|---|---|
| Entrenamiento | Ajuste del algoritmo con datos de entrenamiento. | Se entrena un `RandomForestClassifier`. |
| Evaluación | Medición del desempeño con datos separados. | Se calculan métricas de exactitud para entrenamiento y prueba. |
| Seguimiento | Registro de ejecuciones y resultados. | MLflow Tracking conserva el experimento, el Run y las métricas. |
| Persistencia | Almacenamiento del modelo entrenado. | MLflow guarda el modelo como artefacto. |
| Registro | Incorporación del modelo al catálogo de modelos. | Se registra el modelo en Model Registry. |
| Versionamiento y asignación | Identificación de versiones y referencias funcionales. | Se crea una versión y se asigna el alias `Staging`. |
| Despliegue | Puesta a disposición del modelo para su consumo. | MLflow Model Serving carga el modelo registrado. |
| Inferencia | Generación de predicciones sobre nuevos datos. | La API `/invocations` recibe los datos y devuelve resultados. |

## 4. Cómo se conectan ambos ciclos

```mermaid
flowchart TD
    A[Fuente de datos] --> B[Ingesta]
    B --> C[Exploración y preparación]
    C --> D[Transformación]
    D --> E[División entrenamiento y prueba]
    E --> F[Entrenamiento del modelo]
    F --> G[Evaluación]
    G --> H{¿Resultado aceptable?}
    H -- No --> I[Revisar datos o configuración]
    I --> C
    H -- Sí --> J[Tracking y artefactos]
    J --> K[Registro y versión del modelo]
    K --> L[Alias Staging]
    L --> M[Despliegue]
    M --> N[API de inferencia]
    N --> O[Nuevos datos y predicciones]
```

La calidad de los datos influye directamente en el resultado del entrenamiento. La evaluación permite decidir si el modelo está en condiciones de continuar hacia el registro y despliegue. Una vez desplegado, el servicio consume nuevos datos que deben mantener el formato esperado.

## 5. Importancia de la separación

Separar los ciclos ayuda a identificar responsabilidades:

- Un problema en la ingesta o preparación puede afectar la calidad del modelo.
- Una nueva ejecución de entrenamiento puede producir un resultado diferente.
- El Tracking permite comparar ejecuciones y revisar sus métricas.
- El Registry permite identificar qué versión está disponible para el despliegue.
- El serving desacopla el consumo del modelo del proceso que lo entrenó.

## 6. Qué demuestra este laboratorio y qué no

El ejercicio demuestra un flujo básico de preparación, entrenamiento, evaluación, registro, versionamiento, despliegue e inferencia.

No implementa un pipeline completo de producción para monitorear la calidad de datos, detectar deriva (*data drift* o *concept drift*), recolectar etiquetas reales, disparar reentrenamientos automáticos o aprobar promociones a producción. Esos serían pasos posteriores para ampliar la solución hacia un entorno MLOps más completo.
