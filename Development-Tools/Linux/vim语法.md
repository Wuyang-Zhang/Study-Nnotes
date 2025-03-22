## 初识VIM

### vim 的优势

* 适用于：纯文本文件编辑（代码，markdownw文件，LaTex源码)

优势：

* 高校的移动
* 高效的编辑

* 高效的批量操作

### vim模式

主要4种模式：

* Normal模式：默认进入的模式，最常用的模式
* Insert模式：插入模式，像正常的文本编辑一样输入

* Command模式：命令模式，在底部输入命令
* Visual模式，可视模式，对文本进行选择

#### Normal模式：基本移动

* h 像左移动   l向右  j向下  k向上
* gg :跳到第一行（类似Home)
* G：跳到最后一行（类似End键)
* Ctrl + u /Ctrl + b ：往上翻半页/一页（类似PageUp键)
* Ctrl + d /Ctrl + f ：往上翻半页/一页（类似PageDown键)
* {line}gg:跳到line行 eg ： 15gg  跳到15行
* zz/zt/zb :光标设置为屏幕居中/第一行/最后一行

#### 进入Insert模式

Normal模式下通过特定命令进入Insert模式

* i：代表insert，当前光标之前开始输入
* a：代表append,当前光标之后开始输入
* o：下方插入新的一行，然后开始输入
* s：删除当前光标的字符，然后开始输入
* I：在本行的开头开始输入
* A：在本行的末尾开始输入
* O：上方插入新的一行开始输入
* S：删除当前行，然后开始输入

tips:大小写字母操作存在关联

#### 进入 Command 模式

Normal 模式下输入 : 进入 Command 模式

* :w ：保存当前文件
* :q ：退出
* :q! ：放弃当前更改，然后退出
* :wq ：保存当前更改，然后退出
* :h {command} ：显示关于命令的帮助

`<Esc>` 回到 Normal 模式

#### 进入 Visual 模式

* Normal 模式下按 v 进入可视模式
* 进入可视模式后可以用 Normal 模式下的移动命令选择文本
* 可视模式下 x / y ：剪切/复制；回到 Normal 模式下 p ：粘贴
* Normal 模式下按 V 进入行可视模式，一次选中一整行，在需要选中多行时很方便


`<Esc>` 回到 Normal 模式

#### 对比

![1734098773968](image/vim语法/1734098773968.png)

## Vim：移动与编辑

### 基于单词的移动

简单的 hjkl 显然无法满足我们的需要

* w ：代表“word”，跳转到下一处单词的开头
* b ：代表“back”，跳转到上一处单词的开头
* e ：代表“end”，跳转到下一处单词的结尾
* ge ： e 的反向版本，跳转到上一处单词的结尾


wbe 大写版本 WBE 对应的单词是连续的非空字符

![1734099087062](image/vim语法/1734099087062.png)


## Reference:

* [【Vim】可能是B站最系统的Vim教程](https://www.bilibili.com/video/BV1s4421A7he/?spm_id_from=333.337.search-card.all.click&vd_source=178bce3b288ca6048f07c56b908bc559)
