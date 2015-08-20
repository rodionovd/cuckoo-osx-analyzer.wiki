## Scenario #1: OS X host

 1. Download Cuckoo Sandbox and the OS X analyzer:

    ```bash
    $ git clone https://github.com/cuckoobox/cuckoo.git
    $ git clone https://github.com/rodionovd/cuckoo-osx-analyzer.git
    ```

 2. Symlink `cuckoo-osx-analyzer/analyzer/darwin` into `cuckoo/analyzer/darwin`:

    ```bash
    $ cd ./cuckoo/analyzer
    $ ln -s ./cuckoo-osx-analyzer/analyzer/darwin darwin
    ```

 3. Run `bootstrap_host.sh` (it will prompt for your password):
    > If you'd like, you can setup network forwarding [manually](https://github.com/rodionovd/cuckoo-osx-analyzer#on-the-host-side-os-x).

     ```bash
     $ bash ./cuckoo-osx-analyzer/scripts/bootstrap_host.sh
     ```

    > Also, if you don't have `vboxnet0` network host-only adapter up and running, use the following syntax to create it and assign to the VM:  
    > ``` $ bash ./cuckoo-osx-analyzer/scripts/bootstrap_host.sh -i OSX108 ```

 4. Download my OS X 10.8 virtual machine (for VirtualBox) [here](https://drive.google.com/file/d/0BxBVjisqLRIrSTRySWJJUUlRZm8/view). It's pre-configured to work as a Cuckoo guest. Use any 7z unarchiver (e.g. "The Unarchiver.app" on Mac) to extract the image from an archive.

 5. Add this virtual machine to VirtualBox and adjust Cuckoo's configuration. For example, your `conf/virtualbox.conf` shall contain at least the following items:

    ```ini
    [virtualbox]
    ...
    machines = OSX108
    ...
    [OSX108]
    label = OSX108
    platform = darwin
    ```

 6. Now you can start submitting OS X jobs to Cuckoo 😎:

    ```bash
    $ ./cuckoo/cuckoo.py &
    $ ./cuckoo/utils/submit.py --platform darwin ~/target
    ```

## Scenario #2: Linux host

To be done.