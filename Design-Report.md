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
* **Analysation**. Support analysis on various `log_properties`, such as `FILE`, `FUNC` and `LEVEL`.
* **Parsing**. Parse raw logging records into `log_properties` using Clayer's default logging formats, defined in `logconfig.h`. Parse raw logging records generated from other logging libraries, given user-defined regular expressions.
* **Separation**. Separate the code context and run context from a log entry.
* **State Organisation**. Being able to collect and bundle log entries and indentify how many states are present among all logging entries.
* **Statistics**. Compute aggregate statistics over given log entries. (e.g. query how many DEBUG level logs are generated, how many logs are generated inside function `main`?)

## Library Design

## C++ Features


## Tests

### Stress Test

### Unit Test

### User Test - Simple HTTP Server

## Future Release 1.2
