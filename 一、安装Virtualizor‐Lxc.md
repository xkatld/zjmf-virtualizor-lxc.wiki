没有第二块硬盘的话可以参考[【利用Virtualizor开LXC NAT VPS】](https://blog.dann.top/virtualizor-lxc-nat-vps/)教程。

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
./install.sh email=xx@xxxx.com kernel=lxc lvg=vg0 noos=true
~~~