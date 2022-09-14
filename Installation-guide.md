The installation guide is available as a [README.md file](https://github.com/silkc/silkc-platform/blob/master/README.md) in the project's root folder.

Although the README file mentions software requirements, it doesn't (intentionally) mention hardware requirements, because those will vary highly between setups, based on the number of users and the amount of data the system has to support.

## Web Application

On the web application part, the hardware requirements will vary based on the number of users. Mostly the "simultaneously online" users, as this represents the highest hardware requirement.

### Base (testing) system

A simple test setup can be composed of a virtual machine with the following resources for the whole system (web server + database):
* 1vCPU
* 4GB RAM
* 10GB disk space
* 10mbps connectivity

### Production system

For a system in production with around 100 simultaneous users, a virtual machine with the following resources for the whole system (web server + database) should be enough:
* 8vCPU
* 16GB RAM
* 20GB disk space
* 100mbps connectivity

This is without specific optimizations.

## Machine Learning

The Machine Learning algorithm is currently planned to train the model every day (at night). This is the most resource-hungry process, but due to our lack of considerable data at this time, it is complex to estimate the hardware requirements for this task.

GPUs are recommended, but not necessary at our current scale (only a few hundred data points).

It is necessary to have a minimum, though, to run the memory-hungry process and we recommend:
* 1vCPU
* 16GB RAM
* 20GB disk space
* 10mbps connectivity

With time, the most important hardware element to increase will be processing power (moving from CPUs to GPUs and increasing the quantity or computing power of those).