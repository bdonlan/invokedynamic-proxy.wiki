    Benchmark                                         Mode  Cnt    Score   Error  Units
    IndyProxyBenchmark.incDec                         avgt  200    2.293 ± 0.109  ns/op
    IndyProxyBenchmark.incDec:incdec_decrement        avgt  200    2.305 ± 0.141  ns/op
    IndyProxyBenchmark.incDec:incdec_increment        avgt  200    2.312 ± 0.141  ns/op
    IndyProxyBenchmark.incDec:incdec_noop             avgt  200    2.263 ± 0.142  ns/op
    IndyProxyBenchmark.proxy_nonPrims                 avgt  200    2.379 ± 0.016  ns/op
    IndyProxyBenchmark.proxy_passThrough              avgt  200    2.030 ± 0.032  ns/op
    IndyProxyBenchmark.proxy_passThrough_ctor_cached  avgt  200    7.074 ± 0.031  ns/op
    IndyProxyBenchmark.proxy_prims                    avgt  200    2.073 ± 0.032  ns/op
    IndyProxyBenchmark.proxy_voidMethod               avgt  200    0.262 ± 0.001  ns/op
    ProxyBenchmark.incDec                             avgt  200    9.022 ± 0.498  ns/op
    ProxyBenchmark.incDec:incdec_decrement            avgt  200    9.124 ± 0.667  ns/op
    ProxyBenchmark.incDec:incdec_increment            avgt  200    9.863 ± 0.741  ns/op
    ProxyBenchmark.incDec:incdec_noop                 avgt  200    8.078 ± 0.619  ns/op
    ProxyBenchmark.proxy_nonPrims                     avgt  200    3.009 ± 0.074  ns/op
    ProxyBenchmark.proxy_passThrough                  avgt  200   11.258 ± 0.049  ns/op
    ProxyBenchmark.proxy_passThrough_ctor             avgt  200  281.577 ± 3.162  ns/op
    ProxyBenchmark.proxy_passThrough_ctor_cached      avgt  200   12.585 ± 0.070  ns/op
    ProxyBenchmark.proxy_prims                        avgt  200    2.631 ± 0.017  ns/op
    ProxyBenchmark.proxy_voidMethod                   avgt  200    0.655 ± 0.003  ns/op

|Benchmark name|java.lang.reflect.Proxy|DynamicProxy|
|--------------|-----------------------|------------|
|No-op handler|0.655 ± 0.003  ns/op|0.262 ± 0.001  ns/op|
|Single method, object arg|3.009 ± 0.074  ns/op|2.379 ± 0.016  ns/op|
|Single method, primitive arg|2.631 ± 0.017  ns/op|2.073 ± 0.032  ns/op|
|Single method, pass-through invocation|11.258 ± 0.049  ns/op|2.030 ± 0.032  ns/op|
|Multiple methods, primitive arg|8.078 ± 0.619  ns/op|2.263 ± 0.142  ns/op|
|Construction with state, cached|12.585 ± 0.070  ns/op|7.074 ± 0.031  ns/op|