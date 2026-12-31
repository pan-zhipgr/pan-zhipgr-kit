# pan-zhipgr-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m pan_zhipgr_kit.cli --help
```

```python
from pan_zhipgr_kit.core import PanZhipgrTool

tool = PanZhipgrTool()
print(tool)
```

## Layout

```
pan_zhipgr_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 pan-zhipgr
