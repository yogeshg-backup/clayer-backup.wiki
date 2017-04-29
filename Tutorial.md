# Clayer Tutorial

## Introduction
Clayer is a modern logging library that is implemented with newly introduced features from C++14 and C++17 standards.

In this tutorial we will present a step by step instruction on how to set up the environment to include our Clayer logging library into your C++ program.

This tutorial is designed for users running on most of the popular Linux distributions. It is tested on `Arch Linux 4.9.24-lts`, but also should support `Ubuntu 16.04 LTS` and later.

## Environment Setup

Let's set up the running environment before we talk about how to use our library.

### Step 1: Compile and install GCC 6

GCC-6 that is shipped by package managers of most Linux distributions should have the latest support for C++14 and its concepts branch.

Test your gcc version with the following command and confirm that you are running a 6.x.x version, perferably 6.3.0:

```
$ g++ --version
g++ (GCC) 6.3.1 20170306
```


### Step 2: Obtain our library
To obtain our library, run

```
git clone https://github.com/yogeshg/clayer.git
```

### Step 3: Compile our library

```
cd clayer/
make all
```

### Step 4: Test our library
Now we should test our clayer library by running a little test program called `atm`
Inside `clayer/` directory, run

```
bin/atm
```

You should see logging messages printed out on `stderr`.

## Clayer Logger Usage
In this tutorial, we shall introduce how to incorprorate the Clayer core logger into your program.into the program that you are trying to log.

### Header Files
Include the following header files in your program, they are inside `clayer/include/` directory:

```cpp
#include "logconfig.h"
#include "logger.h"
```

You can either copy our header files or use `-I` flag when you compile, as explained below.

Remember that you either have to compile your program using gcc-6 with the following flags turned on:

```g++ -I<path-to/clayer/include> --std=c++1z -fconcepts -lpthread <...>```

### Using the Logger
The usage of Clayer debugger is simple, it should follow `LOG<SEVERITY> << "MESSAGE";`, a sample usage is shown as follows:

```cpp
LOG(DEBUG) << "Start program, begin logging";
```

### Configure the Logger

You can configure the default Clayer logger via modifying the header file `clayer/include/logconfig.h`. Here are the things that you can configure.

#### Logging Severity

It's common for loggers to have severity level set for each log. Clayer has this built-in as well.

```cpp
enum Severity {
  NOTSET = 0,
  DEBUG = 10,
  INFO = 20,
  WARNING = 30,
  ERROR = 40,
  CRITICAL = 50
};
```

You can configure `enum Severity` to map to different numerial logging severities. However, don't forget to also change how they are printed, by updating the definition of `prop_level`:

```cpp
void prop_level(Stream &o, const Line &l) {
  switch (l.info.level) {
    case 0: o << "NOTSET"; break;
    case 10: o << "DEBUG"; break;
    case 20: o << "INFO"; break;
    case 30: o << "WARNING"; break;
    case 40: o << "ERROR"; break;
    case 50: o << "CRITICAL"; break;
    default: o << l.info.level;
  }
}
```

#### Output Destination

You can also configure where the logging messages are output from `logconfig.h`. The skeleton code prints the logging messages to `std::clog`, which is just `std::cerr`.

```cpp
logger::FullLogger<std::ostream> LOG(std::clog);
```

If you want the Clayer logger to log to a file named `clayer.log`, modify the above line to be:

```cpp
std::ofstream logfile("clayer.log");
logger.FullLogger<std::ofstream> LOG(logfile);
```

#### Skin Logger

We also provide a barebone implementation of the logger that doesn't log any properties other than the user specified logging messages. Simply change `FullLogger` to `BasicLogger`:

```cpp
logger.BasicLogger<std::ofstream> LOG(logfile);
```

#### Output Format

You can configure the logger output format with a customizable formatter:

```cpp
constexpr const char full_fmt[] = "\033[1;31m[% %]\033[0m %[Thread %:%(%:%)]: [%] [%]";
template <typename Stream>
using FullLogger =
  Logger<0, Stream, full_fmt, prop_date, prop_time, prop_level, prop_thread, prop_file,
  prop_func, prop_line, prop_msg, prop_hash>;
```

In `full_fmt` each `%` is a specifier that will get replaced by a log property, such as the log line number, or the logging level, and so on. The order is determined by how the logger is instantiated. In the above code listing, the logger is instantiated with the following template arguments:

1. `0`: output logs with severity level above 0
2. `Stream`: this means we want to output to a Stream type. DO NOT MODIFY this field.
3. `full_fmt`: the format specifier
4. `prop_*`: different logging properties that will take place in the specifier.

Notice that the `BasicLogger` is defined as follows:

```cpp
constexpr const char basic_fmt[] = "%";
template <typename Stream>
using BasicLogger = Logger<INFO, Stream, basic_fmt, prop_msg>;
}
```

### Using Multiple Loggers
Sometimes you might want to have multiple logger instances. We can loosen the singleton constraint and instantiate multiple of them:

```cpp
std::ostringstream x, y;
logger::BasicLogger<std::ostringstream> Logger(x);
logger::BasicLogger<std::ostringstream> Logger2(y);
CLOG(Logger, ERROR) << "broke down";
CLOG(Logger2, ERROR) << "resume up";
```

## Clayer Analyser Usage

Below is a step-by-step guide on how to use the analyser. We have a sample analyser program that you can use as a reference, and we shall explain how to use the Clayer analyser based on the sample analyser program.

### Header files

You need to include the following header files in your analyser program:

```cpp
#include "property.h"
#include "analyser.h"
#include "logconfig.h"
#include <regex>
```
### Parse the Raw Log File

You need to supply our Clayer parser a regular expression with paranthesized grouping information of relevant fields you want to extract. The sample analyser supplies the `std::regex` that precisely fits our output format of Clayer logger.

```cpp
  analyser::Parser parser{};
  std::regex log_format(".*\\[(.*) (.*)\\].* (.*)\\[Thread (.*):(.*)\\((.*):(.*)\\)\\]: \\[(.*)\\] \\[(.*)\\]");

  auto recs = parser.read_file<clayer::DATE, clayer::TIME, clayer::LEVEL,
                clayer::THREAD, clayer::FILE, clayer::FUNC, clayer::LINE,
                clayer::MESG, clayer::HASH> (filename, log_format);
```

`parser.read_file` is templatized by fields that you want to extract, and is given the filename of the raw logger file and the regex.

### Print all logger states

The definition of logger states is defined in the design report.

To print all of them inside a raw logger file, include the following line.

```cpp
  std::cout << "all states : \n";
  auto states = parser.get_states();
  util::to_string(std::cout, states.begin(), states.end(), "\n") << std::endl;
```

### Group Statistics Analysis

If you want to group by function name and print relevant statistics analysis on it, include the following line:

```cpp
  std::cout << "stats by filename : \n";
  auto file_stats = analyser::DomainStat<log_properties::FILE>(recs, 1.0, 3, 0.1);
  std::cout << file_stats << std::endl;
```

## HOW-TO Test
In the design documents, we have set up various tests to measure how well our Clayer library performs. Here in the tutorial we provide a guide to run these tests.

### Performance Test
To run performance test, first `make` the project in the top level directory `clayer`. And then simply run,

```
bin/performance_test
```

If you do not want the logging message to pollute your terminal, run this command instead

```
bin/performance_test 2> performance_test.log
```

In order to measure the performance of our logger, use `time` command line tool.

```
time bin/performance_test 2> performance_test.log
```

### Cross Performance Test

To test how Clayer competes against Boost's logging library and Google's Glog library, we set up two performance test scripts inside `test/comparisons` directory. Make sure you have both libraries installed. On Ubuntu, do so by issuing,

```
sudo apt install boost google-glog
```

Now inside `test/comparisons` directory, `make`.

To measure the performance of Boost logging library, try

```
time ./boost > boost.log
```

And to measure the performance of Glog library, try

```
time GLOG_logtostderr=1 ./glog 2> glog.log
```

Read off the statistics and compare it with Clayer!

### Unit Test
Run `make` inside `clayer/` and simply run

```
bin/tests
```

### Simple HTTP Server
Simple HTTP Server relies on the Boost library. Please make sure `BOOST_ROOT` is configured appropriately in your environment variable. Otherwise, please refer to [Boost Installation Guide] here for directions on installing the Bosst library.

Once Boost is ready, go into our repo `clayer`, run

```
cd /test/server/ ; mkdir build ; cd build
```

This will set up a directory to build a simple HTTP server. Run `cmake ..` and then `make` inside `build/` directory. This will build an executable named `http_examples`. Boot the server by issuing,

```
./http_examples
```

The server by default runs on port `8080`. So you can open your favorite browser and visit `http://127.0.0.1/info`

Now, to stress test the server and Clayer logging library loaded on this server, go into this directory,

```
cd /test/server; ./stress_test.sh 1000 10 127.0.0.1:8080
```

This would open up 10 simultaneous connections to our http server running locally and issue 10 connection requests. You should be able to see from the server session, logs are generated by the Clayer library loaded on the server.

We also provide another random traffic test inside the same folder, the usage is simple. Have the server up and run,

```
./logtest.sh 127.0.0.1:8080
```


[Boost Installation Guide]: http://www.boost.org/doc/libs/1_61_0/more/getting_started/unix-variants.html
