# T2-INC-001 · Cambio espectral y recuperación postincendio en Romerales, PNN Los Nevados

**Serie Técnica de Teledetección · Informe Técnico No. 02**

## Planteamiento y objetivo

En octubre de 2024 se presentó un incendio de cobertura vegetal en el entorno del Parque Nacional Natural Los Nevados, con propagación hacia Romerales.

**Objetivo:** cuantificar la magnitud y distribución espacio-temporal del cambio espectral de la vegetación asociado al incendio mediante Sentinel-2, NBR y diferencias temporales, evaluando el soporte observacional, la evolución posterior y la incertidumbre.

## Datos y dominio de análisis

| Estado | Fecha | Función |
|---|---|---|
| PRE | 04-sep-2024 | Condición previa |
| Evento | 12-oct-2024 | Fecha de referencia del incendio |
| POST | 29-oct-2024 | Condición posterior |
| REC | 10-ago-2026 | Estado principal de evolución posterior |
| REC-SENS | 19-sep-2026 | Evaluación de sensibilidad temporal |

La auditoría previa obtuvo coberturas válidas aproximadas de 100 % (PRE), 97,65 % (POST) y 94,06 % (REC). REC-SENS tiene menor cobertura espacial, pero es estacionalmente más próxima a PRE.

Durante el periodo estacionalmente comparable de 2025 no se obtuvo una observación individual suficientemente completa. Documente esta limitación; 2025 no constituye un estado adicional obligatorio.

El **AOI_ANALYSIS**, de aproximadamente 1 km de radio, contiene la zona candidata de perturbación y territorio circundante de referencia. Es un dominio de análisis, no el perímetro oficial ni la superficie quemada.

- **Producto:** Sentinel-2 Level-2A, reflectancia superficial, `COPERNICUS/S2_SR_HARMONIZED`.
- **Bandas:** B8A y B12; resolución de análisis: 20 m.
- **Calidad:** Cloud Score+ (`cs_cdf ≥ 0,60` como umbral inicial) y Scene Classification Layer (SCL). Excluya ausencia de datos, píxeles defectuosos, nubes, sombras de nube, cirrus, nieve/hielo y agua cuando corresponda al dominio terrestre.
- Documente el factor de escala cuando trabaje con los valores escalados del producto.

## Materiales y lecturas

- [Área de estudio y documentación](datos/).
- [Rúbrica de T2](../../../../docs/rubricas/T2_rubrica.md).
- [Guía para autores](../../../../docs/guia_general/guia_para_autores.md) e [Informe técnico de referencia editable](../../../../examples/informe_tecnico_02/).

Lecturas para fundamentar el NBR/dNBR y sus condiciones de validez:

1. Delcourt et al. (2021). *Evaluating the Differenced Normalized Burn Ratio for Assessing Fire Severity Using Sentinel-2 Imagery in Northeast Siberian Larch Forests*. Remote Sensing, 13(12), 2311. [DOI: 10.3390/rs13122311](https://doi.org/10.3390/rs13122311).
2. Han et al. (2026). *An Improved Framework for Forest Fire Severity Assessment in Mountainous Areas Based on the dNBR Index: A Case Study from Central Yunnan, China*. Remote Sensing, 18(8), 1118. [DOI: 10.3390/rs18081118](https://doi.org/10.3390/rs18081118).

## Decisiones técnicas y evidencias

### E1. Contexto y diseño temporal

Elabore un mapa del AOI_ANALYSIS y un esquema temporal que identifique PRE, evento, POST, REC y REC-SENS.

### E2. Calidad, soporte observacional y comparabilidad

Compruebe la calidad dentro del AOI, diferenciando adquisición disponible, píxel observado, píxel válido y píxel comparable. Documente la cobertura válida de cada estado y la limitación de 2025, indicando la ventana temporal consultada.

Utilice máscaras comunes:

- PRE–POST: `M_PP = M_PRE ∩ M_POST`.
- POST–REC: `M_PR = M_POST ∩ M_REC`.
- Comparación conjunta PRE, POST y REC (y PRE–REC): `M_ALL = M_PRE ∩ M_POST ∩ M_REC`.

**Evidencia:** estadísticas de cobertura válida, criterios de calidad y delimitación de las superficies comparables. Identifique las regiones sin soporte y evite comparar estadísticas de poblaciones espaciales distintas sin justificarlo.

### E3. Estados espectrales

Calcule NBR para cada observación:

`NBR = (ρ_B8A − ρ_B12) / (ρ_B8A + ρ_B12)`

Explique cómo el contraste NIR–SWIR2 responde a vegetación, humedad y condiciones superficiales asociadas al fuego.

**Evidencia:** mapas de NBR_PRE, NBR_POST y NBR_REC con escalas visuales y dominios comparables.

### E4. Perturbación

`dNBR = NBR_PRE − NBR_POST`

Valores positivos indican disminución de NBR entre PRE y POST. Analice dNBR como variable continua; la disminución espectral es compatible con perturbación, pero no constituye por sí sola una medida validada de severidad ecológica.

**Evidencia:** mapa continuo y análisis estadístico y espacial de dNBR sobre la máscara común.

### E5. Evolución posterior

`ΔNBR_POST→REC = NBR_REC − NBR_POST`

`ΔNBR_PRE→REC = NBR_REC − NBR_PRE`

La primera diferencia indica la evolución posterior a POST; la segunda, la distancia espectral de REC respecto de PRE. Un valor cercano a cero en esta última puede indicar semejanza espectral, pero no demuestra recuperación ecológica completa.

**Evidencia:** análisis espacial y cuantitativo de ambas diferencias.

### E6. Robustez e incertidumbre

Compare los resultados correspondientes a REC y REC-SENS sobre **una misma superficie válida**:

`M_SENS = M_PRE ∩ M_POST ∩ M_REC ∩ M_REC-SENS`

Conserve los mismos píxeles y criterios en ambas comparaciones. Preste especial atención a los sectores de mayor perturbación PRE–POST; pueden definirse mediante los percentiles Q75 y Q90 de dNBR (aproximadamente el 25 % y 10 % superiores). Determine los subconjuntos una sola vez sobre M_SENS y manténgalos en ambas fechas. Estos subconjuntos no representan superficie quemada ni categorías de severidad.

**Evidencia:** análisis de sensibilidad que permita comprobar si el signo, la magnitud y el patrón espacial de la evolución posterior se mantienen en los sectores de mayor perturbación. Discuta soporte observacional, estacionalidad, humedad, topografía, sombras, heterogeneidad de coberturas e incertidumbre interpretativa.

## Producto técnico principal

**Diagnóstico espacio-temporal del cambio espectral y de la evidencia de recuperación postincendio.**

El diagnóstico deberá cuantificar qué cambió, dónde y cuánto, y establecer qué evidencia existe de evolución posterior y cuáles son sus límites. Diferencie el cambio o recuperación de la respuesta espectral de la recuperación biofísica o ecológica, que requiere evidencia adicional.

## Estructura específica del informe

Utilice la estructura común de la Guía para autores. Organice las subsecciones específicas de Metodología y Resultados:

| Metodología | Resultados |
|---|---|
| 3.1. Diseño temporal y soporte observacional | 4.1. Soporte observacional |
| 3.2. Control de calidad y máscaras comunes | 4.2. Estados NBR PRE, POST y REC |
| 3.3. Cálculo de NBR | 4.3. Perturbación PRE–POST |
| 3.4. Análisis PRE–POST | 4.4. Evolución POST–REC y relación REC–PRE |
| 3.5. Análisis POST–REC y PRE–REC | 4.5. Sensibilidad temporal |
| 3.6. Sensibilidad temporal e incertidumbre | |

En la Discusión, incluya una subsección sobre alcance e incertidumbre. La Recomendación técnica propondrá una estrategia de seguimiento remoto posterior: observaciones, frecuencia y condiciones de confianza.

## Entrega

Informe técnico en PDF y DOCX, máximo ocho páginas y dos estudiantes. Consulte las condiciones y la fecha límite en Moodle / Plataforma UQ.

---

**Versión del caso:** 1.1 · semestre 2026-2.
