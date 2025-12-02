### The project includes a CI workflow:

File: `.github/workflows/run-selenium.yml`

### Pipeline tasks:

* sets up Python 3.13

* installs dependencies

* configures Firefox + Selenium

* runs scraper in headless mode

* optionally uploads results as artifacts

### Can be extended for:

* cron jobs

* notifications

* automated data exports