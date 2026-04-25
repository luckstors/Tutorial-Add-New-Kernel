# Add New Kernel in JupyterLab

This repository provides a step-by-step guide to creating and adding a new kernel in JupyterLab using a virtual environment.

---

## 1. Create a Virtual Environment

```bash
python -m venv venv
```
OR

```bash
where python
"... Local\Programs\Python\Python312\python.exe" -m venv venv
```
Activate it:

* Windows:

```bash
venv\Scripts\activate
```

* macOS/Linux:

```bash
source venv/bin/activate
```

---

## 2. Install ipykernel

```bash
pip install ipykernel
```

---

## 3. Add the Kernel to Jupyter

```bash
python -m ipykernel install --user --name=venv --display-name "Python (venv)"
```

---

## 4. Launch JupyterLab

```bash
jupyter lab
```

---

## 5. Select the Kernel

* Open a new notebook
* Choose: **Python (venv)**

---

## Check Available Kernels

```bash
jupyter kernelspec list
```

---

## Remove a Kernel

```bash
jupyter kernelspec uninstall venv
```

---

## Requirements

See `requirements.txt` for dependencies.
