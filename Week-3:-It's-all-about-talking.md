Hi! :hamster:  
The third week starts at 06/08/15 and ends at 06/14/15.  This week I'm working mostly on sending reports from the analyser to the Cuckoo host. I'm also making a `dtrace` wrapper for tracing API calls (instead of [raw syscalls](https://github.com/rodionovd/cuckoo-osx-analyzer/blob/master/analyzer/darwin/lib/dtrace/dtruss.py#L20))

#### So, here's my plan

- [ ] *finally* make the analyzer and the host talk to each other *(I've tried last week, but it ended up writing data to `analysis.log` instead of sending it to Cuckoo for further processing)*.
- [X] implement a package for analysing Mach-O executables;   

 > I'm not sure, but it'd be great to have some kind of static analysis there as well. Probably I'll leave it for another week. 

- [X] implement a `dtrace` wrapper similar to [`dtruss.py`](https://github.com/rodionovd/cuckoo-osx-analyzer/blob/master/analyzer/darwin/lib/dtrace/dtruss.py) for tracing API calls (like `task_for_pid()` or `setuid()`);  


----

#### Results 

Well… following children processes with `dtrace` turned out to be *tricky*: there's no built-in way of doing this, so the whole process is like hacking some hacks together. Don't like it at all :( This stuff took me the whole week and I still have no proper solution for following children: my current workaround isn't really stable.

I mean, it's OK for a PoC, but I'm thinking now about code-injection — at least it can be tuned to be quite stable (`dtrace` lives in kernel, so there's no way to tune it for our needs: there're some delays in firing probes, and so on).

I'm in doubt right now. Gonna see what can be done with `dtrace`, but I fear I was wrong talking about `dtrace` as a reliable alternative to injecting our own library into targets. Sure it's easy to set up and running but it doesn't scale well: e.g. tracing children processes with `pid` provider is hell of hacks. 

