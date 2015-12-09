GetStarted
==========

1. 通过XAMPP快速搭建本地测试环境（安装后浏览器访问 `http://localhost/` ）[下载地址](https://www.apachefriends.org/zh_cn/download.html)
2. (已集成CodeIgniter3，跳过该步骤) 安装 CodeIgniter3 
    * 官网 https://codeigniter.com/ 已更新至Version 3.0.3
    * CI中国 http://codeigniter.org.cn/ Version 3.0.2
    * 视频教程 http://codeigniter.org.cn/legacy/tutorials 
    * 中文文档 http://codeigniter.org.cn/user_guide/
    * 论坛 http://codeigniter.org.cn/forums/forum.php
3. 克隆项目 **dev分支** 的代码到本地 (注意：主分支已暂停更新，务必切换到 dev 分支开发) 放在 `XAMPP/htdocs/baidut/markit` 下
4. 导入数据库
    1. 启动apache服务器和mysql数据库模块（运行安装目录下xampp_start.exe，xampp-control.exe，在XAMPP Control Panel中开启两个模块）
    2. 访问 `http://localhost/phpmyadmin/`, 新建数据库，类型`utf-8 general ci`，命名为 `markit`
    2. 导入 `src\application\sql\markit.sql`
5. （已经配置好，跳过）连接数据库， `src/application/config/database.php` 如果你对数据库设置了密码，则需要在这里填写密码
6. 访问  `http://localhost/baidut/markit/src/index.php`

仓库中已集成

* [Ion Auth 2](https://github.com/benedmunds/CodeIgniter-Ion-Auth ) is a simple and lightweight authentication library for the CodeIgniter framework 
* codeigniter语言包
    * 台湾 https://github.com/CodeIgniter-TW/CodeIgniter-Language 
    * 中文 https://github.com/yueyuzhao/codeigniter-language-chinese 