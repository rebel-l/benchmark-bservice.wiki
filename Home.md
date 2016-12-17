# Welcome to the benchmark-bservice wiki!

On this page I'm describing what is tested with this benchmark and what are the results. If you are interested in the usage of this benchmark, please have a look at [How to Use the Benchmark](https://github.com/rebel-l/benchmark-bservice/wiki/Usage).
The tool I use for benchmark is [ApacheBench (ab)](https://httpd.apache.org/docs/2.4/programs/ab.html).

## The Reason

The reason why to do this benchmark was to figure out how the different languages perform. Of course with every of these languages you are able to implement microservice but which one is the best choice?
What I didn't want to do is which language looks or feels better. And I know to decide which programming language to take needs even more parameters then performance only. But that's not my intension of this benchmark.

## The Requirements to the Service

The requirements are very simple to a service, because I want to test the behaviour and response time of the different languages and not the intelligence of an implementation.
That means the service should be:

* RESTful (basic)
* Return a JSON
	* Content should be the sentence _Hello World!_ as default
	* Content should be the sentence _Hello [Name]!_ if a paramter _name_ is given 

Examples:
The request http://[ip]/ should return the following result:

	{
		"sentence":"Hello World!"
	}

The request http://[ip]/?name=Rebel-L should return the following result:

	{
		"sentence":"Hello Rebel-L!"
	}


## Benchmark Environment

As the service VM I used always the same basic setup:

* Ubuntu 14.04 LTS
* 384 MB Memory
* 1 Processor (depending on the hardware of host machine running VirtualBox, see list below)

The used host machine has the following hardware:

* 16 GB RAM
* Intel Core i7-6700HQ (4 x 2.60 GHz)
* 1 x SSD

The last time I did this benchmark I tested several different setups with PHP (Apache, Nginx, PHP server). As it turned 
out the last time that Nginx is not the fastest but hast the most stable response times I have decided to skip the other
setups. If you are interested in the results of different setups have a look at the old benchmark from [version 1.0.0][V1.0.0]. 
I removed also Python from the benchmark, because we have seen the last time that I'm not able to set it up in a
performant way. In the following table the different setups of VMs are listed:

|	Name			|	Installed Details									|
|-------------------|-------------------------------------------------------|
|	PHP-FPM/Nginx	|	PHP-FPM V7.0.14 running on Nginx V1.4.6				|
|	Golang			|	Golang V1.7.4 with built in Webserver				|
|	NodeJS			|	NodeJS V7.2.1 with built in Webserver				|


## Results

Before we get to the comparision between PHP, Golang and NodeJS let's have a look at the performance changes between the
runtime versions I have used the last time.

### PHP 5.6.28 vs. 7.0.14

PHP 7.0 is minimal faster than PHP 5.6 if you use only simple functionality. But what is important with version 7 is that
is more stable on higher concurrency. As PHP 5.6 drops down on 250 concurrent requests PHP 7 keeps the performance.

[[/results/v1.1.0/php-requests.png|PHP request comparision]]

### Golang 1.5.4 vs. 1.7.4

The differences in the performance of each version is so minimal that I would say there is no difference. But as the 
release notes say, there is just a minimal performance increase this result was somehow expected.

[[/results/v1.1.0/go-requests.png|Golang request comparision]]

### NodeJS 4.7.0 vs. 7.2.1

NodeJS promised with version 6 a performance increase by using Google V8 engine as base. Without using any complex code
you see an increase of 5% in average.

[[/results/v1.1.0/nodejs-requests.png|NodeJS request comparision]]

### PHP vs. Golang vs. NodeJS

Now it gets interesting. But as expected the overall winner is again Golang. It's three times faster than PHP 7. And even
NodeJS is twice as fast as PHP 7. As mentioned before the most important part is that PHP 7 get the requests stable by 
increasing the concurrency of requests.

**NOTE**: With PHP-FPM I've tuned around running 6 PHP-FPM child processes. By default PHP-FPM comes 2 child processes.

[[/results/v1.1.0/all-requests.png|PHP, Golang & NodeJS request comparision]]

Here the diffrence is much better to see.

[[/results/v1.1.0/all-requests-line.png|PHP, Golang & NodeJS request comparision]]

If you are interested in the numbers, you can have a look in the [OpenOffice document](https://github.com/rebel-l/benchmark-bservice/wiki/results/v1.1.0/benchmark.ods).


## Other Benchmarks

I have started to do some more benchmarks. Here is the list:

* [JSON Operations Benchmark](/rebel-l/benchmark-bservice/wiki/JSONBenchmark)


## Old Benchmarks

I keep the old benchmark I made with this repository public. Here is the list:

* [Version 1.0.0][V1.0.0]

[V1.0.0]: https://github.com/rebel-l/benchmark-bservice/wiki/BenchmarkV1.0.0