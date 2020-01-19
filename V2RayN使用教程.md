V2RayN 是 PC 平台上一个对新手比较友好的 V2Ray Windows 客户端。写个简单的 V2RayN 使用教程帮助新手

## 备注

以下教程均以使用了本站的一键安装 V2Ray 脚本为前提：[V2Ray 一键安装脚本](https://github.com/233boy/v2ray/wiki/V2Ray一键安装脚本)
如果你还没有安装 V2Ray，可以参考这教程：[V2Ray搭建详细图文教程](https://github.com/233boy/v2ray/wiki/V2Ray搭建详细图文教程)

## 下载 V2RayN

> 备注：按住 Ctrl + 单击， 即可在新窗口打开链接

下载链接：[ https://github.com/2dust/v2rayN/releases/latest](https://github.com/2dust/v2rayN/releases/latest)

然后选择 v2rayN-Core.zip 下载
下载好了之后，解压，然后打开解压的文件夹
目录结构大概如下图所示

![img](https://camo.githubusercontent.com/34689dec580ded5cf176d2347e83e2658f838bd9/68747470733a2f2f692e6c6f6c692e6e65742f323031382f30382f30332f356236343262633136366432392e706e67)

SSH 登录你的 VPS （如果你没登录）
输入 `v2ray url`



然后复制 vmess 链接 （将链接全选，然后鼠标右键，再选择复制即可）

## 配置 V2RayN

双击 `v2rayN.exe` 启动，然后在任务栏托盘找到 V2RayN 图标并双击它
添加一个 VMess 服务器

![img](https://camo.githubusercontent.com/2cc725151b39a0a03d65a29d0f81b732c8805b36/68747470733a2f2f692e6c6f6c692e6e65742f323031382f30322f31302f356137656634663432323634632e706e67)![img](https://camo.githubusercontent.com/ef4c0fb689a2dd183ec0f910afdadb5c0bf36e5e/68747470733a2f2f692e6c6f6c692e6e65742f323031382f30322f31302f356137656634663432323331312e706e67)

设置本地监听端口，此处我将它设置为 2333

![img](https://camo.githubusercontent.com/38e2adf08043ae0e8b776ea1957d87ed85f85dc8/68747470733a2f2f692e6c6f6c692e6e65742f323031382f30322f31302f356137656634663432353336372e706e67)

在任务栏托盘找到 V2RayN 图标并鼠标右键，然后选择 启动系统代理
并且设置 系统代理模式 》PAC 模式
之后在 V2RayN 主界面，找到 检查更新 》检查更新 PAC



## 测试一下

在完成上面的步骤的时候，正常来说，你已经处于翻出去的状态了
OK，此时你已经自由了，赶紧打开 [Google ](https://www.google.com/ncr)找部十八减的大电影喵喵吧。哈哈

**备注一，如果你浏览器有使用 Proxy SwitchyOmega ，请点击它的图标然后选择 系统代理**
**备注二，如果你在使用 Firefox 浏览器，打开选项，找到网络代理，再选上 使用系统代理**

## 暂停一下

默认来说，使用 V2RayN 的 启动系统代理 来管理翻墙比较简捷一些，浏览器直接就能翻出去了
说着当然，如果你想要手动来管理浏览器的代理也行，往下看
**备注，如果你不是有特别的需求，不需要参考下面的 Firefox 和 Chrome 的做法。**

## Firefox (火狐浏览器)

(什么？没有在使用 Firefox ，那赶紧来试用吧，[ Firefox Quantum，更好的浏览器。 ](https://www.mozilla.org/zh-CN/firefox/))
打开选项，找到网络代理

![火狐设置代理](https://camo.githubusercontent.com/247ae4d6d615e70c56ff3a8537e744a2f71adba5/68747470733a2f2f692e6c6f6c692e6e65742f323031382f30312f32382f356136646333343630633730352e706e67)![设置代理信息](https://camo.githubusercontent.com/b334db1a89d04b5d62fae73a755fb98ed42c742f/68747470733a2f2f692e6c6f6c692e6e65742f323031382f30312f32382f356136646333343630376637622e706e67)

OK，此时你已经自由了，赶紧打开 [Google ](https://www.google.com/ncr)找部十八减的大电影喵喵吧。哈哈

## Chrome (谷歌浏览器)

安装 Proxy SwitchyOmega （如果你已经安装，知道怎么设置代理吧。。SOCKS5 协议，2333 端口 ）
在线安装：[从 Chrome 应用商店 安装](https://chrome.google.com/webstore/detail/padekgcemlokbadohgkifijomclgjgif)

手动安装如下：
在 Chrome 地址栏输入 **chrome://extensions** 打开扩展程序，之后
下载 [Proxy SwitchyOmega ](https://github.com/FelisCatus/SwitchyOmega/releases)，打开链接后，找到 SwitchyOmega_Chromium.crx 下载，将下载完后的文件拖动到刚才打开的扩展程序的标签进行安装
然后点击 添加扩展程序 即可

![添加扩展程序](https://camo.githubusercontent.com/7259b0eb2d3dd83dd90bfa94b1d66eab317973b9/68747470733a2f2f692e6c6f6c692e6e65742f323031382f30312f32382f356136646339613465613433382e706e67)![跳过教程](https://camo.githubusercontent.com/5e1bf2dac3cca2490191120bbaeebacc90059339/68747470733a2f2f692e6c6f6c692e6e65742f323031382f30312f32382f356136646339613465643532372e706e67)

选择 导入/导出，在线恢复，输入：[ https://github.com/FelisCatus/SwitchyOmega/wiki/GFWList.bak](https://github.com/FelisCatus/SwitchyOmega/wiki/GFWList.bak)



![在线恢复](https://camo.githubusercontent.com/d43fd949efa2acd923c0cd581935ab70c358efb5/68747470733a2f2f692e6c6f6c692e6e65742f323031382f30312f32382f356136646339613466343166662e706e67)![设置代理](https://camo.githubusercontent.com/907d8072e7cb98ef36961981f07f0d09bf0b5b11/68747470733a2f2f692e6c6f6c692e6e65742f323031382f30312f32382f356136646339613465386136642e706e67)

然后右上角找到 Proxy SwitchyOmega 图标，点击它，再点击自动切换

![切换代理](https://camo.githubusercontent.com/78845c501efd34156afb9a6e5f81adff301b8bbc/68747470733a2f2f692e6c6f6c692e6e65742f323031382f30312f32382f356136646339613465626431382e706e67)

## 结束

实际上，没有特别的需求根本不需要安装 Proxy SwitchyOmega ，直接使用 V2RayN 打开 启动系统代理 就可以自动翻出去了
如果你有使用 Proxy SwitchyOmega
V2RayN 设置的那个 本地鉴听端口 可以随便修改的，如果你修改了，Proxy SwitchyOmega 那边也要设置成对应的端口就行
啊~生活如此美好