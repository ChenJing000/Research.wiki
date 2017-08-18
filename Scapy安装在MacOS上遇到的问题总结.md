#### 1.系统权限问题

首先，如果遇到sudo无法解决的权限问题，是因为新版的MacOS对系统保护进行了加强，可以采用如下手段进行短暂调整：

重启系统并在启动过程中按下Cmd+R，进入保护模式：
打开终端，输入 csrutl disable，然后重启系统即可；
用完之后最好再重启到保护模式将该状态设置为enable。
查询当前保护状态可以使用 csrutl status 查看当前是enable还是disable。



#### 2.python版本问题

最好使用pyenv来管理，最新的需要Pyx库0.14.1，这个需要python3以上



#### 3.python镜像国内被部分屏蔽导致的安装失败

在安装时指定国内**pypi**镜像

- V2EX：[pypi.v2ex.com/simple](http://pypi.v2ex.com/simple)
- 豆瓣：[http://pypi.douban.com/simple](http://pypi.douban.com/simple)
- 中国科学技术大学：[http://pypi.mirrors.ustc.edu.cn/simple/](http://pypi.mirrors.ustc.edu.cn/simple/)
- 清华大学：[https://pypi.tuna.tsinghua.edu.cn/simple](https://pypi.tuna.tsinghua.edu.cn/simple)

指定单次安装源示例：

​	pip install <包名> -i http://pypi.v2ex.com/simple



#### 4.遇到os.chmod错误

```
os.chmod(fname,0755)
                  ^
SyntaxError: invalid token
```

这时只要使用特定pip版本安装指定版本scapy即可，例如：

```
pip3 install scapy-python3
```



#### 参考文献和链接

 1) Scapy官方文档：http://scapy.readthedocs.io/en/latest/installation.html

 2)stackoverflow：https://stackoverflow.com/questions/32138575/scapy-installation-fails-due-to-invalid-token

