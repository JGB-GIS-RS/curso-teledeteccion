# Guía para autores · Serie Técnica de Teledetección

**Programa de Ingeniería Topográfica y Geomática · Universidad del Quindío**  
**Asignatura:** Teledetección · **Versión:** 1.1

Esta guía establece las normas comunes para los informes técnicos de la Serie (T1, T2 y T3). El enunciado de cada caso define el problema, las evidencias obligatorias y sus condiciones específicas; la rúbrica establece los criterios de evaluación.

## 1. Características y formato

El informe es un documento científico-técnico breve: debe presentar un problema, justificar el método, aportar resultados verificables y formular una recomendación técnica sustentada.

- **Autoría:** máximo dos estudiantes. Los autores comparten la responsabilidad por los datos, el método, las fuentes, los resultados y la integridad académica; ambos deberán poder explicar el análisis completo.
- **Extensión:** máximo **8 páginas** del PDF, desde el título y los autores hasta la última página de Referencias, incluyendo figuras y tablas, salvo que el enunciado indique otra extensión. La distribución entre secciones es libre.
- **Formato:** utilizar como base el [Informe Técnico No. 02 editable](../../examples/informe_tecnico_02/), conservando tamaño y márgenes de página, tipografías, encabezados, pies, numeración de líneas, estilos de texto, títulos, figuras, tablas, ecuaciones y referencias. Ajustar las subsecciones al caso.
- **Anexos:** únicamente cuando se soliciten en el enunciado. El material reproducible complementario se entrega por separado.

## 2. Estructura del informe

| Elementos preliminares (sin numeración) | Secciones numeradas | Elementos finales (sin numeración) |
|---|---|---|
| Título, Autores, Resumen, Palabras clave | 1. Introducción; 2. Área de estudio y datos; 3. Metodología; 4. Resultados; 5. Discusión; 6. Recomendación técnica; 7. Conclusiones | Disponibilidad de datos y código; Referencias |

Las subsecciones se adaptan al problema técnico. Consulte la estructura sugerida en el enunciado.

## 3. Contenido de las secciones

### Título, autores, resumen y palabras clave

El título debe identificar el problema y, cuando resulte pertinente, la variable, el método o el territorio. El código del caso se incluye según el formato del documento de referencia.

Los nombres y correos institucionales se presentan sin títulos académicos.

El **Resumen** será autosuficiente; se recomiendan **150–200 palabras** que sinteticen el objetivo, los datos y el método, los resultados principales y la conclusión o decisión técnica. Evite antecedentes extensos, citas innecesarias y afirmaciones ajenas al análisis. Defina las siglas no universales que utilice.

Incluya normalmente **4–6 palabras clave** representativas del contenido técnico.

### 1. Introducción

Presente el problema, su pertinencia para la teledetección y los antecedentes científicos necesarios para comprenderlo. Formule el objetivo claramente en el último párrafo.

### 2. Área de estudio y datos

Describa las características territoriales relevantes: localización, extensión, relieve, cobertura, clima o estacionalidad, según corresponda.

Identifique los datos utilizados:

- misión, plataforma, sensor, producto, colección y nivel de procesamiento;
- fecha o periodo, resoluciones relevantes y sistema de referencia;
- magnitud física, factores de escala, información de calidad y correcciones incorporadas;
- fuente de acceso.

Una tabla puede sintetizar las especificaciones; el texto explica la pertinencia de los datos.

### 3. Metodología

Describa el diseño, los criterios de selección, el preprocesamiento aplicado, las variables o transformaciones, los parámetros, el análisis y, cuando corresponda, la validación y sus métricas. Identifique el software y su versión cuando sean relevantes para reproducir el procedimiento.

Reconozca las correcciones que incorpora el producto y justifique cualquier procesamiento adicional.

### 4. Resultados

Presente la evidencia obtenida: valores, patrones, tendencias, mapas, gráficos, estadísticas y comparaciones. Destaque los hallazgos vinculados al objetivo. Utilice el término «significativo» en sentido estadístico únicamente cuando exista una prueba inferencial que lo respalde.

### 5. Discusión

Interprete los resultados y relaciónelos con los fundamentos físicos, la metodología y la literatura pertinente. Explique los posibles mecanismos con la cautela que permita el diseño.

Declare el alcance, los supuestos y las condiciones de validez. Analice cómo afectan la interpretación las fuentes de incertidumbre, por ejemplo, la resolución, el soporte observacional, el tamaño y distribución de muestras, la calidad de la referencia o el territorio y periodo estudiados.

### 6. Recomendación técnica

Formule una decisión profesional específica y operativa derivada de los resultados y la discusión. Indique bajo qué condiciones resulta válida.

### 7. Conclusiones

Responda directamente al objetivo mediante los hallazgos principales y sus condiciones de validez. No introduzca resultados ni referencias nuevas.

### Disponibilidad de datos y código

Identifique los datos originales, los suministrados por la asignatura, los datos externos, los productos derivados, el código utilizado, el software y la ubicación de los materiales que permiten reproducir el análisis. Indique las restricciones de acceso o licenciamiento, cuando existan. También se incluirá la declaración de uso de IA cuando corresponda (véase el apartado 7).

### Referencias

Incluya únicamente las fuentes citadas en el informe, de acuerdo con el apartado 6.

## 4. Figuras, tablas y cartografía

Las figuras y tablas se numeran por separado y de manera consecutiva; deben citarse en el texto antes de aparecer. Cada una deberá aportar evidencia o complementar la interpretación; evite duplicar sus valores en el texto. Su número depende de las necesidades del análisis.

### Figuras

Las figuras deberán ser legibles al tamaño final y utilizar ejes, unidades, escalas y simbología claros. Mantenga proporciones, márgenes internos y estilos coherentes. El pie debe identificar el contenido, paneles, símbolos, unidades, fechas y fuentes, según corresponda.

Priorice las figuras elaboradas a partir de datos trazables; cite el material externo necesario. Para mapas, consulte las [normas cartográficas](../normas_editoriales/mapas_informes_tecnicos.md).

### Tablas

Utilice encabezados inequívocos, unidades, cifras significativas acordes con la precisión de los datos y notas cuando sean necesarias. Los títulos y pies siguen el formato del documento editable.

## 5. Notación científica y unidades

- Elabore las ecuaciones con el editor de ecuaciones; numérelas consecutivamente al margen derecho cuando se referencien en el texto.
- Escriba las variables matemáticas y símbolos de magnitudes en cursiva; las abreviaturas y operadores técnicos, en letra recta (OA, SVM, RT, LULC). Utilice «coeficiente Kappa» en texto y κ como símbolo matemático.
- Emplee preferentemente el Sistema Internacional de Unidades. Use coma decimal (0,86), espacio antes del símbolo de porcentaje (60 %), el signo × en dimensiones (30 × 30 km) y raya corta en intervalos (B2–B8).
- Defina las siglas no universales en su primera aparición. El resumen y los pies de figuras o tablas pueden necesitar definiciones independientes. Cuando sea útil, indique el término original de una sigla internacional, por ejemplo, uso y cobertura del suelo (LULC).

## 6. Citación y referencias

La Serie utiliza una **variante IEEE compacta**. Numere las referencias según el orden de primera aparición en el texto: `[1]`, `[2]`, `[3]`. Agrupe citas de manera compacta cuando corresponda: `[1,2]` o `[4–6]`.

Las referencias deben ser pertinentes, identificables, efectivamente consultadas y coherentes en su formato. Incluya DOI cuando exista y verifique la correspondencia entre citas y referencias.

| Tipo de afirmación | Fuente preferente |
|---|---|
| Fundamentos físicos, relaciones biofísicas, interpretación y métodos | Literatura científica revisada por pares |
| Especificaciones, calibración, resolución, niveles de procesamiento, factores de escala y control de calidad | Documentación oficial de la misión, sensor, producto o agencia |
| Colecciones, funciones y procedimientos computacionales | Documentación oficial de la plataforma o API |
| Límites, estadísticas e inventarios territoriales | Institución responsable de los datos |

Los tutoriales y materiales divulgativos pueden apoyar el aprendizaje; las afirmaciones científicas y metodológicas deberán sustentarse en literatura y documentación técnica pertinente.

## 7. Reproducibilidad e integridad académica

Documente el origen de los datos, los procedimientos y parámetros necesarios para reconstruir el análisis. Entregue el código utilizado para producir evidencia central cuando corresponda, y documente las operaciones realizadas mediante interfaces gráficas. Las imágenes satelitales recuperables de fuentes oficiales pueden identificarse mediante sus productos, fechas y demás metadatos, sin adjuntar las colecciones completas.

Diferencie el material producido por los autores, el suministrado por la asignatura y el procedente de terceros. Respete sus licencias, atribuya el material externo y declare la reutilización de trabajos previos. La fabricación o alteración injustificada de datos, resultados o referencias constituye una falta de integridad académica.

### Uso de inteligencia artificial generativa

La IA puede utilizarse para apoyar la comprensión de conceptos, la organización del texto, la revisión lingüística y la programación. Los autores son responsables de verificar las ecuaciones, los cálculos, el código, los datos, los productos, las afirmaciones, las referencias y las conclusiones.

Debe declararse su uso cuando contribuya sustancialmente a la generación o reformulación de texto, la traducción, el diseño metodológico, la programación, la interpretación de resultados o la generación o edición de diagramas y figuras. Indique brevemente la herramienta y el propósito al final de **Disponibilidad de datos y código**; no es necesario incluir las conversaciones completas o las instrucciones dadas a la herramienta, salvo solicitud expresa del caso.

La corrección ortográfica, la búsqueda de sinónimos y los ajustes tipográficos sin aportes intelectuales sustantivos no requieren declaración.

No se admite presentar evidencia empírica inexistente o generada artificialmente como observación real, utilizar referencias inventadas, incorporar resultados sin verificar ni presentar interpretaciones que los autores no puedan defender. Estas disposiciones complementan las normas institucionales de integridad académica.

## 8. Entrega y lista de verificación

La entrega ordinaria incluye el **PDF y el DOCX editable del mismo informe final**, junto con los scripts, datos derivados y documentación indispensable para reproducir las evidencias cuando corresponda. El límite de páginas se comprueba en el PDF. El enunciado establece los productos particulares; consulte en Moodle / Plataforma UQ las fechas y condiciones aplicables.

Antes de entregar, compruebe:

- [ ] PDF y DOCX corresponden al mismo contenido y se ajustan a la extensión y al formato.
- [ ] Secciones, subsecciones, objetivo y evidencias corresponden a la TAREA.
- [ ] Datos, método, parámetros, scripts y productos derivados son trazables.
- [ ] Figuras y tablas están citadas, son legibles y aportan evidencia.
- [ ] Resultados, Discusión, Recomendación técnica y Conclusiones cumplen sus funciones.
- [ ] Alcance, limitaciones e incertidumbres están documentados.
- [ ] Siglas, unidades, cifras, notación, citas y referencias son consistentes.
- [ ] Se declara el uso de IA cuando corresponde.
- [ ] Se adjuntan los archivos requeridos de acuerdo con las condiciones de entrega.
