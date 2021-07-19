## iced performance for volume graph
15% memory usage to render at 60fps. Most time spent on tessellation inside `lyon`.

## Benchmarking
Benchmarks in `plugin_host_gui_criterion`. Specific benchmark is `"tessellate"`.

### Tessellate benchmark for 40k points version 0.17
```
tessellate              time:   [157.70 ms 158.70 ms 159.70 ms]                       
                        change: [-4.6951% -2.4368% -0.3103%] (p = 0.03 < 0.05)
                        Change within noise threshold.
```

### Tessellate benchmark for 40k points version 0.16
```
tessellate              time:   [141.95 ms 144.58 ms 147.61 ms]                       
                        change: [-10.551% -8.8967% -6.9494%] (p = 0.00 < 0.05)
                        Performance has improved.
```

- - -

Improving performance:

* Around 2x improvement from disabling intersection checking, which should work for our use-case
* We could implement more low-level drawing

- - - 

