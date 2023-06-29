- Probe: BPF probe
- Target: a function or line we are interested
- Attribute: target's metric type. time, frequency, gc, first argument, etc.
- Precondition: targets are sampled only when preconditions are met

Disk read/write in a function F:
- target: read() / write()
- precondition: F()

