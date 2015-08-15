# Boot process overview

A sun3 series system takes the following steps to boot pre-SunOS 4 system from the network:

1. once POST is done, system first broadcasts RARP requests in order to get its IP address
2. download the boot loader using TFTP from the system which replied the RARP request. The boot loader is expected to be in the root of TFTP server in file named after the client's IP address in hex. For example: a client with IP address 192.168.1.12 searches for file C0A8010C.
3. locate the ND server. The boot loader broadcasts ND requests with its root file system's ND-disk minor number. If this request reaches the ND server which is able to serve the appropriate ND-disk, it sends reply to the client. Client then boots sending its requests directly to this ND server. 

# Configure the server

These steps were tested on a Debian system but they should basically work on almost all Unix-line systems. 

## RARP
Install the rarpd daemon and add entry to /etc/ethers file for your client. It should look like this:

`08:00:20:01:23:45 mysun`

Then add entry to /etc/hosts:

`192.168.1.12 mysun`

and start the rarpd.

## TFTP
Install the FTP daemon. tftpd is usually started via inetd these days so add (or uncomment) its line in  /etc/inetd.conf and restart inetd. My system runs tftpd like this:

`tftp            dgram   udp     wait    nobody  /usr/sbin/tcpd  /usr/sbin/in.tftpd /srv/tftp`

Now you need to extract the boot loader from SunOS installation set. Such a set can be found on the Internet, for example [here](http://www.sun3arc.org/BootTapes/index.phtml).

    $ wget http://www.sun3arc.org/BootTapes/3.5/sun3_sunos3.5.tar.gz
    ...
    $ tar xfz sun3_sunos3.5.tar.gz
    $ cd sun3_sunos3.5
    $ tar xf sun3_pub.tar ./tftpboot/ndboot.sun3.private
    $ cp tftpboot/ndboot.sun3.private /srv/tftp
    # cd /srv/tftp
    # ln -s ndboot.sun3.private C0A8010C

## NDD

# Configure the client

## First boot
