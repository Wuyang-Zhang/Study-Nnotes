# clash for linux

## 相关网址

[clash for  linux](https://ikuuu.org/user/tutorial?os=linux&client=clash##)

[节点修改网页](https://clash.razord.top/#/proxies)

默认应该每次都会被恢复默认值

## 操作步骤

### 1.下载、解压文件并重命名

执行 `mkdir ~/clash; cd ~/clash` 在用户目录下创建 clash 文件夹。

- 下载适合的 Clash 二进制文件，解压，并将解压产物重命名为 `clash`（也就是说把原来的./crashcore文件改名字为clash）


[下载客户端](https://github.com/DustinWin/clash_singbox-tools/releases/tag/Clash-Premium)

```bash
sudo tar zxvf clashpremium-nightly-linux-amd64-v3.tar.gz  # 改名字为clash
```

注：一般个人的64位电脑下载 clashpremium-release-linux-amd64.tar.gz 即可。

### 2 download  config.yaml

在终端 `cd` 到 Clash 二进制文件所在的目录，执行 `wget -O config.yaml "https://lig1m.no-mad-world.club/link/7NgJCjNzXlINvjbz?clash=3"` 下载 Clash 配置文件

```bash
wget -O config.yaml "https://rerg9.no-mad-world.club/link/7NgJCjNzXlINvjbz?clash=3"
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ wget -O config.yaml "https://lig1m.no-mad-world.club/link/7NgJCjNzXlINvjbz?clash=3"
--2024-10-09 16:21:26--  https://lig1m.no-mad-world.club/link/7NgJCjNzXlINvjbz?clash=3
Resolving lig1m.no-mad-world.club (lig1m.no-mad-world.club)... 47.242.16.95, 47.242.67.184, 47.76.134.157, ...
Connecting to lig1m.no-mad-world.club (lig1m.no-mad-world.club)|47.242.16.95|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 481847 (471K) [application/octet-stream]
Saving to: ‘config.yaml’

config.yaml         100%[===================>] 470.55K  1.42MB/s    in 0.3s  

2024-10-09 16:21:28 (1.42 MB/s) - ‘config.yaml’ saved [481847/481847]

```

### 3.执行文件

执行 `./clash -d .` 即可启动 Clash，同时启动 HTTP 代理和 Socks5 代理。

如提示权限不足，请执行 `chmod +x clash`

```bash
sudo chmod +x clash
```

```bash
./clash -d .

(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ ./clash -d .
16:22:26 INF [Config] initial compatible provider name=🐟 漏网之鱼
16:22:26 INF [Config] initial compatible provider name=🌏 爱奇艺&哔哩哔哩
16:22:26 INF [Config] initial compatible provider name=🇨🇳 国内网站
16:22:26 INF [Config] initial compatible provider name=📺 动画疯
16:22:26 INF [Config] initial compatible provider name=🔰 选择节点
16:22:26 INF [Config] initial compatible provider name=🎮 Steam 商店/社区
16:22:26 INF [Config] initial compatible provider name=🌩️ Cloudflare
16:22:26 INF [Config] initial compatible provider name=☁️ OneDrive
16:22:26 INF [Config] initial compatible provider name=🎮 Steam 登录/下载
16:22:26 INF [Config] initial compatible provider name=🛑 拦截广告
16:22:26 INF [API] listening addr=127.0.0.1:9090
16:22:27 WRN [CacheFile] can't open cache file error=timeout
16:22:27 INF inbound create success inbound=http addr=127.0.0.1:7890 network=tcp
16:22:27 INF inbound create success inbound=socks addr=127.0.0.1:7891 network=tcp
16:22:27 INF inbound create success inbound=socks addr=127.0.0.1:7891 network=udp

```

### 4.访问 [Clash Dashboard ](https://clash.razord.top/)可以进行切换节点、测延迟等操作。

Host: `127.0.0.1`，端口: `9090`

![image-20250322164642948](image/VPN/image-20250322164642948.png)

![image-20250322164624582](image/VPN/image-20250322164624582.png)

### 5.系统设置 

以 Ubuntu 19.04 为例，打开系统设置，选择网络，点击网络代理右边的 ⚙ 按钮，选择手动（manul），填写 HTTP 和 HTTPS 代理为 `127.0.0.1:7890`，填写 Socks 主机为 `127.0.0.1:7891`，即可启用系统代理。

![image-20250322164501458](image/VPN/image-20250322164501458.png)



## 端口被占用

```bash
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ ./clash -d . 
15:47:31 INF [Config] initial compatible provider name=🛑 拦截广告
15:47:31 INF [Config] initial compatible provider name=☁️ OneDrive
15:47:31 INF [Config] initial compatible provider name=🌩️ Cloudflare
15:47:31 INF [Config] initial compatible provider name=📺 动画疯
15:47:31 INF [Config] initial compatible provider name=🎮 Steam 登录/下载
15:47:31 INF [Config] initial compatible provider name=🔰 选择节点
15:47:31 INF [Config] initial compatible provider name=🌏 爱奇艺&哔哩哔哩
15:47:31 INF [Config] initial compatible provider name=🐟 漏网之鱼
15:47:31 INF [Config] initial compatible provider name=🇨🇳 国内网站
15:47:31 INF [Config] initial compatible provider name=🎮 Steam 商店/社区
15:47:31 ERR [API] external controller listen failed error=listen tcp 127.0.0.1:9090: bind: address already in use addr=127.0.0.1:9090
15:47:32 WRN [CacheFile] can't open cache file error=timeout
15:47:32 WRN [Inbound] create listener error type=http addr=127.0.0.1:7890 network=tcp error=listen tcp 127.0.0.1:7890: bind: address already in use
15:47:32 WRN [Inbound] create listener error type=socks addr=127.0.0.1:7891 network=tcp error=listen tcp 127.0.0.1:7891: bind: address already in use
15:47:32 WRN [Inbound] create listener error type=socks addr=127.0.0.1:7891 network=udp error=listen udp 127.0.0.1:7891: bind: address already in use

```

### 杀死进程

```bash
sudo apt install net-tools
```

```bash
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ sudo netstat -tulnp | grep 9090
tcp        0      0 127.0.0.1:9090          0.0.0.0:*               LISTEN      11746/./clash   
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ sudo kill -9 11746
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ sudo netstat -tulnp | grep 9090
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ 

```

### 重新运行

```bash
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ ./clash -d . 

```

## 快捷启动

此部分还未证实是否完全可用

```bash
sudo vim ~/.bashrc
```

```bash
# add by vagrant
alias clash='/home/rooter/vagrant/clash -d .'
```

```bash
source ~/.bashrc
```

```bash
sudo clash
```

情形：

# VPN的工作原理和基本配置

[bilibili](https://www.bilibili.com/video/BV11G411i7xK/?spm_id_from=333.337.search-card.all.click&vd_source=178bce3b288ca6048f07c56b908bc559)

公司总部北京，有一个局域网，172.16.10.x  分公司长沙，有个局域网，172.16.20.x

不用VPN可以拉内网专线，（广域网专线中标）很贵，几百万。这里不是指的是互联网专线。

方式1：

拉专线，172.16.10的路由1.1目的地是172.16.20.x,下一跳是172.16.20.x连接的路由1.2。

查询路由表：到达该地址是否有路径，没有要增加路径，可以配置下一跳。

![1733940092836](image/VPN/1733940092836.png)

方式2：

在互联网中，不能传递私网IP的数据包。

私有IP地址是在互联网上不被路由的IP地址，专门为组织内部网络设计。根据RFC 1918，私有IP地址分为以下几个范围：

* 10.0.0.0 - 10.255.255.255 （10.0.0.0/8）

* 172.16.0.0 - 172.31.255.255 （172.16.0.0/12）
* [192.168.0.0 - 192.168.255.255 （192.168.0.0/16）](https://blog.csdn.net/Dontla/article/details/132439470)

电信公司看到IP地址是172.16.x.x,私网IP，会丢弃

原始数据包：

源IP的地址 172.16.10.123

目标IP地址 172.168.20.123

数据

现在是新的源 64.1.1.1   北京公网

新目标的地址202.1.1.1  长沙公网

比喻：发快递的，打包好，贴圆通单子，去顺风公司，单子不合法，但是加新盒子在外面，贴上新快递单子，就合法了。

隧道技术

---

防火墙，默认禁止所有数据通过，

最简单的VPN：jre

配置 北京-长沙

[![1733941643283](image/VPN/1733941643283.png)]()

![1733941746160](image/VPN/1733941746160.png)

配置长沙-北京

![1733941875214](image/VPN/1733941875214.png)

![1733941940070](image/VPN/1733941940070.png)

配置返回

![1733941992959](image/VPN/1733941992959.png)

单独用的不太多，安全性比较差，数据是明文没有加密的。

---

方式：加密 哈希 预共享密钥（第三方证书)

数据发出之前，作运算（md5 sha1),的出一串数字：哈希码。

收到数据之后，运行相同算法，发现的出的数字一样。数据在传输中，没有被动过。发现计算后数字，不一样就被动过。

一般使用上面技术组合。
