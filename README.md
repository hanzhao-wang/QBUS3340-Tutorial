# QBUS3340 Tutorial Materials

This repository contains tutorial materials for QBUS3340 operations analytics topics, including Python notebooks, operations management tutorial documents, slides, and supporting spreadsheets.

## Repository Structure

- `tutorial_notebooks/`: Python notebook tutorials and environment setup files.
- `Tutorials_by_Week/`: tutorial files grouped by topic.
- `*.tex` and `*.pdf`: lecture and tutorial source files and compiled outputs.
- `*.pptx`, `*.docx`, `*.xlsx`: existing teaching materials and supporting files.

The main notebook tutorials are:

- `tutorial_notebooks/tutorial_01_python_basics.ipynb`
- `tutorial_notebooks/tutorial_02_ml_in_om_newsvendor.ipynb`
- `tutorial_notebooks/tutorial_03_sequential_decision_bandits.ipynb`
- `tutorial_notebooks/tutorial_04_genai_for_om.ipynb`

## 1. Install Python

Install Python from:

https://www.python.org/downloads/

Use Python 3.11 or later.

On Windows, tick **Add python.exe to PATH** during installation.

Check the installation in a terminal.

Windows PowerShell:

```powershell
python --version
```

macOS Terminal:

```bash
python3 --version
```

## 2. Install VS Code

Install Visual Studio Code from:

https://code.visualstudio.com/

Open VS Code and install these extensions:

- **Python** by Microsoft
- **Jupyter** by Microsoft

To install extensions, click the Extensions icon on the left side of VS Code and search for each extension name.

## 3. Download or Clone This Repository

If you are using Git:

```bash
git clone https://github.com/hanzhao-wang/QBUS3340-Tutorial.git
cd QBUS3340-Tutorial
```

If you downloaded the repository as a ZIP file, unzip it and open the extracted folder.

## 4. Open the Repository in VS Code

In VS Code:

1. Click **File**.
2. Click **Open Folder**.
3. Select the `QBUS3340-Tutorial` folder.

Open the VS Code terminal:

```text
Terminal > New Terminal
```

## 5. Create a Python Environment

Create one environment for all tutorial notebooks.

Windows PowerShell:

```powershell
python -m venv .venv
```

macOS Terminal:

```bash
python3 -m venv .venv
```

## 6. Activate the Environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run this once:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then run the activation command again.

macOS Terminal:

```bash
source .venv/bin/activate
```

After activation, your terminal prompt should show `(.venv)`.

## 7. Install Required Packages

Run these commands in the activated environment:

```bash
python -m pip install --upgrade pip
python -m pip install -r tutorial_notebooks/requirements.txt
```

## 8. Register the Notebook Kernel

Run this command in the activated environment:

```bash
python -m ipykernel install --user --name qbus3340 --display-name "Python (qbus3340)"
```

This makes the course environment available inside VS Code notebooks.

## 9. Open and Run an `.ipynb` Notebook in VS Code

1. In VS Code, open one of the `.ipynb` files in `tutorial_notebooks/`.
2. Click **Select Kernel** in the top-right corner of the notebook.
3. Choose **Python (qbus3340)**.
4. Click **Run All**, or run cells one at a time using the play button beside each cell.

Use the same **Python (qbus3340)** kernel for all notebooks.

## 10. Check Your Setup

Open:

```text
tutorial_notebooks/00_environment_check.ipynb
```

Select the **Python (qbus3340)** kernel and run all cells.

If the final cell says the environment is ready, continue to the tutorial notebooks.

## 11. Gemini API Key for the GenAI Tutorial

The GenAI notebook uses the Gemini API.

Create a Gemini API key from Google AI Studio:

https://aistudio.google.com/app/apikey

Google AI Studio provides a free way to get started with the Gemini API. The free tier has usage limits, so run each API cell once unless you need to rerun it.

When `tutorial_04_genai_for_om.ipynb` asks for your API key, paste the key into the prompt. The input is hidden while you type or paste it.

## Troubleshooting

### VS Code cannot find `Python (qbus3340)`

Close and reopen VS Code. Open the notebook again and click **Select Kernel**.

If the kernel still does not appear, activate the environment and run:

```bash
python -m ipykernel install --user --name qbus3340 --display-name "Python (qbus3340)"
```

### `python` is not recognized on Windows

Try:

```powershell
py --version
```

If that works, create the environment with:

```powershell
py -m venv .venv
```

### Package installation fails

Make sure the environment is activated. Then run:

```bash
python -m pip install --upgrade pip
python -m pip install -r tutorial_notebooks/requirements.txt
```

### The notebook uses the wrong Python environment

In a notebook cell, run:

```python
import sys
print(sys.executable)
```

The printed path should include `.venv`.

