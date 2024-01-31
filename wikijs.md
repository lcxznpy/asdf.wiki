docker pull 镜像命令
```
docker pull ghcr.io/requarks/wiki:2.5
```
docker 开启容器  运行在8080端口上   需要保证数据库服务是开启的
```
docker run -d -p 8080:3000 --name wiki --restart unless-stopped -e "DB_TYPE=<数据库类型>" -e "DB_HOST=<ip地址>" -e "DB_PORT=<端口号>" -e "DB_USER=<user_name>" -e "DB_PASS=<password>" -e "DB_NAME=<db_name>" ghcr.io/requarks/wiki:2.5
```
# 初始化
容器创建成功后，访问8080端口，第一次访问需要注册一个管理员的账号，按要求输入账号和密码注册
后直接进去管理员界面
# 设置语言
在左侧栏中选择locale，后修改语言，具体步骤如下


