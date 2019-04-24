### Set a static ip for debian9

```bash
$ vim /etc/network/interfaces
```

edit the ip & gateway & netmask 

```
auto enp3s0 #开机自动连接网络
allow-hotplug enp3s0
iface enp3s0 inet static # static表示使用固定ip，dhcp表述使用动态ip
address 192.168.0.210 #设置ip地址
netmask 255.255.255.0 #设置子网掩码
gateway 192.168.0.1 #设置网关
```
restart the network interface

```bash
$ service networking restart
```
checkout the new ip config
```bash
$ ip route
```
