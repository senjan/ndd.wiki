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

Now you need to extract the boot loader from SunOS installation set. Such a set can be found on the Internet, I got mine [here](http://www.sun3arc.org/BootTapes/index.phtml).

    ~$ wget http://www.sun3arc.org/BootTapes/3.5/sun3_sunos3.5.tar.gz
    ...
    ~$ tar xfz sun3_sunos3.5.tar.gz
    ~$ cd sun3_sunos3.5
    ~/sun3_sunos3.5$ tar xf sun3_pub.tar ./tftpboot/ndboot.sun3.private
    ~/sun3_sunos3.5# cp tftpboot/ndboot.sun3.private /srv/tftp
    ~/sun3_sunos3.5# cd /srv/tftp
    /usr/srv# ln -s ndboot.sun3.private C0A8010C

## NDD

Download and build ndd:

    ~$ git clone https://github.com/senjan/ndd
    ~$ git clone http://github.com/ndevilla/iniparser.git
    ~$ cd iniparser
    ~/iniparser$ make
    # cp libiniparser.so.1 /usr/local/lib/libiniparser.so
    # cp src/iniparser.h src/dictionary.h /usr/local/include
    ~/iniparser$ cd ../ndd
    ~/ndd$ aclocal && autoconf && automake --add-missing
    ~/ndd$ ./configure
    ~/ndd$ make

Modify ndd.ini to offer miniroot as nd0. Also some reasonable logging level can be useful:

    [nd0]
    path=/path/to/sun3_sunos3.5/miniroot_sun3
    mode=RO

    [nd1]
    path=/srv/ndd/swap_dump.img
    mode=RW

    [general]
    log_level=2

Create the dump & swap disk:

    # mkdir /srv/ndd
    # dd if=/dev/zero of=/srv/ndd/swap_dump.img bs=1M count=8

Run ndd:

    # ./ndd -d
    nd0 is /home/user/sun3_sunos3.5/miniroot_sun3. 4718592B (RO)
    Lock file /var/lock/ndd.lock created, fd: 5

If you use -d, ndd will stay at foreground logging at console. If your ndd.ini is not in the current directory, you can use -c to specify it location (and also its name if necessary).

Now you should be able to boot your Sun box:

    Selftest Completed.                                                                   
                                                                                      
    Sun Workstation, Model Sun-3/50M.                                                     
    ROM Rev Rev 2.7, 4MB memory installed, Serial #49100.                                 
    Ethernet address 8:0:20:1:23:45.                                                      
                                                                                      
    > **b le()**
    Boot: le(0,0,0)                                                                       
    Using IP Address 192.168.1.12 = C0A8010C
    Booting from tftp server at 192.168.1.3 = C0A80103                                    
    Downloaded 31056 bytes from tftp server.

    Boot: le(0,0,0)vmunix
    Size: 494840+80288+106616 bytes
    Sun UNIX 4.2 Release 3.5EXPORT (GENERIC) #1: Tue Dec 1 19:03:42 PST 1987
    Copyright (c) 1986 by Sun Microsystems, Inc.
    mem = 4096K (0x400000)
    avail mem = 3203072
    Ethernet address = 8:0:20:1:23:45
    ...
    root on nd0
    using 44 buffers containing 360448 bytes of main memory

# Configure the client

## First boot
