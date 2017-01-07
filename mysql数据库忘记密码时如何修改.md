**工具/条件**
mysql数据库
cmd命令行

**方法**
1.打开cmd命令提示符，进入上一步mysql.exe所在的文件夹。
2.输入命令 mysqld --skip-grant-tables(在输入此命令之前现在任务管理器结束mysqld.exe进程，确保mysql服务器端已结束运行。)，回车，此时就跳过了mysql的用户验证。
3.此时可以再打开一个新的命令行。然后直接输入mysql，不需要带任何登录参数直接回车就可以登录数据库。
4.输入show databases;以此验证数据库是否能成功登录。
5.找到mysql数据库中的user表。
6.select user.host,password from user;查看账户信息。
7.更改root密码，输入update user set password=password('123456') where user='root' and host='localhost';
8.退出命令行，重启mysql数据库，用新的密码尝试登录以此验证密码是否更改成功。