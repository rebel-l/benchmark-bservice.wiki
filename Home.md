# Welcome to the benchmark-bservice wiki!

On this page I'm describing what is tested with this benchmark and what are the results. If you are interested in the usage of this benchmark, please have a look at [How to Use the Benchmark](https://github.com/rebel-l/benchmark-bservice/wiki/Usage).
The tool I use for benchmark is [ApacheBench (ab)](https://httpd.apache.org/docs/2.4/programs/ab.html).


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
|	Python/Apache	|	Python Vx.x.x running on Apache 2.4.20 as CGI		|


## Results
