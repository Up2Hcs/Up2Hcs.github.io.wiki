Welcome to the Up2Hcs.github.io wiki!
来自http://yanyd.tk/bind-tk-domain-to-github/

注册TK域名
地址，有时会抽风，注册不了，要耐心一点。

添加CNAME文件
在仓库根目录下添加一个CNAME文件，没有后缀名，里面内容为你的域名(如:test.tk), 不需要添加http/www等前缀。 ping username.github.io 记录下IP地址

添加DNSPod记录
去DNSPod注册个账号，添加域名，设置两个A记录。 分别是@和w w w，ip地址填上个步骤获取的IP地址。

设置TK域名的DNS
在Csutom DNS里，设置DNS service,添加两条记录f1g1ns1.dnspod.net和f1g1ns2.dnspod.net

漫长的等待
要全球解析生效，得等上一会了(72h)。

建议github关联vercel使用。
vercel是我用过的最好用的网站托管服务。本网站就是基于hexo引擎模板开发，托管在vercel上的。

vercel类似于github page，但远比github page强大，速度也快得多得多，而且将Github授权给vercel后，可以达到最优雅的发布体验，只需将代码轻轻一推，项目就自动更新部署了。

vercel还支持部署serverless接口。那代表着，其不仅仅可以部署静态网站，甚至可以部署动态网站，而这些功能，统统都是免费的，简直是白嫖党的福利啊！！！！！

vercel还支持自动配置https，不用自己去FreeSSL申请证书，更是省去了一大堆证书的配置，简直是懒人的福利啊啊啊有木有！

作者：叶什么子
链接：https://www.jianshu.com/p/9f67ff433d8e
来源：简书