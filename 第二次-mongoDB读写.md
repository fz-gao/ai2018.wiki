## 第二次课 （2019年3月20日）

#### 1、在centos中安装mongoDB数据库

- 下载 : https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-rhel70-4.0.6.tgz

  下面选择一种方案：

  - 直接在linux上面下载：

    `# wget https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-rhel70-4.0.6.tgz`

  - 在windows下载完之后上传

    `# rz`   #只要敲入rz，xshell会弹出框让你选择本地文件上传，或者用xftp方式也行

- 解压指令

  ```shell
  # tar -xvzf mongodb-linux-x86_64-rhel70-4.0.6.tgz
  -x：表示抽取文件
  -v: 表示显示解压过程
  -f: 表示文件
  -z: 利用gzip解压
  ```

- 创建软连接

  `ln -s mongodb-linux-x86_64-rhel70-4.0.6 mongodb`

  

#### 2、配置mongoDB

- 执行文本放在/data/bin目录下

  ![1553129494805](第二次课 数据库读写\image\%5CUsers%5Cgsd%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5C1553129494805.png)

- 三个文件作用：

  ```
  mongod.sh #用来启动数据库服务程序
  mongod_stop.sh  # 用来关闭数据库服务
  mongo.sh  # 启动mongo客户端，用来访问数据库
  ```

- 三个文件内容

  ```properties
  一、 mongod_start.sh 文件中的内容如下：
  /data/program/mongodb/bin/mongod -f /data/conf/mongodb.conf
  
  二、 mongod_stop.sh 文件中的内容如下：
  /data/program/mongodb/bin/mongod -f /data/conf/mongodb.conf  --shutdown
  
  三、 其中mongodb.conf配置文件放置在/data/conf目录下，内容为：
  systemLog:
     destination: file
     path: "/data/logs/mongo/mongod.log"
     logAppend: true	# 每一次重启会append日志
  storage:
     journal:
        enabled: true  # 保证数据持久化可恢复
        commitIntervalMs: 100 # 默认使用WT引擎，是100ms同步journal文件数据
     syncPeriodSecs: 60  # 默认是60s，内存数据同步到文件时间周期
     dbPath: "/data/datalake/db/mongo"  # 指定数据存放位置
     wiredTiger:
        engineConfig: 
           cacheSizeGB: 0.256  # 避免这个值超过默认值50% of (RAM - 1 GB)。MongoDB同时使用这个和系统本身缓存（其他应用没有占用的所有系统缓存）
  processManagement:
     fork: true	# 使用守护模式静默运行mongod
  net:
     bindIp: 127.0.0.1,172.18.67.152  # 可以绑定多个地址或sock文件，中间用逗号隔开
     port: 49857
     # bindIpAll 默认是false，如果为真，则绑定所有IP，你必须做好防火墙和权限控制。等同于bindIp: 	 # ::和0.0.0.0
     #ssl:                     # 线上生产环境需要打开ssl
     #  mode: requireSSL
     #  PEMKeyFile: /etc/ssl/mongo/server.pem
  setParameter:
     enableLocalhostAuthBypass: false  # 本地不需要权限校验
  #security:
  #   authorization: enabled # 打开用户名授权验证
  
  
  四、 mongo.sh 文件中的内容如下：
  mongo  --host localhost --port 49857
  ```

- 更改文件为可执行文件

  `# chmod +x *.sh`

- 配置环境变量

  > 作用： 让操作系统知道你的执行文件在哪里

  执行以下指令：(不要敲入#号和指令后面的注释)

  ```
  # cd /etc/profile.d/        # 进入这个放置环境变量的目录
  # touch mongodb.sh          # 创建一个mongodb.sh文件  使用touch指令
  # vim mongodb.sh       		# 用vim打开这个文件，并且编辑
  
  需要学习vim（先自学最基本的，插入文本和退出保存）
  在mongodb.sh文件中输入如下：
  PATH=/data/program/mongodb/bin:$PATH
  
  # . mongodb.sh    			# 环境变量生效， 注意前面是有一个点号
  
  ```

- 创建相关目录

  1. 日志存放目录

     `# mkdir -p /data/logs/mongo`

  2. 数据存放目录

     `# mkdir -p /data/datalake/db/mongo`

#### 3、启动mongoDB服务

```shell
# cd /data/bin
# ./mongod_start.sh
# ps -ef | grep mongod   # 验证下程序是否启动成功
# ss -nltp | grep 49857  # 查看端口49857是否已经对外开放
```

#### 4、连接服务

使用mongo客户端连接，当然本地开发时候使用ide插件的客户端

```shell
# cd /data/bin
# ./mongo.sh  # 如果没有报错就会进入mongo的客户端，可以敲入 show dbs 查看数据库
```

#### 5、配置密码

使用客户端进入后：

https://docs.mongodb.com/manual/core/authorization/

```
use news
db.createUser(
{
    user: "user",
    pwd: "helloworld",    // 这里使用你自己的密码
    roles: [ { role: "readWrite", db: "news" } ]
    }
)
```

#### 6、重启服务

- 把上面配置文件mongodb.conf验证打开（如下，把#号去掉）

```
security:
   authorization: enabled # 打开用户名授权验证
```

- 重启（你可以自己写一个monogd_restart.sh）

```shell
# ./mongod_stop.sh
# ./mongod_start.sh
```

#### 7、重新连接服务验证

```shell
# cd /data/bin
# ./mongo.sh  
###### 进入mongoDB ######
> use admin
> db.auth("admin", "hellowrold")
> show dbs 
```

#### 8、mongoDB的基本指令

记住：增删改查指令

查阅链接：http://www.mongoing.com/docs/tutorial/query-documents.html

#### 6、python程序的增删改查

在本地电脑安装pymongo模块，如果用jupyter notebook

```
!pip install pymongo

显示：
Collecting pymongo
  Downloading https://files.pythonhosted.org/packages/10/35/f081e8f16cb357cc1e082743fed98fb699f3b9f215addc1b4b8bd1b58472/pymongo-3.7.2-cp37-cp37m-win_amd64.whl (311kB)
Installing collected packages: pymongo
Successfully installed pymongo-3.7.2
```

如果使用IDE比如pycharm，可以使用插件安装方式

- 配置获取mongoDB client

  仅供参考

  ```python
  import ssl
  import configparser
  from pymongo import MongoClient
  import os,sys
  
  class MongoDBClient:
      def __init__(self):
          # 初始化配置，设置Desired Capabilities参数
          # current_dir = os.path.dirname(os.path.abspath(__file__))
          # conf = configparser.ConfigParser()
          self.client = MongoClient(host='xxx.xxx.xxx.xxx',
                                    port=49857,
                                    username='user',
                                    password='helloworld',
                                    authSource='news',
                                    # ssl=conf.getboolean('db', 'ssl'),
                                    # ssl_cert_reqs=ssl.CERT_REQUIRED,
                                    # ssl_ca_certs='E:\\workspace\\video-spider\\src\\resources\\ca.pem',
                                    minPoolSize = 2
                                    )
  
  
  mongodb_client = MongoDBClient().client
  ```

- 新增数据

  仅供参考

  ```python
   with open(filename, encoding='UTF-8') as f:
      html = f.read()
      doc = pq(html)
      ul_list = doc('ul[class=""]').items()
      output = {}
      
      for ul in ul_list:
          try:
              title = ul.find("li[class='poster'] img").attr['alt']
              rating = ul.find("li[class='rating']").text()
              output[title] = eval(rating)
          except NameError:
              continue
  
  mongodb_client[db][collection].insert_one(output)
  ```

- 删除数据

   //TODO:

- 查询数据

  //TODO:

- 修改数据

  //TODO: