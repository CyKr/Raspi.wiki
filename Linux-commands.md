### Connecting to the PI via the terminal
- set your ipv4 network to local link only
- type `ssh root@raspberrypi3.local`
- to shutdown type `sudo shutdown -h now` [-r to restart]
- Create an alias via: `echo 'alias sshpi='ssh pi@IP'" | sudo tee -a ~/.bash_aliases` OR edit your .ssh/config file and add:
``` 
Host vmcy
	HostName 192.168.100.159
	User cyrano
```

#### Creating a ssh key
- `ssh-keygen -t ed25519 -C "your_email@example.com"` OR If you are using a legacy system that doesn't support the Ed25519 algorithm, use:
`ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`
- If needed, add your key to the ssh-agend: `ssh-add ~/.ssh/id_ed25519`

#### Adding your key to the remote server:
`ssh-copy-id -i path/to/key.pub username@remoteHost` OR  
`cat <Pathtokey>/id_rsa.pub | ssh user@IP 'chmod 700 /home/root; umask 0077; mkdir -p .ssh; cat >> .ssh/authorized_keys && echo "Key copied"'`



#### Copying files via scp
- `scp src dest` and `scp -r srcdir dest` for folders
- -P for Port. Unlike ssh, you need a capital P

- eg `$ scp root@raspberrypi3.local:~/losci/test/SDL2_hello.cpp /home/cy/Documents/uni/PCSE/code`
- rsync is an alternative

### Linux commands
- search for #1 and replace with #2: `sed -i 's/arm-linux-gnueabi-/arm-linux-gnueabihf-/g'`
- `sudo apt-get update` && `sudo apt-get upgrade` 
- `wget URL -P destdir`
- `mv [Options(-i(prompt),-v,-u)] source dest`
- copy directories `cp -r source dest` [Achtung: move out of source first]
- copy file/s `cp source/. dest # moves all files in source to dest`
- `rm rmdir mkdir` if dir not empty use `rm -rf #don't prompt regardless of file permissions`
- `tar xvfj filename.tar.bz2` #xvf für tar.gz x-extract v-verbose f-file
- 'df -h' partitions + diskusage `du -hs srcdir` for diskusage of dir human readable/summarize
- [resize root sd card](https://raspberrypi.stackexchange.com/questions/499/how-can-i-resize-my-root-partition)
- `sudo umount /dev/mmcblk0p2 && sudo umount /dev/mmcblk0p1` and `sudo mount /dev/mmcblk0p1 /media/cy/raspi`
- `sudo dd if=/dev/mmcblk0 of=~/raspisave/image_ttf.iso status=progress` to backup sd card. swap if and of to write to sd card
- autostart services `systemctl disable <service>  // systemctl start/stop/enable <service>`
- autostart services[Ubunut<14] `update-rc.d servicename defaults` and `update-rc.d -f servicename remove`
- start/stop services `sudo service servicename start/stop` or `/etc/init.d/serivcename start/stop`

### Swap File
- `sudo fallocate -l 1G FILENAME && sudo chmod 600 FILENAME`
- `sudo mkswap FILENAME; sudo swapon FILENAME; swapon --show; free`
- backup: `sudo cp /etc/fstab /etc/fstab.back`
- `echo 'FULL_PATH_TO_FILENAME none swap sw 0 0' | sudo tee -a /etc/fstab`
- for swap priority/frequency/sizeadjustments etc: [see](https://itsfoss.com/create-swap-file-linux/)