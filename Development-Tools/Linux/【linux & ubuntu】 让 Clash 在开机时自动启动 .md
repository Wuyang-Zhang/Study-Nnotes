### 让 Clash 在开机时自动启动

#### 使用 system 设置开机自启 (推荐)

在`/etc/systemd/system/`目录下创建一个新的服务文件。例如，创建 clash. Service 文件：

`sudo gedit /etc/systemd/system/clash. Service`

在文件中添加以下内容：(`clash` 可执行文件位于 `/home/zhangwuyang/clash/clash`)

```
[Unit]
Description=Clash Proxy Service
After=network.target

[Service]
ExecStart=/home/zhangwuyang/clash/clash -d /home/zhangwuyang/clash
WorkingDirectory=/home/zhangwuyang/clash
User=zhangwuyang
Restart=on-failure

[Install]
WantedBy=multi-user.target

```

确保 clash 可执行文件有执行权限:`sudo chmod +x /home/zhangwuyang/clash/clash`

修改完后，重新加载 system 配置，并重启服务

```
sudo systemctl daemon-reload
sudo systemctl restart clash. Service

```

启动服务：可以立即启动 Clash 服务，也可以等下次开机时自动启动：`sudo systemctl start clash. Service`

确保服务已经正确启动：`sudo systemctl status clash. Service`

#### 通过用户登录时自动启动 Clash 的方式:

打开 `~/.bashrc` 文件;

在文件的末尾添加以下命令，确保 clash 可执行文件的路径和工作目录路径正确

```
/home/your_user/clash/clash -d /home/your_user/clash &  

```

`/home/your_user/clash/`：指的是 clash 程序所在的目录，your_user 应该替换为你自己的用户名

`clash`：指的是 Clash 可执行文件的名称，假设它位于 `/home/your_user/clash/` 目录下。

`-d /home/your_user/clash`：这是 Clash 启动时使用的参数，指定 Clash 的工作目录（即配置文件所在的位置）。

`&`：在命令后加上 &，意味着该命令将在后台运行，这样你就可以继续在终端中执行其他命令。

`source ~/.bashrc`

通过 ~/.bashrc 启动 Clash 只会在通过终端登录时有效，如果希望每次系统登录时都启动，可以考虑使用 systemd 或 crontab 方法;

!!! 实际上这是在每次进去`bash`文件就会自启动，随便建立一个新的`bash`终端都会这样；