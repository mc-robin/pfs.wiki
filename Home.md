> Welcome to the pfs wiki!
pfs is a filesystem driver for linux
# description
pfs is a filesystem driver for linux, it's a interesting try to learn filesystem drivers of linux. 
The pfs filesytem isn't a performance filesytem, the p is initials of pokemom. pfs don't use bit map or extent tree, it use array(logically linked list) to organize data block and inodes. the directory is described by hash list, block-to-block map are used by pfs. 
# example
        cd pfspfs-code
        make
        dd if=/dev/zero of=test.img bs=512 count=65536
        ./mkfs 0 65536 10240 test.img
        insmod pfs.ko
        mount -o loop -t pfs test.img tmp
        ls -ail tmp
        touch tmp/1
        ls -ail tmp
        echo "hello world" > tmp/1
        cat tmp/1
        umount tmp
        rmmod pfs.ko
# limits
* partition size: 32ZB
*  file size: 16TB
*  directory size: 16TB
*  symbolic link size: 4096bytes
*  filename length: 256bytes(include '\0')
