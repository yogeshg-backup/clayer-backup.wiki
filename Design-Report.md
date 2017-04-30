# Clayer Design Report
* Yogesh Garg (yg2482)
* Steven Shao (ys2833)
* Andy Xu (lx2180)

## Summary
Clayer is a modern logging library that is implemented with newly introduced features from C++14 and C++17 standards. Clayer comprises two major components - the logger and the analyser. The Clayer logger is designed to be fully featured and customizable, yet lightweight and easily incorporable into arbitrary C++ applications with minimal overhead, due to the bulk of the work pushed to compile-time through heavy use of templating features of the new C++ standards.

## Motivations
Expressive logging has been established time and time again as one of the three pillars of an effective software system, along with a real-time configuration file parser and an extensible event system. We’ve encountered it in this class during David’s talk and our industry experiences have echoed this sentiment. Yogesh’s past work in India also had a full featured logging library that supported different logging levels, optimized out debug lines for production mode and gave a multithreaded implementation of logging using lock-free shared memory.

Modern technology companies like Google devote significant resources to build and maintain a robust logging libraries and infrastructure to sort and sift through the terabytes of debugging and warning data generated every second while making the interface intuitive for developers. Standard libraries for higher level languages like Python have similar priorities. For this reason, we were inspired to develop a similarly powerful library in C++ using its new flexible language features rather than relying on the outdated, unsafe practices with C macros. Intuitively, for a user, most of the parameters for logging are known at compile time, so we wrote our library with the intention of exploiting this knowledge in order to maximize template meta-programming and minimize overhead.

When we set out to develop this library, our primary aim was to take advantage of language features and shortcuts in the most recent C++ standards so we could express logging calls and configure the logger succinctly. The state of the art C++ loggers so far are dynamic loggers with runtime-configurable formats, logging levels, and settings. To make a logging call, these loggers also rely on deep, nested macros to avoid convoluted logging function calls. We sought to explicitly avoid this, convinced that post-C++11 templates would be flexible enough to avoid text-level transformations. In a big sense, this project was an exercise in providing an easy immediate syntactic interface for a singular operation with wide use cases, but also an exploration in the limits of expressibility in C++17 and the places where the patterns we wanted to avoid were necessary.

## List of Features
### Core Logger
* **Basic message output** with minimal overhead
  ```
  LOG(WARNING) << "There's a problem!";
  ```
* **Multiple logger instances** for different output streams or formats.
  ```
  BasicLogger<std::ofstream> Logger1(alice_stream), Logger2(bob_stream);
  CLOG(Logger1, CRITICAL) << "Alice, your house is on fire!";
  CLOG(Logger2, WARNING) << "Bob, maybe help your neighbour.";
  ```
* Compile-time **logging thresholds** and message suppression based on severity levels
* Generalized run-time log record **transformations and filters**
* Configurable **output streams** - `std::ofstream`, `std::clog`, `std::stringstream`, or even user-defined classes implementing `operator<<()`
* Extensive **built-in context information** about the log call, including
  * File name
  * Function name
  * Line number
  * Time and date
  * Hash identifier
  * etc.
* **Custom context information** and tokens, along with a variadic **configurable format**, all compile-time
  ```
  constexpr const char my_fmt = "(%:%): %";
  Logger<std::ofstream, WARNING, my_fmt, prop_file, prop_line, prop_msg> MyLogger(log_stream);
  CLOG(MyLogger, WARNING) << "Bad bad!"
  ```
  This gives`(a.cpp:15): Bad bad!` without any sort of dynamic argument processing.
* **Multithreading** and synchronization support using `std::mutex` and an RAII paradigm

### Clayer Analyser
* **Generic Analysis**. Support analysis on various `log_properties`, such as `FILE`, `FUNC` and `LEVEL`.
* **Parsing**. Parse raw logging records into `log_properties` using Clayer's default logging formats, defined in `logconfig.h`. Parse raw logging records generated from other logging libraries, given user-defined regular expressions.
* **Separation**. Separate the code context and run context from a log entry.
* **State Organisation**. Being able to collect and bundle log entries and identify how many states are present among all logging entries.
* **Statistics**. Compute aggregate statistics over given log entries. (e.g. query how many DEBUG level logs are generated, how many logs are generated inside function `main`?)

## Library Design

In this section we would like to discuss various design decisions we had to make for Clayer.

### Clayer Logger
As mentioned above, the logger is predicated on the use of modern language features like expanded templates for compile-time optimization and more expressive logging. The way this is manifested is through the templated interface for logging calls, and the same for formats and thresholds.

#### Logging Calls
Logging calls follow the form `LOG(level)` or `CLOG(logger, level)`, where `level` is a number, possibly labelled with an `enum` like the provided `Severity`,  and `logger` is an instantiation of the `Logger` template class. The command is a macro that expands to a template call that includes information about the code context, i.e., something like
```cpp
logger.log<level>({... line, function, file info ...})
```
so that `level` becomes a template parameter. The reason for this is to allow compile-time evaluation of whether or not to log each message, depending on whether the level exceeds the threshold of the logger or not. This is internally implemented with `std::enable_if` and template overloading, so that `log<level>(...)` returns different things for different `threshold` and `level`. In particular, if `threshold > level`, the function returns a kind of `/dev/null/` object that when streamed to, does nothing. Otherwise, a regular Record, forwarding objects streamed to it to a destination stream, is returned.

This way avoids dynamic comparison and we expected it to make for overhead-less changing of the logging levels, so that with proper optimization, logging calls that amount to nothing are also compiled to nothing.

We weren't certain how performant this was however, or if there was still any sort of overhead. Testing a simple reduction on [GCC godbolt](https://godbolt.org/g/Yv8R9j) convinced us that even this simple setup is optimal in many common use cases. Note how in the linked example, the logging line beneath the threshold is completely optimized away, so that it's really not possible to do any better in this scenario.

#### Logger Formats
```cpp
template <typename Stream, int threshold, const char *fmt, Prop<Stream>... props> class Logger;
```
The second instance of template usage and metaprogramming comes from the definition of the `Logger` class itself. The class is parameterized by a variadic template taking in a type for a Stream, a threshold level, a format string, and functions to replace the wildcards in the format string.

By putting the format string and the functions in the template parameter, we minimize the penalty of custom log formatting by avoiding the need to store a dynamic list of Properties for the format. The way we work with the static parameter pack is through a key function, behaving like a generalization of `printf`, that takes a parameter pack defined inductively, with the inductive case reproduced below:

```cpp
template <typename T, typename... Targs>
inline void print_fmt(T head, Targs... tail) {
  while (*format != '\0') {
    if (*(format++) == '%') {
      head(stream, line);
      print_fmt(tail...);
      return;
    }
    stream << *(format - 1);
  }
}
```

The function iterates through the format string, printing until it reaches a wildcard, in this case `%`. Once it does, it calls the next element in the parameter pack (`head`) and then calls itself with the remaining elements. Though this is in an internal class (`Record`), this list of `Prop`s is forwarded without any dynamic storage or allocation in the program. 

#### Shortcomings

##### Inspecting code context
One early problem we ran into was the question of retrieving line number, filename, and function name for each logging call. The sole endpoint C++ provides are pre-defined macros `__LINE__`, `__FILE__`, and `__func__`. Since they're evaluated at pre-processing time, the only option for logging calls that don't require the user to supply line, file, and function name is to use a macro ourselves. This is unavoidable given that line number, file name, and so on are inherently properties of the source text, as opposed to the code semantics, though smarter compile-time constants might allow us to circumvent this in the future.

##### Weak compile-time strings
The lack of support for compile-time string parsing, processing, and manipulation (even string literals) thwarted a lot of our ideas, and after some research online we found that because of the special representation string literals have (variable length, determined by null-termination). The most limiting was the inability to specify string literals as template arguments:
```cpp
template<const char *t> func();
func<"hello">(); // fails

constexpr const char s[] = "hello";
func<s>(); // succeeds
```
The inability to inline string literals into template arguments makes it impossible for simpler type expressions like `Logger<"% : %", prop_time, prop_msg>` but instead forces the user to define format string literals beforehand on a separate line, even though implementations exist, as do variadic templated sequences of `char` (see "Conveniently Declaring Compile-Time Strings in C++" on StackOverflow).

##### Deduced template value parameter types
The last restriction that prevented us from really taking advantage of concepts and that weakened our interface was the inability to deduce or generalize types of non-type template parameters. For example, it's impossible to do things like
```cpp
template<auto x> add_to_stream(std::ostream &o) { o << x; }
add_to_stream<5>(std::cout);
```
or `template<auto head, auto... tail> call() { head(); call(tail...); }`

This is the reason we had to resort to a fixed type alias `Prop` for wildcard replacements, even though technically it should be possible to use any template parameter pack of functions satisfying the argument and output constraint. This would be particularly useful for passing in lambdas given the uniqueness of type of each lambda (unless capture list empty).

In fact, this has already been approved for the C++17 standard (document P0127R1). It's only implemented in GCC 7, though, and we're not there yet. As of now, we'll have to stick with the old
```cpp
template<Typename T, T x> add_to_stream(std::ostream &o) { o << x; }
add_to_stream<decltype(5), 5>(std::cout);

using Prop = ...;
template<Prop head, Prop... tail> call() { ... }
```

### Clayer Analyser
The Clayer analyser serves to parse the raw log output from the Clayer logger and perform useful statistical analysis on the generated log data. The analyser library spreads mainly over three header files `analyser.h`, `property.h` and `util.h`. `analyser.h` contains the log parser `Parser`, and an statistical analyser named `DomainStat` that performs statistical analysis over a user-specified logger properties, which we defined as *logging domains*.

Notice that we deliberately chose this spelling fashion for our *analyser* under the rationale that all three of our team members were educated using British English.

#### analayser::Parser

`analyser::Parser::read_file` is the main entry point for our analyser. Given the file name and a `std::regex` representation of the logging format, the parser is able to read in a raw log file into a `std::vector<LogRecord>` container, stored as a private member of a `analyser::Parser` object. 

For each line of log in the raw log file, `analyser::Parser::read_file` makes a call to `parse_prop`. It's worth noticing how it's also implemented using variadic templates so that the parser can iterate through different logging properties (line number, function name, date, time, etc) recursively:

```cpp
template <log_properties... I>
void parse_props(LogRecord &p, std::string &line, 
    std::regex format_regex = std::regex("(.*)\\((.*):(.*)\\):(.*)")) {
  std::smatch m;
  std::regex_match(line, m, format_regex);
  read_props<std::smatch::iterator, I...>(p, m.begin() + 1);
}
```

`read_props` then calls each individual `read_prop` function templated on `enum log_properties`. We give an example of one of them below:

```cpp
template <StringRef PS, log_properties head, log_properties... I>
void read_props(LogRecord &p, PS ps) {
  read_prop<head>(p, *ps);
  ps++;
  read_props<PS, I...>(p, ps);
}

template <> void read_prop<LEVEL>(LogRecord &p, const std::string &s) {
  std::istringstream(s) >> p.code.level;
}
```

This allows the `read_prop` functions being used to be determinable at compile time.

#### analyser::LogRecord
The Clayer parser reads each line of the log record into a `analyser::LogRecord` object, this is the smallest unit upon which the analyser can perform analysis. A `LogRecord` object stores three objects: `CodeContext`, `RunContext` and a string of the log message. `CodeContext` stores relevant information pertaining to the code context of the program that's being logged when the log is produced, such as the line number, function name inside which our logger is called. `RunContext`, on the other hand, concerns about the running environment when our logger is called, that includes the date, time and the thread ID of the caller.

Notice that we defined the *state* of a log record as a tuple (or pair) of `CodeContext` and `RunContext`, because these two objects, along with the information they carry, represent the state information of the program when the log is generated. We only care about the states because they are the ones that are uniquely identifable when we aggregate data and carry out statistical analysis on them. Please see below for an abstracted definition of the `LogRecord` class, notice how we use decltype to automatically infer the type of pairing up the `CodeContext` and `RunContext` objects:


```cpp
class LogRecord {
public:
  using State = std::pair<CodeContext, RunContext>;
  LogRecord() : code(){};

  friend std::ostream &operator<<(std::ostream &s, const LogRecord &c);

  CodeContext code;
  RunContext run;
  std::string message;
  std::vector<float> numbers;

  State get_state() { return std::make_pair(code, run); }

  decltype(auto) tie() const { return std::tie(code, run); }

};
```

#### analyser::DomainStat
Every time when the user tries to perform analysis on a series of parsed `LogRecord` objects, they should construct a `DomainStat` object templatized by a series of `log_properties` enums that they want to perform analysis on, and then feed its constructor with a `std::vector<LogRecord>` object. This is similar to and inspired by the idea of `GROUPBY` in SQL. For instance, the follwing code will group logs by file names and function names and perform analysis on each group:

```cpp
  // print stats by file and function names
  std::cout << "stats by file and function names : \n";
  auto func_stats = analyser::DomainStat<log_properties::FILE, log_properties::FUNC>(recs, 10, 7, 0.2);
  std::cout << func_stats  << std::endl;
```

`DomainStat` is able to perform analysis and statistical data on the max number appearing in the logging message, but also min, mean, frequency distribution and so on. The next section *Test and Use Case* discusses how it's used in a real-life scenario data analysis.

## Tests and Use Cases

We've tested our Clayer logging library with various tests suites including performance/stress tests, unit tests, user case tests on an HTTP server and the analyser test. Step-by-step instructions on how to run the test can be found in the [tutorial] document.

### Performance Test
We would like to measure the performance of our logging library under extreme stresses. We wrote a program under `src/performance_test.cpp` whose sole job is to spawn 50 threads and have each thread write 5 messages for 1000 iterations to the disk (i.e. in total 250000 log messages should be written to the disk).

We compile the `performance_test` program with `-O3` optimization turned on. The experiment was conducted on a virtual machine running a quad-core CPU under the following environment:

```Linux yui 4.9.24-1-lts #1 SMP Fri Apr 21 12:02:03 CEST 2017 i686 GNU/Linux```

#### FullLogger - all logging options turned on and enabled write to the disk

We ran `bin/performance_test` with `time` to measure the performance of Clayer with all logging options turned on. Here's the output of the statistics:

```
$ time ./performance_test

real    0m2.474s
user    0m1.320s
sys     0m1.160s
```

From the `time` output, it seems that in userspace, the program took 1.320s to run and in the kernel space the OS took 1.160s to write the file to the disk. The `sys` time is upper-bounded by the File I/O to the disk, so we cannot do to much to improve the performance over that, especially given the fact that the size of the output log file `output.log` was 32MB. However, we are very interested in the composition of the `user` time, i.e. how much over head does the application add to compute the logging format and handle synchronization.

#### FullLogger w/o Disk I/O - all logging options turned on and disabled write to disk

To breakdown the time our logging library takes in userspace, we ran `time bin/performance_test` again but disabled writing to disk. We'd done so by changing `std::ofstream("output.log");` to `std::ofstream`. We utilized the default constructor of `std::ofstream::ofstream()`, which creates an `ofstream` object that is not backed up by any files on the disk, essentially a dummy *file descriptor* in a sense. Here's the output from the `time` program:

```
$ time bin/performance_test

real    0m0.774s
user    0m0.480s
sys     0m0.290s
```

From the above output, we can see a significant speedup of 69%. We therefore verify our previous claim that disk I/O operation indeed does take a significant portion of the overall running time. What's remaining is the overhead of our Clayer library. Let's try to further break down the running time by disabling more parts of our logging library.

#### BasicLogger w/o Disk I/O - most logging options turned off and disabled write to disk

In this round, instead of using the default `FullLogger` instance, we change to `BasicLogger`, which displays only the log message body, and no auxiliary information. So this cuts the overhead imposed by ordering the logging properties and formatting them according to the user-specified token. We ran `performance_test` again and here's the output we got:

```
$ time bin/performance_test

real    0m0.164s
user    0m0.220s
sys     0m0.140s
```
The user time reduced by half almost due to the elimination of most logging options. This is the core overhead of our logging library that we might need to consider optimized upon in the next version 1.2.

#### BasicLogger w/o Disk I/O - most logging options turned off, disabled write to disk and synchronization mechanisms:

Our final performance measurement lies in the overhead of synchronization mechanisms, i.e. lock creations and contentions among threads that try to call our logger at the same time. We can't really optimize our locking mechanism because this is implemented in the standard library and really already maintain the critical section (the section that writes a log entry to the disk). However, doing this experiment can still help us identify the breakdown of the runnign time. Here's the result:

```
$ time bin/performance_test

real    0m0.119s
user    0m0.300s
sys     0m0.000s
```
As the sys time goes to 0s, we can confirm that the library and the program run in user space now only (so no disk I/O, no use of locks backed by the kernel). As we can see that the user time reduced to 0.3s, we can deduce that the rest of our logging library only takes approximately 20% of the running time.

### Cross Performance Tests

We would also want to know how well Clayer performs compared to other mainstream logging libraries. So we ran performance tests using `Boost::logging` and `Google:Glog` as well. To make the test consistent across all of them, we decide to run the BasicLogger configuration for Clayer (and similarly use basic logging facilities for other logging libraries). All of them write the logs to `stderr` and pipes to a log file backed by the file system. All loggers will log 5000 messages on 50 threads and their performance is measured using `time`. All tests are performed 10 times and we measured the average. Here's the result we get.

|        | Clayer BasicLogger | Boost::logging | Google::Glog |
|--------|--------------------|----------------|--------------|
| real   | 1.083              | 0.72           | 1.223        |
| user   | 0.4                | 0.67           | 0.7          |
| system | 0.68               | 0.04           | 0.54         |

From the cross testing results, we can see that Clayer has the best user-space performance due to its best use of lastest standard libraries, compiler optimizations and light weight. However, its kernel space performance scores the least against other two logging libraries. We believed that this is because the other two libraries have optimization for File I/O operation under multithreading environment, and might potentially have other lock-free designs that circumvents the contention of locks. Nevertheless, by the overall wall clock performance, Clayer loses to Boost's logging library but beats Google's Glog logging library.


### Unit Tests

For one of the applications of our logging library, we wrote a tiny test suite library to demonstrate the power of custom Properties and logging formats, even when restricted to compile time operations. The test library aggregates test procedures, executes them, and then reports, in beautiful colour, the results of the tests and the fraction of tests that have passed so far. We subsequently use the test library to write an extensive test suite to exhaustively cover the code branches in our core logging library as well as most of the analyser library cases.

To demonstrate a sample usage, the following:
```cpp
test::make("Prints a message", []() {
  std::ostringstream x;
  logger::BasicLogger<std::ostringstream, logger::INFO> Logger(x);

  CLOG(Logger, ERROR) << "broke down";
  auto p = x.str().find("broke down");

  return (p != std::string::npos);
})();
```

might result in the output (but with rich formatting):

```
[1/1] PASS - "Prints a message"
```

Though labels for each of the individual tests are available in the source file, the following is a summary of our test coverage:
* Basic functionality verification
  * Correctly printing messages
  * Correctly hiding messages if threshold too high
  * Correctly filtering messages depending on relation to threshold
* Prop behaviour: outputting time, date, thread, hash, etc. correctly
* Robust formatting
  * Can print naked messages
  * Can handle when the number of wildcards doesn't match the number of properties
  * Correctly filters based off dynamic predicate
* Statistical analysis
  * Correct reading/writing of properties from a log file
  * Compatibility with different aggregate data structures
  * Correct statistical calculations (using sample dataset and answers)

The test suite itself also serves as a kind of meta-test to demonstrate the functionality of multiple testers, rich output, custom Props (e.g. printing out test number as a different part of the format) as well as serving as a non-trivial use case of our logging library.

### Application Use Case - Simple HTTP Server
To further illustrate how Clayer, our modern logging library, can be used in industrial-level projects, we decided that a good experiment would be to apply Clayer on an HTTP server. Modern-day HTTP servers shows great nessesity and need for a robost and powerful logging infrastructure. Real-life use cases proved that logging libraries are extremely useful to not only monitor server status, trace down network traffic, but also detect intrusion and illegal attacks. Therefore, having a user test case of running Clayer logging library on an HTTP server presents a great test over its robustness and functionalities.

We pulled a C++ implementation of a multithreaded HTTP server from [eidheim/Simple-Web-Server], and based on the skeleton code, added relevant lines to log that we deemed to be useful for:

1. **Monitoring server status**. Log when the server boots up and is shut down by a `SIGINT` signal.
2. **Report client HTTP requests**. Log every time when the http server receives a client request, (i.e. grouped by POST, GET,...), including the request source IP address and port number. Also log critical errors when the request is not well-formed, bad or illegal. This is useful for the server web admin to detect anomalies.
3. **Report server HTTP responses**. Log when the server successfully handles the HTTP server request or not.
4. **Report special admin actions**. Log every time `/info` is accessed by the admin.

This presents a good case of how our logging library can be used.

With the logger loaded on our `Simple-Web-Server`, we put it on a stress test and a simulation test. The behavior is expected, our logger performed stably with no crashes and any runtime errors.

We also ran our default analyser program `bin/analyser_test` on the raw log file generated by the server, and we were able to compute aggregated statistics, such as during the lifecyle of the web server how many `CRITICAL` logs (in our case, illegal access of directories and shutdown signals) were generated, what's the average of clients' port numbers, and so on.

We hereby demonstrated our Clayer logging library is stable, rubust, and functional to server real world application usage.

### Analyser Use Case

In a typical industrial application, there are billions of logs printed everyday for debugging and auditing purposes.
These are read only when something is off, for example if the application is not behaving well.
There is a need to retrieve information in a log file and make queries on this information, detect outliers and identify the cause of such issues.

The analyser is aimed at doing precisely such kinds of task and make the job of developers easy! It does the following tasks:
* Read all records, all properties from a log file
* Parse all the numbers in a message
* Calculate Statistics
* Make log records queryable by the user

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

```cpp
auto states = parser.get_states();
```

gives us the following five states, the states here are defined by the `CodeContext` and `RunContext`
properties of a log. By using appropriate `std::regex` and template agruments for read_file argument.

    (
    <(src/runner.cpp, deposit,  CRITICAL, 22,   0x7fff580a6c9c ), (2017-04-27, 22:44:13 ,0x1083550AA00    )>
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

```cpp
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

```cpp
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

## Conclusion
The Clayer logging library is designed using the latest C++ features can serve as a robust, powerful logging tool with a supplementary log analysis library. Through rigorous unit tests, performance tests, and stress tests, it demonstrates a lightweight performance footprint yet also boasts beautiful, utile logging formats. Combined with the analysis tools, a user of our library is well equipped to inspect and understand program behaviour.

[eidheim/Simple-Web-Server]: https://github.com/eidheim/Simple-Web-Server
[tutorial]: https://github.com/yogeshg/clayer/wiki/Tutorial
