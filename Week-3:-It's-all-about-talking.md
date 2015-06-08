Hi! :hamster:  
The third week starts at 06/08/15 and ends at 06/14/15.  This week I'm working mostly on sending reports from the analyser to the Cuckoo host. I'm also making a `dtrace` wrapper for tracing API calls (instead of [raw syscalls](https://github.com/rodionovd/cuckoo-osx-analyzer/blob/master/analyzer/darwin/lib/dtrace/dtruss.py#L20))

#### So, here's my plan

- [ ] *finally* make the analyzer and the host talk to each other *(I've tried last week, but it ended up writing data to `analysis.log` instead of sending it to Cuckoo for further processing)*.
- [ ] implement a package for analysing Mach-O executables;   

 > I'm not sure, but it'd be great to have some kind of static analysis there as well. Probably I'll leave it for another week. 

- [ ] implement a `dtrace` wrapper similar to [`dtruss.py`](https://github.com/rodionovd/cuckoo-osx-analyzer/blob/master/analyzer/darwin/lib/dtrace/dtruss.py) for tracing API calls (like `task_for_pid()` or `setuid()`);  


----

#### Results 

To be seen.