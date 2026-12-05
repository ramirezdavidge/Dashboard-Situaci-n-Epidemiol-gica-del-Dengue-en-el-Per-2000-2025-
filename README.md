# 🦟 Situación Epidemiológica del Dengue en el Perú (2000–2025)

Dashboard interactivo en **Power BI** que analiza más de **1.06 millones de casos de dengue** reportados en el Perú entre 2000 y 2025, a partir de los datos abiertos de vigilancia epidemiológica.

## 🎯 Objetivo

Convertir datos abiertos de salud pública en información clara para entender **cuándo, dónde y a quién** afecta el dengue, y qué tan graves son los casos.

## 📸 Vista previa

| Página 1: panorama general del dengue | Página 2: perfil de los casos (edad y sexo) |
|---|---|
| ![Página 1](img/dashboard_pagina_1.png) | ![Página 2](img/dashboard_pagina_2.png) |

## 📂 Fuente de datos

- **Dataset:** Vigilancia epidemiológica de dengue (2000–2025)
- **Origen:** [Plataforma Nacional de Datos Abiertos – gob.pe](https://www.datosabiertos.gob.pe/dataset/vigilancia-epidemiol%C3%B3gica-de-dengue/resource/79e21c8d-3a94-4ac5-b234-bace71fe9675)
- **Registros:** 1,065,274 filas, 15 columnas
- **Variables principales:** departamento, provincia, distrito, enfermedad (clasificación de gravedad), año, semana epidemiológica, tipo de diagnóstico (confirmado/probable), edad y sexo.

> ⚠️ El CSV pesa ~118 MB y supera el límite de 100 MB de GitHub, por eso **no está incluido en el repositorio**. Descárgalo desde el enlace de arriba y colócalo en la carpeta `data/`.

## 📊 Indicadores del dashboard

| Medida | Definición | Valor (sin filtros) |
|---|---|---|
| Total de casos | Número de registros | 1,065,274 |
| Casos confirmados | Diagnóstico tipo **C** | 955,112 |
| Casos probables | Diagnóstico tipo **P** | 110,162 |
| Sin signos de alarma | `enfermedad` = Dengue sin signos de alarma | 944,670 |
| Con signos de alarma | `enfermedad` = Dengue con signos de alarma | 116,407 |
| Dengue grave | `enfermedad` = Dengue grave | 4,197 |
| % Confirmados | Confirmados / Total | 89.66 % |
| % Con alarma o grave | (Con alarma + Graves) / Total | 11.32 % |
| Departamentos afectados | Departamentos distintos | 23 |
| Provincias afectadas | Provincias distintas | 124 |
| Distritos afectados | Distritos distintos | 662 |

**Filtros disponibles:** Año, Departamento, Provincia, Distrito y Grupo de edad (con botón *Borrar filtros*).

**Visuales:** tarjetas KPI, mapa de casos por departamento, barras 100 % apiladas (confirmados vs. probables), líneas de gravedad por departamento/provincia, y análisis por rango etario y género.

## ✅ Validación de datos

Las medidas del dashboard se recalcularon de forma independiente a partir del CSV original (en Excel/Python) y **coinciden** con lo que muestra Power BI:

- Casos totales, confirmados/probables y los tres niveles de gravedad.
- Casos por sexo: mujeres 572,211 y hombres 493,063.
- Cobertura geográfica: 23 departamentos, 124 provincias y 662 distritos.

> 💡 Nota técnica: hay 625 nombres de distrito distintos pero **662 distritos reales** (varios nombres se repiten en distintas provincias). El dashboard muestra 662, es decir, cuenta bien los distritos y no solo los nombres.

## 🧩 Modelo de datos

Modelo en estrella: una tabla de hechos (`Dengue`) conectada a tres dimensiones, más una tabla dedicada a las medidas DAX.

![Modelo de datos](img/modelo_datos.png)

| Tabla | Rol | Relación |
|---|---|---|
| `Dengue` | Hechos: un registro por caso notificado | — |
| `Dim_Calendario` | Fecha de inicio, mes y semana epidemiológica | 1 → * con `Dengue` |
| `Dim_Geografia` | Departamento, provincia, distrito, localidad y ubigeo | 1 → * con `Dengue` |
| `Dim_sexo` | Sexo | 1 → * con `Dengue` |
| `Medidas` | Tabla de medidas DAX | — |

**Medidas DAX (tabla `Medidas`):** Casos, Casos Confirmados, Casos Probables, Casos Sin Alarma, Casos Con Alarma, Casos Graves, % Confirmados, % Con Alarma o Grave, % Graves, % Femenino, % Masculino, % por Sexo, % por Grupo Edad, % Mes del Año, % del Total Departamentos / Provincias / DIRESA, Departamentos / Provincias / Distritos Afectados, Edad Promedio, Edad Mediana, Casos Semana Pico, Semana Pico, Ranking Departamento, Texto Pico y Título.

## 🔎 Hallazgos principales

- **2023 y 2024** concentran **528 mil casos (≈ 49.6 %)** de todo el periodo 2000–2025.
- **2024** registró unos 271 mil casos, cerca de **4 veces** los de 2017.
- **Piura** concentra el **22.4 %** de los casos, seguida de **Lima (11.7 %)**, **Loreto (10.6 %)** y **La Libertad (9.5 %)**.
- **1 de cada 9 casos** presentó signos de alarma o fue grave.
- Las **mujeres** representan el **53.7 %** de los casos.
- El grupo de **30 a 59 años** tiene más casos y también más casos graves.

## 🛠️ Herramientas

- Power BI Desktop (modelo de datos, medidas DAX, visualizaciones)
- Excel / Python (validación de cifras)
- Datos abiertos del Estado peruano

## 🚀 Cómo usar este proyecto

1. Clona el repositorio:
   ```bash
   git clone https://github.com/ramirezdavidge/<nombre-del-repo>.git
   ```
2. Descarga el CSV desde la [fuente oficial](https://www.datosabiertos.gob.pe/dataset/vigilancia-epidemiol%C3%B3gica-de-dengue/resource/79e21c8d-3a94-4ac5-b234-bace71fe9675) y guárdalo en `data/`.
3. Abre `dash_dengue.pbix` con Power BI Desktop.
4. Si Power BI pide la ruta del archivo: *Transformar datos → Configuración del origen de datos* y apunta al CSV en `data/`.

## 📁 Estructura del repositorio

```
├── dash_dengue.pbix        # Dashboard de Power BI
├── data/                   # (aquí va el CSV descargado, no se sube)
├── img/                    # Capturas del dashboard y modelo de datos
└── README.md
```

## ⚠️ Limitaciones

- El dataset llega hasta 2025 y no incluye 2026.
- Los datos dependen de la notificación de los establecimientos de salud; puede haber subregistro y diferencias entre casos probables y confirmados.
- Este dashboard es informativo y no reemplaza los reportes oficiales del CDC-Minsa.

## 👤 Autor

**David Ramírez**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/david-ramirez-7612752bb)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ramirezdavidge)

---
⭐ Si te resultó útil, deja una estrella al repositorio.


