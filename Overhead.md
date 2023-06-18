
#### A Python function call overhead

24.544728014967404e-9 = 24ns

```py
import timeit

def f():
    pass

print(timeit.timeit(f, number=1_000_000_000))
```

https://www.colmryan.org/posts/python_function_call_overhead/
