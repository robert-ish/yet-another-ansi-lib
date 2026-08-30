# yet-another-ansi-lib
Zero-dependency ANSI colors and styles for Python.

## Installation:
```bash
pip install yet-another-ansi-lib
```

## Usage:
```python
from yet_another_ansi_lib import ansi
ansi = ansi()
print(ansi.red("Hello world!"))
```
you can even do:
```python
from yet_another_ansi_lib import ansi
ansi = ansi()
with ansi.styleman('bold', 'red'):
    print('Hello world!')
```

## License:
MIT.