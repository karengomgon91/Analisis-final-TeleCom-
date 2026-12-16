# Analisis-final-TeleCom-
Análisis exploratorio, diagnóstico de calidad y limpieza de datos de **ConnectaTel** (operador de telecomunicaciones en América Latina) para comprender el comportamiento de consumo de sus clientes, segmentarlos por edad y nivel de uso, detectar valores atípicos.
Datasets utilizados
El análisis integra tres fuentes de datos alojadas en el repositorio del proyecto (`/datasets/`):

| Archivo | Registros | Descripción | Variables principales |
| :--- | :---: | :--- | :--- |
| `users_latam.csv` | 4,000 | Información demográfica, plan contratado y estado de suscripción de los usuarios. | `user_id`, `first_name`, `last_name`, `age`, `city`, `reg_date`, `churn_date`, `plan` |
| `usage.csv` | 40,000 | Registros individuales de eventos de llamadas y mensajes de texto. | `id`, `user_id`, `type` (`call` / `text`), `date`, `duration`, `length` |
| `plans.csv` | 2 | Catálogo de tarifas y beneficios incluidos por plan (`basico` y `premium`). | `plan_name`, `messages_included`, `gb_per_month`, `minutes_included`, `usd_monthly_pay`, `usd_per_gb`, `usd_per_message`, `usd_per_minute` |

---

## Etapas del análisis realizadas
1. **Conocimiento de los datos:** Inspección inicial de dimensiones, tipos de datos, estadísticas descriptivas (`info()`, `describe()`), conteo de valores únicos y detección de inconsistencias estructurales[cite: 1].
2. **Diagnóstico de valores ausentes:** Cuantificación de valores nulos y códigos centinela (`"?"` en `city`, `-999` en `age`), validación de rangos de fechas (detección de registros en `2026` fuera del corte `2024`) y clasificación de mecanismos de ausencia (MAR/estructural en `duration` y `length` según el tipo de evento)[cite: 1].
3. **Transformación y limpieza de datos:**
   - Conversión de códigos centinela a valores nulos (`pd.NA` / `np.nan`)[cite: 1].
   - Imputación de `age` mediante la mediana (`47` años) y de `city` como `"Desconocido"`[cite: 1].
   - Estandarización de formatos de fecha (`datetime`) y filtrado/invalidación de fechas futuras en `reg_date`[cite: 1].
   - Creación de métricas agregadas por usuario (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`) y unión con la tabla de usuarios (`user_profile`)[cite: 1].
4. **Segmentación y análisis de patrones:** Evaluación de la distribución de clientes por plan (`64.88%` Básico vs. `35.13%` Premium), rangos de edad, intensidad de uso, tasa de cancelación (*churn*) y detección de *outliers* mediante visualización y rangos intercuartílicos (IQR)[cite: 1].
5. **Síntesis ejecutiva:** Formulación de hallazgos clave y recomendaciones estratégicas para la optimización de planes y prevención de *churn*[cite: 1].

---

## Cómo ejecutar el notebook

### Opción 1: Google Colab (recomendada)
1. Abre [Google Colab](https://colab.research.google.com/).
2. Selecciona **Archivo > Subir cuaderno** (o **GitHub** si el proyecto está alojado en un repositorio) y carga el archivo `.ipynb` del proyecto.
3. Verifica que las celdas iniciales tengan acceso a las URLs de los datasets o sube los archivos CSV a la carpeta de sesión si trabajas en local.
4. Ejecuta todas las celdas en orden desde el menú **Entorno de ejecución > Ejecutar todas** (`Ctrl + F9`).

### Opción 2: Ejecución local (Jupyter Notebook / VS Code)
1. Asegúrate de tener instalado **Python 3.9+** y las librerías necesarias:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
