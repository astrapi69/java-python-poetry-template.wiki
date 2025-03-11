# Getting Started with the Java-Python Template Project

Welcome to the **Java-Python Template Repository**! This template provides a structured starting point for projects using **Java with Gradle** and **Python with Poetry**. This guide will help you set up and use the template efficiently.

## Prerequisites

Before using this template, ensure you have the following installed:

### Java Requirements
- **JDK 17+** (Recommended: JDK 21+)
- **Gradle 8+** (or use the provided `gradlew` wrapper)

### Python Requirements
- **Python 3.8+**
- **Poetry** (for dependency management) – Install via:
  ```sh
  curl -sSL https://install.python-poetry.org | python3 -
  ```

## Project Structure
```
java-python-poetry-template/
│── src/
│   ├── main/java/...       # Java source files
│   ├── test/java/...       # Java test files
│   ├── main/python/        # Python source files
│   │   ├── mypackage/      # Your Python package
│   │   │   ├── __init__.py
│   │   │   ├── module1.py
│   │   │   ├── module2.py
│   ├── test/python/        # Python test files
│   │   ├── test_mypackage/
│   │   │   ├── __init__.py
│   │   │   ├── test_module1.py
│── pyproject.toml          # Poetry configuration file
│── poetry.lock             # Poetry dependency lock file (auto-generated)
│── build.gradle            # Gradle configuration file
│── settings.gradle         # Gradle settings
│── gradle.properties       # Gradle properties file
│── README.md               # Documentation
│── .gitignore
```

## Setting Up the Java Project

### 1. Clone the Repository
```sh
git clone https://github.com/astrapi69/java-python-poetry-template.git
cd java-python-poetry-template
```

## Rename Your Gradle Project After Cloning

Go to the unit test class `io.github.astrapi69.InitialTemplateTest` and set your description for your repository in the
**disabled** unit test method `testRenameToConcreteProject`. Then enable the unit test method `testRenameToConcreteProject` by commenting out or deleting the annotation `@Disabled` and running the test. This will rename your Gradle project.

Now, you can delete all unrelated files and test dependencies that you do not need.

If you are using IntelliJ IDEA, you can add the new Gradle run configurations to Git and delete the run configurations
for the unit test and the unit test class itself.

### 2. Build the Java Project
```sh
./gradlew build  # Linux/macOS
gradlew.bat build  # Windows
```

### 3. Run Java Application (Example)
```sh
./gradlew run
```

## Setting Up the Python Project

### 1. Install Dependencies
```sh
poetry install
```

### 2. Activate Virtual Environment
```sh
poetry shell
```

### 3. Run Python Code
```sh
python src/main/python/mypackage/module1.py
```

## Running Tests

### Java Tests
```sh
./gradlew test
```

### Python Tests
```sh
poetry run pytest src/test/python/
```

## Contribution Guidelines
- Follow the directory structure as described above.
- Use **Poetry** for managing Python dependencies.
- Use **Gradle** for building Java projects.
- Keep documentation up-to-date in the **[wiki](https://github.com/astrapi69/java-python-poetry-template/wiki)**.

## License
This project is licensed under the **MIT License**. See the LICENSE file for details.

---
For further information, refer to the [wiki](https://github.com/astrapi69/java-python-poetry-template/wiki).