# **Prerequisite**
1) jdk 1.8

2) Ruby 1.9

3) Chef-solo  12.12.15

4) Vagrant 1.8.5

5) vagrant-digitalocean plugin (0.9.1)

6) vagrant-triggers plugin (0.5.3)

7) mysql 5.5.50

8) jq (json parser)

9) bc


### Installing ruby
sudo apt-get install ruby-full

### Configuring Chef-solo
  Reference: https://www.youtube.com/watch?v=13CqboU0ijI

1) Install chef with single command line
   curl -L https://www.opscode.com/chef/install.sh | bash

2) check chef-solo installation version
   chef-solo -v

### Configuring Vagrant
    Reference: https://www.digitalocean.com/community/tutorials/how-to-use-digitalocean-as-your-provider-in-vagrant-on-an-ubuntu-12-10-vps

1) installation of virtual box
   sudo apt-get install dpkg-dev virtualbox-dkms

2) wget https://releases.hashicorp.com/vagrant/1.8.5/vagrant_1.8.5_x86_64.deb

3) dpkg -i vagrant_x.x.x_xxxx.deb

4) sudo apt-get install linux-headers-$(uname -r)

5) sudo dpkg-reconfigure virtualbox-dkms

### Generate ssh key
   ssh-keygen -t rsa

### Installing vagrant-digitalocean plugin
1) vagrant plugin install vagrant-digitalocean

2) vagrant box add digital_ocean https://github.com/smdahlen/vagrant-digitalocean/raw/master/box/digital_ocean.box

### For using trigger in vagrant script
   vagrant plugin install vagrant-triggers


### Installing Mysql
Reference: http://askubuntu.com/questions/763240/is-it-possible-to-install-mysql-5-5-or-5-6-on-ubuntu-16-04

1) Please refer 'Installing Mysql 5.5' wiki page and then follow below steps.

2) For accessing mysql from remote machine, execute below lines in mysql

   i. CREATE USER 'root'@'%' IDENTIFIED BY 'root1234';

   ii. GRANT ALL PRIVILEGES ON \*.\* TO 'root'@'%';

   iii. run the command vim /etc/mysql/my.cnf

   iv. comment bind-address = 127.0.0.1 using the # symbol

   v.  restart your mysql server once using below command. 
       service mysql restart

### Installing jq - json parser

    sudo apt-get update

    sudo apt-get install jq

### Installing bc

    apt-get install bc

### Generating digital ocean token
 follow steps in https://www.digitalocean.com/community/tutorials/how-to-use-the-digitalocean-api-v2 to generate digital ocean token. 

Note: If there is already a ssh key named as Vagrant at location setting -> security -> ssh keys, then for the first time installation remove it. For installing it from another machine, you should use same ssh keys because Vagrant-digital ocean plugin use the existing Vagrant key. 

# **Hungryhippos Automation Setup and execution**

1) Copy Hungryhippos automation folder to any location from git branch "remotes/origin/hungryhippos_automation".

2) Open vagrant_functions.rb and assign your digital ocean token to  variable provider.token

## Hungryhippos environment setup

1) Naming nodes

  Open file vagrant_functions.rb file and replace hh with required node name format

                        config.vm.define "hh-#{i}" do |node|

                                node_name="hh-#{i}"
 
   NOTE: the new name replacing hh, should be only text, there should not be any other number or any other special symbol except hyphen ( - ) .

   Execute below command from hungryhippos setup folder to setup environment for hungryhippos.

 ./vagrant_init_caller.sh arg1 arg2 arg3

 where arg1 = number of nodes to be created

       arg2 = number of zookeeper

       arg3 = digital_ocean or virtual_box 

## Hungryhippos automation setup configuration

1) Change the values in json file hungryhippos_operations_conf.json before execution.

2) Import mysql dump ddl/hungryhippos_tester on any machine by using below commands. IP of mysql machine and credentials should be provided in above json file.

  In mysql,

  CREATE DATABASE hungryhippos_tester;

  log out from mysql and execute,

  mysql -u root -proot hungryhippos_tester  < hungryhippos_tester.sql

3) Place all required files of hungryhippos build in distr_original.

4) Remove distributed_input_filepath.txt for first time job execution after environment setup.

## Execute hungryhippos job
   Execute below command from hungryhippos automation setup.  
 
 ./hungryhippos_operations.sh
 


## Deleting droplets
   Execute below command from hungryhippos setup folder

   NODENUM=[no of nodes] ZOOKEEPERNUM=[no of zookeeper] PROVIDER=[digital_ocean|virtual_box] vagrant destroy
 

## Hadoop automation setup configuration

1) Change the values in json file hadoop_conf.json before execution.

2) Import mysql dump ddl/hungryhippos_tester on any machine by using below commands. IP of mysql machine and credentials should be provided in above json file.

  In mysql,

  CREATE DATABASE hungryhippos_tester;

  log out from mysql and execute,

  mysql -u root -proot hungryhippos_tester  < hungryhippos_tester.sql


## Execute hadoop job
   Execute below command from hungryhippos automation setup.  
 
 ./hungryhippos_operations.sh
 


## Deleting droplets
   Execute below command from hungryhippos setup folder

   NODENUM=[no of nodes] PROVIDER=[digital_ocean|virtual_box]  vagrant destroy


