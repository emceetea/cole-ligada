# Cole Ligada

![Cole Ligada](documentation/specimen.png)

**Cole Ligada** es una letra escolar ligada (cursiva de cole) diseñada por Santiago Expósito Jiménez, maestro de Educación Primaria, para niños y niñas que aprenden a leer y escribir en letra ligada. Todas las minúsculas entran y salen por el mismo punto de unión, de modo que cualquier pareja de letras se enlaza sin formas especiales. Las alturas se ajustan a la pauta escolar de cuatro líneas, con tres franjas iguales.

*Cole Ligada is a Spanish school cursive designed by Santiago Expósito Jiménez, a primary school teacher. Every lowercase letter enters and exits at the same joining point, so letters connect smoothly. Regular and Bold, GF Latin Core.*

## Estructura

- `fonts/ttf/`: fuentes listas para instalar (Regular y Bold).
- `sources/`: archivos fuente UFO (comprimidos, .ufoz) y `config.yaml` para compilarlas con [gftools builder](https://github.com/googlefonts/gftools).
- `documentation/`: muestra y descripción.

## Compilar

```
pip install -r requirements.txt
cd sources && gftools builder config.yaml
```

## Licencia

SIL Open Font License 1.1. Ver [OFL.txt](OFL.txt).

Parte de la familia [Cole](https://github.com/emceetea/cole).
