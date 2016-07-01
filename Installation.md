### Requirements

**Jcadmin** requires the following components:

* **Linux** operating system. The author has tested on Debian Linux (Jessie) running on AMD64, and Raspbian (Wheezy) running on Raspberry Pi model B.  It might be possible to run on Windows, but I have not tried.

* Walter S Heath's **[jcblock](http://jcblock.sourceforge.net)** program. 

* **[Node.js](https://nodejs.org/)** version 4.X or higher. Jcadmin was developed on v4.4.6. Some earlier versions might work.

### Installation

* Download the [jcblock source code](https://sourceforge.net/projects/jcblock/files/) and follow the instructions for building and setting up jcblock on your machine. Make a mental note of the directory where jcblock is running, especially where it stores its files `callerID.dat`, `whitelist.dat`, and `blacklist.dat`. You will need this directory later.

* Install Node.js for your Linux system.

* Clone this repo to a separate directory (for example, `/home/youraccount/jcadmin`).

* Change into the jcadmin directory you just created and run the script `./initialize`. This will use npm to download required Node.js packages for you.

* Create a `run` script to launch jcadmin for you, specifying the port number and jcblock directory on the command line. Here is what mine looks like:
````
#!/bin/bash
cd /home/don/jcadmin
node jcadmin.js 9292 /home/don/phone/jcblock >> jcadmin.log
````
- Be sure to change settings to make this script executable: 
`chmod +x run`.

* You can manually run the script by entering `./run`. Now test this by launching a browser and using the address `http://localhost:9292`.  Substitute whatever port number you put in the `run` script.

* If everything is working, you will now probably want to make your system start the jcadmin and jcblock programs automatically every time it boots up.  I do this using `cron`.  Here is the entry I added to the bottom of my `/etc/crontab` file.  (I have a similar `cron` entry to run `jcblock`.)
````
@reboot don /home/don/jcadmin/run
````
