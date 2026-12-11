---
layout: note
title: Python
---

# Python

[The Zen of Python](https://www.python.org/dev/peps/pep-0020/) (`import this`)

`import antigravity`


## Switch / Match / Case Statements

```py
match case:
    case foo:
        pass
    case bar:
        pass
    case _:
        # The default case
        pass
```

If you need to reference the value of the default case, you can use `as`:

```py
case _ as unknown:
    print(f"Unknown case: {unknown}!")
```


## Profiling

Use `cProfile` to profile memory and time usage. You can import it in a program or run it over a module directly by using `python -m cProfile -s time -o report <module>`

```py
import cProfile

```

To read the resulting statistics file, use `pstats`

```py
ps = pstats.Stats(pr, stream=s).sort_stats('tottime')
ps.print_stats()
```
