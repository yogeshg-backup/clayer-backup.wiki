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
In this tutorial, we shall introduce how to incorprorate our logging library into your program.



## Clayer Analyser Usage

## HTTP Server Example

## Conclusion
