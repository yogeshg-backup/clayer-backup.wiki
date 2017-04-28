# Clayer Design Report
* Yogesh Garg (yg2482)
* Steven Shao (ys2833)
* Andy Xu (lx2180)

## Summary
Clayer is a modern logging library that is implemented with newly introduced features from C++14 and C++17 standards. Clayer comprises two major components - the logger and the analyser. The Clayer logger is designed to be fully featured and customizable, yet lightweight and easily incorporable into arbitrary C++ applications with minimal overhead, due to the bulk of the work pushed to compile-time through heavy use of templating features of the new C++ standards.

## Motivations
Expressive logging has been established time and time again as one of the three pillars of an effective software system, along with a real-time configuration file parser and an extensible event system. We’ve encountered it in this class during David’s talk and our industry experiences have echoed this sentiment. Yogesh’s past work in India also had a full featured logging library that supported different logging levels, optimized out debug lines for production mode and gave a multithreaded implementation of logging using lock-free shared memory.

Modern technology companies like Google devote significant resources to build and maintain a robust logging libraries and infrastructure to sort and sift through the terabytes of debugging and warning data generated every second while making the interface intuitive for developers. Standard libraries for higher level languages like Python have similar priorities. For this reason, we were inspired to develop a similarly powerful library in C++ using its new flexible language features rather than relying on the outdated, unsafe practices with C macros. Intuitively, for a user, most of the parameters for logging are known at compile time, so we wrote our library with the intention of exploiting this knowledge in order to maximize template meta-programming and minimize overhead.

When we set out to develop this library, our primary aim was to take advantage of language features and shortcuts in the most recent C++ standards so we could express logging calls and configure the logger succinctly. The state of the art C++ loggers so far are dynamic loggers with runtime-configurable formats, logging levels, and settings. To make a logging call, these loggers also rely on deep, nested macros to avoid convoluted logging function calls. We sought to explicitly avoid this, insisting that post-C++11 templates would be flexible enough to avoid text-level transformations. In a big sense, this project was an exploration in the limits of expressibility in C++17 and the places where the patterns we wanted avoid were necessary.

We want:
full flexibility of logging including levels, formats, logging to different streams
zero overhead if a particular level is not needed
neat and easy to remember the syntax.

## List of Features
### Clayer Logger
* Log to `std::clog`, with the option to log to any user defined `std::ofstream` backed by the file system, or a network stream.
* Logging severity levels and its threshold.
* Reading file name, function name, and line number.
* Support multiple logger instances.
* Log hash
* Compile time suppression of log output below the threshold.
* Customizable formatter.
* Filter
* 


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
