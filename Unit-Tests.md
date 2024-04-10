# Introduction

The unit tests for CA_Embedded are performed using GoogleTest suite. The tests are written in CPP, compiled using cmake, and run using a python script. As far as possible, the tests are written in a black box fashion. In certain cases, some elements of the source code are accessed to simplify the tests, when true black-box testing would be too cumbersome.

The user guide for google test can be found [here](https://google.github.io/googletest/).

# Pre-requisites

* cmake 3.25 or greater
* python 3 or greater

The GoogleTest libraries are automatically downloaded by cmake

# Running Tests

The tests can be run by entering the `unit_testing` sub-folder and running `./unitTests.py>`.

A variety of options exist:

    usage: unitTests.py [-h] [-D DIR] [-R REGEX] [-v]
    
    Run unit tests
    
    options:
      -h, --help            show this help message and exit
      -D DIR, --dir DIR     Run the CMakeLists.txt in the specified directory
      -R REGEX, --regex REGEX
                            Only run the unit tests matching this regex
      -v, --verbose         Maximum output (e.g. outputs reason for failure, in case of failure)


<figure>
  <img src="https://github.com/copenhagenatomics/CA_Embedded/assets/141138893/80473321-295d-46c7-b5dd-72cdfe12f298">
  <figcaption>Successful Test Run</figcaption>
</figure>

If no arguments are given then all of the unit test files are compiled and run. 

# Writing Tests

At the time of writing this page, there is no procedure for writing unit tests, but there are some general suggestions:

1. Try to create fakes at the HAL level. This maximises coverage for code written at CA.
2. Include the ".c" file of the UUT, and include it last. This has two benefits:
    1. The internals of the module are available to perform grey/white box testing, where appropriate
    2. It is possible to add "fake" headers in front of the UUT include, which prevents "real" headers from being included. This allows unit testing code to be included in the source module replacing real code (where appropriate) without modifying the source code at all. An example is the fake HAL header file. By using the same header guards as the real HAL, the fake HAL prevents it from being included, and therefore allows fake HAL functions that can be manipulated for testing.

