# Web Scraping Project

This project demonstrates basic web scraping with Python using `requests`, `BeautifulSoup`, and `pandas`.

## What It Does

- Fetches data from: `https://www.scrapethissite.com/pages/forms/`
- Parses the HTML table
- Extracts table headers and rows
- Stores the scraped results in a CSV file

## Project Files

- `web_scraping.ipynb`: Jupyter notebook containing the scraping workflow
- `web_scrappng (1).csv`: Existing scraped output in this workspace
- `screenshots/workflow.png`: Workflow screenshot
- `screenshots/data-preview.png`: Data preview screenshot

## Requirements

- Python 3.9+
- Packages:
  - beautifulsoup4
  - requests
  - pandas

Install dependencies:

```bash
pip install beautifulsoup4 requests pandas
```

## How To Run

1. Open `web_scraping.ipynb` in Jupyter.
2. Run cells in order.
3. The final cell writes output to a CSV file.

## Screenshots

### Workflow

![Workflow](screenshots/workflow.png)

### Data Preview

![Data Preview](screenshots/data-preview.png)

## Notes

- The notebook currently writes to `web_scrappng.csv`.
- A CSV named `web_scrappng (1).csv` is already present in this project.

## License

This project is for educational use.
