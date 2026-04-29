# Data

`input.txt` is the notebook-ready corpus file.

In Python:

```python
from pathlib import Path

path = Path("data/input.txt")
text = path.read_text(encoding="utf-8")
chars = sorted(set(text))
vocab_size = len(chars)
```

If hosted on GitHub at `pgrach/PlatonovLM`, the raw URL will be:

```text
https://raw.githubusercontent.com/pgrach/PlatonovLM/main/data/input.txt
```
