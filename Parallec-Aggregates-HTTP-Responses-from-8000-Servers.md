**Watch Demo**: **8,000** web server HTTP response aggregation [to memory in **12** seconds](https://youtu.be/Ecnpa0afO6Y) / [to ElasticSearch in **16** seconds](https://youtu.be/HetfWOHIPNI) in a single VM.

##### [Aggregate to memory in 12 seconds](https://youtu.be/Ecnpa0afO6Y)
<a title="Click to Watch HD version in Youtube" href="https://youtu.be/Ecnpa0afO6Y"><img alt="parallec HTTP Response Aggregation from 8000 servers in 12 seconds to memory" src="http://www.parallec.io/demos/http-8000-mem-v1.gif" /></a>

##### [Aggregate to Elastic Search in 15.6 seconds](https://youtu.be/HetfWOHIPNI)
<a title="Click to Watch HD version in Youtube" href="https://youtu.be/HetfWOHIPNI"><img alt="parallec HTTP Response Aggregation from 8000 servers in 15.6 seconds to Elastic Search" src="http://www.parallec.io/demos/http-8000-es-v1.gif" /></a>


#### Test Environment

The Parallec spark server is running on a 4 core CPU VM with 24GB RAM. 

For the 8000 servers 12/16 seconds demo, these are uniform HTTPS GET call request ; request very small string /XX; responses typically are less than 1KB


Note that the speed varies based on network speed, API response time, the slowest servers, timeout, and concurrency settings.