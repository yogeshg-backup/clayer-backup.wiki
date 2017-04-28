# Clayer Design Report
* Yogesh Garg (yg2482)
* Steven Shao (ys2833)
* Andy Xu (lx2180)

## Summary
Clayer is a modern logging library that is implemented with newly introduced features from C++14 and C++17 standards. Clayer is comprised of two major components - the logger and the analyser. The Clayer logger is designed to be easily incorporable into any C++ applications that 

## Motivations
Expressive logging has been established time and time again as one of the three pillars of an effective software system, along with a real-time configuration file parser and an extensible event system. We’ve encountered it in this class during David’s talk and our industry experiences have echoed this sentiment. Yogesh’s past work in India also had a full featured logging library that supported different logging levels, optimized out debug lines for production mode and gave a multithreaded implementation of logging using lock-free shared memory.

Modern technology companies like Google devote significant resources to build and maintain a robust logging libraries and infrastructure to sort and sift through the terabytes of debugging and warning data generated every second while making the interface intuitive for developers. Standard libraries for higher level languages like Python have similar priorities. For this reason, we endeavor to develop a similarly powerful library in C++ using its new flexible features rather than relying on the outdated, unsafe practices with C macros. Most of the parameters for logging are known at compile time, so our aim is to use template meta-programming to minimize overhead.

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

## Library Design

## C++ Features

## Tests

### Stress Test

### Unit Test

### User Test - Simple HTTP Server

## Future Release 1.2
