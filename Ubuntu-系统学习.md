== 折腾 ==
=== Ubuntu 系统安装 ===
既然已经选择了Ubuntu，那么在这里也不扯其他的发行版了。

首选最新的稳定发行版，现在(2017.11.24)是Ubuntu16.04 x64

安装Ubuntu系统其实很简单，准备一个U盘，格式化为FAT磁盘；

然后去Ubuntu官方网站下载系统镜像文件，点击右键装载（win10上），此时资源管理器出现了一个虚拟磁盘，图标就是Ubuntu的Logo，打开复制里面所有的内容到U盘。

然后，重启系统，按F9/ESC/F2进入BIOS，选择UEFI的启动项，之后就进入Ubuntu的安装界面了

...

最后，Ubuntu成功安装完成

=== 安装Ubuntu之后应当做的XX件事 ===
==== 安装搜狗输入法 ====
1. 下载 [http://pinyin.sogou.com/linux/ 搜狗Linux版本]，文件名为：sogoupinyin_2.xxx.deb，xxx表示版本号

2. 然后安装gdebi，用它来安装搜狗输入法。
<syntaxhighlight lang="shell">
sudo apt-get install gdebi
sudo gdebi sogoupinyin_2.xxxx.deb
</syntaxhighlight>

3. 安装好之后，点击右上角的输入法图标，点击设置，出现"Input Method Configuration"窗口，点击下面的+号，出现"Add input method"窗口，取消默认勾选"Only Show Current Language"，然后在搜索框输入"pinyin"，应该会看到"Sogou Pinyin"，选中之，回到上个窗口，把Sogou Pinyin调节到列表第一位，注意，原来的English不要删除，否则输入不了英文。

4. 设置好之后，注销再登录，输入法默认就是搜狗输入法了。