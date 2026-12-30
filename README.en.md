[Lee esta página en español](README.md)

# Dollar price in Chile

A web page that shows how many Chilean pesos one dollar is worth.

**[See the price](https://svn11x.github.io/dolar_scraper_web/)**

![A card with the price of the dollar in Chilean pesos and the date and time of the last update.](docs/images/capture-page.en.svg)

## The idea in one minute

Before you buy something in dollars you want to know how much it is in pesos, without searching among ads.

The page solves it like this:

1. **🔄 Ask.** A program asks for the value every hour.
2. **💾 Save.** The value is kept in a file of the repository.
3. **👀 Look.** You open the page and read the price.

## Words you will find

| Word | What it means |
| --- | --- |
| Observed dollar | The official value of the dollar in Chile for one day. |
| Repository | The project folder on GitHub, with its history. |
| GitHub Actions | The GitHub service that runs programs by itself. |
| JSON | A text file that keeps data in order. |

## Quick start

To check the price, just [open the page](https://svn11x.github.io/dolar_scraper_web/). You install nothing. The page is in Spanish.

To try it on your computer you need [Git](https://git-scm.com/downloads), which downloads the project, and [Python](https://www.python.org/downloads/) 3.9 or later. Type this in a terminal, the window where you give orders with text:

```bash
git clone https://github.com/SVN11X/dolar_scraper_web
cd dolar_scraper_web
python -m pip install -r requirements.txt tzdata
python src/scraper.py
python -m http.server 8000
```

The program writes the price in `data/precios.json`. Then open `http://localhost:8000` in the browser. The `tzdata` package brings the time zones, which Windows does not include for Python.

## One step further: what happens inside

![A Python program asks mindicador.cl for the value, GitHub saves the file and the page shows it.](docs/images/how-it-works.en.svg)

GitHub Actions runs a Python program every hour. The program asks [mindicador.cl](https://mindicador.cl/), a service of economic indicators, for the observed dollar and saves the value. The page only reads that file.

The date you see is the time the program ran, not the date of the value. If the request fails, the previous data stays. For important decisions, confirm the value at the Central Bank of Chile.

## Go deeper

| If you want to | Read |
| --- | --- |
| See how the value is asked for | [src/scraper.py](src/scraper.py) |
| See when it runs | [The automatic workflow](.github/workflows/scraper_workflow.yml) |
| See the last saved data | [data/precios.json](data/precios.json) |

## Contributing

You can open an issue, which is a report or a question on GitHub, or propose a change.

## License

No license was chosen yet. Until then, the rights stay with the author.
