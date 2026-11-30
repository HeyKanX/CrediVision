# CrediVision · Versión final 1.0

Aplicación web en Flask para estimar la aprobación de solicitudes de crédito mediante modelos de Machine Learning. Incluye preparación del dataset, entrenamiento de modelos, comparación de métricas y autenticación de usuarios con SQL Server.

## Estado de la versión

La versión 1.0 reúne el flujo completo de CrediVision: acceso de usuarios, predicción, comparación de modelos, guardado de resultados, historial individual, detalle de registros y panel personal. La información de conexión permanece fuera del repositorio en el archivo local `.env`.

## Funcionalidades

- Registro, inicio y cierre de sesión.
- Predicción de una solicitud de crédito con Regresión Logística, Árbol de Decisión o Random Forest.
- Comparación de exactitud, precisión, sensibilidad, F1 y ROC-AUC.
- Historial personal con detalle de cada predicción guardada.
- Comparación de dos o tres predicciones para contrastar los modelos usados.
- Panel personal con resumen de actividad y modelo recomendado.
- Preparación y validación del dataset de origen.
- Carga de un CSV desde el panel para preparar el dataset y reentrenar los tres modelos.
- Conexión a SQL Server mediante autenticación de Windows.

## Estructura

```text
web_creditos/
├── app.py                   # Rutas y lógica de Flask
├── db.py                    # Conexión a SQL Server
├── crear_sqlserver.sql      # Esquema de base de datos
├── preparar_dataset.py      # Limpieza y normalización de datos
├── train_models.py          # Entrenamiento y métricas
├── loan_approval_dataset.csv
├── datos/
├── modelos/
├── static/
└── templates/
```

## Requisitos

- Python 3.11 o superior.
- SQL Server 2019 o superior.
- Controlador **ODBC Driver 18 for SQL Server**.

## Instalación

1. Crea y activa un entorno virtual:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

2. Instala las dependencias:

   ```powershell
   pip install -r requirements.txt
   ```

3. En SQL Server Management Studio, ejecuta `crear_sqlserver.sql` con una cuenta que pueda crear la base y sus tablas.

4. Copia `.env.example` con el nombre `.env` y ajusta la conexión si es necesario:

   ```powershell
   Copy-Item .env.example .env
   ```

   Para autenticación de Windows, configura por ejemplo:

   ```env
   SQL_AUTHENTICATION=windows
   SQL_SERVER=HEYKAN
   SQL_DATABASE=credivision
   SQL_DRIVER=ODBC Driver 18 for SQL Server
   SQL_ENCRYPT=yes
   SQL_TRUST_SERVER_CERTIFICATE=yes
   ```

5. Si necesitas regenerar los datos procesados y los modelos:

   ```powershell
   python preparar_dataset.py
   python train_models.py
   ```

6. Ejecuta la aplicación:

   ```powershell
   python app.py
   ```

   Abre `http://127.0.0.1:5000`, registra una cuenta e inicia sesión.

## Uso del software

1. **Crear una cuenta.** En la pantalla inicial selecciona **Regístrate**. Completa el nombre, usuario, correo y contraseña. La contraseña se guarda cifrada en SQL Server.

2. **Iniciar sesión.** Ingresa con el usuario o correo electrónico registrado. Las páginas de CrediVision requieren una sesión activa.

3. **Revisar el panel.** El resumen muestra el tamaño del dataset, la distribución de aprobaciones y las métricas principales de los tres modelos.

4. **Generar una predicción.** Abre **Nueva solicitud**, selecciona el modelo que deseas utilizar y completa los campos del perfil, condiciones del crédito y activos declarados. Al enviar el formulario se mostrará la clasificación y la probabilidad estimada de aprobación.

5. **Comparar modelos.** En **Comparar modelos** consulta las métricas de evaluación y la matriz de confusión de Regresión Logística, Árbol de Decisión y Random Forest para elegir el modelo más adecuado.

6. **Reentrenar con un CSV.** Desde el panel pulsa **Seleccionar CSV y reentrenar**. Elige un archivo `.csv` con las columnas fuente indicadas bajo el botón. `loan_id` es opcional; la etiqueta `loan_status` debe contener `Approved` o `Rejected`. La aplicación valida y prepara el archivo, entrena los tres modelos, actualiza métricas y recomendación, y conserva el dataset procesado como el activo. Un CSV inválido no reemplaza los artefactos actuales. El límite de carga es 25 MB.

7. **Consultar el historial.** Cada predicción se guarda automáticamente. En **Historial** puedes filtrar por resultado o modelo y abrir el detalle de cualquier registro.

8. **Comparar predicciones.** En el historial selecciona dos o tres registros y pulsa **Comparar seleccionadas**. Cuando los datos de entrada coinciden, la pantalla indica que se trata del mismo caso y recomienda el modelo según F1-score y ROC-AUC.

9. **Revisar tu actividad.** En **Mi actividad** encontrarás tus totales de predicciones, resultados aprobados/rechazados, modelo más utilizado y la recomendación actual.

10. **Cerrar sesión.** Utiliza el botón **Cerrar sesión** de la barra lateral al terminar de usar la aplicación.

## Base de datos

El esquema crea las tablas `usuarios`, `modelos` y `predicciones`. La aplicación usa `usuarios` para la autenticación, sincroniza las métricas de los modelos en `modelos` y guarda el historial personal en `predicciones`.

## Variables de entorno

| Variable | Descripción |
| --- | --- |
| `SQL_AUTHENTICATION` | `windows` para autenticación integrada o `sql` para autenticación SQL. |
| `SQL_SERVER` | Nombre o dirección del servidor SQL Server. |
| `SQL_DATABASE` | Nombre de la base de datos. |
| `SQL_DRIVER` | Controlador ODBC instalado. |
| `SQL_ENCRYPT` | Activa el cifrado de la conexión. |
| `SQL_TRUST_SERVER_CERTIFICATE` | Acepta el certificado del servidor durante el desarrollo local. |
| `FLASK_SECRET_KEY` | Clave usada para firmar sesiones de Flask. |

El archivo `.env` contiene configuración local y no debe subirse al repositorio.

## Preparación y evaluación sin fuga de información

El preprocesamiento conserva los valores faltantes y representa los valores fuera de rango como faltantes. Al entrenar, cada `Pipeline` ajusta la imputación y el resto del preprocesamiento solo con su partición de entrenamiento. La evaluación usa una división estratificada 80/20 con semilla 42. Además, se calcula validación cruzada estratificada de cinco pliegues únicamente dentro del 80 % de entrenamiento. La prueba final queda separada y se usa para reportar las métricas finales. La recomendación del modelo se basa en el F1 medio de validación cruzada; el ROC-AUC medio resuelve empates.

Después de actualizar el código, regenera los datos y los modelos para reemplazar artefactos de versiones anteriores:

```powershell
python preparar_dataset.py
python train_models.py
```

## Reentrenamiento con un CSV

La carga se realiza desde una sesión autenticada. El preparador exige las variables del dataset de crédito y la etiqueta `loan_status`; elimina duplicados, normaliza categorías, valida rangos y conserva los faltantes de predictores para imputarlos dentro del pipeline. El identificador `loan_id` puede omitirse y se genera automáticamente. Las columnas extra se excluyen.

Los modelos se entrenan primero en un directorio temporal. Solo si la preparación y el entrenamiento terminan correctamente se publican los nuevos artefactos, el JSON de métricas y el dataset procesado. Cada carga crea una versión identificable y actualiza la recomendación. Si la sincronización con SQL Server falla después del entrenamiento, el panel informa ese estado para que se pueda atender la conexión.
