The Python Benchmark Suite (https://github.com/python/pyperformance)



```
# install
pip install pyperformance

# run
./python-orig   -m pyperformance run -o py__orig.json
./python-dtrace -m pyperformance run -o py_dtrace.json

# compare
pyperformance compare py__orig.json py_dtrace.json
```
