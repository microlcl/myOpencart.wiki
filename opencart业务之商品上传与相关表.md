作为管理员，用户能在后台上传各种商品：商品目录==》商品管理==》右上角，新增。
进入页面后我们可以商品添加各种属性，包括：商品品牌，商品分类，相关商品，商品图片等。
相关的表：

oc_product:主表，其中记录了商品的一些关键信息，包括商品id，商品编号，商品品牌（品牌表：oc_manufacturer,用户能在这个表里面管理各种品牌,并且将之添加给各种商品作为品牌属性），上架时间，价格，数量等。

oc_product_attribute:商品的属性，这里的属性是指商品的特性，而不是oc_product中商品的基本信息。比如数码相机的特性是有像素数量，光圈大小，手机有频幕分辨率，cpu性能等。opencart有个功能是比较商品，在进行商品比较时，就会根据这个表的数据展示每个商品自己的特性值。表中有两个外键 一个是产品id，一个是属性id（
属性组名表：oc_attribute_group_description，这个表记录了所有属性组的名字。
属性组表：oc_attribute_group，用户能创建一个熟悉组，在属性组中创建各个属性。
属性表：oc_attribute，属性和属性组的对应关系记录在这个表中。
属性表详情：oc_attribute_description，所有的属性以及描述都存在这个表中。）以及属性缩对应的值（text）。

oc_product_description:记录了商品的描述以及关键字等信息，在商品详细信息页面中会显示。

oc_product_discount:商品的折扣信息，可以在商品管理中设置折扣，如2015年1月1日到2015年1月2日买某商品满5件每件8折等。不同的用户组（
用户组表：oc_customer_group ，用户可以在这里设定不同的用户组，比如会员等级等。
用户组表述：oc_customer_group_description，用户组表的基本信息。
）能够设定不同的折扣。

oc_product_filter:产品过滤信息表，暂时没有弄清这块业务逻辑。

oc_product_image:产品图片表。

oc_product_option:产品规格选择表，比如买鞋子，在这里可以设定选择不同的尺码。（产品选项表：oc_option，在这个表里面可以选择那种选项方式比如单选，多选等。）

oc_product_option_value:给每个选项设定不同价格等熟悉的表。

oc_product_recurring:暂时不知道干啥的。

oc_product_related:用户可以在这个表中添加相关产品，以作推广或者推荐。

oc_product_reward:买某件商品的奖励，就想京东的京豆那样。

oc_product_special:用户可以在这里设定商品的特价信息，如2015年1月1日到2015年1月2日，特价秒杀，可以设定特价。

oc_product_to_category:商品的分类表，用户可以创建商品分类（
商品分类信息表：oc_category，用户所建立的分类信息都存在这个表中，包括子分类等。如分类：数码，它的子分类中有相机，那么相机的子分类：卡片相机、单反相机等。所有关联信息都由字段parent_id 来维持。在这里还可以设置分类的图片，进入相关分类以后会显示该图片。
商品分类信息描述表：oc_category_description：记录了分类的详情以及一些关键信息。
）

oc_product_to_download:下载类商品的信息。

oc_product_to_layout:

oc_product_to_store: