## Transparent proxy in debian

#### [Launchpad](https://launchpad.net/~kunal15595/+archive/ubuntu/iitg-kunal15595/+packages)

### Features
* Transparent intercepting of TCP traffic at ports 80/443(all web traffic).
* No compromise with speed -- does not relay traffic via 3rd-party servers(outside campus).
* Secure -- packet redirection only at localhost.
* No proxy environment for your machine, and for any connected device(to your machine). 
* Memory usage under 1 MB -- nothing to store.


### Installation
* Add ppa and install the package
* `sudo -E add-apt-repository ppa:kunal15595/iitg-kunal15595`
* `sudo apt-get update`
* `sudo apt-get install iitg-tproxy`
* `iitg-tproxy --help`

### Usage
* Set config parameters -- `sudo iitg-tproxy --config`
* Start/stop -- `sudo iitg-tproxy start/stop`

### Note
* See that `/etc/resolv.conf` is empty, if apt is causing problems(initial delay) on terminal.
* Only for root accessible debian systems(Ubuntu/Mint).
* Support only for HTTP proxy.
* This work is extension of [repo](https://github.com/suhailsherif/IITG-Transparent-Proxy).
* Give a _**star**_ at the top of this page if this software helps you.
