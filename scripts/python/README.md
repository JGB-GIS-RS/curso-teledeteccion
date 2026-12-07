# Python

Notebooks docentes de teledetección con Landsat 9.

## Notebooks disponibles

| Notebook | Propósito | Ejecución |
| --- | --- | --- |
| [000 · Corrección atmosférica DOS1](000_2026_RS_L9_DOS1_GEE.ipynb) | Reflectancia óptica a partir de Landsat 9 mediante DOS1 y Google Earth Engine. | [Colab](https://colab.research.google.com/github/JGB-GIS-RS/curso-teledeteccion/blob/main/scripts/python/000_2026_RS_L9_DOS1_GEE.ipynb) |
| [001 · Temperatura superficial mediante RTE](001_2026_RS_L9_LST_RTE.ipynb) | Estimación de LST mediante radiancia térmica, emisividad, parámetros atmosféricos y ecuación de transferencia radiativa. | [Colab](https://colab.research.google.com/github/JGB-GIS-RS/curso-teledeteccion/blob/main/scripts/python/001_2026_RS_L9_LST_RTE.ipynb) |
| [002 · Índices espectrales](002_2026_RS_L9_SPECTRAL_INDICES.ipynb) | Cálculo e interpretación de índices espectrales, incluido NDVI y NDBI, y exploración de umbrales. | [Colab](https://colab.research.google.com/github/JGB-GIS-RS/curso-teledeteccion/blob/main/scripts/python/002_2026_RS_L9_SPECTRAL_INDICES.ipynb) |

## Antes de ejecutar

- En 000, configure el proyecto de Google Earth Engine y verifique el acceso a las geometrías de Barranquilla y de objetos oscuros. Si no dispone de los recursos originales, utilice geometrías equivalentes documentadas.
- 001 y 002 requieren los archivos de entrada en Google Drive. Ajuste las rutas del notebook a la ubicación de los datos suministrados para la práctica; 002 utiliza el archivo `L9_DOS1_reflectance.tif`.
- Documente las dependencias, los parámetros, las fuentes de datos y las salidas utilizadas.

Los scripts específicos de cada caso se encuentran junto a sus enunciados.
