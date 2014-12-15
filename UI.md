UI方案
=====

方案一
-----
应当完全交给视图处理，控制器只是把数据转交给视图就行了，具体排版方案完全交给视图
视图都是完整的页面，但可以间接引用公用的视图元素（这些元素对控制器不可见）

方案二
-----
局部视图，控制器按照需求将视图元素拼接成一个页面

方案三
-----
提供几个统一的模板，控制器负责将视图元素放入模板的某个位置
类似模板引擎的写法  视图元素可以细化js等辅助 便于维护
避免了每个视图页面都要编写外部引用，可以统一修改风格，只需修改公共的模板即可
```php
<!--页眉-->
<?php $this->load->view('includes/header'); ?>

<div class="index_cang">
	<div class="wrap">
		<div class="act">
			<?php $this->load->view($index); ?>
		</div>
	</div>
</div>

<!--主体内容-->
<div class="main wrap">
	<!--左边-->
	<div class="content">
		<div class="t"><?php echo $main_content_title;?></div>
		<?php $this->load->view($main_content); ?>
	</div>
	<!--/左边-->
	<!--右边-->
	<div class="sidebar">
		<p class="t"><?php echo $sidebar_title;?></p>
		<?php $this->load->view($sidebar); ?>
	</div>
	<!--/右边-->
</div>
<!--/主体内容-->

<!--页脚-->
<?php $this->load->view('includes/footer'); ?>
```
存在问题，这里echo 如果变量没有定义的话就会出错，所以每个echo前都要检查变量是否设置，可以写成tryecho函数，但也不美观