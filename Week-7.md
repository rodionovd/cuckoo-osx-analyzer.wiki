*Well, I'm really bad at writing weekly reports :( I'll try my best not to forget about them in the future.*  

***

So, here's the seventh week of my GSoC’15. My plans for this week are:

- [x] Move all "package detection" logic from the analyzer into `packages` module, so it can be reused elsewhere;  
- [x] Add an analysis package for `zip` files;  
- [x] Add an analysis package for OS X GUI apps (aka .app bundles);  
- [x] Adjust apicalls.d so the root script will wait for children to terminate before closing the session;  
- [x] Post real values for `is_success` and `category` fields of API calls to the server ([#16](https://github.com/rodionovd/cuckoo-osx-analyzer/issues/16));  
- [x] Think about API arguments names: where (and how) we're going to store them? ([#18](https://github.com/rodionovd/cuckoo-osx-analyzer/issues/18))    
- [x] Allow user to specify arguments to be passed for an analysis package ([#17](https://github.com/rodionovd/cuckoo-osx-analyzer/issues/17));    
- [ ] Fix [#19](https://github.com/rodionovd/cuckoo-osx-analyzer/issues/19): apicalls loads GUI applications really slow (it's like 30 seconds until a Dock icon starts bouncing);   
- [x] ~~Fix [#20](https://github.com/rodionovd/cuckoo-osx-analyzer/issues/20): stop some test from hanging;~~ **UPD:** I ended up with reverting my previous [dtrace hack to watch after children processes](https://github.com/rodionovd/cuckoo-osx-analyzer/commit/224f4705da51d7f2d54ba6648ed0d41ea41e7a19), so it no longer hangs :ok:   

I also have a few "maybe"s here:  

- [x] Cut apicalls.d into pieces [#21](https://github.com/rodionovd/cuckoo-osx-analyzer/issues/21);   
- [x] `bootstrap_host.sh` => make sure a host-only adapter (e.g. vboxnet0) is up and running [#22](https://github.com/rodionovd/cuckoo-osx-analyzer/issues/22);  