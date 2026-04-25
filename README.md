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
myenv\Scripts\activate
```

* macOS/Linux:

```bash
source myenv/bin/activate
```

---

## 2. Install ipykernel

```bash
pip install ipykernel
```

---

## 3. Add the Kernel to Jupyter

```bash
python -m ipykernel install --user --name=myenv --display-name "Python (myenv)"
```

---

## 4. Launch JupyterLab

```bash
jupyter lab
```

---

## 5. Select the Kernel

* Open a new notebook
* Choose: **Python (myenv)**

---

## Check Available Kernels

```bash
jupyter kernelspec list
```

---

## Remove a Kernel

```bash
jupyter kernelspec uninstall myenv
```

---

## Requirements

See `requirements.txt` for dependencies.
