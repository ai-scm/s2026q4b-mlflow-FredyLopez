# 05. Resultados y conclusiones

## 1. Resultado general

Se implementó un flujo de Machine Learning contenerizado con Docker y MLflow, utilizando el dataset Breast Cancer disponible en Scikit-learn y un clasificador Random Forest.

El laboratorio se ejecutó en dos modalidades:

1. Entrenamiento y serving a partir de un artefacto de modelo guardado localmente.
2. Entrenamiento con MLflow Tracking, registro del modelo en Model Registry y serving mediante el alias `Staging`.

En ambas modalidades se verificó el consumo del modelo a través de una API REST.

## 2. Resultados técnicos observados

| Verificación                    | Resultado esperado                                              |
| ------------------------------- | --------------------------------------------------------------- |
| Construcción de imágenes Docker | Los servicios se construyen correctamente.                      |
| Entrenamiento                   | El script finaliza y genera el modelo.                          |
| Artefacto local                 | El modelo queda guardado para la modalidad sin Registry.        |
| MLflow Tracking                 | Se visualiza el experimento `my-experiment` y una ejecución.    |
| Métricas                        | Se registran `accuracy_train` y `accuracy_test`.                |
| Model Registry                  | El modelo `clf-model` queda registrado con una versión.         |
| Alias                           | La versión correspondiente tiene el alias `Staging`.            |
| Serving                         | El servicio carga el modelo y expone el endpoint de inferencia. |
| Inferencia                      | La API devuelve predicciones al enviar `test.csv`.              |

Los valores numéricos de las métricas deben documentarse a partir de la ejecución real mostrada en la interfaz de MLflow. No se incluyen cifras estimadas.

## 3. Aprendizajes

### Docker y reproducibilidad

Docker permitió encapsular las dependencias y los procesos del laboratorio. Docker Compose facilitó ejecutar los componentes relacionados como servicios coordinados.

### Experiment Tracking

MLflow Tracking permitió centralizar información de las ejecuciones y consultar las métricas obtenidas durante el entrenamiento. Esto facilita comparar resultados y conservar evidencia del proceso.

### Model Registry

Model Registry permitió registrar el modelo y trabajar con versiones y alias. La referencia `models:/clf-model@Staging` desacopla al servicio de inferencia de una ruta fija del sistema de archivos.

### Serving e inferencia

MLflow Model Serving expuso el modelo mediante un endpoint HTTP. Esto permite que otros componentes consuman predicciones sin tener que ejecutar el código de entrenamiento.

### Relación entre datos y modelos

El ejercicio mostró que el resultado del modelo depende de la preparación de los datos y que el trabajo no termina con el entrenamiento: también es necesario evaluar, registrar, desplegar y mantener el modelo.

## 4. Conclusiones

1. MLOps extiende las prácticas de DevOps para considerar las particularidades de los datos y modelos de Machine Learning.
2. La contenerización ayuda a estandarizar el entorno de ejecución y separar responsabilidades.
3. MLflow Tracking proporciona trazabilidad sobre las ejecuciones y sus métricas.
4. Model Registry facilita administrar versiones y seleccionar qué modelo debe utilizar un servicio.
5. El serving mediante una API REST permite integrar el modelo con aplicaciones consumidoras.
6. El ciclo de vida de datos y el ciclo de vida del modelo están relacionados: los datos preparados alimentan el entrenamiento y los nuevos datos alimentan la inferencia.
