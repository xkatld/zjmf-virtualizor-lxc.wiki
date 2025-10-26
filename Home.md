请详细参考本教程以免出现错误。

注：

所有测试开发环境均在Almalinux 9 + Virtualizor-Lxc + 魔方财务系统3.7.5下通过
本程序基于项目Almalinux 8/9最新系统开发，部署请优先使用最新的镜像

可以根据[【利用Virtualizor开LXC NAT VPS】](https://blog.dann.top/virtualizor-lxc-nat-vps/)教程安装，安装配置好后可以直接跳到五、后端安装。

视频教程[【Virtualizor-Lxc对接魔方财务】](https://www.bilibili.com/video/BV1nG4UzXECN/)

[一、安装Virtualizor‐Lxc](https://github.com/xkatld/zjmf-virtualizor-lxc/wiki/%E4%B8%80%E3%80%81%E5%AE%89%E8%A3%85Virtualizor%E2%80%90Lxc)
```
bash <(curl -sSL https://raw.githubusercontent.com/xkatld/zjmf-virtualizor-lxc/refs/heads/main/install/virtualizor.sh)
```

[二、伪授权方案](https://github.com/xkatld/zjmf-virtualizor-lxc/wiki/%E4%BA%8C%E3%80%81%E4%BC%AA%E6%8E%88%E6%9D%83%E6%96%B9%E6%A1%88)
```
bash <(curl -s https://raw.githubusercontent.com/xkatld/zjmf-virtualizor-lxc/refs/heads/main/install/virtualizor-tool.sh)
```

[五、后端安装](https://github.com/xkatld/zjmf-virtualizor-lxc/wiki/%E4%BA%94%E3%80%81%E5%90%8E%E7%AB%AF%E5%AE%89%E8%A3%85)

```
bash <(curl -s https://raw.githubusercontent.com/xkatld/zjmf-virtualizor-lxc/refs/heads/main/install/virtualizor-api.sh) -v 1.0.0
```

[六、魔方插件配置](https://github.com/xkatld/zjmf-virtualizor-lxc/wiki/%E5%85%AD%E3%80%81%E9%AD%94%E6%96%B9%E6%8F%92%E4%BB%B6%E9%85%8D%E7%BD%AE)

[七、常见问题](https://github.com/xkatld/zjmf-virtualizor-lxc/wiki/%E4%B8%83%E3%80%81%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

由于文本描述始终有限,插件和服务端本身免费使用,暂时本人不提供免费部署服务。有尝部署30-100,有意或者咨询联系微信号：fsynetcom