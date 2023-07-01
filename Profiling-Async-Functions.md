![image](https://github.com/elbaro/downtown/assets/1851290/530ff331-ad8b-4414-8259-01001592a632)

The Python interpreter enters `f` at line 8, and exits at the next await point, line 9.
After pause() is finished, `f` is re-entered at line 9. The reentrance is repeated for each await point.

```
myfunc_f 8 - entry
myfunc_f 9 - return
myfunc_g 17 - entry
myfunc_g 18 - return
myfunc_f 9 - entry
myfunc_f 11 - return
myfunc_g 18 - entry
myfunc_g 20 - return
myfunc_f 11 - entry
myfunc_f 13 - return
myfunc_g 20 - entry
myfunc_g 21 - return
myfunc_f 13 - entry
myfunc_f 14 - return
```

We can only count the function__entry at myfunc_f:8 and ignore other lines.
Finding function__return paired with function__entry is not trivial as there can be multiple return points.

```
8   async def myfunc_f():
9       a = 3
10      await pause()
11      d = 6
12      await pause()
```

```
myfunc_f 8 - entry
myfunc_f 10 - return
myfunc_f 10 - entry
myfunc_f 12 - return
myfunc_f 12 - entry
myfunc_f 12 - return
```

Even worse, one line can have multiple re-entrance points.
In this case, it is impossible to find the exact context only from the tuple file:function:line.

```
8 async def myfunc_f2():
9     return [await pause(), await pause()]
```

```
myfunc_f2 8 - entry
myfunc_f2 9 - return
myfunc_f2 9 - entry
myfunc_f2 9 - return
myfunc_f2 9 - entry
myfunc_f2 9 - return
```
