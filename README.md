# Python OOP — Shape Areas

A compact Python example of inheritance, encapsulation and method overriding. A shared `Shape` class stores dimensions, while `Rectangle` and `Triangle` each implement their own area calculation.

## Run

Install Python 3, then run from the repository root:

```bash
python3 main.py
```

No third-party packages are imported. The checked-in `venv/` directory is not required; use your own Python environment.

## Example output

The current [main.py](main.py) creates a rectangle with dimensions `5 × 2` and a triangle with base `10` and height `20`, then prints:

```text
10
100.0
```

This is the expected output derived from the source, not a recorded execution result.

## Explore the example

Change the values passed to `set_values()` and compare the two `GetArea()` implementations. The script is a learning example, so dimensions are not validated and there is no graphical interface or screenshot gallery.
