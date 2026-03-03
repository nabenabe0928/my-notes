---
title: "Markdown Features Demo"
date: 2026-03-02T14:30:00+09:00
description: "Demonstrating GitHub-flavored markdown rendering: tables, task lists, code blocks, and more."
tags: ["markdown", "demo"]
draft: false
---

## GitHub Flavored Markdown

This note demonstrates the GFM features supported by this site.

### Task Lists

- [x] Set up Hugo project
- [x] Create templates
- [ ] Add more notes
- [ ] Deploy to GitHub Pages

### Tables

| Feature       | Supported | Notes                  |
|---------------|-----------|------------------------|
| Tables        | Yes       | GFM extension          |
| Task lists    | Yes       | Checkbox rendering     |
| Strikethrough | Yes       | ~~like this~~          |
| Footnotes     | Yes       | See below[^1]          |
| Code blocks   | Yes       | With syntax highlight  |

### Code with Syntax Highlighting

```python
def fibonacci(n: int) -> list[int]:
    """Generate Fibonacci sequence up to n terms."""
    if n <= 0:
        return []
    fib = [0, 1]
    for i in range(2, n):
        fib.append(fib[i-1] + fib[i-2])
    return fib[:n]

print(fibonacci(10))
```

### Strikethrough

This is ~~deleted text~~ and this is normal text.

### Footnotes

Here is a sentence with a footnote[^1].

[^1]: This is the footnote content.

### Blockquotes

> Markdown is intended to be as easy-to-read and easy-to-write as is feasible.
>
> — John Gruber
