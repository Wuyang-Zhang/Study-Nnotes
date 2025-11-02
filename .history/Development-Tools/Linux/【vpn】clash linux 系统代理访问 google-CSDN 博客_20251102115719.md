### 相关网址

[clash for linux](https://ikuuu.org/user/tutorial?os=linux&client=clash##)

[节点修改网页](https://clash.razord.top/#/proxies)

默认应该每次都会被恢复默认值

具体操作见VPN

### 操作步骤

1. 执行 `mkdir ~/clash; cd ~/clash` 在用户目录下创建 clash 文件夹。

下载适合的 Clash 二进制文件，解压，并将解压产物重命名为 `clash`

[下载客户端](https://github.com/DustinWin/clash_singbox-tools/releases/tag/Clash-Premium)

```
sudo tar zxvf clashpremium-nightly-linux-amd64-v3.tar.gz  # 改名字为clash

```

注：一般个人的 64 位电脑下载 clashpremium-release-linux-amd64.tar.gz 即可。

2. 在终端 `cd` 到 Clash 二进制文件所在的目录，执行 `wget -O config.yaml "https://lig1m.no-mad-world.club/link/7NgJCjNzXlINvjbz?clash=3"` 下载 Clash 配置文件

```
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

3. 执行 `./clash -d .` 即可启动 Clash，同时启动 HTTP 代理和 Socks5 代理。

如提示权限不足，请执行 `chmod +x clash`

```
sudo chmod +x clash

```

```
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

---

[error : [记录 | 命令行模式clash报错Can‘t find MMDB, start download](https://blog.51cto.com/u_15531854/8921380) ;]

下载：
[https://link.zhihu.com/?target=https%3A//gitee.com/mirrors/Pingtunnel/blob/master/GeoLite2-Country.mmdb](https://link.zhihu.com/?target=https%3A//gitee.com/mirrors/Pingtunnel/blob/master/GeoLite2-Country.mmdb)

重命名为 `Country.mmdb` 下载完放到 `./clash` 启动的同级目录就行

不行的话就放到 `~/.config/clash` 下;

5. 访问 [Clash Dashboard](https://clash.razord.top/) 可以进行切换节点、测延迟等操作。

Host: `127.0.0.1`，端口: `9090`

5. 以 Ubuntu 19.04 为例，打开系统设置，选择网络，点击网络代理右边的 ⚙ 按钮，选择手动，填写 HTTP 和 HTTPS 代理为 `127.0.0.1:7890`，填写 Socks 主机为 `127.0.0.1:7891`，即可启用系统代理。

   ![image-20250322164440065](image/【vpn】clash linux 系统代理访问 google-CSDN 博客/image-20250322164440065.png)

### 端口被占用

```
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

#### 杀死进程

```
sudo apt install net-tools

```

```
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ sudo netstat -tulnp | grep 9090
tcp        0      0 127.0.0.1:9090          0.0.0.0:*               LISTEN      11746/./clash     
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ sudo kill -9 11746
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ sudo netstat -tulnp | grep 9090
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ 


```

#### 重新运行

```
(base) rooter@rooter-Legion-Y9000P-IRX9:~/vagrant/clash$ ./clash -d . 


```

### 快捷启动

此部分还未证实是否完全可用

```
sudo vim ~/.bashrc

```

```
# add by vagrant
alias clash='/home/rooter/vagrant/clash -d .'

```

```
source ~/.bashrc

```

```
sudo clash

```
