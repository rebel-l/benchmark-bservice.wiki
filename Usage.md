# How to Use the Benchmark

In the following chapters is described how to use the virtual machines set up in this repository. Some machines have some special handling before you can use them.

## Requirements

To do a bnechmark on your own using this repository you need the following:

* [VirtualBox](https://www.virtualbox.org/)
* [Vagrant](https://www.vagrantup.com/)
* An Ubuntu box for vagrant e.g. [MyBox](https://www.dropbox.com/s/gzbxpgjih67uu2t/ubuntu1404lts5018.box?dl=0)
* [Composer](https://getcomposer.org/)


## Setup Benchmark

First of all you have to clone the repository.

	git clone https://github.com/rebel-l/benchmark-bservice.git
	
Afterwards you need to run composer.

	composer insall
	
If you haven't added the Ubuntu box to vagrant, you have to do so. You can use your own box, but remember to change the name of the box in the _Vagrantfile_ it it differs. If you are using my box, the command looks likes the following:

	 vagrant box add --name Ubuntu14.04LTS5018 ubuntu1404lts5018.box
	 
Now you can start the machines with vagrant. A complete list of machine name you find in the next chapter. Here is an example:

	vagrant up BenchmarkExecutor

## List of Virtual Machines

|	Name				|	Setup			|
|-----------------------|-------------------|
|	PhpService			|	PHP-FPM/Nginx	|
|	PhpApacheService	|	PHP/Apache		|
|	PhpApacheFPMService	|	PHP-FPM/Apache	|
|	GoService			|	Golang			|
|	NodeJsService		|	NodeJS			|
|	PythonApacheService	|	Python/Apache	|


## How to Execute the Benchmark / Benchmark Executor VM

To execute the benchmarks you need the _BenchmarkExecutor_ machine running.

	vagrant up BenchmarkExecutor

Now connect via ssh with this machine. The command to execute the benchmark looks like the following:

	ab -n [number of requests] -c [number of concurrent requests] http://[ip]/
	
E.g. the command for the PhpService can be:

	ab -n 1000 -c 10 http://192.168.34.3/


## Usage of Special VMs

### PHP Only VM

### Go Service VM

### NodeJS Service VM
