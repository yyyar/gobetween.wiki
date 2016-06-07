
![](https://github.com/yyyar/gobetween/blob/master/logo.png?raw=true)

Long time all of us used and using common LB / proxies like nginx , haproxy , etc…
But in modern world balancing become more  and more flexible because of environment changes are made more often . Nodes behind balancer are spawning and disappears according to load and/or requirements. Auto scaling and containers become a silver bullet in modern it infrastructure architectures.
Let me introduce our small Load Balancer /proxy that , we hope, become a big deal for modern,small and rapidly rising projects that uses flexible dynamic environments.

It named gobetween.
Main goal of this project - make small, fast , easy configurable proxy.

In ip-telephony world SRV records are a main system to determine nearest and less loaded call router.

Same in microservice world , but unfortunately no one lb/router have no complete AUTOMATIC DISCOVERY implementation. Only tricks like this .
We trying to cover this  emptiness .

 So, let's start from the beginning .

In deployment documentation you have read brief installation manual.
So you already get a binary and finally you ready to start .