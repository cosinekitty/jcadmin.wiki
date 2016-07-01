### Requirements

* **Linux** operating system. The author has tested on Debian Linux (Jessie) running on AMD64, and Raspbian (Wheezy) running on Raspberry Pi model B.  It might be possible to run on Windows, but I have not tried.

* Walter S Heath's **[jcblock](http://jcblock.sourceforge.net)** program. 

* **[Node.js](https://nodejs.org/)** version 4.X or higher. Jcadmin was developed on v4.4.6. Some earlier versions might work.

### Installation

* Download the [jcblock source code](https://sourceforge.net/projects/jcblock/files/) and follow the instructions for building and setting up jcblock on your machine. Make a mental note of the directory where jcblock stores its files `callerID.dat`, `whitelist.dat`, and `blacklist.dat`. You will need this directory later because jcadmin has to know where to find these three files.  On my system, this directory is `/home/don/phone/jcblock`.

* Install Node.js for your Linux system.

* Clone the [https://github.com/cosinekitty/jcadmin](jcadmin repo) to a separate directory.  Do not try to put jcadmin and jcblock in the same directory! On my system, I keep jcadmin in `/home/don/github/jcadmin`.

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

* Setup is now complete! Enjoy blocking all those telephone pests.