# Informe técnico de referencia y base editable · Informe Técnico No. 02

Esta carpeta contiene el **Informe Técnico No. 02**, utilizado en la **Serie Técnica de Teledetección** con una doble función:

1. servir como **ejemplo editorial terminado** de un informe técnico de la Serie; y
2. actuar como **base editable** para preparar los informes de las diferentes TAREAS.

El documento de referencia desarrolla el caso:

> **Efecto del tamaño y balance de las muestras de entrenamiento en la clasificación de coberturas mediante Support Vector Machine y Random Trees.**

Su contenido científico corresponde exclusivamente a ese estudio. **No constituye una solución para otros casos ni una metodología que deba copiarse de manera automática.**

> **Nota sobre autoría:** el Informe Técnico No. 02 conserva los autores del estudio de referencia. Esta composición no modifica la regla académica de la Serie: los informes estudiantiles tendrán un máximo de dos autores.

## Archivo editable

El único documento base de trabajo de la Serie es:

[**Informe_Tecnico_02_Referencia.docx**](Informe_Tecnico_02_Referencia.docx)

No existe una plantilla paralela. El estudiante debe descargar una copia de este documento y utilizar **Guardar como** antes de iniciar su informe. El propósito es conservar la configuración editorial y los estilos del documento, no reutilizar su contenido científico.

## Cómo utilizar el documento

Al preparar un nuevo Informe Técnico:

1. descargue `Informe_Tecnico_02_Referencia.docx`;
2. guarde inmediatamente una copia con el nombre solicitado para la TAREA;
3. actualice número del informe, título, autores, correos, semestre y fecha;
4. conserve la configuración de página, encabezados, pies, numeración de líneas y estilos editoriales;
5. elimine o sustituya **todo el contenido científico del ejemplo**, incluidas figuras, tablas, ecuaciones, resultados y referencias;
6. adapte las subsecciones de Metodología, Resultados y demás apartados al problema específico de la TAREA;
7. compruebe el cumplimiento de la **Guía para autores**, la rúbrica correspondiente y las condiciones particulares del enunciado.

## Qué debe conservarse y qué debe adaptarse

| Conservar | Sustituir o adaptar |
|---|---|
| Tamaño de página y márgenes | Número del Informe Técnico |
| Tipografías y estilos | Título |
| Encabezados y pies de página | Autores, correos, semestre y fecha |
| Numeración de líneas | Todo el contenido científico |
| Estilos de títulos y subtítulos | Subsecciones específicas de la TAREA |
| Estilos de figuras y pies de figura | Figuras y sus contenidos |
| Estilos y estructura gráfica de tablas | Tablas y sus contenidos |
| Estilos de ecuaciones y referencias | Ecuaciones y referencias del estudio |
| Arquitectura editorial principal de la Serie | Desarrollo metodológico y evidencias requeridas por cada caso |

> **Regla fundamental:** se conserva la **arquitectura editorial principal**, pero las **subsecciones se adaptan al problema técnico**. Los subtítulos específicos del Informe Técnico No. 02 —por ejemplo, segmentación, diseño de muestras o configuración de clasificadores— no deben trasladarse a una TAREA donde no sean metodológicamente pertinentes.

## Arquitectura editorial de la Serie

Los informes conservan la siguiente estructura general:

- Resumen
- Palabras clave
- 1. Introducción
- 2. Área de estudio y datos
- 3. Metodología
- 4. Resultados
- 5. Discusión
- 6. Recomendación técnica
- 7. Conclusiones
- Disponibilidad de datos y código
- Referencias

**Resumen, Palabras clave, Disponibilidad de datos y código y Referencias no llevan numeración.** Las subsecciones se definen de acuerdo con la TAREA.

## Qué debe contener cada sección

### Resumen

Síntesis autosuficiente del problema u objetivo, datos y enfoque metodológico esenciales, resultados principales y conclusión o decisión técnica. Como referencia editorial, se recomienda no exceder **200 palabras**.

### Palabras clave

Entre **cuatro y seis** términos o expresiones breves que representen el contenido técnico del informe. Deben aportar capacidad de identificación temática y evitar repetir innecesariamente palabras del título.

### 1. Introducción

Presenta el **problema técnico**, los antecedentes estrictamente necesarios para comprenderlo, su pertinencia y el objetivo del estudio. No debe convertirse en un marco teórico extenso ni en una revisión general de la teledetección.

### 2. Área de estudio y datos

Describe las características territoriales que afectan la interpretación del problema y documenta los datos utilizados. Cuando corresponda, debe identificar misión o plataforma, sensor, producto o colección, nivel de procesamiento, fecha o periodo, resoluciones relevantes, magnitud física, factores de escala, información de calidad, correcciones incorporadas y procedencia.

La información incluida debe responder a una pregunta metodológica: **¿qué características del territorio y de los datos son necesarias para comprender y reproducir el análisis?**

### 3. Metodología

Explica las **decisiones, procedimientos y criterios reproducibles** utilizados para resolver el problema. Debe documentar parámetros, transformaciones, criterios de selección, control de calidad, procedimientos de análisis, validación y métricas cuando correspondan.

No debe redactarse como un tutorial de botones o menús de software. Las subsecciones de esta sección son **específicas de cada TAREA**.

### 4. Resultados

Presenta **qué se obtuvo** mediante valores, patrones, tendencias, mapas, gráficos, tablas o comparaciones. La evidencia debe estar vinculada con el objetivo y con las decisiones que posteriormente serán discutidas.

No deben repetirse mecánicamente en el texto todos los valores de una tabla o todos los elementos visibles en una figura. Tampoco debe introducirse aquí la interpretación metodológica que corresponde a la Discusión.

### 5. Discusión

Interpreta **qué significan los resultados**, los relaciona con fundamentos físicos, metodológicos o literatura pertinente y analiza compromisos, limitaciones y transferibilidad. Debe diferenciarse claramente de los Resultados.

Cuando la TAREA lo requiera, debe incluir explícitamente el **alcance de los resultados y la incertidumbre metodológica**, declarando supuestos, restricciones de los datos y condiciones bajo las cuales las conclusiones son válidas.

### 6. Recomendación técnica

Convierte la evidencia en una **decisión profesional**. Debe establecer qué debería hacerse, con qué datos, sistema o método, bajo qué condiciones y con qué limitaciones. La recomendación no puede aparecer como una opinión aislada: debe poder reconstruirse a partir de los resultados y la discusión.

### 7. Conclusiones

Responde directamente al objetivo mediante hallazgos declarativos, sintéticos y sustentados. No introduce resultados, referencias ni procedimientos nuevos y no repite la Recomendación técnica.

### Disponibilidad de datos y código

Documenta la procedencia de datos suministrados y externos, productos derivados, scripts o notebooks, software y versiones relevantes, ubicación del material reproducible y restricciones de acceso cuando existan. Cuando corresponda, también debe incluir las declaraciones requeridas por la Guía para autores sobre uso de herramientas de inteligencia artificial generativa.

### Referencias

Incluye únicamente las fuentes citadas en el informe. **Las referencias y las citas en el texto deben presentarse en formato IEEE**, utilizando la variante IEEE compacta definida en la **Guía para autores**: numeración según el orden de primera aparición, citas entre corchetes —por ejemplo `[1]`, `[2]`, `[4–6]`— y referencias bibliográficas consistentes, con DOI cuando exista.

Para afirmaciones científicas deben priorizarse fuentes primarias y literatura arbitrada; para especificaciones de productos, misiones o procesamiento deben utilizarse preferentemente fuentes oficiales.

## Figuras, tablas y ecuaciones

El Informe Técnico No. 02 muestra ejemplos reales de composición de figuras, tablas, ecuaciones, notas y pies. Estos elementos pueden utilizarse para conservar su **formato y estilo**, pero su contenido debe sustituirse completamente.

No existe una cuota fija de figuras, tablas o ecuaciones. Cada elemento debe tener una función analítica, ser citado en el texto antes de aparecer y aportar evidencia que no sea redundante.

## Relación con los demás documentos del curso

Los documentos cumplen funciones distintas y complementarias:

- **Enunciado de la TAREA:** define el problema, las decisiones técnicas y las evidencias específicas que deben producirse.
- **Guía para autores:** establece las normas científicas y editoriales comunes de la Serie.
- **Rúbrica:** define los criterios mediante los cuales se evalúa la calidad del trabajo.
- **Informe técnico de referencia y base editable:** muestra cómo se materializan esas normas en un documento terminado y proporciona los estilos para redactar uno nuevo.

## Extensión y entrega

Como norma general, el informe completo tiene un máximo de **8 páginas**, incluyendo título, autores, figuras, tablas, Disponibilidad de datos y código y Referencias, salvo que el enunciado establezca explícitamente otra condición.

La entrega ordinaria incluye **el PDF final y el DOCX editable del mismo informe**. Los archivos reproducibles complementarios se entregarán según lo indicado en el enunciado o en la hoja de entrega de la TAREA.

No deben modificarse arbitrariamente márgenes, tipografías, interlineados, encabezados, numeración de líneas u otros elementos editoriales para ganar espacio.

---

**Estado:** documento de referencia y base editable de la Serie Técnica de Teledetección.
