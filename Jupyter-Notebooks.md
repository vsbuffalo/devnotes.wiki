
## Numpy Array to LaTeX Matrix

Sypya's `sympy.latex(sympy.Matrix(ary))` function will take a numpy array `ary` and convert it to LaTeX. You can use:


```python
from sympy import init_printing
init_printing()
```

to turn on automatic printing in a notebook.

If you don't want to turn on autoprinting globally, you can use:

```python
from IPython.display import display, Latex
Latex(display(sympy.latex(sympy.Matrix(ary))))
```
