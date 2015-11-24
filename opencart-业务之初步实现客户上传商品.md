在opencart 项目中，能够上传商品的只有后台的管理员，客户是不允许对商品信息做任何改动的。

但是在opencart的后台，管理员能够创建用户组，并且给用户组分配各种权限。那么为了实现我们的需求，我们可以在后台新建一个用户组，这个用户组仅仅有上传商品的权限，在客户注册成为会员时，给客户直接开通管理员账号，并且将账号加入这个用户组赋予其上传商品的权限，然后在主页的header上添加一个跳转到后台管理的url，那么我们的这个需求就基本解决了。

由于opencart的oc_product表没有商品上传者的的表示，因此在oc_product表中我们要加入一个uploader字段（int 长度11 不为空），来记录商品的上传者是谁。这样我们就基本解决了客户查看、管理自己上传的商品的问题。

**1.首先，用admin登陆后台，在后台创建一个名为common_vendor的用户组：**

系统设置=>用户管理=>用户群组=>新建
群组名：common_vendor
群组查询权限：
catalog/manufacturer （品牌管理）
catalog/option （商品选项管理，比如鞋子的码数、衣服的码数等）
catalog/product （商品管理）
common/filemanager（文件管理，用户上传商品的图片等）
群组修改权限：同群组查询权限。

**2.创建用户组完以后，我们需要修改客户注册账号的代码，给客户注册的同时开通有上传商品权限的管理员账号。**

修改catalog/model/account/customer.php addCustomer方法，在$customer_id = $this->db->getLastId();上面添加如下代码：

$query_user_group_id = $this->db->query("SELECT USER_GROUP_ID FROM " . DB_PREFIX . "user_group where name='common_vendor'");  //查询名为common_vendor的用户组id
$this->db->query("INSERT INTO " . DB_PREFIX . "user SET user_group_id = '" . (int)$query_user_group_id->row['USER_GROUP_ID'] . "', firstname = '" . $this->db->escape($data['firstname']) . "', lastname = '" . $this->db->escape($data['lastname']) . "', email = '" . $this->db->escape($data['email']) . "', salt = '" . $this->db->escape($salt = token(9)) . "', password = '" . $this->db->escape(sha1($salt . sha1($salt . sha1($data['password'])))) . "', ip = '" . $this->db->escape($this->request->server['REMOTE_ADDR']) .  "', date_added = NOW(), status = '1',username = '". $this->db->escape($data['email']) ."'");   //将用户信息加入管理员表，并加入common_vendor 群组


**3.在后台修改产品的添加和展示逻辑：**

修改admin/model/catalog/product.php ：
addProduct方法中，$product_id = $this->db->getLastId(); 上面一行改为：$this->db->query("INSERT INTO " . DB_PREFIX . "product SET model = '" . $this->db->escape($data['model']) . "', sku = '" . $this->db->escape($data['sku']) . "', upc = '" . $this->db->escape($data['upc']) . "', ean = '" . $this->db->escape($data['ean']) . "', jan = '" . $this->db->escape($data['jan']) . "', isbn = '" . $this->db->escape($data['isbn']) . "', mpn = '" . $this->db->escape($data['mpn']) . "', location = '" . $this->db->escape($data['location']) . "', quantity = '" . (int)$data['quantity'] . "', minimum = '" . (int)$data['minimum'] . "', subtract = '" . (int)$data['subtract'] . "', stock_status_id = '" . (int)$data['stock_status_id'] . "', date_available = '" . $this->db->escape($data['date_available']) . "', manufacturer_id = '" . (int)$data['manufacturer_id'] . "', shipping = '" . (int)$data['shipping'] . "', price = '" . (float)$data['price'] . "', points = '" . (int)$data['points'] . "', weight = '" . (float)$data['weight'] . "', weight_class_id = '" . (int)$data['weight_class_id'] . "', length = '" . (float)$data['length'] . "', width = '" . (float)$data['width'] . "', height = '" . (float)$data['height'] . "', length_class_id = '" . (int)$data['length_class_id'] . "', status = '" . (int)$data['status'] . "', tax_class_id = '" . (int)$data['tax_class_id'] . "', sort_order = '" . (int)$data['sort_order'] . "', date_added = NOW(), uploader = ".$this->session->data[user_id]);    //添加uploader字段，以区分上传者。

getProducts方法，在$sql .= " GROUP BY p.product_id";这句上面加入：
if(!empty($this->session->data['user_id'])){
			$query_user_group_id = $this->db->query("SELECT user_group_id FROM ". DB_PREFIX ."user WHERE user_id = '". $this->session->data['user_id'] ."'");
			$user_group_id = $query_user_group_id->row['user_group_id'];
			if($user_group_id != 1){
				$sql .= "AND p.uploader = '". $this->session->data['user_id'] ."'";
			}
		}
//检查管理员分组来区别查询结果，客户只允许查看自己上传的商品，管理员可以查询所有的商品。

**4.在header中添加跳转到后台的链接**

修改catalog/view/theme/default/template/common/header.tpl 53行下面添加：
<li><a href="<?php echo $upload; ?>"><?php echo $text_sell; ?></a></li> //跳转链接

catalog/language/zh-CN/common/header.php 在语言文件中添加：
$_['text_sell']='我有好货';
英文语言文件一样。

catalog/controller/common/header.php 第71行下面添加：
$data['text_sell'] = $this->language->get('text_sell'); //加载language 
 第87行下面添加：
$data['upload'] = 'admin';  //跳转路径

这样我们就基本满足客户上传商品的需求了，但是后台有很多信息是不应该展示给客户的，在展示的逻辑上还需要进行修改。有什么问题或者疑问大家可以提出来，一起探讨，谢谢！
