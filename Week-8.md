Whee, we're halfway down the summer! It was a time (one and a half months!) with lots of exiting research, thousands lines of code and really tricky bugs. Let's summarise what's already done at this point:  

 * [A pair of handy bash scripts](https://github.com/rodionovd/cuckoo-osx-analyzer/tree/master/scripts) to help you with setting up your guest and host machines. They take care of many boring stuff like networking on both sides, enabling passwordless `sudo` and downloading the Cuckoo agent on guest, Virtual Box configuration on the host and so on with even [more](https://github.com/rodionovd/cuckoo-osx-analyzer/issues/12) [to come](https://github.com/rodionovd/cuckoo-osx-analyzer/issues/14).  

 * An analyzer that's able to receive a target, figure out how to analyze it (i.e. choose the right package -- see below) and (most importantly) run the analysis and *send results back to the host*, yay! I'm using the same reports format as the original windows analyzer, so there's no need to adjust anything on a Cuckoo host side *(it may be changed in the future, of cause, so stay tuned)*.  

 * There're *four* analysis packages: for bash shell scripts, for Mach-O executables, for Cocoa applications (.app) and for zip archives. The latter is the most interesting one: as an archive gets unpacked, there's additional super-sohisticated logic involved in order to figure out how to analyse this specific contents (e.g., you may have a bash script inside an archive -- in this case `bash` package will be used).

 * As stated above, these analysis packages send their results in the default format, so everything (including API arguments names, timestamps and categories) [is included in a report](http://i.imgur.com/1XH7L2j.png) 

 * Everything is built on top of `dtrace`: I've created a few dtrace scripts and wrappers for watching syscalls, network connections and API calls our target makes.  

 * Tests? I got you covered: take a look at [Travis-CI builds](https://travis-ci.org/rodionovd/cuckoo-osx-analyzer) or just [./tests](https://github.com/rodionovd/cuckoo-osx-analyzer/tree/master/tests) directory. 


-----  

So far so good, my plans for the current week are:  

- [ ] Work around issue [#19](https://github.com/rodionovd/cuckoo-osx-analyzer/issues/19): apicalls loads GUI applications really slow (it's like 30 seconds until a Dock icon starts bouncing);   
- [x] Fix bug [#24](https://github.com/rodionovd/cuckoo-osx-analyzer/issues/24): OverflowError: MongoDB can only handle up to 8-byte ints