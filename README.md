# math628-final-project

## Getting Started

### Data
You can access the dataset from the following link: [Dataset Link](https://drive.google.com/drive/folders/1FBXmkl69yzW5LSPgpqW0sdNO8qeHDiEC?usp=sharing)

Download the following files and place them in the `data/` directory:
- `compustat.csv`
- `ibes.csv`
- `crsp.csv`
- `merged_earning_data.csv`
- `common_tickers.txt`
- `s_and_p500.csv`

### Prerequisites

-   Python 3.11+
-   `uv` package installer (`pip install uv`)
-   Git and GitHub CLI

### Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/ctungyu11/math628-final-project.git
    cd math628-final-project
    ```
2.  **Create and activate the virtual environment:**
    ```bash
    uv venv
    source .venv/bin/activate
    ```
3.  **Install dependencies:**
    ```bash
    uv sync
    ```

## Before Pushing Changes

1.  **Run pre-commit hooks:**
    ```bash
    uv run pre-commit run --all-files
    ```
2.  **Run ruff to lint the code:**
    ```bash
    uv run ruff check --fix .
    ```
3.  **Run tests:**
    ```bash
    uv run pytest
    ```
4.  **Commit your changes:**
    ```bash
    git add .
    git commit -m "Your commit message"
    git push origin your-branch-name
    ```
