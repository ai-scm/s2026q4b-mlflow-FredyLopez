# 01. Introducción a MLOps

## 1. Contexto

Un modelo de Machine Learning no termina cuando finaliza su entrenamiento. Para utilizarlo de manera confiable en una aplicación, también es necesario controlar los datos empleados, conservar el código y la configuración, evaluar el resultado, guardar el modelo, desplegarlo y observar su comportamiento.

**MLOps** reúne prácticas de ingeniería que permiten gestionar ese proceso de forma reproducible y colaborativa. Extiende principios de DevOps al trabajo con datos y modelos de Machine Learning.

## 2. DevOps y MLOps

DevOps busca mejorar la colaboración entre desarrollo y operaciones mediante automatización, integración, entrega y operación continua del software.

MLOps conserva esas ideas, pero incorpora elementos propios de Machine Learning:

| Aspecto | DevOps tradicional | MLOps |
|---|---|---|
| Unidad principal | Código y aplicación | Código, datos y modelo |
| Validación | Pruebas de software | Pruebas de software y evaluación del modelo |
| Versionamiento | Código y artefactos de software | Código, datos, parámetros y versiones del modelo |
| Seguimiento | Logs, métricas y disponibilidad | También experimentos, métricas predictivas y deriva |
| Despliegue | Aplicación o servicio | Servicio que carga y ejecuta un modelo |
| Mantenimiento | Correcciones y nuevas versiones | También reentrenamiento y reevaluación |

## 3. ¿Qué aporta MLflow?

MLflow es una plataforma de código abierto para gestionar distintas etapas del ciclo de vida de Machine Learning. En este laboratorio se utilizan principalmente estos componentes:

### MLflow Tracking

Permite registrar ejecuciones de entrenamiento (*runs*) dentro de experimentos. Una ejecución puede conservar métricas, parámetros, etiquetas y artefactos.

- **Experiment:** agrupa ejecuciones relacionadas.
- **Run:** representa una ejecución concreta.
- **Metrics:** valores numéricos utilizados para evaluar el resultado, como la exactitud.
- **Artifacts:** archivos producidos o asociados a una ejecución, por ejemplo el modelo.

En el script de entrenamiento de este laboratorio se registran las métricas `accuracy_train` y `accuracy_test`.

### MLflow Model Registry

Permite administrar modelos registrados y sus versiones. En lugar de depender exclusivamente de una ruta de archivos, el servicio puede solicitar una versión mediante una referencia del Registry.

En este ejercicio el modelo se registra y se le asigna el alias `Staging`.

### MLflow Model Serving

Permite exponer un modelo mediante un endpoint HTTP para recibir datos y devolver predicciones. En el laboratorio se consume el endpoint `/invocations`.

## 4. ¿Por qué utilizar Docker?

Docker empaqueta el entorno de ejecución y sus dependencias en imágenes. Esto reduce diferencias entre máquinas y permite ejecutar los componentes con una configuración controlada.

Docker Compose coordina los servicios que necesita el laboratorio, como el servidor MLflow, el entrenamiento y el servicio de inferencia.

La contenerización no garantiza por sí sola la reproducibilidad completa: también es necesario controlar versiones de dependencias, código, datos y configuración.

## 5. Conceptos clave

- **Entrenamiento:** proceso de ajuste del modelo utilizando datos.
- **Evaluación:** medición del desempeño con datos separados del entrenamiento.
- **Experimento:** agrupación lógica de ejecuciones.
- **Run:** registro de una ejecución de entrenamiento.
- **Artefacto:** archivo generado o almacenado durante el proceso.
- **Registro de modelos:** catálogo de modelos y sus versiones.
- **Versión:** instancia identificable de un modelo registrado.
- **Alias:** nombre asignado a una versión para referenciarla por su función, por ejemplo `Staging`.
- **Inferencia:** uso de un modelo entrenado para producir predicciones sobre nuevos datos.
- **Serving:** exposición del modelo mediante un servicio consumible por otros sistemas.

## 6. Aplicación en el laboratorio

El proyecto recorre dos alternativas. Primero guarda y sirve el modelo como artefacto local. Después incorpora MLflow Tracking y Model Registry para registrar las métricas, administrar la versión del modelo y desplegarlo utilizando el alias `Staging`.

La segunda alternativa representa un flujo más administrable, porque separa el entrenamiento del mecanismo utilizado para identificar la versión que consume el servicio.
