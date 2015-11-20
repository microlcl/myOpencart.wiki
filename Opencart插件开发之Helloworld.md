## 前言
  首先非常抱歉，另外最近一周一直在负责PPR里一个story，
没有太多时间来实现这个东西，偶尔转向做这个的时候，思路总是被打断，
所以这个wiki做的比较匆忙，成果非常简陋，还望大家能够理解。


如何用opencart做一个helloworld的插件，
我其实也没有什么太好的入手点，后来我想，与其去做一个意义不大的helloworld，
还不如干脆开始着手进行我们的初步目标：多商家平台插件。

经过这几天的考虑，对于这个插件在业务上如何实现，我有了个大体的概念，

## 多商家平台插件初步概念

首先，在首页上加入一个对象为商家的“登录/注册/信息展示链接”的接口，
样式可以参考既存的客户“登录/注册/信息展示链接”。
在载入网站的时候，首先从session里面判断当前用户的身份（商家/买家/游客），和状态（登录/未登录），
并且将之在页面的最顶端显示出来。

如果是买家并且是登录状态的话，目前网站对其功能可以满足我们需求，暂不考虑，
如果是游客的话，是有两个登录/注册入口的，一个指向买家，我们也不考虑。

另外一个是指向商家，这个是我们需要修改的对象，而这个又分为两种情况：

1.注册

2.登录

这两点详细分析如下。

### 注册：

首先我们来看注册的部分，注册页面我们可以参考买家注册页面，个别属性可以直接复用，
但是需要注意加入一些商家特有的信息内容，比如和付款信息相关联的商户ID，付款秘钥等等。
（留后讨论）
除了基本信息需要进行登录之外，商家的注册区别于普通用户注册一点，就是权限。
（具体权限设定请参照如下，登录）


### 登录：

如何实现商家登录之后可以操作自己商品，我是这么想的，直接通过网站管理者权限（最高权限）来创建一个用户组，
（创建方法：后台admin登录->系统设置->用户管理->用户群组->新增:用户群组名称 商家 查看权限和修改权限待定留后讨论）
所有通过上面注册产生的“商家”用户都注册到这个用户组里（目前可以手动添加用户，至于如何通过商家注册页面调用这是一个task），
这个用户组里的所有用户都是权限“有限”的admin。

对于商家使用网站的角度来讲，他们通过点击网站首页的商家登录链接，
可以直接跳转到后台（e.g. opencart/admin页面）登录界面，
输入用户名和密码后，他们可以看到左侧的导航条有如下内容:

“后台首页展示”，

“商品目录”，

“营销推广”，

“客户列表”，

“市场营销”，

“统计报表”，

“商家信息修改”

这几个链接，其他没有权限的链接全部屏蔽不显示。
这样基本上可以实现我们预期的目标，有什么不合适的地方大家可以进行讨论。



## 插件开发初步尝试

好了，上面就是实现这个插件的大概思路，

我们先来尝试一下实现最简单的主页面head部分，卖家用户登陆/注册显示这个功能，


想要修改一个页面首先要定位这个页面的代码，分别从MVCL四个方面进行变更：


### 1.模块（Module）

首页是根目录Index页面，它负责装载所有首页信息和一些共通的信息，和我们相关的有以下代码：

    // Customer

    $customer = new Customer($registry);

    $registry->set('customer', $customer);


这步是装载买家信息，调用Customer这个类来实现，我们可以模仿写一个Merchant类（卖家模块），

这里涉及到DB的访问，于是我们暂时先追加四个表，模仿customer关联的表进行创建就可以，分别为：

    merchant

    merchant_ip

    merchant_transaction

    merchant_reward

这里表的创建方法，比如merchant，

可以通过PhpMyAdmin工具点开该schema下的DB，找到customer表，选operation选项

最右边有个copy table to，给它改个名字，选上Structure Only就OK了，表中的详细项目名称变更就不说了。


这个时候我们就可以将Merchant信息加载进来了，和上面同样的代码：

    // Merchant

    $merchant = new Merchant($registry);

    $registry->set('merchant', $merchant);


PS:这里registery是opencart核心的设计模式，它是一个单例，把所有数据/模块都关联（注册）在一起的一个模块。


上面只是加载卖家模块，还有模块状态判断的代码，如下：

    // Merchant Group

    if ($merchant->isLogged()) {

	    $config->set('config_merchant_group_id', $merchant->getGroupId());

    }

### 2.语言（Language）

上面是模块加载部分，我们搭好了比较粗糙的框架，下面开始Language部分的变更了，

首先打开所有language语言包下面的header.php页面，比如：

/catalog/language/zh-CN/common/header.php

/catalog/language/english/common/header.php

里面追加变量：

    $_['text_merchantAccount']       = '卖家中心';
    
    $_['text_merchantRegister']      = '卖家注册';
    
    $_['text_merchantLogin']         = '卖家登陆';

英语版的这里就不说了，一个样。


### 3.显示(View)

打开页面文件：

catalog/view/theme/default/template/common/header.tpl

在原来会员登录的上面追加下面代码：


        &lt;li class=&quot;dropdown&quot;&gt;
		
			&lt;a href=&quot;&lt;?php echo $account; ?&gt;&quot; title=&quot;&lt;?php echo $text_merchantAccount; ?&gt;&quot; class=&quot;dropdown-toggle&quot; data-toggle=&quot;dropdown&quot;&gt;
			
				&lt;i class=&quot;fa fa-user&quot;&gt;&lt;/i&gt; 
				
				&lt;span class=&quot;hidden-xs hidden-sm hidden-md&quot;&gt;&lt;?php echo $text_merchantAccount; ?&gt;&lt;/span&gt;
				
				&lt;span class=&quot;caret&quot;&gt;&lt;/span&gt;
				
			&lt;/a&gt;
			
          &lt;ul class=&quot;dropdown-menu dropdown-menu-right&quot;&gt;
		  
            &lt;?php if ($logged) { ?&gt;
			
            &lt;li&gt;&lt;a href=&quot;&lt;?php echo $account; ?&gt;&quot;&gt;&lt;?php echo $text_merchantAccount; ?&gt;&lt;/a&gt;&lt;/li&gt;
			
            &lt;li&gt;&lt;a href=&quot;&lt;?php echo $order; ?&gt;&quot;&gt;&lt;?php echo $text_order; ?&gt;&lt;/a&gt;&lt;/li&gt;
			
            &lt;li&gt;&lt;a href=&quot;&lt;?php echo $transaction; ?&gt;&quot;&gt;&lt;?php echo $text_transaction; ?&gt;&lt;/a&gt;&lt;/li&gt;
			
            &lt;li&gt;&lt;a href=&quot;&lt;?php echo $download; ?&gt;&quot;&gt;&lt;?php echo $text_download; ?&gt;&lt;/a&gt;&lt;/li&gt;
			
            &lt;li&gt;&lt;a href=&quot;&lt;?php echo $logout; ?&gt;&quot;&gt;&lt;?php echo $text_logout; ?&gt;&lt;/a&gt;&lt;/li&gt;
			
            &lt;?php } else { ?&gt;
			
            &lt;li&gt;&lt;a href=&quot;&lt;?php echo $merchantRegister; ?&gt;&quot;&gt;&lt;?php echo $text_merchantRegister; ?&gt;&lt;/a&gt;&lt;/li&gt;
			
            &lt;li&gt;&lt;a href=&quot;&lt;?php echo $merchantLogin; ?&gt;&quot;&gt;&lt;?php echo $text_merchantLogin; ?&gt;&lt;/a&gt;&lt;/li&gt;
			
            &lt;?php } ?&gt;
			
          &lt;/ul&gt;
		  
        &lt;/li&gt;


### 4.控制（Controller）

模块,语言和显示部分已经搭建好之后，最后剩下控制的部分:

打开home的控制器：/catalog/controller/common/header.php

加上如下代码：

		//Merchant Login

		if ($this->merchant->isLogged()) {

			echo 'merchant login! need to turn to admin pages';

		} else {

			$data['text_merchantAccount'] = $this->language->get('text_merchantAccount');

			$data['text_merchantRegister'] = $this->language->get('text_merchantRegister');

			$data['text_merchantLogin'] = $this->language->get('text_merchantLogin');

		}



OK，现在我们实现了非常非常小的一部分功能，后续可以继续进行商家注册/登录这两个功能的实现（在上面3里页面上实际链接的
action：merchantRegister，merchantLogin）
