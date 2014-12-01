```
$ sudo apt-get install portmap nfs-kernel-server
$ sudo vi /etc/exports
   add a line /<EXPORT_DIR> *(rw,no_root_squash,no_all_squash,async,no_subtree_check)
$ sudo service portmap restart
$ sudo service nfs-kernel-server restart
$ sudo service portmap restart

To test:
$ sudo mount -t nfs -o nolock <HOST_IP>:/<EXPORT_DIR> /mnt/<MOUNT_DIR>
```