The dtrace has 2 types of probes.

- Dynamic Tracing: modify the assembly in runtime. When unused, it is zero overhead because there isn't even a branching to dtrace.
- Static Tracing (kernel): define probe points before the compilation. the overhead is little to zero. On x86-64, it's two NOPs.
- Static Tracing (user): little to no overhead, dynamically enabled like all other DTrace probes.


https://docs.oracle.com/en/operating-systems/oracle-linux/dtrace-guide/dtrace-ref-StaticallyDefinedTracingofKernelModules.html#dt_km_sdt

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

```txt
py__orig.json
=============

Performance version: 1.0.9
Report on Linux-6.1.29-1-MANJARO-x86_64-with-glibc2.37
Number of logical CPUs: 24
Start date: 2023-06-22 20:36:06.647881
End date: 2023-06-22 20:55:44.338029

py_dtrace.json
==============

Performance version: 1.0.9
Report on Linux-6.1.29-1-MANJARO-x86_64-with-glibc2.37
Number of logical CPUs: 24
Start date: 2023-06-22 20:57:31.147319
End date: 2023-06-22 21:17:59.847935

### 2to3 ###
Mean +- std dev: 295 ms +- 2 ms -> 318 ms +- 2 ms: 1.08x slower
Significant (t=-34.41)

### async_generators ###
Mean +- std dev: 408 ms +- 4 ms -> 424 ms +- 3 ms: 1.04x slower
Significant (t=-14.39)

### async_tree_cpu_io_mixed ###
Mean +- std dev: 909 ms +- 20 ms -> 973 ms +- 28 ms: 1.07x slower
Significant (t=-8.29)

### async_tree_io ###
Mean +- std dev: 1.55 sec +- 0.00 sec -> 1.60 sec +- 0.05 sec: 1.03x slower
Significant (t=-4.60)

### async_tree_memoization ###
Mean +- std dev: 794 ms +- 8 ms -> 843 ms +- 15 ms: 1.06x slower
Significant (t=-12.61)

### async_tree_none ###
Mean +- std dev: 678 ms +- 30 ms -> 715 ms +- 29 ms: 1.05x slower
Significant (t=-3.99)

### asyncio_tcp ###
Mean +- std dev: 728 ms +- 4 ms -> 729 ms +- 4 ms: 1.00x slower
Not significant

### asyncio_tcp_ssl ###
Mean +- std dev: 1.84 sec +- 0.12 sec -> 1.87 sec +- 0.13 sec: 1.02x slower
Not significant

### bench_mp_pool ###
Mean +- std dev: 17.7 ms +- 17.3 ms -> 23.6 ms +- 15.3 ms: 1.33x slower
Not significant

### bench_thread_pool ###
Mean +- std dev: 1.09 ms +- 0.03 ms -> 1.18 ms +- 0.06 ms: 1.08x slower
Significant (t=-5.71)

### chameleon ###
Mean +- std dev: 8.24 ms +- 0.10 ms -> 9.61 ms +- 0.11 ms: 1.17x slower
Significant (t=-41.87)

### chaos ###
Mean +- std dev: 110 ms +- 2 ms -> 118 ms +- 1 ms: 1.08x slower
Significant (t=-16.62)

### comprehensions ###
Mean +- std dev: 25.4 us +- 0.5 us -> 28.0 us +- 0.3 us: 1.10x slower
Significant (t=-20.83)

### coroutines ###
Mean +- std dev: 30.0 ms +- 0.4 ms -> 31.6 ms +- 0.5 ms: 1.05x slower
Significant (t=-11.46)

### coverage ###
Mean +- std dev: 51.2 ms +- 1.1 ms -> 54.6 ms +- 0.8 ms: 1.07x slower
Significant (t=-11.36)

### create_gc_cycles ###
Mean +- std dev: 979 us +- 9 us -> 967 us +- 8 us: 1.01x faster
Not significant

### crypto_pyaes ###
Mean +- std dev: 118 ms +- 2 ms -> 123 ms +- 2 ms: 1.05x slower
Significant (t=-10.02)

### dask ###
Mean +- std dev: 395 ms +- 8 ms -> 418 ms +- 8 ms: 1.06x slower
Significant (t=-8.91)

### deepcopy ###
Mean +- std dev: 421 us +- 3 us -> 485 us +- 8 us: 1.15x slower
Significant (t=-32.39)

### deepcopy_memo ###
Mean +- std dev: 51.4 us +- 0.3 us -> 59.3 us +- 1.2 us: 1.15x slower
Significant (t=-28.79)

### deepcopy_reduce ###
Mean +- std dev: 3.69 us +- 0.08 us -> 4.31 us +- 0.06 us: 1.17x slower
Significant (t=-26.85)

### deltablue ###
Mean +- std dev: 6.98 ms +- 0.07 ms -> 7.96 ms +- 0.17 ms: 1.14x slower
Significant (t=-23.90)

### django_template ###
Mean +- std dev: 43.7 ms +- 0.4 ms -> 49.3 ms +- 0.4 ms: 1.13x slower
Significant (t=-41.36)

### docutils ###
Mean +- std dev: 2.70 sec +- 0.03 sec -> 2.85 sec +- 0.02 sec: 1.06x slower
Significant (t=-21.34)

### dulwich_log ###
Mean +- std dev: 70.9 ms +- 0.8 ms -> 74.3 ms +- 0.5 ms: 1.05x slower
Significant (t=-16.18)

### fannkuch ###
Mean +- std dev: 475 ms +- 7 ms -> 501 ms +- 5 ms: 1.05x slower
Significant (t=-13.86)

### float ###
Mean +- std dev: 104 ms +- 1 ms -> 114 ms +- 1 ms: 1.10x slower
Significant (t=-30.45)

### gc_traversal ###
Mean +- std dev: 2.60 ms +- 0.04 ms -> 2.74 ms +- 0.03 ms: 1.05x slower
Significant (t=-12.53)

### generators ###
Mean +- std dev: 48.7 ms +- 0.3 ms -> 50.1 ms +- 0.3 ms: 1.03x slower
Significant (t=-15.33)

### genshi_text ###
Mean +- std dev: 28.0 ms +- 0.3 ms -> 31.0 ms +- 0.2 ms: 1.11x slower
Significant (t=-42.19)

### genshi_xml ###
Mean +- std dev: 58.7 ms +- 1.4 ms -> 64.1 ms +- 0.8 ms: 1.09x slower
Significant (t=-15.11)

### go ###
Mean +- std dev: 212 ms +- 2 ms -> 233 ms +- 1 ms: 1.10x slower
Significant (t=-34.20)

### hexiom ###
Mean +- std dev: 8.95 ms +- 0.09 ms -> 10.19 ms +- 0.13 ms: 1.14x slower
Significant (t=-35.15)

### html5lib ###
Mean +- std dev: 80.1 ms +- 1.8 ms -> 84.5 ms +- 1.6 ms: 1.05x slower
Significant (t=-8.30)

### json_dumps ###
Mean +- std dev: 11.2 ms +- 0.1 ms -> 11.9 ms +- 0.1 ms: 1.06x slower
Significant (t=-17.58)

### json_loads ###
Mean +- std dev: 25.4 us +- 0.4 us -> 24.6 us +- 0.2 us: 1.03x faster
Significant (t=6.84)

### logging_format ###
Mean +- std dev: 8.50 us +- 0.26 us -> 9.65 us +- 0.14 us: 1.14x slower
Significant (t=-17.52)

### logging_silent ###
Mean +- std dev: 151 ns +- 7 ns -> 205 ns +- 10 ns: 1.36x slower
Significant (t=-19.78)

### logging_simple ###
Mean +- std dev: 7.99 us +- 0.12 us -> 8.57 us +- 0.20 us: 1.07x slower
Significant (t=-11.24)

### mako ###
Mean +- std dev: 14.7 ms +- 0.2 ms -> 15.2 ms +- 0.2 ms: 1.03x slower
Significant (t=-8.67)

### mdp ###
Mean +- std dev: 2.69 sec +- 0.03 sec -> 2.76 sec +- 0.03 sec: 1.02x slower
Significant (t=-7.09)

### meteor_contest ###
Mean +- std dev: 103 ms +- 2 ms -> 107 ms +- 1 ms: 1.04x slower
Significant (t=-9.67)

### nbody ###
Mean +- std dev: 137 ms +- 3 ms -> 144 ms +- 1 ms: 1.05x slower
Significant (t=-8.87)

### nqueens ###
Mean +- std dev: 99.1 ms +- 1.2 ms -> 102.9 ms +- 1.3 ms: 1.04x slower
Significant (t=-9.18)

### pathlib ###
Mean +- std dev: 17.3 ms +- 0.3 ms -> 18.1 ms +- 0.2 ms: 1.05x slower
Significant (t=-11.09)

### pickle ###
Mean +- std dev: 10.7 us +- 0.6 us -> 10.8 us +- 0.4 us: 1.00x slower
Not significant

### pickle_dict ###
Mean +- std dev: 23.1 us +- 0.4 us -> 23.9 us +- 0.2 us: 1.03x slower
Significant (t=-8.71)

### pickle_list ###
Mean +- std dev: 3.38 us +- 0.05 us -> 3.46 us +- 0.09 us: 1.02x slower
Significant (t=-3.31)

### pickle_pure_python ###
Mean +- std dev: 419 us +- 8 us -> 497 us +- 3 us: 1.18x slower
Significant (t=-42.15)

### pidigits ###
Mean +- std dev: 162 ms +- 2 ms -> 171 ms +- 1 ms: 1.05x slower
Significant (t=-15.91)

### pprint_pformat ###
Mean +- std dev: 1.89 sec +- 0.04 sec -> 2.13 sec +- 0.02 sec: 1.13x slower
Significant (t=-24.59)

### pprint_safe_repr ###
Mean +- std dev: 935 ms +- 17 ms -> 1047 ms +- 19 ms: 1.12x slower
Significant (t=-19.88)

### pyflate ###
Mean +- std dev: 606 ms +- 6 ms -> 660 ms +- 5 ms: 1.09x slower
Significant (t=-30.04)

### python_startup ###
Mean +- std dev: 8.59 ms +- 0.08 ms -> 8.75 ms +- 0.09 ms: 1.02x slower
Not significant

### python_startup_no_site ###
Mean +- std dev: 5.85 ms +- 0.06 ms -> 5.93 ms +- 0.05 ms: 1.01x slower
Not significant

### raytrace ###
Mean +- std dev: 460 ms +- 7 ms -> 507 ms +- 7 ms: 1.10x slower
Significant (t=-20.87)

### regex_compile ###
Mean +- std dev: 169 ms +- 1 ms -> 184 ms +- 1 ms: 1.09x slower
Significant (t=-39.05)

### regex_dna ###
Mean +- std dev: 171 ms +- 2 ms -> 166 ms +- 1 ms: 1.03x faster
Significant (t=9.28)

### regex_effbot ###
Mean +- std dev: 2.95 ms +- 0.06 ms -> 2.83 ms +- 0.05 ms: 1.04x faster
Significant (t=6.70)

### regex_v8 ###
Mean +- std dev: 23.2 ms +- 0.7 ms -> 23.5 ms +- 0.1 ms: 1.01x slower
Not significant

### richards ###
Mean +- std dev: 70.1 ms +- 1.1 ms -> 83.3 ms +- 1.2 ms: 1.19x slower
Significant (t=-35.84)

### richards_super ###
Mean +- std dev: 84.9 ms +- 1.0 ms -> 101.9 ms +- 2.4 ms: 1.20x slower
Significant (t=-28.95)

### scimark_fft ###
Mean +- std dev: 410 ms +- 5 ms -> 422 ms +- 7 ms: 1.03x slower
Significant (t=-5.52)

### scimark_lu ###
Mean +- std dev: 169 ms +- 3 ms -> 198 ms +- 4 ms: 1.17x slower
Significant (t=-27.57)

### scimark_monte_carlo ###
Mean +- std dev: 102 ms +- 1 ms -> 113 ms +- 2 ms: 1.11x slower
Significant (t=-24.25)

### scimark_sor ###
Mean +- std dev: 187 ms +- 2 ms -> 217 ms +- 9 ms: 1.16x slower
Significant (t=-14.22)

### scimark_sparse_mat_mult ###
Mean +- std dev: 5.47 ms +- 0.14 ms -> 5.67 ms +- 0.15 ms: 1.04x slower
Significant (t=-4.26)

### spectral_norm ###
Mean +- std dev: 156 ms +- 1 ms -> 162 ms +- 6 ms: 1.04x slower
Significant (t=-4.66)

### sqlalchemy_declarative ###
Mean +- std dev: 126 ms +- 3 ms -> 131 ms +- 3 ms: 1.04x slower
Significant (t=-5.04)

### sqlalchemy_imperative ###
Mean +- std dev: 19.4 ms +- 0.2 ms -> 20.3 ms +- 0.2 ms: 1.05x slower
Significant (t=-13.68)

### sqlglot_normalize ###
Mean +- std dev: 134 ms +- 1 ms -> 149 ms +- 1 ms: 1.11x slower
Significant (t=-39.48)

### sqlglot_optimize ###
Mean +- std dev: 64.5 ms +- 0.8 ms -> 69.7 ms +- 0.5 ms: 1.08x slower
Significant (t=-24.74)

### sqlglot_parse ###
Mean +- std dev: 2.03 ms +- 0.02 ms -> 2.18 ms +- 0.02 ms: 1.07x slower
Significant (t=-21.05)

### sqlglot_transpile ###
Mean +- std dev: 2.36 ms +- 0.02 ms -> 2.58 ms +- 0.03 ms: 1.09x slower
Significant (t=-23.80)

### sqlite_synth ###
Mean +- std dev: 2.76 us +- 0.03 us -> 2.81 us +- 0.03 us: 1.02x slower
Not significant

### sympy_expand ###
Mean +- std dev: 518 ms +- 5 ms -> 565 ms +- 3 ms: 1.09x slower
Significant (t=-35.46)

### sympy_integrate ###
Mean +- std dev: 21.7 ms +- 0.1 ms -> 23.6 ms +- 0.1 ms: 1.08x slower
Significant (t=-56.29)

### sympy_str ###
Mean +- std dev: 309 ms +- 3 ms -> 334 ms +- 4 ms: 1.08x slower
Significant (t=-22.86)

### sympy_sum ###
Mean +- std dev: 168 ms +- 2 ms -> 178 ms +- 1 ms: 1.06x slower
Significant (t=-21.08)

### telco ###
Mean +- std dev: 7.67 ms +- 0.10 ms -> 7.82 ms +- 0.10 ms: 1.02x slower
Not significant

### tomli_loads ###
Mean +- std dev: 2.72 sec +- 0.03 sec -> 2.97 sec +- 0.03 sec: 1.09x slower
Significant (t=-24.69)

### tornado_http ###
Mean +- std dev: 122 ms +- 2 ms -> 129 ms +- 3 ms: 1.06x slower
Significant (t=-8.86)

### typing_runtime_protocols ###
Mean +- std dev: 499 us +- 10 us -> 486 us +- 4 us: 1.02x faster
Significant (t=4.84)

### unpack_sequence ###
Mean +- std dev: 42.6 ns +- 0.5 ns -> 47.2 ns +- 3.6 ns: 1.11x slower
Significant (t=-5.55)

### unpickle ###
Mean +- std dev: 13.4 us +- 0.3 us -> 13.5 us +- 0.3 us: 1.01x slower
Not significant

### unpickle_list ###
Mean +- std dev: 3.77 us +- 0.07 us -> 3.86 us +- 0.05 us: 1.02x slower
Significant (t=-4.31)

### unpickle_pure_python ###
Mean +- std dev: 304 us +- 3 us -> 343 us +- 4 us: 1.13x slower
Significant (t=-36.08)

### xml_etree_generate ###
Mean +- std dev: 92.2 ms +- 0.9 ms -> 103.7 ms +- 1.0 ms: 1.12x slower
Significant (t=-38.61)

### xml_etree_iterparse ###
Mean +- std dev: 100 ms +- 1 ms -> 103 ms +- 1 ms: 1.02x slower
Significant (t=-8.58)

### xml_etree_parse ###
Mean +- std dev: 151 ms +- 3 ms -> 156 ms +- 2 ms: 1.03x slower
Significant (t=-6.33)

### xml_etree_process ###
Mean +- std dev: 73.5 ms +- 0.9 ms -> 84.1 ms +- 0.9 ms: 1.14x slower
Significant (t=-38.53)
```