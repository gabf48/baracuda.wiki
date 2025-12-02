baracuda-main/
│
├── data.xlsx                      # Example of generated output
│
├── pages/                         # Page Object Model
│   ├── base_category_page.py
│   ├── pagination.py
│   ├── product_page.py
│
├── scripts/
│   └── extract_data.py            # Main script
│
├── utils/
│   ├── base_page.py               # Selenium wrapper
│   ├── browser_utils.py           # Browser initialization
│   ├── excel_writer.py            # Excel generation
│
└── .github/workflows/
    └── run-selenium.yml           # CI for Selenium
