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
|	PhpNginxService		|	PHP-FPM/Nginx	|
|	PhpApacheService	|	PHP/Apache		|
|	PhpApacheFPMService	|	PHP-FPM/Apache	|
|	GoService			|	Golang			|
|	NodeJsService		|	NodeJS			|
|	PythonApacheService	|	Python/Apache	|


## How to Execute the Benchmark / Benchmark Executor VM

To execute the benchmarks you need the _BenchmarkExecutor_ machine running.

	vagrant up BenchmarkExecutor

Now connect via ssh with this machine. The command to execute the benchmark looks like the following:

	ab -l -n [number of requests] -c [number of concurrent requests] http://[ip]/
	
E.g. the command for the PhpService can be:

	ab -l -n 1000 -c 10 http://192.168.34.3/


## Usage of Special VMs

Some setups are not in my chef repository. These machines need some post install or starting scripts for serving the REST service. How to use them is described for every machine below.


### PhpApacheService VM

Connect via ssh to the machine and switch the directory to:

	 cd /vagrant/src/php/

Execute the install script for Apache etc.

	sudo ./apache-setup.sh
	
Now it is ready.


### PhpApacheFPMService VM

Connect via ssh to the machine and switch the directory to:

	 cd /vagrant/src/php/

Execute the install script for Apache etc.

	sudo ./apache-fpm-setup.sh
	
Now it is ready.


### PHP Only VM

There is no machine configured for PHP only in my _Vagrantfile_. For this benchmark I reuse the _PhpApacheService_ machine and stop Apache.

	sudo service apache2 stop
	
Then switch to the directory of the php script.

	cd /vagrant/src/php/
	
Now start the PHP development server.

	sudo php -S 192.168.34.5:80
	
Now it is ready.


### Go Service VM

If you are running this machine the first time, you need to compile the application. First switch to directory where the code is.

	cd /vagrant/src/gs/
	
Then build the application.

	go build main.go
	
And now start it.

	./main
	
Now it is ready.	
**NOTE**: The application is running on port 8080, so you have to run the benchmark with:
	
	ab -l -n 1000 -c 10 http://192.168.34.4:8080/
	

### NodeJS Service VM

The NodeJS application must just be started. So first switch to the directory.

	cd /vagrant/src/nodejs/
	
Then start the application.

	node main.js
	
Now it is ready.	
**NOTE**: The application is running on port 8080, so you have to run the benchmark with:
	
	ab -l -n 1000 -c 10 http://192.168.34.7:8080/


### PythonApacheService

Connect via ssh to the machine and switch the directory to:

	 cd /vagrant/src/python/

Execute the install script for Apache etc.

	sudo ./apache-setup.sh
	
Now it is ready.
