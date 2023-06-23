## Background
The dtrace has 2 types of probes.

- Dynamic Tracing: modify the assembly in runtime. When unused, it is zero overhead because there isn't even a branching to dtrace.
- Static Tracing (kernel): define probe points before the compilation. the overhead is little to zero. On x86-64, it's two NOPs.
- Static Tracing (user): little to no overhead, dynamically enabled like all other DTrace probes.

https://docs.oracle.com/en/operating-systems/oracle-linux/dtrace-guide/dtrace-ref-StaticallyDefinedTracingofKernelModules.html#dt_km_sdt

## Benchmark

Python 3.10 (original) and Python 3.10 (dtrace) are compared with The Python Benchmark Suite (https://github.com/python/pyperformance).
Note that this benchmark is very noisy, even with the robust flag -r. Some items differ by 30% on the second run.
Any item that took less than 10us should be considered noisy and ignored.

For example, `scimark_lu` and `json_loads` finished faster with dtrace, which doesn't make sense. Both have low deviation.

```txt
### scimark_lu ###
Mean +- std dev: 169 ms +- 3 ms -> 186 ms +- 3 ms: 1.10x slower
Significant (t=-16.94)

### json_loads ###
Mean +- std dev: 25.7 us +- 0.3 us -> 24.7 us +- 0.4 us: 1.04x faster
Significant (t=8.93)
```

### Raw Result

```
# install
pip install pyperformance

# run
./python-orig   -m pyperformance run -o py__orig.json
./python-dtrace -m pyperformance run -o py_dtrace.json

# compare
pyperformance compare py__orig.json py_dtrace.json
```

```txt
py__orig2.json
==============

Performance version: 1.0.9
Report on Linux-6.1.29-1-MANJARO-x86_64-with-glibc2.37
Number of logical CPUs: 24
Start date: 2023-06-23 15:05:18.253691
End date: 2023-06-23 15:25:00.227466

py_dtrace2.json
===============

Performance version: 1.0.9
Report on Linux-6.1.29-1-MANJARO-x86_64-with-glibc2.37
Number of logical CPUs: 24
Start date: 2023-06-23 14:37:36.472895
End date: 2023-06-23 14:57:26.368321

### 2to3 ###
Mean +- std dev: 298 ms +- 3 ms -> 302 ms +- 4 ms: 1.01x slower
Not significant

### async_generators ###
Mean +- std dev: 413 ms +- 4 ms -> 418 ms +- 7 ms: 1.01x slower
Not significant

### async_tree_cpu_io_mixed ###
Mean +- std dev: 921 ms +- 23 ms -> 950 ms +- 29 ms: 1.03x slower
Significant (t=-3.47)

### async_tree_io ###
Mean +- std dev: 1.55 sec +- 0.03 sec -> 1.56 sec +- 0.05 sec: 1.00x slower
Not significant

### async_tree_memoization ###
Mean +- std dev: 807 ms +- 14 ms -> 809 ms +- 10 ms: 1.00x slower
Not significant

### async_tree_none ###
Mean +- std dev: 681 ms +- 29 ms -> 686 ms +- 27 ms: 1.01x slower
Not significant

### asyncio_tcp ###
Mean +- std dev: 736 ms +- 8 ms -> 733 ms +- 17 ms: 1.00x faster
Not significant

### asyncio_tcp_ssl ###
Mean +- std dev: 1.78 sec +- 0.08 sec -> 1.81 sec +- 0.12 sec: 1.02x slower
Not significant

### bench_mp_pool ###
Mean +- std dev: 13.9 ms +- 11.3 ms -> 9.4 ms +- 4.9 ms: 1.48x faster
Not significant

### bench_thread_pool ###
Mean +- std dev: 1.12 ms +- 0.03 ms -> 1.13 ms +- 0.01 ms: 1.00x slower
Not significant

### chameleon ###
Mean +- std dev: 8.26 ms +- 0.17 ms -> 8.57 ms +- 0.08 ms: 1.04x slower
Significant (t=-7.21)

### chaos ###
Mean +- std dev: 111 ms +- 3 ms -> 112 ms +- 2 ms: 1.01x slower
Not significant

### comprehensions ###
Mean +- std dev: 25.4 us +- 0.9 us -> 26.3 us +- 0.4 us: 1.04x slower
Significant (t=-4.16)

### coroutines ###
Mean +- std dev: 29.6 ms +- 0.8 ms -> 30.5 ms +- 0.6 ms: 1.03x slower
Significant (t=-4.05)

### coverage ###
Mean +- std dev: 50.8 ms +- 1.0 ms -> 54.8 ms +- 0.9 ms: 1.08x slower
Significant (t=-12.88)

### create_gc_cycles ###
Mean +- std dev: 983 us +- 12 us -> 969 us +- 15 us: 1.01x faster
Not significant

### crypto_pyaes ###
Mean +- std dev: 117 ms +- 1 ms -> 122 ms +- 2 ms: 1.05x slower
Significant (t=-9.28)

### dask ###
Mean +- std dev: 403 ms +- 6 ms -> 405 ms +- 8 ms: 1.00x slower
Not significant

### deepcopy ###
Mean +- std dev: 422 us +- 6 us -> 430 us +- 9 us: 1.02x slower
Not significant

### deepcopy_memo ###
Mean +- std dev: 50.6 us +- 1.4 us -> 51.0 us +- 1.1 us: 1.01x slower
Not significant

### deepcopy_reduce ###
Mean +- std dev: 3.67 us +- 0.10 us -> 3.76 us +- 0.07 us: 1.02x slower
Significant (t=-3.08)

### deltablue ###
Mean +- std dev: 6.88 ms +- 0.12 ms -> 7.29 ms +- 0.20 ms: 1.06x slower
Significant (t=-7.72)

### django_template ###
Mean +- std dev: 43.5 ms +- 0.7 ms -> 45.2 ms +- 0.8 ms: 1.04x slower
Significant (t=-7.82)

### docutils ###
Mean +- std dev: 2.75 sec +- 0.04 sec -> 2.74 sec +- 0.03 sec: 1.01x faster
Not significant

### dulwich_log ###
Mean +- std dev: 71.1 ms +- 1.2 ms -> 72.5 ms +- 0.6 ms: 1.02x slower
Not significant

### fannkuch ###
Mean +- std dev: 471 ms +- 4 ms -> 494 ms +- 7 ms: 1.05x slower
Significant (t=-13.09)

### float ###
Mean +- std dev: 105 ms +- 2 ms -> 106 ms +- 1 ms: 1.00x slower
Not significant

### gc_traversal ###
Mean +- std dev: 2.62 ms +- 0.03 ms -> 2.80 ms +- 0.06 ms: 1.07x slower
Significant (t=-11.35)

### generators ###
Mean +- std dev: 49.0 ms +- 0.4 ms -> 50.2 ms +- 1.0 ms: 1.02x slower
Significant (t=-4.81)

### genshi_text ###
Mean +- std dev: 28.2 ms +- 0.5 ms -> 29.3 ms +- 0.3 ms: 1.04x slower
Significant (t=-8.16)

### genshi_xml ###
Mean +- std dev: 59.2 ms +- 1.0 ms -> 62.0 ms +- 0.6 ms: 1.05x slower
Significant (t=-10.06)

### go ###
Mean +- std dev: 209 ms +- 2 ms -> 218 ms +- 2 ms: 1.04x slower
Significant (t=-14.44)

### hexiom ###
Mean +- std dev: 9.00 ms +- 0.07 ms -> 9.22 ms +- 0.10 ms: 1.02x slower
Significant (t=-8.26)

### html5lib ###
Mean +- std dev: 80.9 ms +- 2.3 ms -> 82.3 ms +- 1.8 ms: 1.02x slower
Not significant

### json_dumps ###
Mean +- std dev: 11.4 ms +- 0.1 ms -> 11.7 ms +- 0.1 ms: 1.02x slower
Not significant

### json_loads ###
Mean +- std dev: 25.7 us +- 0.3 us -> 24.7 us +- 0.4 us: 1.04x faster
Significant (t=8.93)

### logging_format ###
Mean +- std dev: 8.83 us +- 0.25 us -> 9.05 us +- 0.21 us: 1.02x slower
Significant (t=-3.02)

### logging_silent ###
Mean +- std dev: 150 ns +- 5 ns -> 174 ns +- 4 ns: 1.16x slower
Significant (t=-15.62)

### logging_simple ###
Mean +- std dev: 8.01 us +- 0.17 us -> 8.17 us +- 0.15 us: 1.02x slower
Not significant

### mako ###
Mean +- std dev: 14.8 ms +- 0.2 ms -> 14.8 ms +- 0.2 ms: 1.00x slower
Not significant

### mdp ###
Mean +- std dev: 2.73 sec +- 0.07 sec -> 2.78 sec +- 0.05 sec: 1.02x slower
Not significant

### meteor_contest ###
Mean +- std dev: 103 ms +- 2 ms -> 103 ms +- 1 ms: 1.00x slower
Not significant

### nbody ###
Mean +- std dev: 138 ms +- 3 ms -> 145 ms +- 2 ms: 1.05x slower
Significant (t=-8.64)

### nqueens ###
Mean +- std dev: 98.4 ms +- 2.0 ms -> 100.1 ms +- 2.3 ms: 1.02x slower
Not significant

### pathlib ###
Mean +- std dev: 17.5 ms +- 0.2 ms -> 17.5 ms +- 0.3 ms: 1.00x slower
Not significant

### pickle ###
Mean +- std dev: 10.9 us +- 0.4 us -> 10.8 us +- 0.4 us: 1.00x faster
Not significant

### pickle_dict ###
Mean +- std dev: 23.3 us +- 0.2 us -> 24.5 us +- 0.7 us: 1.05x slower
Significant (t=-7.36)

### pickle_list ###
Mean +- std dev: 3.45 us +- 0.06 us -> 3.47 us +- 0.14 us: 1.01x slower
Not significant

### pickle_pure_python ###
Mean +- std dev: 424 us +- 5 us -> 442 us +- 8 us: 1.04x slower
Significant (t=-8.73)

### pidigits ###
Mean +- std dev: 165 ms +- 2 ms -> 171 ms +- 2 ms: 1.04x slower
Significant (t=-11.28)

### pprint_pformat ###
Mean +- std dev: 1.88 sec +- 0.03 sec -> 1.98 sec +- 0.03 sec: 1.05x slower
Significant (t=-10.63)

### pprint_safe_repr ###
Mean +- std dev: 923 ms +- 16 ms -> 956 ms +- 16 ms: 1.04x slower
Significant (t=-6.62)

### pyflate ###
Mean +- std dev: 610 ms +- 9 ms -> 629 ms +- 11 ms: 1.03x slower
Significant (t=-6.10)

### python_startup ###
Mean +- std dev: 8.85 ms +- 0.15 ms -> 8.83 ms +- 0.11 ms: 1.00x faster
Not significant

### python_startup_no_site ###
Mean +- std dev: 6.04 ms +- 0.09 ms -> 6.03 ms +- 0.10 ms: 1.00x faster
Not significant

### raytrace ###
Mean +- std dev: 464 ms +- 9 ms -> 472 ms +- 7 ms: 1.02x slower
Not significant

### regex_compile ###
Mean +- std dev: 170 ms +- 3 ms -> 175 ms +- 2 ms: 1.03x slower
Significant (t=-6.36)

### regex_dna ###
Mean +- std dev: 175 ms +- 2 ms -> 169 ms +- 3 ms: 1.03x faster
Significant (t=8.14)

### regex_effbot ###
Mean +- std dev: 2.88 ms +- 0.05 ms -> 2.83 ms +- 0.09 ms: 1.02x faster
Not significant

### regex_v8 ###
Mean +- std dev: 23.6 ms +- 0.8 ms -> 23.6 ms +- 0.2 ms: 1.00x faster
Not significant

### richards ###
Mean +- std dev: 71.2 ms +- 1.1 ms -> 73.4 ms +- 1.7 ms: 1.03x slower
Significant (t=-5.08)

### richards_super ###
Mean +- std dev: 87.6 ms +- 1.4 ms -> 89.0 ms +- 1.3 ms: 1.02x slower
Not significant

### scimark_fft ###
Mean +- std dev: 409 ms +- 10 ms -> 418 ms +- 12 ms: 1.02x slower
Significant (t=-2.63)

### scimark_lu ###
Mean +- std dev: 186 ms +- 3 ms -> 171 ms +- 4 ms: 1.09x faster
Significant (t=13.65)

### scimark_monte_carlo ###
Mean +- std dev: 102 ms +- 2 ms -> 109 ms +- 2 ms: 1.06x slower
Significant (t=-8.44)

### scimark_sor ###
Mean +- std dev: 188 ms +- 3 ms -> 200 ms +- 3 ms: 1.06x slower
Significant (t=-11.89)

### scimark_sparse_mat_mult ###
Mean +- std dev: 5.37 ms +- 0.13 ms -> 5.64 ms +- 0.13 ms: 1.05x slower
Significant (t=-6.66)

### spectral_norm ###
Mean +- std dev: 155 ms +- 2 ms -> 147 ms +- 4 ms: 1.05x faster
Significant (t=7.81)

### sqlalchemy_declarative ###
Mean +- std dev: 127 ms +- 4 ms -> 128 ms +- 3 ms: 1.01x slower
Not significant

### sqlalchemy_imperative ###
Mean +- std dev: 19.4 ms +- 0.3 ms -> 19.9 ms +- 0.4 ms: 1.03x slower
Significant (t=-4.74)

### sqlglot_normalize ###
Mean +- std dev: 134 ms +- 3 ms -> 138 ms +- 2 ms: 1.03x slower
Significant (t=-4.87)

### sqlglot_optimize ###
Mean +- std dev: 64.0 ms +- 1.6 ms -> 65.8 ms +- 1.0 ms: 1.03x slower
Significant (t=-4.31)

### sqlglot_parse ###
Mean +- std dev: 2.00 ms +- 0.03 ms -> 2.06 ms +- 0.04 ms: 1.03x slower
Significant (t=-5.30)

### sqlglot_transpile ###
Mean +- std dev: 2.34 ms +- 0.03 ms -> 2.39 ms +- 0.03 ms: 1.02x slower
Significant (t=-5.08)

### sqlite_synth ###
Mean +- std dev: 2.75 us +- 0.08 us -> 2.80 us +- 0.04 us: 1.02x slower
Not significant

### sympy_expand ###
Mean +- std dev: 516 ms +- 11 ms -> 535 ms +- 9 ms: 1.04x slower
Significant (t=-6.26)

### sympy_integrate ###
Mean +- std dev: 21.6 ms +- 0.2 ms -> 22.3 ms +- 0.2 ms: 1.03x slower
Significant (t=-11.14)

### sympy_str ###
Mean +- std dev: 309 ms +- 4 ms -> 316 ms +- 4 ms: 1.02x slower
Significant (t=-5.86)

### sympy_sum ###
Mean +- std dev: 168 ms +- 3 ms -> 172 ms +- 3 ms: 1.02x slower
Significant (t=-4.07)

### telco ###
Mean +- std dev: 7.45 ms +- 0.12 ms -> 7.81 ms +- 0.14 ms: 1.05x slower
Significant (t=-8.88)

### tomli_loads ###
Mean +- std dev: 2.73 sec +- 0.04 sec -> 2.84 sec +- 0.04 sec: 1.04x slower
Significant (t=-7.97)

### tornado_http ###
Mean +- std dev: 126 ms +- 2 ms -> 126 ms +- 2 ms: 1.00x slower
Not significant

### typing_runtime_protocols ###
Mean +- std dev: 499 us +- 10 us -> 481 us +- 12 us: 1.04x faster
Significant (t=5.08)

### unpack_sequence ###
Mean +- std dev: 45.6 ns +- 3.9 ns -> 46.6 ns +- 0.6 ns: 1.02x slower
Not significant

### unpickle ###
Mean +- std dev: 13.3 us +- 0.3 us -> 13.6 us +- 0.3 us: 1.02x slower
Not significant

### unpickle_list ###
Mean +- std dev: 3.89 us +- 0.20 us -> 4.01 us +- 0.23 us: 1.03x slower
Not significant

### unpickle_pure_python ###
Mean +- std dev: 305 us +- 6 us -> 309 us +- 6 us: 1.01x slower
Not significant

### xml_etree_generate ###
Mean +- std dev: 93.6 ms +- 1.4 ms -> 95.5 ms +- 1.3 ms: 1.02x slower
Significant (t=-4.73)

### xml_etree_iterparse ###
Mean +- std dev: 103 ms +- 1 ms -> 106 ms +- 2 ms: 1.03x slower
Significant (t=-7.00)

### xml_etree_parse ###
Mean +- std dev: 151 ms +- 2 ms -> 153 ms +- 2 ms: 1.01x slower
Not significant

### xml_etree_process ###
Mean +- std dev: 73.9 ms +- 0.6 ms -> 76.3 ms +- 1.0 ms: 1.03x slower
Significant (t=-9.42)
```

- There are 50 "Significant" and 41 "Not significant".
- With dtrace, 14 items are faster and 75 items are slower. An obvious incline to original means this dtrace is not zero overhead.
- Most slower items are slower by 2~4%, or 3% in average.

Why is there so large overhead (3%)?

```c
static void
dtrace_function_entry(PyFrameObject *f)
{
    const char *filename;
    const char *funcname;
    int lineno;

    PyCodeObject *code = f->f_code;
    filename = PyUnicode_AsUTF8(code->co_filename);
    funcname = PyUnicode_AsUTF8(code->co_name);
    lineno = PyFrame_GetLineNumber(f);

    PyDTrace_FUNCTION_ENTRY(filename, funcname, lineno);
}


if (PyDTrace_FUNCTION_ENTRY_ENABLED()) {
    dtrace_function_entry(frame);
}
```

`PyDTrace_FUNCTION_ENTRY_ENABLED()` returns true when attached.
According to http://dtrace.org/blogs/ahl/2006/05/08/user-land-tracing-gets-better-and-better/ , dtrace dynamically puts 0 or 1 into the return value register. Although it's faster than a normal function call, the overhead is not zero.
