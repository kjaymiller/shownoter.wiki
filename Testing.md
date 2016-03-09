Shownoter uses automated tests to monitor and ensure the health of the project. Below are the ways to run the different sorts of tests for Shownoter.

### Test setup

Before running the tests you will need to install the dev-requirements as outlined above.  Additionally, you will need to install the module in editable mode: ```pip install -e .```

### Running unit tests

To run unit tests, use the following command:

```python -m pytest test```

### Running the linter

Linters do static analysis to find potential issues or style problems in the code.  To run the linter use the following command:

```python -m pylint app```

### Testing coverage

Test coverage can be determined using the pytest-cov plugin.  Use it as follows:

```
python -m pytest --cov-report term-missing --cov=app test/test_shownoter.py
```
