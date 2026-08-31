[![.github/workflows/test.yml](https://github.com/tsaonetapologo/IDS706-ASSIGNMENT-1/actions/workflows/test.yml/badge.svg)](https://github.com/tsaonetapologo/IDS706-ASSIGNMENT-1/actions/workflows/test.yml)
# IDS706 Assignment 1

This project is a small Python application for Data Engineering Systems IDS706. It asks for a name of the student and prints a welcome message for the Data Engineering course. The assignment also demonstrates unit testing, make automation, Docker, code quality tools, and GitHub Actions continuous integration.

## Requirements

- Python 3.12 or later. In my case I just used python
- `make`
- Docker, for the container commands

## Assignment Steps

### STEP 1. Create the Python application

The application is implemented in `src/main.py`. The `welcome_message(name)` in my case 'Tsaone' function returns a greeting in this format:

```text
<name>, welcome to the Data Engineering course.
```

When run as a script, the application asks the user for a name and prints the
result.

### STEP 2. Add a unit test

`tests/test_main.py` tests `welcome_message` with the my name `Tsaone` and checks
that the returned message is correct.

### STEP 3. Define project dependencies

The dependencies are listed in `requirements.txt`:

- `pytest` runs the unit tests.
- `black` formats the Python code.
- `flake8` checks Python style and lint errors.

Create or activate a virtual environment, then install everything with:

```bash
make install
```

For a new local environment, the setup can be run as follows:

```bash
python -m venv .venv
source .venv/bin/activate
make install
```

## STEP 4. Automate common commands with Make

The `makefile` provides repeatable commands for development:

Run the application locally:

```bash
make run
```

Run the test suite:

```bash
make test
```

Format and lint the source and test directories:

```bash
make lint
make format
```

The Makefile recipes use tab indentation, which is required by Make.

### STEP 5. Add Docker support

The `Dockerfile` uses Python 3.12, installs the dependencies, copies the
source and tests into the image, and runs the application by default.

Build and run the Docker image:

```bash
make docker-build
make docker-run
```

Run the tests inside Docker:

```bash
make docker-test
```

### STEP 6. Add continuous integration

The workflow in `.github/workflows/test.yml` runs for pushes, pull requests,
and manual dispatches. It performs these checks in order:

1. Checks out the repository.
2. Sets up Python.
3. Installs the project dependencies.
4. Runs the local test suite.
5. Builds the Docker image.
6. Runs the test suite inside Docker.
7. Runs Flake8.
8. Runs Black.

### STEP 7. Clean generated files

Remove Python bytecode and the pytest cache with:

```bash
make clean
```

## Project Structure

```text
src/main.py              Application and `welcome_message` function
tests/test_main.py       Unit test for the welcome message
requirements.txt         Python development dependencies
Dockerfile               Python 3.12 container configuration
makefile                 Common development commands
.github/workflows/test.yml  Continuous integration workflow
```

## Verification Checklist

Run the following commands from the project root to verify the assignment:

```bash
make install
make test
make lint
make format
make docker-build
make docker-test
```
