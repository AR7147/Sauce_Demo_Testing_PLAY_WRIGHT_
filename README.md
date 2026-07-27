# SauceDemo Automation Suite — Playwright + Python

Automated test project for **Session 3, Task 1** (SQA Internship). Built with
Playwright's Python bindings, pytest, and the Page Object Model, targeting
[saucedemo.com](https://www.saucedemo.com).

## Project structure

```
pw-python-project/
├── pages/                  # Page Object Model classes
│   ├── login_page.py
│   ├── inventory_page.py
│   ├── cart_page.py
│   └── checkout_page.py
├── tests/
│   ├── conftest.py         # fixtures + auto screenshot-on-failure
│   └── test_saucedemo.py   # 6 test scenarios
├── screenshots/            # manual screenshots saved by tests
├── report/                 # HTML test report output
├── pytest.ini
└── requirements.txt
```

## Setup (run these yourself — requires internet access)

```bash
# 1. Create and activate a virtual environment (recommended)
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Install Playwright browser binaries
playwright install
```

## Running the tests

Run on a single browser (Chromium, default):
```bash
pytest
```

Run on Chromium and Firefox (two browsers, as required by the task):
```bash
pytest --browser chromium --browser firefox
```

Run with a visible browser window (useful while learning/debugging):
```bash
pytest --headed --browser chromium
```

Run with video recording enabled for every test:
```bash
pytest --video=on --browser chromium --browser firefox
```

Run a single test file or test:
```bash
pytest tests/test_saucedemo.py::test_page_load_and_title
```

## Viewing the HTML report

After any run, an HTML report is generated at:
```
report/report.html
```
Open it directly in your browser, or run:
```bash
python -m http.server --directory report
```
and visit `http://localhost:8000/report.html`.

Videos (when `--video=on` is used) and screenshots are saved automatically
into `test-results/` (per-test folders) and `screenshots/` respectively.

## Test scenarios covered

| # | Scenario (task requirement) | Test function |
|---|---|---|
| 1 | Website loading and page title verification | `test_page_load_and_title` |
| 2 | Navigation between pages | `test_navigation_between_pages` |
| 3 | Contact/checkout form validation | `test_checkout_form_validation_empty_fields` |
| 4 | Valid and invalid form submission | `test_invalid_login_submission`, `test_valid_checkout_submission` |
| 5 | Responsive layout / element visibility | `test_responsive_layout_mobile_viewport` |
| 6 | Broken link / button verification | `test_add_to_cart_button_state_change` |

## Page Object Model

Each SauceDemo page (Login, Inventory, Cart, Checkout) has its own class in
`pages/`, holding locators and reusable actions. Tests never reference raw
selectors directly — they call methods on these Page Objects, which keeps
tests short and makes the suite easy to maintain if the site's markup changes.

## Notes

- Login credentials used: `standard_user` / `secret_sauce` (valid) and a
  deliberately wrong password (invalid), as provided on the SauceDemo login
  page itself.
- This project was generated in a sandboxed environment without live internet
  access to saucedemo.com or the Playwright browser CDN, so tests have not
  been executed here — run them locally following the steps above.
