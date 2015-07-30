Please keep the questions coming !

### What does "multiple TCP paths" mean? TCP does not deal with paths (routing/forwarding). Is it just a typo for "connections" or does the library really use multiple paths where available?

Facebook internally use SDN which hashes source host/port destination host/port to pick paths. By using multiple connections on independent ports we do get multiple path utilized and can thus get better reliability and throughput if some are less healthy than others.

### Why not UDP ?

http://udt.sourceforge.net/ is a solution using UDP but we decided that TCP with multiple flow was a better tradeoff for us (not to reinvent most of the window, congestion control, etc... of TCP)

### Why not bittorrent ?

bittorrent is optimized for sending to many and across peers. for fastest data transfer the time it takes to read the data is the bottleneck once the network is optimized, so hashing before sending would be more costly (for a 1:1 copy)
we are considering 1:many case for future development but there are tools (like bittorrent) which already excel at this

### I'm getting an error when running wdt
#### Trying to use directly an ipv4 address
You get an error like
```
E0729 17:08:27.555832 26484736 ClientSocket.cpp:49] Failed getaddrinfo 192.168.2.2 , 22363 : 8 : nodename nor servname provided, or not known
```
By default wdt prefers IPV6 and can't resolve an ipv4 address; use --ipv6=false (or --ipv4=true) to fix that. The difference is if you put --ipv6=false and you give a hostname it will try both ipv6 and ipv4 (if the host has both).

Fixed/changed the default in 2015 07 29 build so this shouldn't be a problem anymore

### How do I ask more questions ?

Create a new issue or email: ldemailly at fb dot com

Feel free to suggest your favorite collaboration tool - Would a facebook group work for people ?
