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
    mode=WR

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

Now you should be able to boot your Sun box into the miniroot:

    Selftest Completed.                                                                   
                                                                                      
    Sun Workstation, Model Sun-3/50M.                                                     
    ROM Rev Rev 2.7, 4MB memory installed, Serial #49100.                                 
    Ethernet address 8:0:20:1:23:45.                                                      
                                                                                      
    > b le()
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
    WARNING: clock gained 4258 days -- CHECK AND RESET THE DATE!
    Can't open checklist file: /etc/fstab
    Reboot failed...help!
    # ls
    .MINIROOT       bin             etc             tmp
    .profile        boot            lost+found      usr
    a               dev             stand           vmunix

## SunOS installation

So we have verified that we are able to boot our Sun box, now we can install SunOS to a new ND disk. Let's create it:

    # dd if=/dev/zero of=/srv/ndd/root.img count=409600

and let's prepare also an installation data. First create an install script to automate things a bit. Choose whatever name you like, mine is install.sh:

    #!/bin/sh

    cd /a
    /bin/tar xpvf /a/install/sun3_root.tar
    /bin/tar xpvf /a/install/sun3_setup.tar
    /bin/tar xpvf /a/install/sun3_pub.tar

    cd /a/usr
    /bin/tar xpvf /a/install/sun3_usr.tar
    /bin/tar xpvf /a/install/sun3_debugging.tar
    /bin/tar xpvf /a/install/sun3_demo.tar
    /bin/tar xpvf /a/install/sun3_fortran.tar
    /bin/tar xpvf /a/install/sun3_games.tar
    /bin/tar xpvf /a/install/sun3_manual.tar
    /bin/tar xpvf /a/install/sun3_networking.tar
    /bin/tar xpvf /a/install/sun3_pascal.tar
    /bin/tar xpvf /a/install/sun3_profiled_libraries.tar
    /bin/tar xpvf /a/install/sun3_suncore.tar
    /bin/tar xpvf /a/install/sun3_sunpro.tar
    /bin/tar xpvf /a/install/sun3_sunview_demo.tar
    /bin/tar xpvf /a/install/sun3_sunview_programmers.tar
    /bin/tar xpvf /a/install/sun3_sunview_users.tar
    /bin/tar xpvf /a/install/sun3_sys.tar
    /bin/tar xpvf /a/install/sun3_system_v.tar
    /bin/tar xpvf /a/install/sun3_text.tar
    /bin/tar xpvf /a/install/sun3_user_diag.tar
    /bin/tar xpvf /a/install/sun3_uucp.tar
    /bin/tar xpvf /a/install/sun3_versatec.tar

Now create the installation disk. In fact it is a tar file which contains all sun3_*.tar files from the installation set plus the script we just created:

    # tar cf /srv/ndd/install.tar sun3_*.tar install.sh

Add our new disks to ndd.ini. Unfortunately ND client supports only 3 disks (nd0 thru nd2) so we need to replace our swap and dump with the install.tar. We also need to make the miniroot writable:

    [nd0]
    path=/srv/ndd/miniroot_sun3
    mode=WR

    [nd1]
    path=/srv/ndd/install.tar
    mode=RO

    [nd2]
    path=/srv/ndd/root.img
    mode=WR

After you rebooted the Sun box, create ND entries under /dev:

    # cd /dev
    # ./MAKEDEV nd0
    # ./MAKEDEV nd1
    # ./MAKEDEV nd2
Construct a new file system on the new root disk (nd2). The 2nd parameter is number of blocks (512bytes each) and mount it under /a:

    # mkfs /dev/nd2 409600
    /dev/nd2:       409600 sectors in 800 cylinders of 16 tracks, 32 sectors
            209.7Mb in 50 cyl groups (16 c/g, 4.19Mb/g, 1920 i/g)
    super-block backups (for fsck -b#) at:
     32, 8256, 16480, 24704, 32928, 41152, 49376, 57600, 65824, 74048,
     82272, 90496, 98720, 106944, 115168, 123392, 131104, 139328, 147552, 155776,
     164000, 172224, 180448, 188672, 196896, 205120, 213344, 221568, 229792, 238016,
     246240, 254464, 262176, 270400, 278624, 286848, 295072, 303296, 311520, 319744,
     327968, 336192, 344416, 352640, 360864, 369088, 377312, 385536, 393248, 401472,
    # > /etc/mtab
    # mount /dev/nd2 /a
Untar the installation set to /a/install:

    # mkdir /a/install
    # cd /a/install
    # tar xfv /dev/nd1
    x sun3_client_image.tar, 1740800 bytes, 3400 tape blocks
    x sun3_debugging.tar, 1126400 bytes, 2200 tape blocks
    x sun3_demo.tar, 2355200 bytes, 4600 tape blocks
    x sun3_fortran.tar, 1126400 bytes, 2200 tape blocks
    x sun3_games.tar, 3686400 bytes, 7200 tape blocks
    x sun3_manual.tar, 4812800 bytes, 9400 tape blocks
    x sun3_networking.tar, 2355200 bytes, 4600 tape blocks
    x sun3_pascal.tar, 1024000 bytes, 2000 tape blocks
    x sun3_profiled_libraries.tar, 2457600 bytes, 4800 tape blocks
    x sun3_pub.tar, 3993600 bytes, 7800 tape blocks
    x sun3_root.tar, 1843200 bytes, 3600 tape blocks
    x sun3_setup.tar, 1024000 bytes, 2000 tape blocks
    x sun3_standalone_diags.tar, 102400 bytes, 200 tape blocks
    x sun3_suncore.tar, 2867200 bytes, 5600 tape blocks
    x sun3_sunpro.tar, 1024000 bytes, 2000 tape blocks
    x sun3_sunview_demo.tar, 614400 bytes, 1200 tape blocks
    x sun3_sunview_programmers.tar, 2457600 bytes, 4800 tape blocks
    x sun3_sunview_users.tar, 2048000 bytes, 4000 tape blocks
    x sun3_sys.tar, 2355200 bytes, 4600 tape blocks
    x sun3_system_v.tar, 3686400 bytes, 7200 tape blocks
    x sun3_text.tar, 819200 bytes, 1600 tape blocks
    x sun3_user_diag.tar, 1843200 bytes, 3600 tape blocks
    x sun3_usr.tar, 12390400 bytes, 24200 tape blocks
    x sun3_uucp.tar, 614400 bytes, 1200 tape blocks
    x sun3_versatec.tar, 6348800 bytes, 12400 tape blocks
    x install.sh, 1006 bytes, 2 tape blocks
    # ./install.sh
    ...

Create fstab file, disable ypbind, and create /dev entries:

    # echo "/dev/nd0 / 4.2 rw 1 1" > /a/etc/fstab
    # mv /a/etc/ypbind /a/etc/ypbind.1
    # cd /a/dev
    # ./MAKEDEV std
    # ./MAKEDEV nd0
    # ./MAKEDEV pty0
    # /a/etc/halt
    syncing disks... done
    Unix Halted

    >

Now we should be able to boot SunOS from the new root. Update the ini file:

    [nd0]
    path=/srv/ndd/root.img
    mode=WR

    [nd1]
    path=/srv/ndd/swap_dump.img
    mode=WR

and boot the box:

    > b le()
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
    si0 at obio 140000 pri 2 
    sd0 at si0 slave 0
    sd1 at si0 slave 1
    sd2 at si0 slave 8
    sd3 at si0 slave 9
    st0 at si0 slave 32
    st1 at si0 slave 40
    zs0 at obio 20000 pri 3 
    zs1 at obio 0 pri 3 
    le0 at obio 120000 pri 3 
    bwtwo0 at obmem 100000 pri 4 
    bwtwo0: resolution 1152 x 900
    sd0:  scsi bus failure
    si0:  sd0, unit offline
    sd0:  scsi bus failure
    si0:  sd0, unit offline
    root on nd0
    using 44 buffers containing 360448 bytes of main memory
    /dev/nd0: 5495 files, 122343 used, 69640 free (360 frags, 8660 blocks)
    Automatic reboot in progress...
    Mon Aug  2 15:22:45 PDT 1999
    starting rpc and net services: portmap router biod.
    local daemons: statd lockd.
    preserving editor files
    clearing /tmp
    standard daemons: update cron uucp.
    starting network: inet.
    Mon Aug  2 15:22:54 PDT 1999

    noname login: 

## Basic configuration