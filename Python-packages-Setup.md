# 📘 Poetry Project Setup with Gradle/Maven-Style Structure

This documentation provides step-by-step guidance on setting up a Python project using **Poetry** while maintaining a Gradle/Maven-style directory structure.

---

## 📂 Project Structure
We follow the convention of placing source files under `src/main/python` to align with Java-based projects:

```
project-root/
│── src/
│   ├── main/
│   │   ├── python/
│   │   │   ├── mergeimg/  # Python package
│   │   │   │   ├── __init__.py
│   │   │   │   ├── img_merger.py
│   │   │   ├── another_module/
│   │   │   │   ├── __init__.py
│── pyproject.toml  # Poetry configuration
│── README.md
```

---

## 📜 Configuring `pyproject.toml`
To ensure Poetry recognizes our source structure, we must explicitly define the package location in `pyproject.toml`.

```toml
[tool.poetry]
name = "my_project"
version = "0.1.0"
description = "A project with a Gradle/Maven-style source structure"
authors = ["Your Name <you@example.com>"]
readme = "README.md"

# Declare where to find packages
packages = [
    {include = "mergeimg", from = "src/main/python"}
]

[tool.poetry.dependencies]
python = "^3.8"

[tool.poetry.scripts]
mergeimg = "mergeimg.img_merger:main"
```

### 🔹 Explanation:
- `packages = [{include = "mergeimg", from = "src/main/python"}]` → Tells Poetry to look for the `mergeimg` package inside `src/main/python/`.
- `[tool.poetry.scripts]` → Defines a CLI command `mergeimg` that runs the `main()` function in `img_merger.py`.

---

## 🏗 Setting Up the `__init__.py` File
Each package **must** include an `__init__.py` file for Python to recognize it.

### 🔹 Minimal Version (Empty File)
```
touch src/main/python/mergeimg/__init__.py
```

### 🔹 Exposing Key Functions
Modify `src/main/python/mergeimg/__init__.py`:
```python
from .img_merger import merge_images
__all__ = ["merge_images"]
```
Users can now import functions like this:
```python
from mergeimg import merge_images
```

### 🔹 Adding Logging (Optional)
```python
import logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)
logger.info("mergeimg package initialized!")
```

---

## ⚙️ Installing and Running the Project

### 🔹 Install Dependencies
```bash
poetry install
```

### 🔹 Run the Module
Activate the environment:
```bash
poetry shell
```
Then run the module:
```bash
python -m mergeimg
```
Or, using the CLI shortcut:
```bash
poetry run mergeimg
```

---

## 📦 Building & Publishing the Package
### 🔹 Build the Package
```bash
poetry build
```
### 🔹 Publish to PyPI
```bash
poetry publish --username YOUR_USERNAME --password YOUR_PASSWORD
```
For testing, use [[TestPyPI](https://test.pypi.org/)](https://test.pypi.org/):
```bash
poetry publish -r testpypi
```

---

## ✅ Summary
This guide helps you set up a **Poetry-based Python project** while following a **Java-style directory structure**. Now, your project is well-structured and ready for development and distribution! 🚀