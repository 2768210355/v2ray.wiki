确保你已经成功付款之后

打开：https://bwh89.net/services

在 Manage 那选择 Open KiwiVM

如果出现以下界面，稍等一会，等待资源分配即可。

Task in progress
等待两三分钟，刷新一下。
这是已经在运行的界面，请记下 IP address然后点击 stop

停止VPS
当出现：Great Success! Virtual server will stop in a few seconds. 相关提示

证明 VPS 已经停止了，我们需要重装一个系统。点击左边的 Install new OS

之后选择 ubuntu-22.04-x86_64

再勾上：I agree that all existing data on my VPS will be lost.

然后点击 Reload

Install new OS
当点击 Reload 之后，稍等片刻将会出现下图所示的界面，

请务必记下： You will need a new root password to access your VPS：xxxx

还有：New SSH Port:

一个是 root密码，一个是 SSH端口

Reload
OK，这时我们已经获取到VPS的信息了。

[安装 Xshell](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E5%AE%89%E8%A3%85-xshell)
Xshell 是一个易用的 SSH 客户端，要登录 VPS，当然需要 SSH 客户端

[Xshell 下载链接点我](https://file.affpass.com/file/Xshell+Xftp.zip)

这是一个绿色版本的 Xshell ，打开链接后，就点击 下载，下载好了之后，就双击打开，然后点击 浏览... 可以选择解压的路径，比如说 D 盘，之后再选择 解压 即可。

解压 Xshell
然后在解压的目录找到 Xshell+Xftp 文件夹，打开它，之后找到 !安装.bat 并且右键选择 以管理员身份运行，安装完成后会有一个提示窗口，关闭即可。这样来就安装好了 Xshell

安装 Xshell
[登录VPS](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E7%99%BB%E5%BD%95vps)
在桌面找到 Xshell ，打开它，新建一个会话。

新建会话
主机写上你的 VPS IP 地址，端口写上 SSH 端口。

new
之后点击 用户身份验证，用户名：root，密码：你的 root 密码。然后点击确定

user-and-passwd
之后选择连接。

连接
然后会提示SSH安全警告，选择，接受并保存。

SSH 安全警告
这是登录成功后的界面

登陆成功
[安装 V2Ray](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E5%AE%89%E8%A3%85-v2ray)
输入下面命令回车，你可以复制过去，然后在 Xshell 界面按 Shift + Insert 即可粘贴，不能按 Ctrl + V 的。。

bash <(wget -qO- -o- https://git.io/v2ray.sh)
[安装完成](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E5%AE%89%E8%A3%85%E5%AE%8C%E6%88%90)
当你执行了上面的安装命令，并且没有错误提示的话，那么你就能看到类似下面的图片

V2Ray 脚本安装完成
脚本特意弄了一个时间显示，给反馈用来检测安装时间的…

理论上，绝大多数情况下 15秒内会安装完成

为方便你快速使用，脚本在安装完成后会自动创建一个 VMess-TCP 配置。

此时你可以复制 URL 到相关软件 (例如 v2rayN) 去测试一下是否正常使用。

如果无法正常使用，请尝试使用 v2ray add ss 添加一个 SS 来再测试一下

[V2Ray 管理面板](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#v2ray-%E7%AE%A1%E7%90%86%E9%9D%A2%E6%9D%BF)
现在可以尝试一下输入 v2ray 回车，即可管理 V2Ray

V2Ray 脚本管理面板
提示，如果你不想执行任何功能，直接按 Enter 回车退出即可。

[无法使用](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E6%97%A0%E6%B3%95%E4%BD%BF%E7%94%A8)
无法使用一般都是两种情况，一是无法连接上端口，二是客户端内核支持有问题。

如果你的 VPS 有外部防火墙，请确保你已经开放了端口

测试端口是否能连接上：

打开：https://tcp.ping.pe/

写上你的 VPS IP 跟端口；内容为 ip:端口，示例：1.1.1.1:443，然后点击 Go；或者直接回车

如果显示 successful；证明端口能连接；如果显示 failed；那是无法连接上端口。

提醒，你可以使用 v2ray ip 查看 VPS IP。

关闭防火墙，执行如下命令：

systemctl stop firewalld; systemctl disable firewalld; ufw disable

关闭防火墙之后再测试一下端口是否通，如果不通，你可能还有外部防火墙没关，必须要能连接上端口才能正常使用。

如果能连接上端口，那就继续

使用 v2ray add ss 添加一个 SS 看看能不能正常使用，如果正常使用，证明运行没有问题。

提醒，默认安装的 V2Ray 内核为最新版本

如果无法使用，可能是你客户端的内核太旧

请尝试使用不同的客户端进行测试；比如 v2rayN；v2rayNG 等

请尝试设置 VMessAEAD，某些客户端会有相关选项

某些客户端得把 额外id(alterid) 填写为 0；比如垃圾苹果那边的东西

解决方案一，请尝试将服务器端的内核版本降级

使用 v2ray update core 4.45.2 降级即可

解决方案二，升级客户端内核

备注，请尽量将客户端内核和服务器端内核保持一致！内核版本低于 5 可能会出现莫名其妙的问题

[快速入门](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)
本人的 V2Ray 脚本简化了很多流程，例如我们常用的是 (添加、更改、查看、删除) 配置，以下内容让你可以快速掌握使用

添加配置：

v2ray add -> 添加配置

v2ray add ss -> 添加一个 Shadowsocks 配置

v2ray add tcp -> 添加一个 VMess-TCP 配置

v2ray add kcpd -> 添加一个 VMess-mKCP-dynamic-port 动态端口配置

备注，使用 v2ray add 添加配置的时候，仅 *TLS 相关协议配置必须提供域名，其他均可自动化处理。

如需查看更多 add 参数用法，请查看 V2Ray 脚本说明

–

更改配置：

v2ray change -> 更改配置

v2ray change tcp -> 更改 TCP 相关配置

v2ray change tcp port auto -> 更改 TCP 相关配置的端口，端口使用自动创建，也可以使用 v2ray port tcp auto

v2ray change kcp id auto -> 更改 mKCP 相关配置的 UUID，UUID 使用自动创建，也可以使用 v2ray id tcp auto

如需查看更多 change 参数用法，请查看 V2Ray 脚本说明

–

查看配置：

v2ray info -> 查看配置

v2ray info tcp -> 查看 TCP 相关配置

v2ray info kcp -> 查看 kcp 相关配置

–

删除配置：

v2ray del -> 删除配置

v2ray del kcp -> 删除 KCP 相关配置

v2ray del tcp -> 删除 TCP 相关配置

提醒，谨慎使用 del 参数

–

非常棒！你已经掌握最常用的功能 (添加、更改、查看、删除)

add / change / info / del ： 添加、更改、查看、删除

对于绝大多数用户来说

使用 v2ray add 添加配置，使用 v2ray change v2ray info v2ray del 来 (更改、查看、删除) 配置即可。

提醒，如果只匹配到一个配置时则自动选择该配置，否则将显示匹配到的配置列表，要求选择其中一个配置
[打开 BBR 优化](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E6%89%93%E5%BC%80-bbr-%E4%BC%98%E5%8C%96)
使用：v2ray bbr 便会自动打开 BBR 优化了！非常简单方便

[mKCP](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#mkcp)
mKCP 这个东西其实就是 KCP 协议，反正你知道是能提速的就行，但是不保证都能提速，还能避免 TCP 阻断

使用方法：服务器输入 v2ray add kcp 回车，即可

备注：由于 UDP 的原因也许会被运营商 Qos，这是无解的。

还有就是使用 mKCP 会花费更多流量，请注意！

[动态端口](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E5%8A%A8%E6%80%81%E7%AB%AF%E5%8F%A3)
听说使用动态端口可能会对 ISP 封锁端口有点帮助作用。。

使用方法：服务器输入 v2ray add kcpd 回车，即可

也可以使用 v2ray add tcpd

[VMess-WS-TLS](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#vmess-ws-tls)
实现 VMess-WS-TLS 超级无敌简单，前提是要拥有一个能正常解析的域名 (并且知道怎么解析域名)

服务器输入 v2ray add ws 回车，输入域名，搞定。

[VLESS-H2-TLS](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#vless-h2-tls)
实现 VLESS-H2-TLS 超级无敌简单，前提是要拥有一个能正常解析的域名 (并且知道怎么解析域名)

服务器输入 v2ray add vh2 回车，输入域名，搞定。

备注，VLESS-H2-TLS 相比 VMess-WS-TLS，在浏览网页时有一些优势，速度是差不多的啦

[Trojan-gRPC-TLS](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#trojan-grpc-tls)
实现 Trojan-gRPC-TLS 超级无敌简单，前提是要拥有一个能正常解析的域名 (并且知道怎么解析域名)

服务器输入 v2ray add tgrpc 回车，输入域名，搞定。

和其他 *TLS 配置的速度差异？有人说快，有人说慢，你自己对比吧

[哪个传输协议好？](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E5%93%AA%E4%B8%AA%E4%BC%A0%E8%BE%93%E5%8D%8F%E8%AE%AE%E5%A5%BD)
心中无杂念，用 TCP

ISP 常作怪，用 动态端口

VPS速度不好，用 mKCP

处子之身，用 *TLS

[V2Ray 脚本说明](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#v2ray-%E8%84%9A%E6%9C%AC%E8%AF%B4%E6%98%8E)
请看：[V2Ray一键安装脚本](https://github.com/233boy/v2ray/wiki/V2Ray%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC)

哎呀，虽然脚本很好用，但是为了你能更加了解掌握各种使用技巧，还是建议看一虾吧！

[V2Ray 脚本帮助](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#v2ray-%E8%84%9A%E6%9C%AC%E5%B8%AE%E5%8A%A9)
使用：v2ray help

[反馈问题](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E5%8F%8D%E9%A6%88%E9%97%AE%E9%A2%98)
Telegram 群组：https://t.me/tg233boy

Github 反馈：https://github.com/233boy/v2ray/issues

[分享](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E5%88%86%E4%BA%AB)
如果这篇文章对你帮助的话，记得分享给你的小伙伴们哦！

[机场备用](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E6%9C%BA%E5%9C%BA%E5%A4%87%E7%94%A8)
为防止自建节点不可用，可考虑购买一个机场作为备用方案，以防止失联

机场推荐： [Just My Socks](https://justmysocks.xyz/justmysocks-v2ray/)

[Just My Socks](https://justmysocks.xyz/justmysocks-v2ray/) 是搬瓦工提供的服务，不怕跑路，非国人商家，无须担心 IP 被墙问题。

购买教程：[Just My Socks 购买及使用](https://justmysocks.xyz/justmysocks-v2ray/)

[其他](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E5%85%B6%E4%BB%96)
请勿违反国家法律法规，否则后果自负！

低调低调低调。

[结束](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B#%E7%BB%93%E6%9D%9F)
我有写少了什么吗？我这种小小白萌新看了这教程都觉得很明白了啊。

一次不会，那么就两次，还是不会，那就再来一次。可还是不会啊？大佬请收下我的膝盖。