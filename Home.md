# Titulo

## 1. Introducción 
En la actualidad, el análisis de datos y el mantenimiento predictivo de máquinas son de gran importancia dentro de un entorno industrial. Estos procesos de análisis permiten anticipar posibles fallos en la maquinaria mediante el estudio de datos históricos. De esta manera, es posible identificar patrones de comportamiento de las máquinas en diferentes situaciones lo que hace posible predecir su funcionamiento para reducir futuros errores y reducir costos de mantenimiento. 

El presente proyecto tiene como objetivo integrar y analizar diferentes conjuntos de datos relacionados con el funcionamiento de máquinas industriales, utilizando herramientas de procesamiento y visualización de datos en Python. Para ello, se empleó un dataset local en formato CSV con información de **máquinas y registros de errores**, así como un dataset remoto almacenado en una base de datos PostgreSQL con información de **telemetría de sensores**. 

Este datos se obtuvieron de parte del taller **"Azure ML Workshop"**  diseñado por Microsoft para aprendizaje de Machine Learning. El taller utiliza un escenario empresarial de mantenimiento predictivo centrado en la predicción de fallos en turbinas hidroeléctricas. (DeepWiki, 2025) 

Para el desarrollo del proyecto se utilizaron las librerías **Pandas**, **SQLAlchemy**, **Matplotlib** y **Seaborn** para realizar procesos de integración, análisis y visualización de datos dentro de un entorno **JupyterLab**. 

## 2. Marco teórico de las tecnologías/librerías usadas 

### 2.1 JupyterLab
JupyterLab es una aplicación de creación de cuadernos (notebooks) dentro de un entorno personalizable con capacidad de añadir funcionalidades mediante extensiones. Además, forma parte del Proyecto Jupyter, un gran proyecto paraguas cuyo objetivo es proporcionar herramientas (y estándares) para la informática interactiva mediante cuadernos computacionales. (JupyterLab,2026)

### 2.2 Pandas
Pandas es una biblioteca de código abierto diseñada para la manipulación y análisis de datos estructurados en Python. Tiene una gran capacidad para procesar datos de manera eficiente. El uso de tablas bidimensionales (dataframes) proporciona una gran flexibilidad al momento de la manipulación de datos teniendo la capacidad de agrupar y eliminar, realizar operaciones, detectar o reemplazar valores nulos. Esta librería permite adquirir dataset de diferentes tipos de archivos (.csv, .json, .html, etc.) para trabajar en su análisis.

Pandas en una librería ya establecida dentro del análisis de datos en Python por lo que existe una gran cantidad de tutoriales, casos de uso y una fuerte comunidad lo que ayudan a que su aprendizaje sea sencillo. 
### 2.3 PostgreSQL
PostgreSQL es un potente sistema de base de datos relacional-objeto de código abierto que utiliza y amplía el lenguaje SQL, combinado con numerosas funciones que permiten almacenar y escalar de forma segura las cargas de datos más complejas. 

PostgreSQL incluye numerosas funciones diseñadas para ayudar a los desarrolladores a crear aplicaciones, a los administradores a proteger la integridad de los datos y a crear entornos tolerantes a fallos, y para facilitar la gestión de los datos, independientemente del tamaño del conjunto de datos. (PostgreSQL, 2026)

### 2.4 Neon
Neon es una aplicación que ofrece PostgreSQL como servicio en la nube. Esta se basa en una arquitectura distribuida que separa el almacenamiento de la capacidad de computación, lo que permite alcanzar un  mayor rendimiento y escalabilidad. Neon está diseñado para ayudar a los equipos a crear aplicaciones escalables y fiables de una forma más rápida. (Neon, 2026)

### 2.5 SQLAlchemy 
SQLAlchemy es un conjunto de herramientas SQL y un mapeador objeto-relacional para Python que ofrece a los desarrolladores de aplicaciones toda la potencia y flexibilidad de SQL. Permite trabajar directamente desde Python con bases de datos SQL mediante un conjunto completo de patrones diseñados para un acceso a bases de datos eficiente y de alto rendimiento, adaptados a un lenguaje de dominio sencillo y propio de Python. (SQLAlchemy, 2026).

### 2.6 Seaborn
Seaborn es una biblioteca para crear gráficos estadísticos basada en matplotlib que se integra con las estructuras de datos de pandas. Sus funciones de trazado operan sobre dataframes y matrices que contienen conjuntos de datos completos y realizan internamente la asignación semántica y la agregación estadística necesarias para producir gráficos informativos permitiendo centrarte en el significado de los diferentes elementos de tus gráficos, en lugar de en los detalles de cómo dibujarlos. (Seaborn, 2026)

### 2.7 Matplotlib
Es una de las herramientas más populares en Python para la creación de gráficos básicos. Muy sencilla de usar siendo una de las librerías básica para programación en Pyhton. Tiene compatibilidad con la gran mayoría de librerías usadas en IA lo que permite generar gran cantidad de gráficos asociados a modelos desarrollados. Además, no requiere de gran cantidad de recursos que sumen a la carga de los modelos de IA. 


## 3. Descripción del dataset usado 

### 3.1 Origen del Dataset

### 3.2 Machine Data (Machines y Errors)

### 3.3 Telemetry 

## 4. Descripción de los pasos realizados en el proyecto 

### 4.1 Elección de los Datasets 

#### 4.1.1 Dataset Local (Machine_Data)

#### 4.1.2 Dataset Remoto (Machine_Telemetry)

### 4.2 Dataset Final Utilizado

### 4.3 Visualizaciones 

#### 4.3.1 Distribución de edades de las máquinas para cada tipo de error

#### 4.3.2 Densidad de registros entre presión y vibración según los tipos de error

## 5. Conclusiones 

## 6. Bibliografía

* AMLWorkshop. (2023, November 13). microsoft/AMLWorkshop: Student Materials for MTC Azure ML Workshop. https://github.com/microsoft/AMLWorkshop

* DeepWiki. (2025, May 31). microsoft/AMLWorkshop | DeepWiki. https://deepwiki.com/microsoft/AMLWorkshop/1-overview

* JupyterLab. (2026). JupyterLab Documentation — JupyterLab 4.6.0a4 documentation. https://jupyterlab.readthedocs.io/en/latest/

* Matplotlib. (2026). Matplotlib documentation — Matplotlib 3.10.9 documentation. https://matplotlib.org/stable/

* Neon. (2026). Neon Serverless Postgres — Ship faster. https://neon.com/

* pandas documentation — pandas 3.0.2 documentation. (2026). Retrieved April 16, 2026, from https://pandas.pydata.org/docs/#

* PostgreSQL. (2026). PostgreSQL: The world’s most advanced open source database. https://www.postgresql.org/

* Seaborn. (2026). seaborn: statistical data visualization — seaborn 0.13.2 documentation. https://seaborn.pydata.org/

* SQLAlchemy. (2026). SQLAlchemy - The Database Toolkit for Python. 2026. https://www.sqlalchemy.org/


