### Analysis Test


#### Log Records

Following is a sample of `LogRecords` that are read by a program using `analyser.h`

    ((src/runner.cpp,main     ... )) Begin logging
    ((src/runner.cpp,withdraw ... )) Balance after withdraw: 10000 logging a random integer 1007
    ((src/runner.cpp,deposit  ... )) Balance after deposit: 10000 logging a random integer 1049
    ((src/runner.cpp,withdraw ... )) Balance after withdraw: 9999 logging a random integer 1073
    ((src/runner.cpp,withdraw ... )) Balance after withdraw: 9998 logging a random integer 1058
    ((src/runner.cpp,withdraw ... )) Balance after withdraw: 9997 logging a random integer 1030
    ((src/runner.cpp,withdraw ... )) Balance after withdraw: 9996 logging a random integer 1072
    ((src/runner.cpp,withdraw ... )) Balance after withdraw: 9995 logging a random integer 1044
    ((src/runner.cpp,withdraw ... )) Balance after withdraw: 9994 logging a random integer 1078
    ((src/runner.cpp,deposit  ... )) Balance after deposit: 9995 logging a random integer 1023
    ((src/runner.cpp,withdraw ... )) Balance after withdraw: 9994 logging a random integer 1009
    .
    .
    .

#### States
The analyser breaks down the logs into `State`s, for example, the following function

```c++
auto states = parser.get_states();
```

gives us the following five states, the states here are defined by the `CodeContext` and `RunContext`
properties of a log. By using appropriate `std::regex` and template agruments for read_file argument.

    (
    <(src/runner.cpp, deposit,  CRITICAL, 22,   0x7fff580a6c9c ), (2017-04-27, 22:44:13 ,0x108355000    )>
    <(src/runner.cpp, deposit,  CRITICAL, 22,   0x7fff580a6c9c ), (2017-04-27, 22:44:14 ,0x108355000    )>
    <(src/runner.cpp, main,     ERROR,    34,   0x107f5a84b    ), (2017-04-27, 22:44:13 ,0x7fff7317a310 )>
    <(src/runner.cpp, withdraw, 60,       13,   0x7ffe5fe79b63 ), (2017-04-27, 22:44:13 ,0x1082d2000    )>
    <(src/runner.cpp, withdraw, 60,       13,   0x7ffe5fe79b63 ), (2017-04-27, 22:44:14 ,0x1082d2000    )>
    )

Users can customize these states, for example, they may choose to not break the states by seconds, by
ignoring the seconds in the time capture group of the regular expression.


    (
    <(src/runner.cpp, deposit,  CRITICAL, 22,   0x7fff580a6c9c ), (2017-04-27, 22:44: ,0x108355000    )>
    <(src/runner.cpp, main,     ERROR,    34,   0x107f5a84b    ), (2017-04-27, 22:44: ,0x7fff7317a310 )>
    <(src/runner.cpp, withdraw, 60,       13,   0x7ffe5fe79b63 ), (2017-04-27, 22:44: ,0x1082d2000    )>
    )


#### Statistics
We also introduce `DomainStat`, which aggregate these states by the given template arguments,
using syntax that looks like:

```c++
auto file_stats = analyser::DomainStat<log_properties::FILE>(recs, 1.0, 3, 0.1);
auto func_stats = analyser::DomainStat<log_properties::FILE, log_properties::FUNC>(recs, 10, 7, 0.2);
```

To collect the statiscs, we identify all the numbers that exist in a log file and
aggregate them while going through the list. We support `min`, `max`, `num` (count)
`mean` and `freq_dist` which stores the frequency distribution by a given **precision**
(1.0 in the above example). We also allow outlier detection on this by reporting a
**k-smallest** or **q-quantiles** (3 and 0.1 in the above example), which ever criteria
yields fewer.

We allow users to access these data structures so that they can find out
statistics relevant to their use case, using syntax like:

```c++
const auto fd1 = func_stats.domain_stats["deposit"].stats[0].freq_dist;
```

Following are few examples:

 * stats by file names : 

    ```
    (
    <src/runner.cpp,{
        0 : max:10001 min:9668 num:2000 mean:9770.34 outliers:(<9668,124>,)
        1 : max:1099 min:1000 num:2000 mean:1048.28 outliers:(<1000,25>,<1001,20>,)
    }>,
    )
    ```

* stats by file and function names : 

    ```
    (
    <src/runner.cpp deposit ,{
        0 : max:10001 min:9668 num:1000 mean:9770.98 outliers:(<9660,125>,)
        1 : max:1099 min:1000 num:1000 mean:1048.08 outliers:(<1000,87>,)
    }>,
    <src/runner.cpp main ,{
    }>,
    <src/runner.cpp withdraw ,{
        0 : max:10000 min:9668 num:1000 mean:9769.7 outliers:(<9660,130>,)
        1 : max:1099 min:1000 num:1000 mean:1048.48 outliers:(<1000,96>,)
    }>,
    )
    ```

 * frequency distribution of deposit function, balance number : 
    ```
    (<9660,125>,<9670,99>,<9680,67>,<9690,49>,<9700,48>,<9710,40>,<9720,38>,<9730,30>,<9740,30>,<9750,30>,<9760,27>,<9770,28>,<9780,23>,<9790,24>,<9800,24>,<9810,21>,<9820,21>,<9830,20>,<9840,20>,<9850,20>,<9860,18>,<9870,17>,<9880,17>,<9890,16>,<9900,18>,<9910,15>,<9920,15>,<9930,15>,<9940,16>,<9950,14>,<9960,14>,<9970,13>,<9980,13>,<9990,12>,<10000,3>,)
    ```

 * frequency distribution of withdraw function, balance number : 

    ```
    (<9660,130>,<9670,102>,<9680,65>,<9690,49>,<9700,48>,<9710,39>,<9720,37>,<9730,30>,<9740,30>,<9750,30>,<9760,27>,<9770,27>,<9780,23>,<9790,25>,<9800,23>,<9810,21>,<9820,20>,<9830,20>,<9840,20>,<9850,20>,<9860,18>,<9870,18>,<9880,16>,<9890,18>,<9900,16>,<9910,16>,<9920,15>,<9930,15>,<9940,15>,<9950,14>,<9960,14>,<9970,13>,<9980,14>,<9990,11>,<10000,1>,)
    ```

 * stats by thread names : 

    ```
    (
    <0x1082d2000,{
        0 : max:10000 min:9668 num:1000 mean:9769.7 outliers:()
        1 : max:1099 min:1000 num:1000 mean:1048.48 outliers:()
    }>,
    <0x108355000,{
        0 : max:10001 min:9668 num:1000 mean:9770.98 outliers:(<9668,1>,)
        1 : max:1099 min:1000 num:1000 mean:1048.08 outliers:()
    }>,
    <0x7fff7317a310,{

    }>,
    )
    ```