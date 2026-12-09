# 📊 TFM - Monitorización del Rendimiento Industrial con Power BI

Este proyecto corresponde al Trabajo Fin de Máster del programa de Industria 4.0, centrado en el diseño e implementación de un sistema de monitorización de la productividad de una línea de producción de encendedores mediante herramientas de Business Intelligence.

---

## 🎯 Objetivo

Diseñar un sistema de visualización e interpretación de datos industriales en tiempo real que permita al equipo directivo y técnico analizar el rendimiento operativo, detectar cuellos de botella y tomar decisiones basadas en datos para la mejora continua.

---

## 🏭 Contexto Industrial

El proyecto se basa en datos reales de una fábrica de encendedores con alta variabilidad operativa. Se han integrado tres fuentes clave de información:

- **ERP**: Información de órdenes de producción y planificación.
- **MES** (Manufacturing Execution System): Datos de producción en planta y rendimiento por turno.
- **MTTO**: Base de datos de mantenimiento correctivo y preventivo.

---

## ⚙️ Tecnologías Utilizadas

- **Power BI Desktop**
- **DAX (Data Analysis Expressions)**
- **Excel + CSV** como fuente de datos
- **Modelado Estrella** para creación de relaciones entre tablas
- **KPI Cards, Matrix, Slicers, Time Filters**
- **Gráficos de evolución, análisis de pérdidas OEE, rendimiento por equipo**

---

## 🖼️ Capturas

### Arquitectura del sistema (capa de control → MES → ERP → BI)
Integración de la capa de control (PLC Rockwell), el **MES (Mapex)**, el **ERP/MRP (SAP)** y el sistema de **Business Intelligence (Power BI)** para el análisis del rendimiento de producción.

![Arquitectura PLC/MES/ERP/BI](./images/01_arquitectura_plc_mes_erp_bi.png)

### Integración de fuentes de datos (MES + ERP + Mantenimiento)
Perfilado y obtención de datos desde MES (Mapex), ERP (SAP) y el registro de mantenimiento (MTTO).

![Integración MES/ERP/MTTO](./images/02_integracion_mes_erp_mtto.png)

### Dashboard — visualizaciones
Gráficos de evolución, segmentadores temporales/máquina y matrices con formato condicional para la identificación de alertas.

![Visualizaciones del dashboard](./images/03_dashboard_visualizaciones.png)

### Modelado de datos — medidas DAX
Medidas DAX para productividad, mermas, rechazos y KPIs de mantenimiento (MTTR, nº de incidencias).

![Medidas DAX](./images/04_medidas_dax.png)

---

## 🗂️ Estructura del Dashboard

El informe Power BI contiene varias páginas temáticas:

- **Visión General**: Resumen de KPIs globales de planta (producción, OEE, disponibilidad).
- **Análisis de Paradas**: Identificación de causas principales de inactividad y su impacto.
- **Productividad por Línea**: Evolución diaria de líneas productivas, eficiencia y tiempos de ciclo.
- **Calidad y Scrap**: Métricas de rechazo por lote y rendimiento de calidad.
- **Mantenimiento**: Estadísticas de mantenimiento por tipo, equipo y duración.

---

## 📈 Impacto Esperado

- Visibilidad clara del rendimiento operativo
- Identificación de áreas de mejora técnica
- Apoyo a la toma de decisiones estratégicas
- Base para futura integración con IoT e Industria 4.0

---

## 👤 Autor

**Daniel Vargas Olivencia**  
Máster en Industria 4.0 – Universidad Politécnica de Madrid

---

## 📬 Contacto

- 📧 danidvo@gmail.com  
- 🌐 [LinkedIn](https://www.linkedin.com/in/danielvargaso/)


