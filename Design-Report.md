# Clayer Design Report
* Yogesh Garg (yg2482)
* Steven Shao (ys2833)
* Andy Xu (lx2180)

## Summary
Clayer is a modern logging library that is implemented with newly introduced features from C++14 and C++17 standards. Clayer comprises two major components - the logger and the analyser. The Clayer logger is designed to be fully featured and customizable, yet lightweight and easily incorporable into arbitrary C++ applications with minimal overhead, due to the bulk of the work pushed to compile-time through heavy use of templating features of the new C++ standards.

## Motivations
Expressive logging has been established time and time again as one of the three pillars of an effective software system, along with a real-time configuration file parser and an extensible event system. We’ve encountered it in this class during David’s talk and our industry experiences have echoed this sentiment. Yogesh’s past work in India also had a full featured logging library that supported different logging levels, optimized out debug lines for production mode and gave a multithreaded implementation of logging using lock-free shared memory.

Modern technology companies like Google devote significant resources to build and maintain a robust logging libraries and infrastructure to sort and sift through the terabytes of debugging and warning data generated every second while making the interface intuitive for developers. Standard libraries for higher level languages like Python have similar priorities. For this reason, we were inspired to develop a similarly powerful library in C++ using its new flexible language features rather than relying on the outdated, unsafe practices with C macros. Intuitively, for a user, most of the parameters for logging are known at compile time, so we wrote our library with the intention of exploiting this knowledge in order to maximize template meta-programming and minimize overhead.

When we set out to develop this library, our primary aim was to take advantage of language features and shortcuts in the most recent C++ standards so we could express logging calls and configure the logger succinctly. The state of the art C++ loggers so far are dynamic loggers with runtime-configurable formats, logging levels, and settings. To make a logging call, these loggers also rely on deep, nested macros to avoid convoluted logging function calls. We sought to explicitly avoid this, insisting that post-C++11 templates would be flexible enough to avoid text-level transformations. In a big sense, this project was an exercise in providing an easy immediate syntactic interface for a singular operation with wide use cases, but also an exploration in the limits of expressibility in C++17 and the places where the patterns we wanted avoid were necessary.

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
* **Multithreading** and synchronization support

### Clayer Analyser
* **Generic Analysis**. Support analysis on various `log_properties`, such as `FILE`, `FUNC` and `LEVEL`.
* **Parsing**. Parse raw logging records into `log_properties` using Clayer's default logging formats, defined in `logconfig.h`. Parse raw logging records generated from other logging libraries, given user-defined regular expressions.
* **Separation**. Separate the code context and run context from a log entry.
* **State Organisation**. Being able to collect and bundle log entries and identify how many states are present among all logging entries.
* **Statistics**. Compute aggregate statistics over given log entries. (e.g. query how many DEBUG level logs are generated, how many logs are generated inside function `main`?)

### Test Suite

### HTTP Server

## Library Design

### Clayer Logger

### Clayer Analyser

## C++ Features

## Tests

We've tested our Clayer logging library with various tests suites including the performance/stress test, the unit test, the user case test on an HTTP server and the analyser test. Details on how to run the test can be found in the [tutorial] document.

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

From the `time` output, it seems that in userspace, the program took 1.320s to run and in the kernel space the OS took 1.160s to write the file to the disk. The `sys` time is upper bounded by the File I/O to the disk, so we cannot do to much to improve the performance over that, especially given the fact that the size of the output log file `output.log` was 32MB. However, we are very interested in the composition of the `user` time, i.e. how much over head does the application add to compute the logging format and handle synchronization.

#### FullLogger w/o Disk I/O - all logging options turned on and disabled write to disk

To breakdown the time our logging library takes in userspace, we ran `time bin/performance_test` again but disabled writing to disk. We'd done so by changing `std::ofstream("output.log");` to `std::ofstream`. We utilized the default constructor of `std::ofstream::ofstream()`, which creates an `ofstream` object that is not backed up by any files on the disk, essentially a dummy *file descriptor* in a sense. Here's the output from the `time` program:

```
$ time bin/performance_test

real    0m0.774s
user    0m0.480s
sys     0m0.290s
```

From the above output, we can see a significant speedup of 69%. We therefore verify our previous claim that disk I/O operation indeed does take a significant portion of the overall running time. What's remaining left is the overhead of our Clayer library. Let's try to further break down the running time by disabling more parts of our logging library.

#### BasicLogger w/o Disk I/O - most logging options turned off and disabled write to disk

In this round, instead of using the default `FullLogger` instance, we change to `BasicLogger`, which disabled most logging options but logging the log message body. So this cuts the overhead imposed by ordering the logging properties and formatting them according to the user-specified token. We ran `performance_test` again and here's the output we got:

```
$ time bin/performance_test

real    0m0.164s
user    0m0.220s
sys     0m0.140s
```
The user time reduced by half almost due to the elimination of most logging options. This is the core overhead of our logging library that we might need to consider optimized upon in the next version 1.2.

#### BasicLogger w/o Disk I/O - most logging options turned off, disabled write to disk and synchronization mechanisms:

Our final performance measurement lies on the overhead of synchronization mechanisms, i.e. lock creations and contentions among threads that try to call our logger at the same time. We can't really optimize our locking mechanism because this is implemented in the standard library and really already maintain the critical section (the section that writes a log entry to the disk). However, doing this experiment can still help us identify the breakdown of the runnign time. Here's the result:

```
$ time bin/performance_test

real    0m0.119s
user    0m0.300s
sys     0m0.000s
```
As the sys time goes to 0s, we can confirm that the library and the program run in user space now only (so no disk I/O, no use of locks backed by the kernel). As we can see that the user time reduced to 0.3s, we can deduce that the rest of our logging library only takes approximately 20% of the running time.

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

The test suite itself also serves as a kind of meta-test to demonstrate the functionality of multiple testers and colour output, as well as serving as a non-trivial use case of our logging library.

### User Test - Simple HTTP Server
To further illustrate how Clayer, our modern logging library, is used in industrial-level projects, we decided that it is a good measurement to apply Clayer on an HTTP server. Modern days HTTP servers shows great nessesity and need for a robost and powerful logging infrastructure. Real-life use cases proved that logging libraries are extremely useful to not only monitor server status, trace down network traffic, but also detect intrusion and illegal attacks. Therefore, having a user test case of running Clayer logging library on an HTTP server presents a great test over its robustness and functionalities.

We pulled a C++ implementation of HTTP server from [eidheim/Simple-Web-Server], and based on the skeleton code, add relevant codes to log that we deemed to be useful for:

1. **Monitoring server status**. Log when the server boots up and is shut down by a `SIGINT` signal.
2. **Report client HTTP requests**. Log every time when the http server receives a client request, (i.e. grouped by POST, GET,...), including the request source IP address and port number. Also log critical errors when the request is not well-formed, bad or illegal. This is useful for the server web admin to detect anomalies.
3. **Report server HTTP responses**. Log when the server successfully handles the HTTP server request or not.
4. **Report special admin actions**. Log every time `/info` is accessed by the admin.

With the logger loaded on our `Simple-Web-Server`, we are ready to put it on a stress test and a simulation test.


## Future Release 1.2

[eidheim/Simple-Web-Server]: https://github.com/eidheim/Simple-Web-Server
