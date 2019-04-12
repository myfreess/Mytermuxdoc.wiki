
关于Termux的常见问题解答。

该怎么安装应用?

+ Termux使用Debian的包管理工具`apt`管理 应用包。也有很多在命令行中很实用的Python/ruby/node模块可以用pip/gem/npm安装。因 此，应该学会使用上述包管理工具。

Android4.0/IOS可以装Termux吗?

+ Termux运行于Android 5.0+。如果想在IOS 上运行Linux应用包，`ISH`是一个较好的选择。

Termux有图形应用吗?

+ Termux上运行的应用包多半是CLI应用，只 有少数GUI应用。顺便一说，Termux的默认shell是Bash。

Termux不能读写`/sdcard`下的文件……

+ Android的`/sdcard`目录非常特殊，此目录内文件的属主和权限无法更改，要让Termux内的应用有权限读取`/sdcard`目录下的文件， 应该在Termux会话中执行`termux-setup-storage`,或者在Android的授权管理中手动为Termux开启文件读写权限。

有Termux教程吗?

+ Termuxwiki是最好的Termux文档:https://wiki.termux.com/wiki/Main_Page
+ 国光的文档则更倾向于教程:http://www.freebuf.com/geek/170510.html
+ 真的什么都不会，就读这个:https://github.com/breathiness/learn-termux

插件安装失败……

+ 一定要保证主应用与插件签名一致。所以请从F-droid下载Termux主应用和插件。

`[Process completed - press Enter]`

请看[Termux.md](https://github.com/myfreess/Mytermuxdoc/wiki/Termux)

