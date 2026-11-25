# 02. Arquitectura de la solución

## 1. Visión general

La solución está compuesta por contenedores Docker que ejecutan el entrenamiento, el servidor de seguimiento de MLflow y el servicio de inferencia. Docker Compose coordina los servicios y sus configuraciones.

Se implementaron dos variantes: una sin Model Registry y otra con Tracking Server y Model Registry.

## 2. Componentes

| Componente | Función |
|---|---|
| Dataset Breast Cancer | Proporciona las observaciones y etiquetas para el entrenamiento y evaluación. |
| `clf-train.py` | Prepara los datos, entrena el modelo y guarda el artefacto local. |
| `clf-train-registry.py` | Entrena y registra una ejecución, métricas y modelo en MLflow. |
| Dockerfile | Define la imagen y las dependencias de Python del proyecto. |
| `docker-compose-no-registry.yml` | Coordina la variante de entrenamiento y serving sin Registry. |
| `docker-compose.yml` | Coordina la variante con servidor MLflow y Registry. |
| MLflow Tracking Server | Recibe y almacena información de los experimentos y ejecuciones. |
| MLflow Model Registry | Administra modelos registrados, versiones y alias. |
| MLflow Model Serving | Carga el modelo y lo expone mediante HTTP. |
| `predict.sh` | Envía datos de prueba al endpoint de inferencia. |

Los nombres de servicios, rutas internas y volúmenes concretos se definen en los archivos Docker Compose y scripts del repositorio.

## 3. Variante sin Model Registry

```mermaid
flowchart TD
    A[Dataset Scikit-learn] --> B[Contenedor de entrenamiento]
    B --> C[clf-train.py]
    C --> D[Pipeline de preprocesamiento y Random Forest]
    D --> E[Modelo serializado como artefacto]
    E --> F[Directorio compartido / persistido]
    F --> G[Contenedor de serving]
    G --> H[HTTP /invocations]
    H --> I[Cliente predict.sh]
    I --> J[Predicciones]
```

En esta modalidad, el modelo se guarda en una ubicación de archivos que el servicio de inferencia puede consultar. Es una forma directa de demostrar entrenamiento y serving, aunque la selección y administración de versiones queda fuera de un registro centralizado.

## 4. Variante con Tracking Server y Model Registry

```mermaid
flowchart TD
    A[Dataset Scikit-learn] --> B[Contenedor de entrenamiento]
    B --> C[clf-train-registry.py]
    C --> D[Entrenamiento y evaluación]
    D --> E[MLflow Tracking Server]
    E --> F[Experiment y Run]
    F --> G[Métricas y artefactos]
    G --> H[MLflow Model Registry]
    H --> I[Versión registrada]
    I --> J[Alias Staging]
    J --> K[Contenedor de Model Serving]
    K --> L[HTTP /invocations]
    L --> M[Cliente]
    M --> N[Predicciones]
```

En esta variante, el entrenamiento informa sus resultados al servidor MLflow. El modelo se registra y se identifica mediante una referencia que utiliza el nombre del modelo y el alias:

```text
models:/clf-model@Staging
```

El servicio de inferencia utiliza esa referencia para cargar la versión asociada al alias.

## 5. Comunicación y puertos

En la configuración del laboratorio:

- La interfaz web de MLflow se consulta desde el host en `http://localhost:8000`.
- El servicio de inferencia se consume desde el host en `http://localhost:1234/invocations`.
- La comunicación entre contenedores debe utilizar los nombres de servicio y puertos internos definidos en Docker Compose. Dentro de un contenedor, `localhost` se refiere a ese mismo contenedor, no a los demás servicios.

Los puertos publicados pueden cambiar si se modifica el archivo Compose.

## 6. Persistencia

La configuración de volúmenes permite conservar datos generados por los contenedores en el entorno del proyecto. En la variante con Registry, el backend de seguimiento configurado utiliza SQLite y el servidor MLflow administra los artefactos según las rutas definidas en el Compose y en el script de arranque.

Para conservar los resultados entre reinicios, es importante que los volúmenes y rutas de backend/artifacts estén configurados de forma coherente.

## 7. Decisiones de diseño

1. **Contenerizar el entrenamiento y serving:** mantiene las dependencias dentro de imágenes Docker.
2. **Separar entrenamiento e inferencia:** permite ejecutar y actualizar cada responsabilidad de manera independiente.
3. **Incorporar Tracking:** hace posible consultar qué ejecución produjo los resultados y revisar sus métricas.
4. **Incorporar Registry:** proporciona versiones y alias para identificar el modelo que debe consumir el servicio.
5. **Exponer una API REST:** desacopla al consumidor del modelo y permite integrarlo desde otros sistemas.

## 8. Límites de esta arquitectura

Este es un laboratorio local y didáctico. Utiliza una configuración sencilla de almacenamiento y no implementa por completo prácticas de producción como autenticación, gestión de secretos, alta disponibilidad, monitoreo de deriva, aprobación formal de promociones, escalado, CI/CD o reentrenamiento automatizado.
