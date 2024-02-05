[wikijs官方文档](https://docs.requarks.io/)

关于权限是如何分配的
管理员先创建一个小组，为小组分配权限，设置用户注册默认被分配到的小组，用户注册后，管理员需要先验证用户，用户才能登录，用户有着所在小组的操作权限。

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

# 创建小组，为小组分配权限
wikijs的每个成员都需要分配在小组上，wikijs中权限是分配到小组上的，成员被分配在小组上才有权限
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

# 内容展示和引用
可以在首页链接的文档引入其他文档
进入首页查看内容
![edit_front_page](https://github.com/lcxznpy/asdf/assets/80241815/b346f84b-c1b2-4a01-915e-a26238f9361a)
编辑首页引入文档
![quote](https://github.com/lcxznpy/asdf/assets/80241815/87aab2ff-4c33-4628-a45c-424bceed4842)

# wikijs大纲  
形式1:展示wikijs中当前的所有文件和文件夹列表(默认全是md)
![type1](https://github.com/lcxznpy/asdf/assets/80241815/5fe514f9-6197-4e43-8de1-0b8d93994328)
形式2:自定义展示的大纲列表    
![type](https://github.com/lcxznpy/asdf/assets/80241815/9956a423-acc9-4514-b7ac-a91a48cd8829)
按照需求，就是在形式2中添加和删除page，大纲列表中的增加和删除page，并不是直接增加和删除文件，而是删除对文件的索引，文件还是在的
# 新增page
在github仓库下添加一个md，然后wikijs每几分钟（自定义）会从github仓库拉取最新的内容
在管理员界面的导航中，可以增加和删除page
![page1](https://github.com/lcxznpy/asdf/assets/80241815/69ab4a13-512c-41d5-b8eb-53739dea6118)
在添加中选择头部区域（类似于一级标题）或链接（类似于二级标题） 
![page2](https://github.com/lcxznpy/asdf/assets/80241815/3e04c082-8ff8-425d-b69e-d61b46f551c0)
设置完成后在右上角点击应用保存设置
移动大纲中元素位置
![page3](https://github.com/lcxznpy/asdf/assets/80241815/52fddef9-1d3a-4ba8-8630-a84adc88f620)
# 删除page
在管理员界面的导航中选择元素删除后应用即可

# 注意事项
注册用户后不能第一时间登录，需要管理员验证过后才能登录
