## For windows users:
## 对于 windows用户：

#### Download the binary file of Redis here I provided:
#### 请先直接下载我已经编译好的redis二进制文件： 
https://github.com/ketoo/NoahGameFrame/wiki/software/Redis-x64-3.2.100.zip

#### or here:
#### 或者从这里下载编译:
https://github.com/ServiceStack/redis-windows


#### Create a file named: redis.bat, the content listed below:
#### 在redis的目录下，创建一个文件名字为:redis.bat 的文件，它的内容如下:

redis-server.exe "redis.windows.conf"


#### Run script: redis.bat to start redis database.
#### 运行脚本: redis.bat 来启动redis数据库


## For non-windows users:
## 对于非windoiws用户:

##### $ wget http://download.redis.io/releases/redis-5.0.8.tar.gz
##### $ tar xzf redis-5.0.8.tar.gz
##### $ cd redis-5.0.8
##### $ make

#### MODIFY PASSWORD FOR REDIS DATABASE:
#### 修改redis密码:

###### 1. Find the file named: redis.conf
###### 找到文件名字为：redis.conf的文件

###### 2. modify the password as: requirepass NoahGameFrame
###### 修改密码的地方为: requirepass NoahGameFrame

###### 3. Create a file named: redis.sh located folder redis-5.0.8, the content listed below:
###### 在redis的目录下，创建一个文件名字为:redis.sh 的文件，它的内容如下:

 ./redis-server redis.conf &


Run script: ./redis.sh to start redis database.
运行脚本: ./redis.bat 来启动redis数据库

## For cloud database service users:
## 对于使用云数据库服务的用户:

#### You can modify the URL and password to connect your cloud database.
#### 你可以直接修改redis数据库的url 和密码

_Out/NFDataCfg/Excel/Side/NoSqlServer.xlsx
![](https://github.com/ketoo/NoahGameFrame/wiki/images/tutorial/redis.png)

#### 但是在修改后，请一定要运行脚本 GenerateConfigXML.bat (GenerateConfigXML.sh) 来产生配置文件。
#### After you modified the excel file, please run the script named GenerateConfigXML.bat (GenerateConfigXML.sh)  to generate configuration files

#### more details please ref to: 
#### 更多的细节请参考:
[https://github.com/ketoo/NoahGameFrame/wiki/How-to-debug-with-unity3d](https://github.com/ketoo/NoahGameFrame/wiki/How-to-debug-with-unity3d)