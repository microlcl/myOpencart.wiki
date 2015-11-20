## Opencart UI定制
Opencart 的UI是指Opencart的主题模版。前台的UI显示会根据模版的不同显示不同的页面风格和布局。程序中有一个默认的主题模版。程序中的位置时：/catalog/view/theme/default/，这个Default目录里就是网店的设计。文件夹里还有image,stylesheet,template 3个目录，分别是用来存储设计图片，CSS文件，模板文件。
Opencart程序初始时只有一个默认主题模版， 若想对UI进行个性化定制，则需要重新创建一个Opencart主题模版（注意不可以在默认主题里进行修改）。新建主题的方法： [创建Opencart主题模版](http://www.yezhongqi.com/archives/466.html)
创建主题可以先将默认主题复制到新的主题模版在对模版进行修改。创建好之后现在是有两个主题模版，需要以管理员身份登陆后台－settings－edit store－General－Template 切换主题模版。
这只是一个大概的UI定制的方法，对模版的具体修改（改变颜色，布局等）在后续的学习研究中分享。

Opencart前台显示接口的程序行表：

Catalog\view\theme\your template\template\account 会员功能

-account.tpl 会员功能主页
-address.tpl 地址管理(更改,新增) 
-addresses.tpl 地址管理(列表,删除) 
-create.tpl 创建账号
-download.tpl 商品下载
-edit.tpl 编辑个人资料
-forgotten.tpl 取回密码
-history.tpl 订单记录列表
-invoice.tpl 折扣券接收处理程序
-login.tpl 登入
-newsletter.tpl 电子报订阅取消
-password.tpl 密码变更

Catalog\view\theme\your template\template\checkout 结账功能
-address.tpl 地址处理(配送,账单地址) 
-cart.tpl 浏览购物清单(购物车) 
-confirm.tpl 结账功能-最后确认
-guest_step_1.tpl 免登入结账第一步
-guest_step_2.tpl 免登入结账第二步
-payment.tpl 结账功能-选择付款方式
-shipping.tpl 结账功能-选择配送方式

Catalog\view\theme\your template\template\common 主要版面
-column_left.tpl 左栏模块加载
-column_right.tpl 右栏模块加载
-footer.tpl 页尾
-header.tpl 页首
-home.tpl 首页
-maintenance.tpl 维护中显示页
-success.tpl 成功讯息

Catalog\view\theme\your template\template\error 404错误
-not_found.tpl 无此页

Catalog\view\theme\your template\template\information 网站信息
-contact.tpl 发送信件给店家
-information.tpl 商店文章
-sitemap.tpl 网站导览

Catalog\view\theme\your template\template\mail 订单通知信
-order_confirm.tpl 订单通知信

Catalog\view\theme\your template\template\module 功能模块
-bestseller.tpl 畅销商品(侧栏) 
-bestseller_home.tpl 畅销商品(中间) 
-cart.tpl 购物清单(侧栏) 
-category.tpl 目录(侧栏) 
-featured.tpl 推荐商品(侧栏) 
-featured_home.tpl 推荐商品(中间) 
-google_talk.tpl google实时通(侧栏) 
-information.tpl 商店文章(侧栏) 
-latest.tpl 最新商品(侧栏) 
-latest_home.tpl 最新商品(中间) 
-manufacturer.tpl 品牌选单(侧栏)
-special.tpl 特价商品(侧栏) 
-special_home.tpl 特价商品(中间)

Catalog\view\theme\your template\template\product 商品功能
-category.tpl 同目录商品列表
-manufacturer.tpl 同品牌商品列表
-product.tpl 商品详细内容页
-review.tpl 商品评论
-search.tpl 搜寻功能
-special.tpl 特价商品列表