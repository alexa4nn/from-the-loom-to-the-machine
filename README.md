# python install + required libraries

## overview

this project uses:

- python (recommended: **3.11**)
- numpy
- pillow (PIL)
- opencv (`cv2`)

### note on python 3.6

python **3.6 is deprecated** (end-of-life dec 2021).  
modern macOS / pip no longer resolves packages for it, and opencv / pillow no longer ship wheels for 3.6.  
**use python 3.10 or 3.11.**

---

## install python 3.11 (macOS)

```bash
brew install python@3.11
```

verify version:

```bash
python3.11 --version
```

---

## create virtual environment

```bash
python3.11 -m venv venv
source venv/bin/activate
```

---

## install dependencies

```bash
pip install numpy pillow opencv-python
```

(optional: freeze requirements)

```bash
pip freeze > requirements.txt
```

---

## legacy note (only if absolutely necessary)

if you must run old scripts that require python 3.6:

- use `pyenv` to install 3.6.15
- expect build errors and SSL patching
- opencv (`cv2`) will require manual compilation from source

this is not recommended.

---

## usage

activate virtual environment:

```bash
source venv/bin/activate
```

run your scripts:

```bash
python your_script.py
```

---

## summary

| component | version |
|----------|---------|
| python   | 3.11 (recommended) |
| numpy    | latest |
| pillow   | latest |
| opencv-python | latest |
