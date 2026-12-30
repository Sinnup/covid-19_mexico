### Covid 19 Mexico

The purpose of this project is to show some plots and other relevant 
information about the evolution of Covid-19 in Mexico and to demonstrate
that we as human race have been adapting to this new virus faster than ever
before and the rate of deaths has decreased and continues decreasing, even
if the virus continues infecting people.

## Instalation

Choose your Anaconda installer in order to work with Jupyter Notebook or Visual Studio Code
https://www.anaconda.com/products/individual#Downloads
https://code.visualstudio.com/download.

## Datasets

The dataset we work with is found here:
http://datosabiertos.salud.gob.mx/gobmx/salud/datos_abiertos/datos_abiertos_covid19.zip
https://www.gob.mx/salud/documentos/datos-abiertos-152127.

Download it and change the name of the file in the jupyter corresponding cell.
## Sitio publicado

https://covid-19-mexico-exploratory.web.app

Para regenerar `Covid19Mexico/public/index.html` desde el notebook, exporta con las
imágenes como archivos externos (no incrustadas en base64) para mantener la página ligera:

```
jupyter nbconvert --to html --no-input --ExtractOutputPreprocessor.enabled=True Covid19Mexico.ipynb
```

Después despliega con `firebase deploy --only hosting` desde la carpeta `Covid19Mexico/`.
