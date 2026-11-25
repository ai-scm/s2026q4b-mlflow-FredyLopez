# MLflow + Docker: del dato al modelo desplegado

Laboratorio práctico de **MLOps** que recorre el flujo desde la preparación de datos y el entrenamiento de un modelo de Machine Learning hasta su registro, despliegue y consumo mediante una API REST.

## Objetivo

Implementar un flujo reproducible de entrenamiento y serving utilizando Docker y MLflow. El laboratorio permite observar cómo se conectan el ciclo de vida de los datos y el ciclo de vida de un modelo, y cómo MLflow ayuda a gestionar experimentos, métricas, artefactos y versiones de modelos.

## ¿Qué se construyó?

El proyecto utiliza el conjunto de datos Breast Cancer incluido en Scikit-learn y entrena un clasificador `RandomForestClassifier` dentro de contenedores Docker. Se implementaron dos modalidades:

1. **Sin Model Registry:** el modelo se guarda como artefacto local de MLflow y luego se sirve desde esa ubicación.
2. **Con Model Registry:** el entrenamiento registra métricas y el modelo en MLflow; se asigna el alias `Staging` a una versión y el servicio de inferencia carga el modelo mediante ese alias.

En ambos casos, el modelo se expone mediante una API REST para recibir datos y devolver predicciones.

## Tecnologías

- **Python:** lenguaje utilizado para el entrenamiento y la lógica del modelo.
- **Scikit-learn:** preparación de datos, pipeline y algoritmo Random Forest.
- **MLflow:** seguimiento de experimentos, almacenamiento de artefactos, registro y serving de modelos.
- **Docker y Docker Compose:** construcción y ejecución de los servicios en contenedores.
- **SQLite:** backend de seguimiento configurado para el servidor MLflow de este laboratorio.
- **Bash y cURL:** ejecución de scripts y consumo de la API desde la terminal.

## Arquitectura general

```mermaid
flowchart TD
    A[Dataset Breast Cancer] --> B[Contenedor de entrenamiento]
    B --> C[Preparación y división de datos]
    C --> D[Pipeline: StandardScaler + Random Forest]
    D --> E[Modelo entrenado]
    E --> F[MLflow Tracking]
    F --> G[Experimento, Run, métricas y artefactos]
    G --> H[Model Registry]
    H --> I[Versión del modelo con alias Staging]
    I --> J[Contenedor MLflow Model Serving]
    J --> K[API REST /invocations]
    K --> L[Cliente: predict.sh o cURL]
    L --> M[Predicciones]
```

La modalidad sin Registry omite los componentes de Tracking Server y Model Registry para servir directamente el artefacto generado por el entrenamiento.

## Estructura del repositorio

Los nombres pueden variar ligeramente según la versión del repositorio base. La estructura funcional del laboratorio incluye:

```text
.
├── README.md
├── Dockerfile
├── docker-compose.yml
├── docker-compose-no-registry.yml
├── requirements.txt
├── clf-train.py
├── clf-train-registry.py
├── runServer.sh
├── serveModel.sh
├── predict.sh
├── docs/
│   ├── 01-introduccion-a-mlops.md
│   ├── 02-arquitectura.md
│   ├── 03-guia-de-reproduccion.md
│   ├── 04-ciclo-de-vida-de-datos-y-modelos.md
│   └── 05-resultados-y-conclusiones.md
└── img/
    └── evidencias y diagramas
```

## Requisitos previos

- Docker instalado y funcionando.
- Docker Compose disponible mediante `docker compose`.
- Git.
- Terminal Bash.
- Puerto `8000` disponible para la interfaz del servidor MLflow y puerto `1234` disponible para el servicio de inferencia, según la configuración del laboratorio.

No es necesario instalar localmente las dependencias de entrenamiento para ejecutar el flujo contenerizado.

## Ejecución rápida

### A. Entrenamiento y serving sin Model Registry

```bash
docker compose -f docker-compose-no-registry.yml up --build
```

Cuando los servicios estén disponibles, realiza una inferencia:

```bash
./predict.sh test.csv
```

Alternativamente:

```bash
curl http://localhost:1234/invocations \
  -H 'Content-Type: text/csv' \
  --data-binary @test.csv
```

### B. Flujo con Tracking Server y Model Registry

```bash
docker compose -f docker-compose.yml up --build
```

Abre la interfaz de MLflow en:

- http://localhost:8000

Verifica el experimento `my-experiment`, sus ejecuciones y métricas, y el modelo registrado con su versión y alias `Staging`.

Cuando el servicio de inferencia esté activo, realiza la predicción:

```bash
./predict.sh test.csv
```

O mediante cURL:

```bash
curl http://localhost:1234/invocations \
  -H 'Content-Type: text/csv' \
  --data-binary @test.csv
```

> Los comandos anteriores corresponden a los nombres y puertos utilizados en este laboratorio. Si se modifica Docker Compose o los scripts, deben actualizarse también estas instrucciones.

## Documentación

- [01. Introducción a MLOps](docs/01-introduccion-a-mlops.md)
- [02. Arquitectura](docs/02-arquitectura.md)
- [03. Guía de reproducción](docs/03-guia-de-reproduccion.md)
- [04. Ciclo de vida de datos y modelos](docs/04-ciclo-de-vida-de-datos-y-modelos.md)
- [05. Resultados y conclusiones](docs/05-resultados-y-conclusiones.md)

## Consideraciones

- El conjunto de datos Breast Cancer es un dataset de demostración incluido en Scikit-learn; no representa un sistema clínico ni debe utilizarse para decisiones médicas.
- Las métricas concretas deben consultarse en la ejecución registrada en MLflow. No se fijan valores en esta documentación porque dependen de la ejecución y de la configuración efectiva.
- Los archivos generados localmente, como bases SQLite, directorios de artefactos, modelos exportados y datos temporales, no deberían versionarse salvo que el ejercicio lo solicite expresamente.
- No se deben subir credenciales, tokens ni archivos `.env` con secretos al repositorio.

## Resultado

Al finalizar, el repositorio contiene un flujo contenerizado para entrenar un modelo, registrar y consultar experimentos, versionar modelos, asignar un alias de despliegue y consumir predicciones a través de una API REST.
