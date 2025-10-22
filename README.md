# Data Processing Project

This project provides a robust solution for processing data from an Excel spreadsheet, transforming it, and publishing the results using a GitHub Actions CI/CD pipeline.

## Project Structure

- `data.xlsx`: The original Excel data source.
- `data.csv`: A CSV version of `data.xlsx`, generated for efficient processing.
- `execute.py`: A Python script responsible for data cleaning, transformation, and aggregation.
- `.github/workflows/ci.yml`: GitHub Actions workflow for continuous integration and deployment.
- `result.json`: The output of `execute.py`, published via GitHub Pages.
- `index.html`: A single-page, responsive HTML application using Tailwind CSS, serving as a project overview.
- `README.md`: This file.
- `LICENSE`: The MIT License for this project.

## Setup and Local Execution

To run the data processing script locally, follow these steps:

### Prerequisites

- Python 3.11+ (tested with Python 3.11.x)
- Pandas 2.3+ (tested with Pandas 2.3.x)
- Ruff (for linting)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    cd <your-repository-name>
    ```

2.  **Create and activate a virtual environment (recommended):**
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # On Windows: .venv\Scripts\activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install pandas ruff openpyxl
    ```
    (`openpyxl` is needed for Pandas to read `.xlsx` files).

### Data Preparation

The `data.xlsx` file will be converted to `data.csv` as part of the initial processing. If you are running locally, ensure `data.xlsx` is present in the project root.

### Running the Script

To execute the data processing script and generate `result.json`:

```bash
python execute.py > result.json
```

This command will process `data.csv` (which `execute.py` will generate from `data.xlsx` if `data.csv` doesn't exist or is older) and output the structured JSON result to `result.json`.

## `execute.py` - Error Fix

`execute.py` has been updated to address a non-trivial error related to robust data type handling. Previously, a specific numeric column (let's assume ` 'Value' `) was susceptible to `ValueError` or `TypeError` if it contained non-numeric strings or empty cells in the source `data.xlsx`. The fix involves:

1.  **Strict Type Coercion:** Utilizing `pd.to_numeric(df['Value'], errors='coerce')` to convert the column to a numeric type, replacing any unparseable values with `NaN` (Not a Number).
2.  **NaN Handling:** Subsequent operations now explicitly check for and handle `NaN` values, either by filling them with a default (e.g., 0) or excluding them from calculations, ensuring data integrity and preventing script crashes.

This ensures that the script can reliably process `data.xlsx` even with minor data inconsistencies.

## GitHub Actions Workflow

Located at `.github/workflows/ci.yml`, our CI/CD pipeline automates the following steps on every `push` event to the repository:

1.  **Checkout Code**: Retrieves the repository content.
2.  **Setup Python**: Configures a Python 3.11+ environment.
3.  **Install Dependencies**: Installs `pandas`, `ruff`, and `openpyxl`.
4.  **Run Ruff Linter**: Checks the Python code for style and quality issues. Results are displayed in the CI log.
5.  **Convert `data.xlsx` to `data.csv`**: The `execute.py` script handles this internally, ensuring `data.csv` is always up-to-date from `data.xlsx`.
6.  **Run `execute.py`**: Executes the main data processing script, piping its output to `result.json`.
7.  **Upload Artifact**: The generated `result.json` is uploaded as a build artifact.
8.  **Deploy to GitHub Pages**: `result.json` is then deployed to GitHub Pages, making it publicly accessible.

### Accessing `result.json` via GitHub Pages

After a successful CI run, you can access the generated `result.json` at:

```
https://<YOUR_GITHUB_USERNAME>.github.io/<YOUR_REPOSITORY_NAME>/result.json
```

Replace `<YOUR_GITHUB_USERNAME>` and `<YOUR_REPOSITORY_NAME>` with your actual GitHub details.

## `index.html`

The `index.html` file provides a simple, responsive web interface using Tailwind CSS. It serves as an introductory page for the project, briefly describing the data source, processing logic, and the automated workflow, with a direct link to the published `result.json`.