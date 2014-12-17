新建文件注意用utf-8 without DOM 编码，可以用notepad++调整编码


视图编写规范
-----------

通过模板显示数据 
```php
$data['title'] = '网页title，如果有主体会显示到页面主体部分'; 
$data['main_content'] = '主体视图文件名';
$data['sidebar'] = '侧边栏视图文件名';

$this->load->view('includes/template', $data);
```

 * html中插入php时 php使用短标签写法
    * 变量输出`<?=$var?>`
    * 控制语句使用PHP流程替代语法`if: elseif: else: endif;`
    * 数据库项目输出采用`<?php foreach($query->result() as $row): ?>` 的形式
 * 网址的可移植问题，视图中提供的内部链接用CI的URL辅助函数编写
    * 资源链接，如图片，js代码等的引用`<?=base_url('img/logo.png')?>`
    * 用户操作链接，即转入某控制器`<?=site_url('控制器名/方法名')?>`
    * 不要使用php一部分html一部分的写法`<?php echo base_url();?>img/logo.png`