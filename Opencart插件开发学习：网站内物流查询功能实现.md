  本WIKI用于实现订单的网站内物流信息查询，需要调用第三方平台，
可能会有一些限制，但就目前看来基本满足我们的需求。

暂时只实现物流信息的查询，未实现卖家对发货后物流单号的录入功能。

### 1.首先找到调用页面
我们初步选择从订单页面进行link进入。
我们先定位修改目标文件：

    L:catalog/language/english/account/order.php

    V:catalog/view/theme/default/template/account/order_info.tpl

    C:catalog/controller/account/order.php

    M:catalog/model/account/order.php


### 2.Module部分
我们需要在DB里oc_order表里面追加两个字段来存储用户的物流信息。

logistic_com（物流公司编号）

logistic_id(物流单号)

同样在取订单信息的Moudule部分也加上这两个字段

	return array(
		......
		'logistic_com'            => $order_query->row['logistic_com'],
		'logistic_id'             => $order_query->row['logistic_id']
	);

### 3.其次再进行Language的操作
追加一个物流信息的模块title名字。

	$_['text_logistic_info']    = 'Logistic Info';

### 4.然后是Controller
把从DB取到的物流信息装载进显示模块，

	$data['logistic_com'] = $order_info['logistic_com'];
	$data['logistic_id'] = $order_info['logistic_id'];

同时也不要忘了title部分，

	$data['text_logistic_info'] = $this->language->get('text_logistic_info');

### 5.最后进行页面View端的修改
这里我们需要调用一个第三方提供的物流查询平台，接口参数有我们已经准备好的物流公司ID，物流单号，
其次是一些排序，返回类型要求之类次要的东西，最主要的是一个key，这个key需要到它的官网上申请，
要求比较严格，需要提供加载友链的网站才可以审核通过并发放这个key。

我通过私人渠道暂时拿到了一个key，如果有人需要可以跟我在ST上联系。

页面需要加入的代码如下，

	<h3><?php echo $text_logistic_info; ?></h3>
	<?php
		$typeCom = $logistic_com;//快递公司
		$typeNu = $logistic_id;  //快递单号
		
		$AppKey='xxx';
		$url ='http://api.kuaidi100.com/api?id='.$AppKey.'&com='.$typeCom.'&nu='.$typeNu.'&show=2&muti=1&order=asc';
	
		//下面这个字段该平台会验证(该平台的推广)，如果没有的话，不会返回数据，所以必须加上...
		$powered = '';
	
		if (function_exists('curl_init') == 1){
			$curl = curl_init();
			curl_setopt ($curl, CURLOPT_URL, $url);
			curl_setopt ($curl, CURLOPT_HEADER,0);
			curl_setopt ($curl, CURLOPT_RETURNTRANSFER, 1);
			curl_setopt ($curl, CURLOPT_USERAGENT,$_SERVER['HTTP_USER_AGENT']);
			curl_setopt ($curl, CURLOPT_TIMEOUT,5);
			$get_content = curl_exec($curl);
			curl_close ($curl);
		}
		print_r($get_content . '<br/>' . $powered);
	?>

### 6.OK， 实现结束
下面是效果图：

![订单物流查询](http://7xou04.com1.z0.glb.clouddn.com/Logistics%20Info.jpg)