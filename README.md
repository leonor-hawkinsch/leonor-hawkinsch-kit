# leonor-hawkinsch-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m leonor_hawkinsch_kit.cli --help
```

```python
from leonor_hawkinsch_kit.core import LeonorHawkinschTool

tool = LeonorHawkinschTool()
print(tool)
```

## Layout

```
leonor_hawkinsch_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 leonor-hawkinsch
