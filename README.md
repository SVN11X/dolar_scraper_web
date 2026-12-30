[Read this page in English](README.en.md)

# Precio del dólar en Chile

Una página web que muestra cuántos pesos chilenos vale un dólar.

**[Ver el precio](https://svn11x.github.io/dolar_scraper_web/)**

![Una tarjeta con el precio del dólar en pesos chilenos y la fecha y hora de la última actualización.](docs/images/capture-page.es.svg)

## La idea en un minuto

Antes de comprar algo en dólares quieres saber cuánto es en pesos, sin buscar entre anuncios.

La página lo resuelve así:

1. **🔄 Consulta.** Un programa pide el valor cada hora.
2. **💾 Guarda.** El valor queda en un archivo del repositorio.
3. **👀 Mira.** Abres la página y lees el precio.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| Dólar observado | El valor oficial del dólar en Chile para un día. |
| Repositorio | La carpeta del proyecto en GitHub, con su historial. |
| GitHub Actions | El servicio de GitHub que ejecuta programas solo. |
| JSON | Un archivo de texto que guarda datos ordenados. |

## Inicio rápido

Para consultar el precio basta con [abrir la página](https://svn11x.github.io/dolar_scraper_web/). No instalas nada.

Para probarlo en tu equipo necesitas [Git](https://git-scm.com/downloads), que descarga el proyecto, y [Python](https://www.python.org/downloads/) 3.9 o superior. Escribe esto en una terminal, la ventana donde se dan órdenes con texto:

```bash
git clone https://github.com/SVN11X/dolar_scraper_web
cd dolar_scraper_web
python -m pip install -r requirements.txt tzdata
python src/scraper.py
python -m http.server 8000
```

El programa escribe el precio en `data/precios.json`. Después abre `http://localhost:8000` en el navegador. El paquete `tzdata` trae las zonas horarias, que Windows no incluye para Python.

## Un paso más: qué pasa por dentro

![Un programa de Python pide el valor a mindicador.cl, GitHub guarda el archivo y la página lo muestra.](docs/images/how-it-works.es.svg)

GitHub Actions ejecuta cada hora un programa de Python. El programa pide el dólar observado a [mindicador.cl](https://mindicador.cl/), un servicio de indicadores económicos, y guarda el valor. La página solo lee ese archivo.

La fecha que ves es la hora en que corrió el programa, no la fecha del valor. Si la consulta falla, se mantiene el dato anterior. Para decisiones importantes, confirma el valor en el Banco Central de Chile.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver cómo se pide el valor | [src/scraper.py](src/scraper.py) |
| Ver cuándo se ejecuta | [El flujo automático](.github/workflows/scraper_workflow.yml) |
| Ver el último dato guardado | [data/precios.json](data/precios.json) |

## Contribuir

Puedes abrir un issue, que es un aviso o una pregunta en GitHub, o proponer un cambio.

## Licencia

Todavía no se ha elegido una licencia. Mientras tanto, los derechos son del autor.
