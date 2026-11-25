# 03. Guía de reproducción del laboratorio

Esta guía describe cómo ejecutar las dos variantes del laboratorio en un entorno local con Docker.

## 1. Requisitos

- Linux, macOS o Windows con un entorno compatible con Docker.
- Docker instalado y en ejecución.
- Docker Compose disponible mediante `docker compose`.
- Git y una terminal.
- Puertos `8000` y `1234` disponibles, de acuerdo con la configuración incluida.

Para el flujo contenerizado no es necesario instalar localmente las dependencias Python de entrenamiento.

## 2. Obtener el proyecto

Clona el repositorio de la organización o entra al directorio del proyecto:

```bash
git clone <URL_DEL_REPOSITORIO>
cd <DIRECTORIO_DEL_REPOSITORIO>
```

Si ya tienes el proyecto, ubícate en su directorio raíz.

## 3. Revisar los archivos principales

```bash
ls
```

Los archivos relevantes son:

- `Dockerfile`
- `docker-compose-no-registry.yml`
- `docker-compose.yml`
- `requirements.txt`
- `clf-train.py`
- `clf-train-registry.py`
- `runServer.sh`
- `serveModel.sh`
- `predict.sh`

Si los scripts no tienen permiso de ejecución, puedes habilitarlo:

```bash
chmod +x runServer.sh serveModel.sh predict.sh
```

## 4. Variante A: entrenamiento y serving sin Registry

Esta primera modalidad entrena el modelo, guarda el artefacto y lo utiliza desde el servicio de inferencia.

### 4.1 Construir e iniciar los contenedores

```bash
docker compose -f docker-compose-no-registry.yml up --build
```

Observa los logs para confirmar que el entrenamiento finaliza y que el servicio de inferencia queda disponible.

### 4.2 Verificar el artefacto

El entrenamiento genera el modelo en la ubicación configurada por el proyecto, que en este laboratorio se maneja como `clf-model`.

La estructura interna puede variar según la versión de MLflow. Entre los archivos habituales de un modelo MLflow están `MLmodel`, `model.pkl`, `requirements.txt` y archivos de entorno.

### 4.3 Ejecutar inferencia

Desde otra terminal, en la raíz del repositorio:

```bash
./predict.sh test.csv
```

También se puede consumir el endpoint directamente:

```bash
curl http://localhost:1234/invocations \
  -H 'Content-Type: text/csv' \
  --data-binary @test.csv
```

La respuesta contiene las predicciones para las filas enviadas.

### 4.4 Detener el entorno

```bash
docker compose -f docker-compose-no-registry.yml down
```

## 5. Variante B: Tracking Server y Model Registry

Esta modalidad incorpora el seguimiento de experimentos y el registro de modelos.

### 5.1 Construir e iniciar el entorno

```bash
docker compose -f docker-compose.yml up --build
```

Espera a que los servicios estén disponibles. Si el entrenamiento se ejecuta como parte del Compose, revisa sus logs para confirmar que finaliza sin errores.

### 5.2 Abrir la interfaz de MLflow

En el navegador:

```text
http://localhost:8000
```

Verifica que exista el experimento `my-experiment` y que contenga una ejecución del entrenamiento.

### 5.3 Revisar métricas

En la ejecución revisa las métricas registradas por el script:

- `accuracy_train`
- `accuracy_test`

Los valores concretos deben tomarse de la ejecución observada en la interfaz.

### 5.4 Revisar el modelo registrado

En la sección de modelos, localiza el modelo registrado por el script. En esta implementación se utiliza el nombre `clf-model`.

Comprueba que exista una versión y que el alias `Staging` apunte a esa versión.

La referencia utilizada por el serving es:

```text
models:/clf-model@Staging
```

### 5.5 Comprobar el servicio de inferencia

En otra terminal:

```bash
docker compose -f docker-compose.yml ps
```

Verifica que el servicio de inferencia esté activo y que el puerto publicado corresponda a la configuración del proyecto.

### 5.6 Ejecutar predicciones

```bash
./predict.sh test.csv
```

O directamente:

```bash
curl http://localhost:1234/invocations \
  -H 'Content-Type: text/csv' \
  --data-binary @test.csv
```

La respuesta debe contener las predicciones del modelo registrado.

### 5.7 Detener el entorno

```bash
docker compose -f docker-compose.yml down
```

## 6. Solución de problemas frecuentes

### El puerto ya está ocupado

Comprueba qué proceso utiliza el puerto correspondiente y detén ese proceso o modifica el mapeo de puertos en Docker Compose.

### El contenedor de inferencia no puede encontrar el modelo

Verifica que:

- El entrenamiento haya terminado correctamente.
- El modelo esté registrado en MLflow.
- El alias `Staging` esté asignado a una versión.
- El servicio de inferencia tenga configurada la URI del Tracking Server correcta.
- Los contenedores se comuniquen mediante el nombre de servicio y el puerto interno correspondiente, no mediante `localhost`.

### No se puede conectar a MLflow

Revisa los logs:

```bash
docker compose -f docker-compose.yml logs
```

Confirma que el servidor MLflow esté activo y que la URI de seguimiento configurada en el entrenamiento y serving sea accesible desde los contenedores.

### El script de predicción no encuentra `test.csv`

Comprueba que el archivo exista en el directorio desde el que ejecutas el script:

```bash
ls -l test.csv
```

El archivo debe tener el formato y las columnas esperados por el modelo.

### Consultar logs de un servicio

```bash
docker compose -f docker-compose.yml logs <NOMBRE_DEL_SERVICIO>
```

El nombre debe coincidir con el declarado en `docker-compose.yml`.

## 7. Evidencias recomendadas

Guardar capturas en `img/` para demostrar:

1. Construcción e inicio de los contenedores.
2. Ejecución del entrenamiento.
3. Artefacto del modelo generado.
4. Respuesta de inferencia sin Registry.
5. Experimento y ejecución en MLflow.
6. Métricas registradas.
7. Modelo y versión en Model Registry.
8. Alias `Staging`.
9. Respuesta de inferencia con Registry.

## 8. Limpieza

Para detener y eliminar los contenedores y redes creados por Compose:

```bash
docker compose -f docker-compose.yml down
docker compose -f docker-compose-no-registry.yml down
```

No agregues `-v` si deseas conservar los volúmenes persistentes. Antes de eliminar directorios de artefactos o bases de datos, verifica que no contengan resultados que quieras conservar.
