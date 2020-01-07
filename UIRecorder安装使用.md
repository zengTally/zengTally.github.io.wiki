# 1.工具准备
## 1.1.Nodejs
下载地址 http://nodejs.cn/download/
(Ps:Windows系统的下载.msi)
安装过程一直下一步即可，安装完成后可以到cmd中查看下版本（--version），校验是否安装成功。
## 1.2.Chrome
自行下载安装即可，最好是用最新版本
## 1.3.Uirecorder
### 1.3.1.安装环境
1.机器上需要具备jdk，并配置好环境变量
2.需要具备.NET Framework
### 1.3.2.安装步骤
1.新建安装目录，并在cmd中进入该安装目录；（这一步也可以跳过，这样就会默认安装到用户目录下；Ps：如果新建了目录，则下文所有命令都在该目录下执行）
2.执行命令 npm install uirecorder mocha -g 
3.执行命令uirecorder init 进行配置属性设置，可以一直enter，使用默认配置
