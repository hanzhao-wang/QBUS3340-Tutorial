# Python and VS Code Setup Guide

This guide sets up one Python environment for all tutorial notebooks in this folder.

You only need to complete the setup once on your computer.

## 1. Install Python

Install Python from the official website:

https://www.python.org/downloads/

Recommended version: Python 3.11 or later.

During installation on Windows, tick **Add python.exe to PATH**.

After installation, open a terminal and check Python:

Windows PowerShell:

```powershell
python --version
```

macOS Terminal:

```bash
python3 --version
```

You should see a Python version number.

## 2. Install VS Code

Install Visual Studio Code:

https://code.visualstudio.com/

Open VS Code and install these extensions:

- **Python** by Microsoft
- **Jupyter** by Microsoft

To install extensions, click the Extensions icon on the left side of VS Code and search for each extension name.

## 3. Open the course folder

In VS Code:

1. Click **File**.
2. Click **Open Folder**.
3. Select the folder containing the tutorial notebooks.

If you are using this exact folder on your computer, open:

```text
QBUS3340_new
```

## 4. Create the Python environment

Open the VS Code terminal:

```text
Terminal > New Terminal
```

Then run the command for your operating system.

Windows PowerShell:

```powershell
python -m venv .venv
```

macOS Terminal:

```bash
python3 -m venv .venv
```

This creates a folder named `.venv`. That folder stores the Python environment for the tutorials.

## 5. Activate the environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run this once:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then try the activation command again.

macOS Terminal:

```bash
source .venv/bin/activate
```

After activation, your terminal prompt should show `(.venv)`.

## 6. Install the tutorial packages

Run this command in the activated environment:

```bash
python -m pip install --upgrade pip
python -m pip install -r tutorial_notebooks/requirements.txt
```

This installs the packages used in the notebooks.

## 7. Register the notebook kernel

Run this command in the activated environment:

```bash
python -m ipykernel install --user --name qbus3340 --display-name "Python (qbus3340)"
```

This makes the environment appear as a notebook kernel in VS Code.

## 8. Select the kernel in each notebook

Open a tutorial notebook in VS Code.

At the top right of the notebook, click **Select Kernel**.

Choose:

```text
Python (qbus3340)
```

Use this same kernel for all tutorial notebooks.

## 9. Check the setup

Open:

```text
tutorial_notebooks/00_environment_check.ipynb
```

Select the `Python (qbus3340)` kernel and run all cells.

If the final message says the environment is ready, you can run the tutorial notebooks.

## 10. Gemini API key for the GenAI tutorial

The GenAI tutorial uses the Gemini API.

Create a Gemini API key from Google AI Studio:

https://aistudio.google.com/app/apikey

Google AI Studio provides a free way to get started with the Gemini API. The free tier has usage limits, so run each API cell once unless you need to rerun it.

When the GenAI notebook asks for your API key, paste the key into the prompt. The input is hidden while you type or paste it.

## Common issues

### VS Code cannot find the kernel

Close and reopen VS Code, then open the notebook again and click **Select Kernel**.

If it still does not appear, activate the environment and run:

```bash
python -m ipykernel install --user --name qbus3340 --display-name "Python (qbus3340)"
```

### `python` is not recognized on Windows

Try:

```powershell
py --version
```

If that works, use this command to create the environment:

```powershell
py -m venv .venv
```

### `python` uses the wrong environment

In the terminal, check:

```bash
python -c "import sys; print(sys.executable)"
```

The path should include `.venv`.

### Package installation fails

Make sure the environment is activated, then run:

```bash
python -m pip install --upgrade pip
python -m pip install -r tutorial_notebooks/requirements.txt
```
