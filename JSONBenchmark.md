# JSON Operations Benchmark

With the common benchmark I just wanted to do a quick check how the different languages perform without having any logic. 
The winner here was clear: Golang. Designing a service means also that you define the data structure. There are several 
formats which you can choose. XML and JSON are the most common. If you build a web application the client side is always 
Javascript and therefor it is obvious to use JSON. But how does the different languages perform on encoding and decoding 
JSON.


# Benchmark and Its Data

My approach for this benchmark is to encode data to a JSON string and decode it back. In general these operations are quite fast,
that's why I decided to iterate over this two operations. In the code it looks like the following: 

```javascript
    ...
    
    start = new Date().getTime();
    for (let i = 0; i < this.iterations; i++) {
         myString = JSON.stringify(data);
         myJson = JSON.parse(myString);
    }
    stop = new Date().getTime();
    
    ...
```

For the data itself I decided to have a list of 10 books. To test with
different data types my books have strings, integer and float which I think are the most common. The data structure looks as the
following:

```json
    [
        {
    		"title": "Der Herr der Ringe",
    		"author": "J.R.R. Tolkien",
    		"price": 34.99,
    		"pages": 1245
    	},
    	
    	...
    ]
```

In every language I used the definition in its pendant. That means:

* PHP: array of standard objects
* NodeJS: array of objects
* Golang: array of structs

**Note**: Python I have left out because I'm not much skilled in Python and I'm not not planning building any application 
in Python at the moment.

If you are interested in the code, you'll find it at _/rebel-l/benchmark-bservice/tree/develop/src/[LANGUAGE]/json-encode_, e.g. 
[/rebel-l/benchmark-bservice/tree/develop/src/nodejs/json-encode](/rebel-l/benchmark-bservice/tree/develop/src/nodejs/json-encode). 
I've written a command line and a server version. These two versions make sense to test for PHP, because PHP has two different 
runtime environments for each.


# Benchmark Environment

As environment I used always a VM with the same basic setup:

* Ubuntu 16.04 LTS
* 384 MB Memory
* 1 Processor (depending on the hardware of host machine running VirtualBox, see list below)

The used host machine has the following hardware:

* 16 GB RAM
* Intel Core i7-6700HQ (4 x 2.60 GHz)
* 1 x SSD

The languages and versions I used are the following:

|	Name			|	Installed Details									|
|-------------------|-------------------------------------------------------|
|	PHP-FPM/Nginx	|	PHP-CLI/PHP-FPM V7.0.14 running on Nginx V1.10.1    |
|	Golang			|	Golang V1.7.4 with built in Webserver				|
|	NodeJS			|	NodeJS V7.2.1 with built in Webserver				|


# The Results

The results were very exciting and I've never expected them like this. Or as Mr. Spock would say: fascinating! Before I 
start telling you more about the results, be aware that one process would not do a thousand encodes and decodes in the real 
world. Realistic will be maybe one, two or three each, but never more than ten in most cases. And in NodeJS where JSON is 
natural it's questionable if these encoding and decodings are really necessary.

## CLI - Command Line Interface Results

Here is a big surprise on Golang as you can see in the graphs. Golang is always the slowest as NodeJS and PHP are quite similar.
For Golang there are maybe two reasons for this result:

1. the datatypes must be converted and ensured
2. for each encoding and decoding there is also a convertion from string to byte array or the other way round

[[/results/v1.1.0/json-encode/cli.png|PHP, Golang & NodeJS request comparision]]

## Web HTML Output

This is the same benchmark as for cli, but called from a browser. This benchmark I wanted to have for the PHP FPM setup,
just to check if there is a difference between PHP FPM and PHP CLI. For Golang and NodeJS the result is the same as in 
command line. I've expected that. But PHP is a bit slower than the command line version. But it's the same implementation.
**Important**: The http and network latency is not part of the test, so this is not responsible for the difference.

[[/results/v1.1.0/json-encode/web-html.png|PHP, Golang & NodeJS request comparision]]

## Web JSON Output

This benchmark is different than the two before. Here I used again Apache Benchmark tool to measure the requests per second.
As the operations for the measurement is part of the code, these operations are part in this benchmark. But I think this 
fact we can disregard. The number of iterations were fixed to 1000 for each request.

As you see for the 250 concurrent requests PHP explodes in performance. That circumstance is not explainable to me. I've
tested that several times, but everytime I get the same result. Maybe it has something to do with the warmed up PHP FPM processes
but I'm not sure.

Surprise is that Golang shows again its power, as it has proofed in the [simple service benchmark][wiki] I've done before.
It seems that Golang is very good in managing it's resources on many parallel requests.

But what about NodeJS? I didn't beleive these numbers, as NodeJS is weak compared to the results in the [simple service benchmark][wiki].
I've investigated that a bit deeper and made another benchmark with 2 cores (see next chapter). 

[[/results/v1.1.0/json-encode/web-json-single.png|PHP, Golang & NodeJS request comparision]]

## Web JSON Output (Multicore Processor)

The results of NodeJS are unsatisfied to me. That's why I tried to figure out what happens if I use 2 cores instead of one. 
Golang is just faster, not twice but nearly. As for PHP I didn't get that spike for 250 concurrent requests anymore. I'm 
not able to explain it, but this is the result I can believe more than the other.

For NodeJS I made the same results as for the single core. Than I checked the running processes with _htop_ during the benchmark.
I could'nt believe it, but NodeJS uses just one core. 

[[/results/v1.1.0/json-encode/nodejs-process.jpg|NodeJS uses one core by nature]]

I just verified that Golang and PHP FPM are using both cores. Searching in the web for this behaviour I found out that 
NodeJS is running in a single thread only. But there is a [solution](https://serversforhackers.com/using-nginx-as-a-load-balancer) 
from _@fideloper_ using NGINX as a loadbalancer between several NodeJS processes running on different ports. 

[[/results/v1.1.0/json-encode/nodejs-multi-process.jpg|Nginx loadbalancing between NodeJS processes]]

With that solution I was able to nearly double the performance.

[[/results/v1.1.0/json-encode/web-json-multi.png|PHP, Golang & NodeJS request comparision]]

# Summary

This time it's more difficult to have a clear winner. Every language has it's advantages and disadvantages. You just need
to know them and more important is how to avoid the disadvantages. I think Golang is again a good choice if you just build a
backend microservice. And my most important learning this time was that NodeJS is running in a single thread only and you
have to manage the multi processing by yourself. By the way with PHP it's the same, but you never encounter that as it is
common to work with Apache or Nginx in front which does this management automatically.

[wiki]: /rebel-l/benchmark-bservice/wiki/