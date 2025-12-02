6.1 browser_utils.py

**Responsible for:**

* WebDriver setup

* headless mode configuration

* timeouts

6.2 base_page.py

**Contains reusable actions such as:**

* find_element / find_elements

* click

* scroll

* smart wait utilities

6.3 pagination.py

**Handles:**

* detecting next/previous buttons

* navigating pages

* checking for the last page

6.4 product_page.py

**Extracts product-level data:**

* name

* description

* image URLs

* price

* specifications (if available)

6.5 excel_writer.py

**Handles:**

* generating Excel files per category

* adding rows

* handling multiple sheets