[**Watch Demo**](https://www.youtube.com/watch?v=9m1TFuO1Mys"Parallec Ping vs FPing demo - Click to Watch!"): Parallec is **2x Speed** of [FPing](http://fping.org) and ping 8000 servers within 11.1 seconds.

<a title="Click to Watch HD version in Youtube" href="https://www.youtube.com/watch?v=9m1TFuO1Mys"><img alt="parallec pings 8000 servers in 11.1 seconds" src="http://www.parallec.io/demos/parallec-vs-fping-v1.gif" /></a>

Parallec is **2x speed** of best-effort tuned [FPing](http://fping.org) and gets the same accurate result (53 out of 1500 unreachable) on 1500 servers.  (2.2 vs 4.5 seconds)

FPing is a well-noted parallel ping tool. Tuning parameter: minimum interval 1 second 1000 ping; no retries; -i 1; -r 0; v3.12 published 10/2015). Both FPing and Parallec use the same 0.5 sec timeout with no retry.

Parallec pings 8000 servers in 11.1 seconds. (Our version of fping does not allow us to obtain reliable results when more than 2000 hosts)

As usual, don't rely on these numbers and perform your own benchmarks. Below is the fping command to check time.

Test environment:

Parallec: We use the Parallec [Sample Spark Server](https://github.com/eBay/parallec-samples) 

Fping:
```bash

fping -v;
num=$(cat 1500servers | wc -l) ;
start=$(date +%s%N) ; 
fping -i 1 -r 0 -f 1500servers > 1500servers.log ; 
duration=$((($(date +%s%N) - $start)/1000000)) ; 
unreach=$(cat 1500servers.log | grep unreach | wc -l);
echo "FPING found $unreach unreachable after taking $duration MilliSeconds to ping $num target servers.";


```
