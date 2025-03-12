# Creating a Python File and a Corresponding Unit Test

This guide will walk you through creating a new Python file in the project and writing a corresponding unit test using **pytest**.

## 1. Creating a Python Module

1. Navigate to the Python source directory:
   ```sh
   cd src/main/python/mypackage
   ```
2. Create a new Python file, e.g., `calculator.py`:
   ```sh
   touch calculator.py
   ```
3. Open `calculator.py` in your editor and add the following code:
   ```python
   def add(a: float, b: float) -> float:
       """Returns the sum of two numbers."""
       return a + b
   
   def subtract(a: float, b: float) -> float:
       """Returns the difference between two numbers."""
       return a - b
   
   def multiply(a: float, b: float) -> float:
       """Returns the product of two numbers."""
       return a * b
   
   def divide(a: float, b: float) -> float:
       """Returns the quotient of two numbers. Raises ValueError if division by zero."""
       if b == 0:
           raise ValueError("Cannot divide by zero.")
       return a / b
   ```

## 2. Writing a Unit Test for the Module

1. Navigate to the Python test directory:
   ```sh
   cd src/test/python/test_mypackage
   ```
2. Create a test file for `calculator.py`:
   ```sh
   touch test_calculator.py
   ```
3. Open `test_calculator.py` in your editor and add the following test cases:
   ```python
   import pytest
   from mypackage.calculator import add, subtract, multiply, divide
   
   def test_add():
       assert add(2, 3) == 5
       assert add(-1, 1) == 0
   
   def test_subtract():
       assert subtract(5, 3) == 2
       assert subtract(2, 5) == -3
   
   def test_multiply():
       assert multiply(2, 3) == 6
       assert multiply(-2, 3) == -6
   
   def test_divide():
       assert divide(6, 3) == 2
       assert divide(10, 2) == 5
   
       with pytest.raises(ValueError, match="Cannot divide by zero."):
           divide(5, 0)
   ```

## 3. Running the Unit Tests

Since **Poetry 2.0.0**, the `poetry shell` command is not installed by default. To enable it, install the **Poetry shell plugin**:
```sh
poetry self add poetry-plugin-shell
```

Once installed, activate the virtual environment:
```sh
poetry shell
```

### Ensure pytest is Installed
If you encounter an error saying `Command not found: pytest`, install **pytest** as a development dependency:
```sh
poetry add --dev pytest
```

Verify the installation with:
```sh
poetry run pytest --version
```

### Configure pytest to Recognize the Python Path
To ensure `pytest` correctly finds the `mypackage` module, create a `pytest.ini` file in the root of your repository with the following content:
```ini
[pytest]
pythonpath = src/main/python
```
This tells `pytest` to look for Python modules inside the `src/main/python` directory.

### Running the Tests
Now, you can run the tests:
```sh
poetry run pytest src/test/python/
```

## 4. Verify Installed Dependencies
Check if all test dependencies are installed correctly:
```sh
poetry show --tree
```

## 5. Run Tests With Coverage
Now, you can run tests with coverage:
```sh
poetry run pytest --cov=src/main/python/ --cov-report=html
```
This will:
- Run all tests inside `src/test/python/`
- Generate a test coverage report in `htmlcov/` (open `htmlcov/index.html` in your browser)

---
You have now successfully created a Python module with a corresponding unit test! 🚀

