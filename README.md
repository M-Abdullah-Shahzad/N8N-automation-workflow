# Selenium Demo Forms and n8n Automation

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![Flask](https://img.shields.io/badge/Web-Flask-black) ![Automation](https://img.shields.io/badge/Automation-Selenium%20%7C%20n8n-orange)

A learning project containing a Flask demo application with login and HTML-input forms, plus Selenium and n8n automation assets for testing form interactions.

## Features
- Login form with arithmetic CAPTCHA.
- Demonstration page containing common HTML input types.
- SQLite storage and CSV submission logging.
- Submission viewer.
- Selenium automation that reads test inputs from CSV.
- n8n workflow export for form automation.

## Architecture

```mermaid
flowchart TD
 A[Demo user / test CSV] --> B[Flask demo app]
 B --> C[Login form and CAPTCHA]
 B --> D[All HTML inputs form]
 C --> E[SQLite and CSV logging]
 D --> E
 F[Selenium automation] --> B
 G[n8n workflow JSON] --> B
 E --> H[Submission viewer]
```

## Requirements
- Python and packages in `requirements.txt`.
- Browser and compatible Selenium WebDriver for automation.
- n8n instance to import the workflow.
- SQLite is used by the demo app.

## Installation

```bash
git clone https://github.com/M-Abdullah-Shahzad/N8N-automation-workflow.git
cd N8N-automation-workflow
python -m venv .venv
```

Activate:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install:

```bash
pip install -r requirements.txt
```

## Run the Flask app

```bash
python app.py
```

Open:
- `http://127.0.0.1:5000/login`
- `http://127.0.0.1:5000/all-inputs`
- `http://127.0.0.1:5000/submissions`

## Run Selenium automation
Inspect `selenium_automation/inputs.csv` and the automation script, then run:

```bash
python selenium_automation/run_automation.py
```

The script expects the Flask app to be running and the browser driver to be configured.

## Import n8n workflow
In n8n, choose **Import from File** and select `Task 1 – All Input Form Automation (Complete with CAPTCHA).json`. Review node URLs, credentials and input assumptions before executing.

## Test cases

| Test | Expected result |
|---|---|
| Flask startup | App starts and serves local routes |
| Login form | Form fields and arithmetic CAPTCHA render |
| Valid demo submission | Submission is logged |
| All-inputs form | Supported HTML input controls render |
| Selenium run | Automation interacts with the running local app |
| n8n import | Workflow loads and node configuration can be reviewed |
| Invalid input | App rejects or handles invalid values appropriately |

No automated test command is documented; these are manual validation scenarios.

## Security and scope
This is a local educational form-testing application, not a production authentication system. The arithmetic CAPTCHA is a demo mechanism, not strong bot protection. Do not expose the submission viewer publicly or use real passwords/personal data.

## License
No license is declared.
