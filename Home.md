# Welcome to the benchmark-bservice wiki!

On this page I'm describing what is tested with this benchmark and what are the results. If you are interested in the usage of this benchmark, please have a look at [How to Use the Benchmark](https://github.com/rebel-l/benchmark-bservice/wiki/Usage).


## The Requirements to the Service

The requirements are very simple to a service, because I want to test the behaviour and response time of the different languages and not the intelligence of an implementation.
That means the service should be:

* RESTful (basic)
* Return a JSON
** Content should be the sentence ''Hello World!''as default
** Content should be the sentence ''Hello [Name]!'' if a paramter ''name'' is given 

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

## Results
