Welcome to the guotaiping.github.io wiki!
Hexo安装教程，以及排坑过程
安装过程

git安装，以及注册github
nodejs，npm安装
hexo安装
使用过程

本地初始化hexo
利用git Bash工具，将本地代码与github同步，并部署到github上
上传新的blog，开启blog之旅吧
注册github，以及git安装

注册github都不多说了，不会的，我也没有办法了，自行百度吧！作为一个程序猿git的安装我也不多叙述！！！

github设置

有了github帐号，点击左上角图标

选择new

然后

点击Create repository

这个为我们在Github上的个人blog的repository就建完了

SSH Key

这个在这里也不多介绍了，使用git必备，网上教程很多，自行百度吧

至此git以及gitHub的前期准备工作就完成了

nodejs，npm安装

如何安装就不说了，去nodejs官网下载，然后安装，然后最好设置一下环境变量，最后用git Bash试一下


$ node -v
$ npm -v
确定已经安装成功

hexo安装

上一步中npm已经安装成功，所以直接用npm去安装hexo吧，这里坑挺多的，安装的时候务必注意哦！选择一个文件夹比如Hexo，在该文件夹下Git Bash


$ npm install hexo-cli -g
以上在git Bash上个是没错的，但是如果很久没有反应是正常的，原因么，大家懂的，怎么办呢？结束上面的代码先然后


$ npm config set registry https://registry.npm.taobao.org
以上代码修改npm的安装源，选择了淘宝的NPM，这个npm是可以代替官方版本的，所以大家放心使用，再然后


$ npm install hexo-cli -g      #安装淘宝源上的hexo
本地初始化hexo

继续在git Bash上操作


$ hexo init                             #初始化hexo
$ npm install                           #安装npm
$ npm install --save hexo-deployer-git #部署插件
修改hexo根目录下的_config.yml文件

具体怎么改这里就不详细描述了，能看的上面的注释，基本也会改了！

特别提一下yml里面有个

deploy:

type: git

repository:

branch:master

repository这个要改成最上面git上建立的repository的地址哦 ，不知道的去github的setting里找到！
至此hexo在本地就搭建完成了

利用git Bash工具，将本地代码与github同步，并部署到github上


$ hexo clean    #清一下上次生成的
$ hexo g        #本地生成文件
$ hexo d        #上传并部署到github
上传新的blog，开启blog之旅吧

按照上面的一步步下去，hexo的搭建就基本完成了，要上传自己 的blog，以及如何美化blog，笔者有些个人觉得还可以的法子，后面介绍吧！