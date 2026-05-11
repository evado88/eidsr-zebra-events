# ZEBRA Events Export Sync Script

A lightweight python file that exports data from ZEBRA that was previosuly synced from eIDSR

## Project Structure (Example)

    project/
        config/
        .gitignore
        README.md
        auth-template.json
        zebra-events-export.py
        requirements.txt


## Prerequisites

-   Python 3.10+
-   pip
-   Git
-   Virtual environment tool: venv (recommended)

## 1. Create and Activate Virtual Environment

### UNIX (macOS / Linux)

    python3 -m venv venv
    source venv/bin/activate

### Windows (PowerShell)

    python -m venv venv
    .env\Scripts\Activate

## 2. Install Dependencies

After activating your virtual environment:

### UNIX & Windows

    pip install --upgrade pip
    pip install -r requirements.txt

## 3. Copy server auth file to config folder and provide server and user details
 
    cp auth-template.json config/zebra_auth.json

## 4. Run Sync

### UNIX & Windows

    python3 zebra-events-export.py
    python zebra-events-export.py

Sync results will be displayed in console

## 4. Running Tests (optional)

### UNIX & Windows

    pytest

## 5. Exporting Updated Dependencies

    pip freeze > requirements.txt

## Notes

-   Activate your virtual environment before running commands.
-   Ensure the server name and user authentication details are specified correctly in the zebra_auth.json before running project
-   Keep requirements.txt updated for consistent deployments.
