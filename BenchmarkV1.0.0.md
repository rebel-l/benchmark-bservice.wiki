# Benchmark Results of Version 1.0.0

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


## Details of Tested Setups

As the service VM I used always the same basic setup:

* Ubuntu 14.04 LTS
* 384 MB Memory
* 1 Processor (depending on the hardware of host machine running VirtualBox, see list below)

The used host machines has the following hardware:

* Desktop
	* 32 GB RAM
	* Intel Core i7-6700K (4 x 4.00 GHz)
	* 2 x SSDs (RAID 0 / striping)
* Laptop
	* 8 GB RAM
	* Intel Core i7-3610QM (4 x 3.30 GHz)
	* 1 x SSD

In the following table the different setups of VMs are listed:

|	Name			|	Installed Details									|
|-------------------|-------------------------------------------------------|
|	PHP-FPM/Nginx	|	PHP-FPM V5.6.20 running on Nginx V1.4.6				|
|	PHP-FPM/Apache	|	PHP-FPM V5.6.20 running on Apache 2.4.20				|
|	PHP/Apache		|	PHP V5.6.20 running on Apache 2.4.20 with mod_php	|
| 	PHP only		|	PHP V5.6.20 with built in Webserver					|
|	Golang			|	Golang V1.5.3 with built in Webserver				|
|	NodeJS			|	NodeJS V4.4.3 with built in Webserver				|
|	Python/Apache	|	Python V3.4.3 running on Apache 2.4.20 as CGI		|


## Results

As expected the Desktop machine is faster than the Laptop. Let's have first a look on the PHP setups. 

We see the more concurrent requests you have the more the PHP setups go down. Interesting is that Apache with mod_php (yellow) is faster than Apache with PHP-FPM (orange).
But with PHP-FPM the performance is more stable espacially if you use Nginx as webserver. Of course the PHP Development Server is no choice of all. Even PHP itself says not to use it in production environment.

**NOTE**: With PHP-FPM I've tuned around running 6 PHP-FPM child processes. By default PHP-FPM comes 2 child processes.

The fastest of all is Golang. It is very stable if you have many concurrent requests, which shows that this language is optimized for parallelization. It is more than double faster than PHP. And deployment is easy, because you need nothing else than your compiled application.

Even NodeJS is much faster than PHP and can handle concurrent request better. But at last it is one third slower than Golang. But the advantage of NodeJS is when you need to render HTML output, because you can reuse the templates of your client frontend if it nessescary.

Python ... I can't believe it. In my setup it is so slow with just 10 concurrent request that you cannot see it in the graph. That's why I skipped the other benchmarks. Maybe it's because of the VirtualBox shared folders. Or it is even the worst setup. So I'm not a Python developer, maybe there is a better solution.
Feel free to fork the repository and commit a better Python setup.
  
The Desktop chart:
[[https://github.com/rebel-l/benchmark-bservice/wiki/results/v1.0.0/desktop.png|Desktop results]]

The Laptop chart:
[[https://github.com/rebel-l/benchmark-bservice/wiki/results/v1.0.0/laptop.png|Laptop results]]

If you are interested in the numbers, you can have a look in the [OpenOffice document](https://github.com/rebel-l/benchmark-bservice/wiki/results/v1.0.0/benchmark.ods).
