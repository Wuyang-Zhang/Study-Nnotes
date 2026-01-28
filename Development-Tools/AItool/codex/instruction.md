## 纯WINDOWS

- window install:[Windows](https://developers.openai.com/codex/windows);（这个方式不太行还是直接一点比较好）
- 按照这个配置：window；[（2026年最新）Codex CLI 国内使用全攻略：终端 + VSCode + Cursor + Opencode 四种姿势全搞定 - 彭涛](https://www.ipengtao.com/codex-cli-china-guide-terminal-cursor-vscode-opencode/)；可以成功；另外学习笔记也在这里；
- 以一种访问权限不允许的方式做了一个访问套接字的尝试。 (os error 10013): 解决方式：[here](https://linux.do/t/topic/934004); [why](https://askai.glarity.app/zh-CN/search/%E5%A6%82%E4%BD%95%E8%A7%A3%E5%86%B3Codex%E7%99%BB%E5%BD%95%E6%97%B6%E5%87%BA%E7%8E%B0%E7%9A%84-%E4%BB%A5%E4%B8%80%E7%A7%8D%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90%E4%B8%8D%E5%85%81%E8%AE%B8%E7%9A%84%E6%96%B9%E5%BC%8F%E5%81%9A%E4%BA%86%E4%B8%80%E4%B8%AA%E8%AE%BF%E9%97%AE%E5%A5%97%E6%8E%A5%E5%AD%97%E7%9A%84%E5%B0%9D%E8%AF%95--os-error-10013--%E9%94%99%E8%AF%AF):

```bash
# fix:
# cmd 以管理员身份运行:
netsh int ipv4 set dynamicport tcp start=49152 num=16384
netsh int ipv6 set dynamicport tcp start=49152 num=16384
```

***

## WSL2

这些问题其实不是主要问题，按照解决好在WIN上可以登录之后，直接按照[here](https://github.com/Wuyang-Zhang/Study-Nnotes/blob/main/Development-Tools/WSL/WSL2%E5%AE%89%E8%A3%85%E4%B8%8E%E8%A3%85codex.md)操作就可；

***

目前使用wsl可能也可以，但是受限于网络代理问题：（供参考）

* [闲来无事，折腾了下codex在wsl环境中使用的方法，使用openai账号登录的，希望能给有需要的佬友提供一点帮助，代理工具使用的是v2rayN - 开发调优 - LINUX DO](https://linux.do/t/topic/933176)；
* [为 WSL2 设置代理 - 丘狸尾 - 博客园](https://www.cnblogs.com/qiuliw/p/18927370)；
* [让 WSL 成功使用 Codex - 阮的文档](https://docs.zxiaoruan.cn/vibe-coding/%E4%BC%98%E7%A7%80%E9%A1%B9%E7%9B%AE%E5%92%8C%E6%96%87%E7%AB%A0/%E8%AE%A9%20WSL%20%E6%88%90%E5%8A%9F%E4%BD%BF%E7%94%A8%20Codex)；
* [wsl-codex配置 - Hexo](https://rubbishbro.github.io/2025/12/06/wsl-codex-config/)；

## LINUX-Ubuntu

follow [here](https://github.com/Wuyang-Zhang/Study-Nnotes/blob/main/Development-Tools/AItool/codex/ubuntu%20install.md);
