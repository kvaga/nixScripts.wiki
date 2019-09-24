### Upgrade
``` bash
$ sudo apt update
$ sudo apt upgrade
$ sudo apt dist-upgrade
$ sudo apt-get autoremove
$ sudo apt install update-manager-core
$ sudo do-release-upgrade
$ lsb_release -a
```
### Mount usb
```bash
sudo fdisk -l
mkdir -p /media/usb
sudo mount /dev/sdb /media/usb
...
sudo umount /media/USB
```

### Решение проблемы DNS при использовании wifi с расшаренной точки доступа
```
# sudo vi /etc/resolv.conf
...
nameserver 8.8.8.8
options edns0
...
```

### TP-Link wifi point
```
wget https://github.com/lwfinger/rtl8188eu && \
cd rtl8188eu/ && \
make all && \
sudo make install
```
Добавить usb устройство в настройках Virtual Box и повторно вставить устройство

### Benchmark
```
# sysbench --test=cpu --cpu-max-prime=20000 run
```