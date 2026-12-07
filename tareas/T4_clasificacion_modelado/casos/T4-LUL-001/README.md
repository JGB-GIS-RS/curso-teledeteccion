# T4-LUL-001 · Clasificación supervisada y análisis retrospectivo de cambios LULC en Barranquilla

**Modalidad:** presentación de resultados y entrega de productos geoespaciales.  
**Integrantes:** dos estudiantes por grupo.  
**Herramientas:** Orfeo ToolBox (OTB), QGIS y MOLUSCE.

## Planteamiento y objetivos

Barranquilla y su periferia reúnen superficies urbanizadas, coberturas vegetales y ecosistemas costeros y estuarinos. Se estudiarán las transformaciones ocurridas entre dos fechas Landsat mediante clasificación supervisada.

1. Generar dos clasificaciones de uso y cobertura del suelo (LULC) y evaluar su exactitud temática.
2. Cuantificar las variaciones de superficie, identificar conversiones entre clases y analizar espacialmente los cambios mediante MOLUSCE.

El caso se concentra en la clasificación, validación y análisis retrospectivo.

## Datos y periodo

Cada grupo deberá localizar y descargar las dos escenas Landsat 8 Collection 2 Level-2 (Path 009 / Row 052) correspondientes a uno de los periodos indicados.

| Año | Fecha exacta | Identificador |
|---|---|---|
| 2015 | 28-feb-2015 | `LC08_L2SP_009052_20150228_20200909_02_T1` |
| 2020 | 10-feb-2020 | `LC08_L2SP_009052_20200210_20200823_02_T1` |
| 2025 | 07-feb-2025 | `LC08_L2SP_009052_20250207_20250214_02_T1` |

Periodos: **A. 2015–2020** o **B. 2020–2025**.

## Sistema de clases

| Código | Clase | Descripción |
|---|---|---|
| 1 | Superficie impermeable | Suelo urbano, construcciones, vías y otras superficies artificiales impermeables. |
| 2 | Manglar | Vegetación arbórea de ambientes costeros y estuarinos. |
| 3 | Vegetación baja | Pastos, vegetación herbácea, matorrales y pastos arbolados. |
| NoData | Agua y áreas excluidas | Superficies ajenas al dominio de clasificación. |

Mantenga los mismos códigos, definiciones y colores en ambas fechas. Identifique las superficies ambiguas o insuficientemente representadas por las tres categorías y discuta sus implicaciones. Cualquier modificación del esquema requiere acuerdo con el docente.

## Materiales

- [Área de estudio y archivos auxiliares](datos/).
- [Máscara terrestre suministrada](datos/dominio_terrestre.tif), de uso opcional.
- [Documentación geoespacial y referencias Landsat](datos/README.md).
- [Rúbrica de evaluación](../../../../docs/rubricas/T4-LUL-001_rubrica.md).

## Decisiones técnicas y evidencias

### E1. Datos, calidad y dominio espacial

Utilice `aoi.shp` como extensión. Mantenga el mismo CRS, resolución, extensión y alineación píxel a píxel en ambas fechas.

Aplique una máscara terrestre común (la suministrada o una propia, documentada). Controle nubes, sombras, ausencia de datos y saturación mediante la información de calidad de Landsat (QA_PIXEL y QA_RADSAT, según corresponda). El análisis de cambios utilizará la intersección del dominio terrestre y los píxeles válidos de ambas fechas.

**Evidencia:** identificación de escenas y periodo, AOI, criterios de calidad, máscara terrestre y superficie común efectivamente analizada.

### E2. Dataset de clasificación

Construya un conjunto de variables predictoras para cada fecha que incluya bandas espectrales, componentes PCA e índices espectrales seleccionados. Justifique cómo contribuyen a diferenciar las coberturas; puede apoyarse en firmas espectrales o matrices de correlación.

**Evidencia:** `stack_t1.tif` y `stack_t2.tif`, con las variables efectivamente utilizadas y su justificación.

### E3. Muestras

Digitalice **al menos 30 polígonos por clase y fecha**, distribuidos en el área de estudio, asociados al código temático y representativos de superficies identificables y homogéneas. Documente las composiciones de bandas utilizadas; una captura representativa por clase será suficiente.

Antes de entrenar, distribuya por clase aproximadamente el **70 % de los polígonos para entrenamiento y el 30 % para validación**. Mantenga separados ambos conjuntos: ningún polígono ni sus píxeles podrá participar en los dos. Distribuya espacialmente los conjuntos de manera que la validación no se concentre junto a las muestras de entrenamiento.

**Evidencia:** archivos vectoriales `entrenamiento_t1.shp` y `entrenamiento_t2.shp` con sus auxiliares, o los equivalentes GeoPackage. Incluya código de clase y un atributo que identifique la asignación a entrenamiento o validación.

### E4. Clasificador y calibración

Se recomienda Support Vector Machine (SVM) mediante OTB. Puede utilizarse otro clasificador si se justifica y documenta. Registre algoritmo, variables predictoras, kernel y parámetros de calibración (C y gamma, cuando correspondan).

Seleccione los parámetros utilizando el conjunto de entrenamiento, reservando el conjunto de validación para la evaluación final.

**Evidencia:** configuración del clasificador, parámetros y distribución 70/30.

### E5. Evaluación temática

Evalúe por separado las clasificaciones finales de ambas fechas utilizando los polígonos reservados para validación. Si realiza refinamientos manuales o posclasificación, documente el procedimiento y evalúe el producto final sin utilizar las muestras de validación para ajustarlo.

**Evidencia:** matriz de confusión, exactitud global (OA), coeficiente Kappa y exactitudes del productor y del usuario por clase, para cada fecha.

### E6. Clasificaciones comparativas

Presente los dos raster clasificados lado a lado, con extensión idéntica, leyenda común, mismos códigos y colores y fechas visibles. Se requiere una representación raster legible.

**Evidencia:** `lulc_t1.tif` y `lulc_t2.tif`, y visualización comparativa.

### E7. Cambios en MOLUSCE

Utilice MOLUSCE para el análisis estadístico de cambios sobre el dominio comparable. Cuantifique superficies por clase y variaciones absolutas y relativas.

| Cobertura | T1 (ha) | T2 (ha) | Cambio (ha) | Cambio (%) |
|---|---:|---:|---:|---:|
| Superficie impermeable | | | | |
| Manglar | | | | |
| Vegetación baja | | | | |

Construya una matriz de transición en hectáreas: filas para T1, columnas para T2, diagonal para permanencias y demás celdas para conversiones.

**Evidencia:** procesamiento en MOLUSCE, tabla de superficies y matriz de transición.

### E8. Distribución espacial e interpretación

Genere una representación raster de permanencias y conversiones a partir de ambos mapas; puede utilizar herramientas de QGIS. Identifique los cambios dominantes, su magnitud, localización y posible relación con la expansión urbana y las coberturas vegetales.

**Evidencia:** `cambios_t1_t2.tif`, explicación de su codificación y conclusiones. Considere la exactitud de ambas clasificaciones y las limitaciones del esquema temático al interpretar las transiciones.

## Producto técnico principal

**Diagnóstico retrospectivo de cambios de cobertura terrestre mediante dos clasificaciones Landsat evaluadas temáticamente y comparadas con MOLUSCE.**

## Presentación PowerPoint

Se recomienda esta secuencia:

1. Caso, área de estudio, periodo y calidad de los datos.
2. Variables predictoras: bandas, PCA e índices.
3. Muestras y distribución entrenamiento/validación.
4. Clasificador y calibración.
5. Matrices de confusión y métricas.
6. Clasificaciones comparativas.
7. Evidencia del análisis en MOLUSCE.
8. Superficies y variaciones.
9. Matriz de transición y mapa de cambios.
10. Interpretación y conclusiones.

El producto de comunicación es una presentación `.pptx`; se acompaña de los archivos geoespaciales que se indican a continuación.

## Archivos digitales obligatorios

```text
T4-LUL-001_Apellido1_Apellido2/
├── presentacion.pptx
├── 01_datasets/
│   ├── stack_t1.tif
│   └── stack_t2.tif
├── 02_muestras/
│   ├── entrenamiento_t1.shp
│   └── entrenamiento_t2.shp
├── 03_clasificaciones/
│   ├── lulc_t1.tif
│   └── lulc_t2.tif
├── 04_cambios/
│   └── cambios_t1_t2.tif
└── 05_dominio_mascaras/
    └── dominio_terrestre.tif
```

- Los Shapefile deben incluir como mínimo `.shx`, `.dbf` y `.prj`; pueden sustituirse por `entrenamiento_t1.gpkg` y `entrenamiento_t2.gpkg`.
- Incluya en `05_dominio_mascaras/` la máscara terrestre utilizada (aunque tenga otro nombre) y documente o incluya las máscaras de calidad que permitan reconstruir el dominio común.
- Los archivos deben conservar su información geoespacial y poder abrirse en QGIS. Las matrices, parámetros, justificaciones y tablas se documentan en la presentación.

## Bono adicional · Variable espacial asociada al cambio

Puede obtener hasta **+0,30 puntos** mediante al menos un raster georreferenciado de una variable independiente potencialmente asociada al cambio, por ejemplo, distancia a vías, a superficies urbanizadas, a centros urbanos o a cuerpos de agua, o pendiente.

Entregue el raster y justifique su relación con los cambios. Consulte la distribución del bono en la [rúbrica](../../../../docs/rubricas/T4-LUL-001_rubrica.md). La nota final no podrá superar 5,0.

## Entrega

Consulte la fecha y hora límite en Moodle / Plataforma UQ.

---

**Versión del caso:** 1.2 · semestre 2026-2.
