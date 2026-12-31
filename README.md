# qamatildarmg-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m qamatildarmg_kit.cli --help
```

```python
from qamatildarmg_kit.core import QamatildarmgTool

tool = QamatildarmgTool()
print(tool)
```

## Layout

```
qamatildarmg_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 qamatildarmg
