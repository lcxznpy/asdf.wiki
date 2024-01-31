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
![langu](https://github.com/lcxznpy/asdf/assets/80241815/b5dbc577-9f52-43ea-9f75-72658799b593)

# 创建小组，为小组分配权限，wikijs的每个成员都需要分配在小组上，wikijs中权限是分配到小组上的，成员被分配在小组上才有权限
![new_group](https://github.com/lcxznpy/asdf/assets/80241815/8df31967-1116-4f83-ac7d-94af399ff102)
小组设置
![group_setting](https://github.com/lcxznpy/asdf/assets/80241815/bf4b871d-d1e1-48a4-9b8f-e2453990744e)
# 身份验证   设置用户登录方式和注册方式
![auth](https://github.com/lcxznpy/asdf/assets/80241815/369a4af5-e5a5-4e95-ac40-9763e6fe1f2a)
# 同步github仓库 
设置1
![ssh1](https://github.com/lcxznpy/asdf/assets/80241815/bb092c6f-b7de-4a9c-b62f-c5998adff154)
设置2
![ssh2](https://github.com/lcxznpy/asdf/assets/80241815/b0aae4f1-9d4d-481f-bd58-1922a574f23f)
设置3
![ssh3](https://github.com/lcxznpy/asdf/assets/80241815/b129e367-e215-4042-8e6d-8462c12dc801)




