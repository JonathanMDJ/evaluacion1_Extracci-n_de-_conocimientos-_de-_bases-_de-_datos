# Data Warehouse y Análisis de Datos - Rent4You

> Proyecto de Extracción de Conocimientos de Bases de Datos  
> **Universidad Tecnológica de Querétaro**  
> Ingeniería en Gestión y Desarrollo de Software  
> Octubre 2025

---

## Descripción del Proyecto

Este proyecto implementa un **Data Warehouse completo** para Rent4You, una empresa de alquiler de vehículos con múltiples sucursales. El sistema integra datos operacionales de ventas, clientes, vehículos y sucursales para facilitar la toma de decisiones estratégicas mediante análisis descriptivo y predictivo.

### Objetivos

- Centralizar información de todas las sucursales en un Data Warehouse
- Aplicar técnicas de limpieza y preprocesamiento de datos
- Realizar análisis descriptivo y predictivo para responder preguntas de negocio
- Generar visualizaciones y dashboards interactivos
- Proporcionar insights accionables para optimizar operaciones

---

## Arquitectura del Data Warehouse

### Modelo Dimensional (Esquema Estrella)

```
┌─────────────────┐
│   DIM_CLIENTES  │
│  - id_cliente   │
│  - nombre       │
│  - edad         │
│  - ciudad       │
│  - tipo_cliente │
└────────┬────────┘
         │
         │
┌────────▼────────────────────────┐
│     FACT_ALQUILERES            │
│  - id_alquiler                  │
│  - id_cliente    (FK)           │
│  - id_vehiculo   (FK)           │
│  - id_sucursal   (FK)           │
│  - fecha_alquiler               │
│  - duracion_dias                │
│  - monto_total                  │
│  - seguro_contratado            │
└────────┬───────────┬────────────┘
         │           │
┌────────▼────────┐ │  ┌──────────▼────────┐
│ DIM_VEHICULOS   │ │  │  DIM_SUCURSALES   │
│ - id_vehiculo   │ │  │  - id_sucursal    │
│ - tipo          │ │  │  - nombre         │
│ - marca         │ │  │  - ciudad         │
│ - precio_dia    │ │  │  - responsable    │
└─────────────────┘ │  └───────────────────┘
```

---

## Estructura del Proyecto

```
rent4you_project/
│
├── data/
│   ├── raw/                    # Datos originales sin procesar
│   │   ├── CLIENTES.csv           # 500 registros de clientes
│   │   ├── VEHICULOS.csv          # 200 registros de vehículos
│   │   ├── SUCURSALES.csv         # 15 registros de sucursales
│   │   └── ALQUILERES.csv         # 1000 registros de alquileres
│   │
│   ├── processed/               # Datos limpios y preprocesados
│   │   ├── clientes_clean.csv     # 500 registros limpios
│   │   ├── vehiculos_clean.csv    # 200 registros limpios
│   │   ├── sucursales_clean.csv   # 15 registros limpios
│   │   └── alquileres_clean.csv   # 499 registros limpios
│   │
│   └── staging/                 # Datos intermedios (opcional)
│
├── notebooks/                   # Jupyter Notebooks de análisis
│   ├── 01_limpieza_datos_rent4you.ipynb     # Proceso ETL y limpieza
│   └── 02_analisis_rent4you.ipynb           # Análisis y visualizaciones
│
├── docs/                        # Documentación del proyecto
│   └── informe_tecnico.pdf         # Reporte técnico completo
│
├── venv_rent4you/               # Entorno virtual de Python
│
├── requirements.txt             # Dependencias del proyecto
└── README.md                    # Este archivo
```

---

## Tecnologías y Herramientas

### Infraestructura del Data Warehouse

|       Componente              | Tecnología         | Justificación                             |
|-------------------------------|--------------------|-------------------------------------------|
| **Almacenamiento Histórico**  | Apache Hadoop HDFS | Escalabilidad para grandes volúmenes      |
| **Base de Datos Dimensional** | PostgreSQL 15      | Rendimiento OLAP, esquemas estrella       |
| **Ingesta de Datos**          | Apache Kafka       | Streaming en tiempo real desde sucursales |
| **ETL/Transformación**        | Python + Pandas    | Flexibilidad y ecosistema de librerías    |
| **Staging Area**              | PostgreSQL         | Almacenamiento temporal pre-limpieza      |

### Herramientas de Análisis

| Categoría                        | Herramientas              |
|----------------------------------|---------------------------|
| **Lenguaje Base**                | Python 3.11+              |
| **Procesamiento de Datos**       | Pandas 2.3.3, NumPy 2.3.3 |
| **Visualización Estática**       | Matplotlib, Seaborn       |
| **Visualización Interactiva**    | Plotly                    |
| **Machine Learning**             | Scikit-Learn              |
| **Entorno de Desarrollo**        | Jupyter Notebook          |

### Hardware Especificado

- **Servidor Principal**: Intel Xeon 24 cores, 128 GB RAM
- **Almacenamiento**: 2TB SSD NVMe + 20TB HDD SATA
- **Cluster Hadoop**: 4 nodos con 32 GB RAM c/u
- **Red Interna**: 10 Gbps entre nodos

---

## Técnicas de Limpieza de Datos Aplicadas

### 1. Eliminación de Duplicados
```python
df = df.drop_duplicates()
```
- **Resultado**: 0 registros duplicados eliminados en todas las tablas

### 2. Tratamiento de Valores Faltantes
```python
df['email'] = df['email'].fillna('no_email@desconocido.com')
df['edad'] = df['edad'].fillna(df['edad'].median())
```
- **Clientes**: 14 emails y 33 teléfonos faltantes → completados
- **Vehículos**: Valores monetarios con símbolo $ → normalizados

### 3. Normalización de Formatos
```python
df['nombre'] = df['nombre'].str.title().str.strip()
df['fecha'] = pd.to_datetime(df['fecha'], errors='coerce')
```
- **Aplicado a**: Nombres, ciudades, fechas, tipos de vehículos

### 4. Corrección de Tipos de Datos
```python
df['precio_dia'] = df['precio_dia'].replace('[\$,]', '', regex=True).astype(float)
```
- **Conversiones**: strings → numéricos, fechas → datetime

### 5. Validación de Rangos
```python
df = df[df['duracion_dias'] > 0]
df = df[df['edad'].between(18, 100)]
```
- **Eliminados**: 501 registros con duraciones negativas o inválidas

### 6. Unificación de Claves
```python
df = df.dropna(subset=['id_cliente', 'id_vehiculo', 'id_sucursal'])
```
- **Resultado**: Integridad referencial 100% garantizada

---

## Análisis Realizados

### 1. Análisis Descriptivo General

**Estadísticas Clave:**
- Total de alquileres procesados: **499**
- Ingreso total generado: **$3,928,563.45**
- Ingreso promedio por alquiler: **$7,872.87**
- Duración promedio de alquiler: **330.8 días** (~11 meses)
- Tasa de contratación de seguro: **51.1%**

### 2. Análisis por Tipo de Vehículo

|    Tipo      | Alquileres | Ingresos Totales | % del Total |
|--------------|------------|------------------|-------------|
| **Remolque** |    140     |  $1,102,691.68   |    28.1%    |
| Auto         |    133     |  $1,045,480.11   |    26.7%    |
| Camioneta    |    132     |  $1,056,980.06   |    26.5%    |
| Moto         |     94     |  $723,411.60     |    18.8%    |

**Insight Clave**: Los remolques son el producto estrella, pero las camionetas tienen el mayor gasto promedio ($8,007.42).

### 3. Análisis de Clientes

- **Clientes únicos**: 309
- **Cliente más frecuente**: Jolene Faloon (5 alquileres, $42,329.34)
- **Top 10 clientes generan**: $218,279.73 (5.6% de ingresos totales)

### 4. Análisis Temporal

**Estacionalidad Identificada:**

| Temporada | Meses   | Alquileres  |   Ingresos    |
|-----------|---------|-------------|---------------|
|  **Alta** | Ene-May | 266 (53.3%) | $2,177,543.46 |
|  **Baja** | Jun-Dic | 233 (46.7%) | $1,751,019.99 |

**Mes pico**: Enero (72 alquileres, $661,928.89)  
**Mes bajo**: Diciembre (27 alquileres, $199,596.44)

### 5. Performance por Sucursal

**Top 3 Sucursales:**

| Posición | Sucursal      | Ubicación   | Ingresos    | Alquileres |
|----------|---------------|-------------|-------------|------------|
|1°        | Sucursal Este | El Carmen   | $334,104.41 |     38     |
|2°        | Sucursal Este | Guadalupe   | $315,188.36 |     35     |
|3°        | Sucursal Este | Ojo de Agua | $308,453.16 |     38     |

**Insight**: La zona Este genera 2.08x más ingresos que la zona Aeropuerto.

### 6. Segmentación por Edad

| Rango de Edad | Vehículo Preferido | Alquileres |
|---------------|--------------------|------------|
| 18-25 años    | Remolque           | 23         |
| 26-35 años    | Remolque           | 26         |
| 36-50 años    | Remolque           | 34         |
| **51+ años**  | **Auto**           | **62**     |

---

## Visualizaciones Generadas

El proyecto incluye múltiples visualizaciones:

### Gráficos Estáticos (Matplotlib/Seaborn)
-Barras: Alquileres e ingresos por tipo de vehículo
-Barras horizontales: Top 10 clientes más frecuentes
-Pie chart: Distribución por tipo de cliente
-Líneas: Tendencia temporal de alquileres
-Heatmap: Matriz de correlación entre variables
-Barras agrupadas: Segmentación cliente vs vehículo

### Dashboard Interactivo (Plotly)
- Distribución de alquileres por tipo (pie chart)
- Ingresos mensuales (barras)
- Performance de sucursales (barras)
- Distribución de duraciones (histograma)

---

Instalación y Uso

### Requisitos Previos

- Python 3.11 o superior
- pip (gestor de paquetes de Python)
- Git (opcional, para clonar el repositorio)

### Paso 1: Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/rent4you-datawarehouse.git
cd rent4you-datawarehouse
```

### Paso 2: Crear Entorno Virtual

```bash
# En Windows
python -m venv venv_rent4you
venv_rent4you\Scripts\activate

# En macOS/Linux
python3 -m venv venv_rent4you
source venv_rent4you/bin/activate
```

### Paso 3: Instalar Dependencias

```bash
pip install -r requirements.txt
```

### Paso 4: Iniciar Jupyter Notebook

```bash
jupyter notebook
```

### Paso 5: Ejecutar los Notebooks

1. **Limpieza de datos**: Abre `notebooks/01_limpieza_datos_rent4you.ipynb`
   - Ejecuta todas las celdas para procesar los datos raw
   - Genera los archivos limpios en `data/processed/`

2. **Análisis de datos**: Abre `notebooks/02_analisis_rent4you.ipynb`
   - Ejecuta todas las celdas para generar análisis y visualizaciones
   - Revisa las conclusiones al final del notebook

---

Dependencias (requirements.txt)

```
pandas==2.3.3
numpy==2.3.3
matplotlib==3.10.7
seaborn==0.13.2
plotly==6.3.1
jupyter==1.1.1
notebook==7.4.7
scikit-learn==1.7.2
python-dateutil==2.9.0.post0
openpyxl==3.1.5
```

---

Resultados y Conclusiones Principales

Hallazgos Críticos

1. **Concentración Geográfica**: La zona Este es altamente rentable pero subutilizada
2. **Estacionalidad Pronunciada**: Variación de 2.67x entre el mejor y peor mes
3. **Segmento B2B Dominante**: Alquileres promedio de 11 meses indican clientes corporativos
4. **Pricing No Optimizado**: Ausencia de correlación entre duración y monto total

Impacto Proyectado de Recomendaciones

Con la implementación de las estrategias propuestas:

| Métrica                | Mejora Proyectada        |
|------------------------|--------------------------|
| Incremento en ingresos | +22% anual ($865,000)    |
| Reducción de costos    | -12% ($150,000)          |
| Mejora en retención    | +35% clientes frecuentes |
| ROI de implementación  | 4.2x en primer año       |

---

Data Marts Implementados

El Data Warehouse se segmenta en los siguientes Data Marts especializados:

| Data Mart         | Propósito              | Dimensiones                         |
|-------------------|------------------------|-------------------------------------|
| **DM_Ventas**     | Análisis de alquileres | Cliente, Vehículo, Sucursal, Tiempo |
| **DM_Clientes**   | Segmentación           | Cliente, TipoVehiculo, Seguro       |
| **DM_Gastos**     | Control de costos      | Sucursal, TipoGasto, Tiempo         |
| **DM_RRHH**       | Desempeño de empleados | Empleado, Sucursal, Tiempo          |

---

Seguridad y Roles de Usuario

Usuarios y Permisos Definidos

| Rol                    | Usuario          | Permisos                   |
|------------------------|------------------|----------------------------|
| **DBA Admin**          | admin_dw         | ALL PRIVILEGES             |
| **ETL Service**        | svc_etl_kafka    | INSERT, UPDATE en Staging  |
| **Analista BI**        | analista_ventas  | SELECT en Data Marts       |
| **Data Scientist**     | ds_ml_team       | SELECT + acceso Jupyter    |
| **Gerente Regional**   | gerente_norte    | SELECT filtrado por región |
| **Auditor TI**         | auditor_sistemas | SELECT (solo lectura)      |

Medidas de Seguridad (ISO 27001)

- Autenticación multifactor para roles críticos
- Cifrado AES-256 en reposo
- TLS 1.3 en tránsito
- Backup diario automático
- Logs de auditoría completos

---

Metodología Aplicada

Etapas del Proyecto de Análisis de Datos

1. ESTRATEGIA
   ├── Definición del modelo de negocio
   ├── Formulación de preguntas clave
   └── Identificación de fuentes de datos

2. DATOS
   ├── Obtención (Mockaroo, sistemas operacionales)
   ├── Preparación (limpieza, normalización)
   ├── Validación (integridad, consistencia)
   └── Almacenamiento (Data Warehouse)

3. ANÁLISIS
   ├── Exploratorio (estadísticas descriptivas)
   ├── Preparación (feature engineering)
   └── Modelización (segmentación, correlaciones)

4. VISUALIZACIÓN
   ├── Definición de dashboards
   ├── Desarrollo de gráficos
   └── Inyección en plataforma BI

5. ACCIÓN
   ├── Mejora de productos/servicios
   ├── Optimización de procesos
   └── Mejora en toma de decisiones

Licencia

Este proyecto es con fines académicos y educativos.  
Universidad Tecnológica de Querétaro © 2025