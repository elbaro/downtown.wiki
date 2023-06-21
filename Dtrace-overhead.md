The Python Benchmark Suite (https://github.com/python/pyperformance)



```
# install
pip install pyperformance

# run
pyperformance run --python=python3.10        -o py__orig.json
pyperformance run --python=python3.10-dtrace -o py_dtrace.json

# compare
pyperformance compare py__orig.json py_dtrace.json
```
