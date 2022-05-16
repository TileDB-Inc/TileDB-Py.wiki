# Test process

Tests are run locally with [pytest](https://docs.pytest.org/).

## Prerequisites

- [pytest](https://docs.pytest.org/en/7.1.x/): `pip install pytest` or `mamba install pytest`
- *Suggested*: Note that [pytest-xdist](https://pypi.org/project/pytest-xdist/) allows executing tests in parallel, which can allow tests to complete much more quickly.
    - `pip install pytest-xdist` or `mamba install pytest-xdist`

- Build the library following the [build instructions](https://github.com/TileDB-Inc/TileDB-Py/wiki/Build-instructions)

## Running tests

```
pytest
```
or, with `pytest-xdist` installed, run `N` test processes:
```
pytest -nN
```