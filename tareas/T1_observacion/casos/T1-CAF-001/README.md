# T1-CAF-001 · Diseño de una estrategia de observación remota para cultivos de café en el Quindío

**Serie Técnica de Teledetección · Informe Técnico No. 01**

## Planteamiento y objetivo

La caficultura del Quindío se desarrolla en un paisaje andino de relieve complejo, unidades productivas de distintos tamaños, mosaicos de vegetación y disponibilidad de imágenes ópticas condicionada por la nubosidad.

**Objetivo:** diseñar y justificar una estrategia de observación remota de los cultivos de café mediante el análisis de sus requerimientos de observación, respuesta espectral, escala espacial, disponibilidad temporal efectiva y características de los productos.

### Sistemas de observación

Cada equipo analizará como mínimo tres alternativas. Dos son comunes a todos:

- Sentinel-2 MSI.
- Landsat 8/9.

La tercera alternativa será seleccionada por el equipo y deberá justificarse técnicamente. Podrán considerarse otras misiones satelitales de observación óptica o productos armonizados.

## Materiales del caso

- [Datos y cartografía](datos/): límite departamental, inventarios de Sentinel-2 y Landsat 8/9 y estadísticas de disponibilidad 2021–2025.
- [Diccionario de datos](datos/DICCIONARIO_DATOS.md).
- [Script de auditoría de disponibilidad óptica y documentación](scripts/).
- [Bibliografía de partida](referencias/).
- [Rúbrica de T1](../../../../docs/rubricas/T1_rubrica.md).
- [Guía para autores](../../../../docs/guia_general/guia_para_autores.md) e [Informe técnico de referencia editable](../../../../examples/informe_tecnico_02/).
- [Condiciones de entrega](ENTREGA_2026-2.md).

## Decisiones técnicas y evidencias

### E1. Contexto territorial

Elabore un mapa que permita comprender la localización, configuración territorial y contexto general de las áreas cafeteras; incluya el relieve cuando sea pertinente.

### E2. Requerimientos de observación y evidencia espectral

Identifique las propiedades del cultivo relevantes para su caracterización y seguimiento, distinguiendo la magnitud observada por el sensor de las propiedades biofísicas que se infieren indirectamente.

Relacione la respuesta espectral con procesos de absorción, reflexión, transmisión o emisión y con las regiones VIS, NIR, SWIR y, cuando exista justificación, TIR.

**Evidencia:** al menos una figura elaborada por el equipo a partir de bibliotecas espectrales, datos satelitales, mediciones documentadas, literatura científica u otras fuentes trazables.

### E3. Adecuación espacial

Analice la relación entre el tamaño de las unidades productivas y el tamaño del píxel. Considere fragmentación, mosaicos de coberturas, vegetación asociada, relieve, sombras y píxeles mixtos.

**Evidencia:** una representación o análisis que sustente la adecuación de los sistemas a la escala de los cultivos de café.

### E4. Disponibilidad temporal efectiva

Diferencie la frecuencia nominal de revisita de la disponibilidad efectiva. Utilice los datos 2021–2025 para analizar adquisiciones brutas, fechas únicas y fechas válidas por píxel, variabilidad interanual y estacional, periodos favorables y restrictivos, y efecto de nubes y sombras.

Las estadísticas suministradas representan el **departamento del Quindío**, a una escala estadística de 250 m, no exclusivamente las superficies cafeteras. El archivo MONTHLY describe el patrón mensual agregado de los cinco años.

**Evidencia:** al menos un gráfico propio elaborado a partir de los datos suministrados. Para la tercera alternativa, documente la cobertura, revisita y disponibilidad de datos sobre el área y periodo de interés mediante fuentes trazables o consultas a los catálogos; distinga lo verificable de la disponibilidad potencial.

### E5. Comparación de alternativas y compatibilidad

Identifique para cada alternativa la misión, el sensor, el producto y nivel de procesamiento, la magnitud física disponible, las resoluciones pertinentes, las bandas, la información de calidad y las correcciones incorporadas.

Si propone una estrategia multisensor, examine la comparabilidad espectral, radiométrica, espacial, geométrica y temporal de los productos. Cuando corresponda, deberá consultarse si existen procedimientos o productos diseñados específicamente para mejorar la comparabilidad entre misiones.

**Evidencia:** matriz técnica que compare capacidad espectral, adecuación espacial, disponibilidad temporal efectiva, restricciones atmosféricas, producto, acceso y limitaciones. Justifique los pesos o puntuaciones si los utiliza.

## Producto técnico principal

**Estrategia de observación remota para cultivos de café en el Quindío.**

La estrategia establecerá el sistema principal y, si es necesario, un sistema complementario; los productos, las bandas prioritarias, la escala espacial, la estrategia temporal, el tratamiento de las restricciones atmosféricas y las condiciones de validez e incertidumbre. La selección o el descarte de alternativas se sustentará en las evidencias anteriores.

## Estructura específica del informe

Utilice la estructura común de la [Guía para autores](../../../../docs/guia_general/guia_para_autores.md). Las subsecciones de Metodología y Resultados podrán organizarse así:

| Metodología | Resultados |
|---|---|
| 3.1. Diseño de la evaluación | 4.1. Observabilidad espectral y adecuación espacial |
| 3.2. Requerimientos de observación y análisis espectral | 4.2. Disponibilidad temporal efectiva |
| 3.3. Evaluación de la adecuación espacial | 4.3. Comparación de alternativas |
| 3.4. Evaluación de la disponibilidad temporal efectiva | 4.4. Estrategia de observación resultante |
| 3.5. Comparación de sistemas | |
| 3.6. Compatibilidad e integración (cuando corresponda) | |

En la Discusión, interprete los compromisos entre resolución espacial y temporal, nubosidad, píxeles mixtos y complementariedad de los sistemas. Incluya una subsección de alcance e incertidumbre. La Recomendación técnica concretará la estrategia propuesta en función de las evidencias.

## Entrega

Informe técnico de máximo **8 páginas**, en PDF y DOCX, elaborado por un máximo de dos estudiantes. Consulte las [condiciones de entrega](ENTREGA_2026-2.md) y la fecha y hora límite en Moodle / Plataforma UQ.

---

**Versión del caso:** 1.1 · semestre 2026-2.
