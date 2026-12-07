# T3-REP-001 · Representaciones espectrales del paisaje urbano–agrícola del valle del río Cauca

**Serie Técnica de Teledetección · Informe Técnico No. 03**

## Planteamiento y objetivo

El sector Cali–Candelaria reúne tejido urbano e industrial, agricultura intensiva, vegetación arbórea, suelos expuestos y corredores hídricos. Su heterogeneidad permite analizar cómo distintas representaciones de una misma observación resaltan o reorganizan los contrastes del territorio.

**Objetivo:** comparar las bandas originales, firmas espectrales, composiciones, índices NDVI/NDBI y análisis de componentes principales (PCA) de una observación Sentinel-2, para establecer la utilidad y las limitaciones de cada representación.

## Datos y observación

El AOI rectangular de aproximadamente 398,6 km² se encuentra entre -76,55° y -76,36° de longitud y entre 3,39° y 3,56° de latitud.

| Parámetro | Definición |
|---|---|
| Fecha | 10-ago-2026 |
| Colección | `COPERNICUS/S2_SR_HARMONIZED` |
| Producto fijo | `S2A_MSIL2A_20260810T153641_N0512_R068_T18NUJ_20260811T003714` |
| Satélite / tesela | Sentinel-2A / 18NUJ |
| Nivel de procesamiento | Level-2A, reflectancia superficial |
| Calidad | Cloud Score+ `cs_cdf ≥ 0,60` y SCL |
| Cobertura válida del gránulo | 100 % del AOI a 20 m |
| Cobertura válida de la preparación final | 99,9304 % a 20 m |
| Malla común | 20 m, EPSG:32618 (UTM 18N) |

La TAREA utiliza exclusivamente esta observación; la auditoría y preparación espacial se documentan en la [carpeta de datos](datos/).

## Materiales

- [Área de estudio y documentación](datos/).
- [Script base de preparación multiespectral](scripts/base_preparacion_multiespectral_gee.js).
- [Bloque E2 · Superficies de referencia y firmas espectrales](scripts/firmas_espectrales_gee.js) y [documentación de scripts](scripts/).
- [Rúbrica de T3](../../../../docs/rubricas/T3_rubrica.md).
- [Guía para autores](../../../../docs/guia_general/guia_para_autores.md) e [Informe técnico de referencia editable](../../../../examples/informe_tecnico_02/).

## Decisiones técnicas y evidencias

### E1. Observación y soporte espectral

Documente el producto, las bandas, la resolución, el criterio de máscara, la cobertura válida del AOI y el tratamiento de píxeles no válidos. Utilice reflectancia superficial y la malla común de 20 m para las comparaciones multibanda.

**Evidencia:** mapa del AOI y documentación de la observación preparada.

### E2. Superficies de referencia y firmas espectrales

Seleccione cuatro tipos de superficie:

- Vegetación agrícola vigorosa.
- Vegetación agrícola con menor respuesta, parcela cosechada o cobertura vegetal reducida.
- Superficie construida.
- Suelo expuesto.

Para cada tipo, digitalice **cuatro polígonos independientes**, distribuidos espacialmente, para un total de **16 polígonos**. Seleccione sectores visualmente homogéneos, evitando bordes y píxeles mixtos, con 9–25 píxeles válidos de 20 m por polígono, preferiblemente. Justifique las desviaciones.

Utilice las bandas originales y las composiciones suministradas para seleccionar los polígonos **antes de calcular NDVI, NDBI o PCA**. Esta selección independiente evita circularidad en la interpretación. Las geometrías son superficies de referencia para el análisis espectral.

Bandas de las firmas:

`B2, B3, B4, B5, B6, B7, B8, B8A, B11, B12`

Resuma la respuesta de cada tipo de superficie con la mediana y P25–P75 de los píxeles válidos agrupados por tipo, como medida descriptiva de dispersión; estos percentiles no representan intervalos de confianza.

**Evidencias:**

- **E2a:** mapa de los 16 polígonos con identificador individual y número de píxeles válidos; documente las geometrías.
- **E2b:** gráfico de firmas de reflectancia superficial (mediana y P25–P75), con análisis de contrastes, similitudes, dispersión y solapamientos en VIS, borde rojo, NIR y SWIR.

### E3. Composiciones de bandas

Analice comparativamente:

- Color natural: B4/B3/B2.
- Falso color de vegetación: B8/B4/B3.
- Composición SWIR: B12/B8A/B4.

**Evidencia:** representación comparable de las tres composiciones y explicación de los contrastes territoriales a partir de la respuesta espectral de las superficies.

### E4. Índices espectrales

Calcule los dos índices obligatorios:

`NDVI = (B8 − B4) / (B8 + B4)`

`NDBI = (B11 − B8) / (B11 + B8)`

Interprete NDVI mediante el contraste rojo–NIR. Analice NDBI considerando su respuesta tanto a superficies construidas como a suelo expuesto u otras superficies secas.

**Evidencia:** mapas continuos de NDVI y NDBI, evidencia cuantitativa, comparación con las superficies de referencia y análisis de coincidencias y ambigüedades.

### E5. Análisis de componentes principales (PCA)

Utilice exclusivamente:

`B2, B3, B4, B5, B6, B7, B8A, B11, B12`

Condiciones: reflectancia superficial, malla de 20 m, máscara común, bandas centradas respecto de su media, matriz de covarianza, sin estandarización a varianza unitaria en el análisis principal.

**Evidencias:**

1. Valores propios y porcentaje de varianza explicada por componente.
2. Varianza acumulada.
3. Coeficientes de los vectores propios (pesos de las bandas en PC1, PC2 y PC3).
4. Mapas de PC1, PC2 y PC3 e interpretación sustentada.

Interprete los componentes mediante sus coeficientes, firmas, patrones espaciales y comparación con bandas e índices. PCA maximiza varianza; el signo del vector propio es arbitrario y la varianza explicada no implica por sí misma significado biofísico. Una composición PC1/PC2/PC3 puede incluirse si aporta información analítica.

### E6. Comparación integradora

Compare bandas originales, composiciones, NDVI, NDBI y PC1–PC3 para determinar qué información conserva, resalta, combina o vuelve menos evidente cada representación.

**Evidencia:** matriz comparativa u otra estructura analítica equivalente, vinculada a contrastes concretos: vegetación vigorosa y de menor respuesta, vegetación y superficies no vegetadas, suelo expuesto y superficies construidas, heterogeneidad agrícola y estructura del paisaje.

## Producto técnico principal

**Diagnóstico comparativo de representaciones espectrales del paisaje urbano–agrícola.**

La recomendación se fundamentará en los contrastes territoriales analizados y en las ventajas, ambigüedades y limitaciones de las representaciones.

## Estructura específica del informe

Utilice la estructura común de la Guía para autores y las siguientes subsecciones específicas:

| Metodología | Resultados |
|---|---|
| 3.1. Control de calidad y preparación multiespectral | 4.1. Respuesta espectral de las superficies |
| 3.2. Superficies de referencia y firmas espectrales | 4.2. Contrastes de las composiciones |
| 3.3. Composiciones de bandas | 4.3. Respuesta de NDVI y NDBI |
| 3.4. NDVI y NDBI | 4.4. Varianza y componentes principales |
| 3.5. PCA | 4.5. Comparación entre representaciones |
| 3.6. Estrategia de comparación | |

En la Discusión, distinga entre transformaciones dirigidas y estadísticas no dirigidas, interprete ventajas y ambigüedades y declare los límites de inferencia. La Recomendación técnica justificará qué representación o combinación utilizaría para distintos contrastes del paisaje.

## Entrega

Informe técnico en PDF y DOCX, máximo ocho páginas y dos estudiantes. Consulte las condiciones y la fecha límite en Moodle / Plataforma UQ.

---

**Versión del caso:** 1.6 · semestre 2026-2.
