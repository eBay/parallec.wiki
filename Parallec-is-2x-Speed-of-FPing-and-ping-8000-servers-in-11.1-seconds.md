[**Watch Demo**](https://www.youtube.com/watch?v=9m1TFuO1Mys"Parallec Ping vs FPing demo - Click to Watch!"): Parallec is 2x Speed of FPing and ping 8000 servers in 11.1 seconds.

FPing is well regarded as one of the best parallel ping tool available. We installed version 3.12 (published 10/2015) and tuned it with the **fastest possible run mode** (1 second 1000 ping no retries; -i 1; -r 0) on pinging 1500/2000/8000 servers. 

Parallec is twice as fast and gets the same accurate result (53 out of 1500 unreachable) as best-effort tuned FPing on 1500 servers.  (2.2 vs 4.5 seconds)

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
