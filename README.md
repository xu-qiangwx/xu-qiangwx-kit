# xu-qiangwx-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m xu_qiangwx_kit.cli --help
```

```python
from xu_qiangwx_kit.core import XuQiangwxTool

tool = XuQiangwxTool()
print(tool)
```

## Layout

```
xu_qiangwx_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 xu-qiangwx
