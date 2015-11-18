**Server Installation**: 
The server installation is really easy; just follow the tutorial on the cfengine website: https://cfengine.com/learn/installing-cfengine-enterprise-25-free-policyserver/ 


**Installation client:**
First some prerequisites:

apt-get install libssl-dev

apt-get install make

apt-get install gcc

apt-get install libbz2-dev

apt-get install libtokyocabinet-dev

apt-get install libpcre3-dev


Finally install CFEngine, to be found here: https://cfengine.com/product/community/source-code/ 
- wget https://s3.amazonaws.com/cfengine-package-repos/tarballs/cfengine-3.7.1.tar.gz 
- tar xzf cfengine-3.7.1.tar.gz
- cd cfengine-3.7.1
- Because our ./configure failed due to mldb missing we needed to install that first;
     	1) apt-get install git
 	2) git clone https://github.com/LMDB/lmdb.git 
 	3) navigate to the directory with the makefile in it.
 	4) make –f Makefile
 	5) make install
- Then the PAM library was missing…
 	1) apt-get install libpam0g-dev
- ./configure
- make
- make install
FINALLY!
Now to configure:
 	1) Generate keys with “/var/cfengine/bin/cf-key”
 	2) Bootstrap the host “/var/cfengine/bin/cf-agent --bootstrap serverip”




 
**Minimal install:**

apt-get update
apt-get install libssl-dev
apt-get install libtokyocabinet-dev
apt-get install libpcre3-dev
apt-get install gcc
apt-get install make

wget https://s3.amazonaws.com/cfengine-package-repos/tarballs/cfengine-3.7.1.tar.gz 
tar xzf cfengine-3.7.1.tar.gz
cd cfengine-3.7.1
./configure --with-tokyocabinet --without-pam
make
make install
Now to configure:
 	1) Generate keys with “/var/cfengine/bin/cf-key”
 	2) Bootstrap the host “/var/cfengine/bin/cf-agent --bootstrap serverip”

 

**Community edition install**
CFEngine also provides “Community editions”, meaning CFEngine installations that are made by and for the community, but are not officially supported. Luckily there’s one for the Raspberry Pi to be found at: http://www.cfengineers.net/downloads/cfengine-community-packages/ 
Simply download and install the .deb package using the following steps:

 	1) wget http://www.cfengineers.net/files/packages/cfengine-community/3.7.1/cfengine-community_3.7.1-1.debian_7_armhf.deb 

 	2) dpkg –I cfengine-3.7.1.deb

We ran into the problem where it couldn’t find the yaml library. If this happens to you it can be easily installed using the following steps:

1)	Look up the latest version on: http://pyyaml.org and get the link from http://pyyaml.org/download/libyaml/
 
2)	Download the tarball with “wget http://pyyaml.org/download/libyaml/yaml-0.1.6.tar.gz” 

3)	Unpack with “tar xzf yaml-0.1.6.tar.gz”

4)	Move to the newly created directory “cd yaml-0.1.6”

5)	And install with “./configure”, “make” and “make install” (you may need to install gcc and make if not already installed)

