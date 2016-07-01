### Requirements

* **Linux** operating system. The author has tested on Debian Linux (Jessie) running on AMD64, and Raspbian (Wheezy) running on Raspberry Pi model B.  It might be possible to run on Windows, but I have not tried.

* Walter S Heath's **jcblock** program. 

* **Node.js** version 4.X or higher.

### Installation

* Download the [jcblock source code](https://sourceforge.net/projects/jcblock/files/) and follow the instructions for building and setting up jcblock on your machine. Make a mental note of the directory where jcblock stores its files `callerID.dat`, `whitelist.dat`, and `blacklist.dat`. You will need this directory later because jcadmin has to know where to find these three files.  On my system, this directory is `/home/don/phone/jcblock`.

* Install Node.js for your Linux system. Jcadmin was developed on v4.4.6. Some earlier versions might work, but I strongly recommend using 4.4.6 or higher. **IMPORTANT**: For many Linux distributions, it turns out the official Node.js package is woefully obsolete!  Jcadmin **will not work** with these old versions. For best results on all systems, pick the latest "**LTS**" (**not** "Current") version of Node.js for your operating system.

* **Raspberry Pi** users should execute `uname -m` to see which processor your Pi uses. You will see something like `armv6l` or `armv7l`. Visit the official [Node.js download page](https://nodejs.org/en/download/) and pick the matching processor number under the ARM Binaries section.  For example, if `uname -m` printed `armv6l`, you should download the ARMv6 image. The downloaded file will be named something like `node-v4.4.7-linux-armv6l.tar.xz`. Make a mental note of the directory where you save the file, for example `/home/download`. Then open a terminal window and enter the following commands:

````
cd /home/download
tar -xvf node*.tar.xz
cd node*
sudo cp -R * /usr/local/
````

* **Other Linux** users can visit the [Node.js home page](https://nodejs.org) and it will often correctly guess which file you should download. Again, pick the **LTS** build (**not** the "Current" build). You want something well-tested and stable, not bleeding-edge!

* Clone the [jcadmin repo](https://github.com/cosinekitty/jcadmin) to a separate directory.  Do not try to put jcadmin and jcblock in the same directory! On my system, I keep jcadmin in `/home/don/github/jcadmin`.

* Change into the jcadmin directory you just cloned and run the script `./initialize`. This will use npm to download required Node.js packages for you.

* Create a script to launch jcblock for you. My script for running jcblock is `/home/don/bin/jcblock.sh`. It contains the following:

````
#!/bin/bash
# jcblock.sh - Runs Walter S. Heath's jcblock program to block junk calls.
cd /home/don/phone/jcblock
echo `date --rfc-3339=seconds` "**** Snoozing for 30 seconds..." >> jcblock.log
sleep 30
echo `date --rfc-3339=seconds` "**** Starting jcblock" >> jcblock.log
./jcblock >> jcblock.log
````

* Create another script to run jcadmin.  Mine is called `/home/don/bin/jcadmin.sh`.
You can customize the port number where jcadmin is hosted (I used 9292) and the directory where jcblock hosts its data files. Here is what my jcadmin.sh script looks like:
````
#!/bin/bash
# jcadmin.sh - Hosts junk call blocking web interface.
cd /home/don/github/jcadmin
node jcadmin.js 9292 /home/don/phone/jcblock >> jcadmin.log
````

* Be sure to make both scripts executable, for example:
````
chmod +x /home/don/bin/jcadmin.sh
chmod +x /home/don/bin/jcblock.sh
````

* Run the scripts to verify that they are working correctly. I recommend opening two terminal windows, one for each script. First run your jcblock script in the first terminal window, for example:
````
/home/don/bin/jcblock.sh
```` 

* In the second terminal window, run your jcadmin script. For example:
````
/home/don/bin/jcadmin.sh
````
While both scripts are running, launch a web browser and visit the address `http://server:9292`.  Substitute the name of your server and the port number you used in the `jcadmin.sh` script.

* If everything is working, you will now probably want to make your system automatically start the jcadmin and jcblock scripts every time it boots up.  I do this using `cron`.  Here are the entries I added to the bottom of my `/etc/crontab` file.  Change `don` to your own username and adjust the paths as needed for your own setup.
````
@reboot don /home/don/bin/jcblock.sh
@reboot don /home/don/bin/jcadmin.sh
````

* After setting up the `/etc/crontab` entries, you should probably reboot your machine to make sure they work. Repeat the test with browsing `http://server:9292` to confirm this.

* Setup is now complete! Leave a browser tab always open to jcadmin and enjoy blocking all those telephone pests.