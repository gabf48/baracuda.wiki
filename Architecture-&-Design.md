4.1 Paradigm

The project uses a structured Page Object Model (POM) approach, splitting logic into:

BasePage: common Selenium actions

CategoryPage: product extraction & pagination

ProductPage: detailed product data extraction

ExcelWriter: generates files and sheets

This makes the project modular, scalable, and easy to maintain.