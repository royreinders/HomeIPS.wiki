### Dashboard code
Our dashboard code consists of PHP,CSS, JavaScript, HTML and JQuery. 
We also make use of Bootstrap v3.3.5 (http://getbootstrap.com/)  for helping to serve as a framework for our dashboard website. We also make use of Chart.js for all of our charts (http://www.chartjs.org/) 

### Setting up the webserver and Dashboard
To configure our HomeIPS to run the HomeIPS dashboard we need the following things: 
* Raspberry Pi 2 
* Web server on our Raspberry Pi 2
* SQL server
* The WebGUI folder content from github

For this documentation we are going to assume you already have a Linux distribution like Raspian installed on the Raspberry Pi. To set up our dashboard you must follow the following steps.

### Step One: Install Apache
Apache is a free open source software which will make our Raspberry Pi have a web server to run the dashboard from.

To install apache, open the terminal and type in these commands:

`sudo apt-get update`

`sudo apt-get install apache2`

To check if Apache is installed, direct your browser to your server’s IP address (eg. http://192.168.34.1). The page should display the words “It works!".

### Step Two: Install PHP
PHP is an open source web scripting language that is widely used to build dynamic webpages. It is also used by our Dashboard.

To install PHP, open a terminal and type in these two commands.

`sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt`

`sudo apt-get install php5-mysql`

After you answer yes to the prompts, PHP will install itself.

It may also be useful to add php to the directory index, to serve the relevant php index files:

`sudo nano /etc/apache2/mods-enabled/dir.conf`

Add index.php to the beginning of index files. The page should now look like this:

**`<IfModule mod_dir.c>`**

**`DirectoryIndex index.php index.html index.cgi index.pl index.php index.xhtml index.htm`**

**`</IfModule>`**


### Step Three: Setting up an SQL server
For this documentation we used MySQL. Of course you can use something different if you want to. Make sure you have an SQL database with a table called AlertDefinitions with the following columns in them:
* alertID
* definition
* priority

**alertID** is the id of the alert which is used to find the correct alert in the database for the one found in the snort logging. Make sure when adding an alertID that this is the same id as in the snort alert file. 

An example of a snort alert line:

`[**] [1:10000:0] Incoming SSH connection!!! [**] `

the number 10000 between the : would be the alertID.

**definition**: A description that will pop up when you try to get more information about an alert. Can be anything you want it to be. 

**priority**: this can range from 0 to 2. 0 is low priority. 1 is medium priority. 2 is high priority.

To make the dashboard properly connect you will have to edit a file called sqlopen.php which you will get from the WebGUI folder in “Step Four: Setting up the Dashboard”.
In it you must fill in your: 
* database IP
* database username
* database password
* database name

The locations where you need to fill this in are self-explanatory in the sqlopen.php file.

### Step Four: Setting up the Dashboard
Now copy the contents from WebGUI folder from HomeIPS to your own webserver html folder. The current content in the output folder (which is a folder in the WebGUI folder) is filler content but should be updated automatically after you start running the HomeIPS system. The functions of these files are:
* CurrentProfile contains the currently selected profile
* Profiles contains all the profiles that snort can run
* alert file contains all the alerts from snort
* Webservers.txt contains the total amount of devices scanned for weak passwords
* Defaultinterface.txt contains all the detected weak passwords
* OpenPorts.txt contains all the detected open ports

Make sure your output folder has the proper read/write permissions. Otherwise the webserver and other scripts can’t read/write files in it.

You should now have a fully functional dashboard that is connected to all the other HomeIPS systems!
