This will show how to setup a build environment for the provided build script. The build script uses Ubuntu 16.04 Xenial Xerus. You can use a different distribution environment by changing *xenial* to another Ubuntu version name

First, you will need to install deboostrap and schroot

`sudo apt-get install debootstrap schroot `

Create a folder to install the environment to. In this example we will use /var/chroot/xenial

Create a config file for your environment in /etc/schroot/chroot.d/*insert file name*.conf

Write this into the file:

`
[xenial] #name of environment

description=Ubuntu xenial 16.04

directory=/var/chroot/xenial #path to environment

root-users=*insert your user here* #users who can enter without root

type=directory

users=*insert your user here* #users
`
Now install the environment using debootstrap:
`
sudo debootstrap --variant=buildd --arch amd64 xenial /var/chroot/xenial http://mirror.hmc.edu/ubuntu
`

You can check if it's configured correctly by calling:
`schroot -l`

You should see your environment listed here

Now enter your environment:
`sudo chroot /var/chroot/xenial`

Edit /etc/apt/sources.list . Copy and paste the default package list for that distribution. An example for xenial can be found [here](https://gist.github.com/rohitrawat/60a04e6ebe4a9ec1203eac3a11d4afc1)

Update the environment repository:
`apt-get update`
Install the packages listed in the build guide

You can now exit the chroot environment:
`exit`

The environment should now be setup for the default build script to work. You can create other environments by changing the distribution environment, version and installed packages. You can run commands from inside the environment like so:
`schroot -c *insert environment name* -- *insert command*` 


