# Análisis de Evasión de Clientes (Churn) – TelecomX

## Descripción

Este proyecto tiene como objetivo analizar la evasión de clientes (Churn) en una empresa de telecomunicaciones.
A partir de un conjunto de datos en formato JSON, se realizó un proceso de extracción, transformación, limpieza y análisis de datos para identificar posibles factores asociados a la cancelación del servicio.

El análisis se realizó utilizando Python en un notebook de Google Colab.

---

## Proceso realizado

El desarrollo del proyecto se dividió en las siguientes etapas:

### 1. Extracción de datos

Se importaron los datos desde un archivo JSON utilizando la librería Pandas.

### 2. Transformación y limpieza

En esta etapa se realizaron las siguientes tareas:

* Normalización de los datos del archivo JSON.
* Conversión de variables a los tipos de datos adecuados.
* Identificación y eliminación de valores nulos.
* Verificación de inconsistencias en los datos.

Después del proceso de limpieza, el dataset final quedó compuesto por **7032 registros de clientes**.

### 3. Análisis exploratorio de datos

Se analizaron diferentes variables del dataset para identificar patrones relacionados con la evasión de clientes, incluyendo:

* Distribución de clientes que cancelan y que permanecen en la empresa.
* Evasión según tipo de contrato.
* Evasión según tipo de servicio de internet.
* Evasión según método de pago.
* Comparación de variables numéricas entre clientes que cancelan y los que permanecen.

---

## Tecnologías utilizadas

* Python
* Pandas
* Matplotlib
* Google Colab

---

## Autor

Dilan Polo
