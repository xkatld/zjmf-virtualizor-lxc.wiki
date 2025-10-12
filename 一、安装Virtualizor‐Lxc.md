

## 1.硬盘设置
官方只推荐使用lvm：
~~~
pvremove /dev/sdb
vgcreate vg0 /dev/sdb
pvs
~~~

## 2.安装
使用官网命令安装：
~~~
wget -N http://files.virtualizor.com/install.sh
chmod 0755 install.sh
./install.sh email=xxxx@xxx.com kernel=lxc noos=true
~~~