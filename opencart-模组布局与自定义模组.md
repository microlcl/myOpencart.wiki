代码部分可能有点乱，可在点击Edit Page查看 

1.了解模组

OpenCart是一个以模组为基础的系统，使用户能够轻松地扩展他们需要的功能。OpenCart默认有一些模组，可以快速、轻松地设置他们。
查看模组：后台-扩展功能-模组管理。模组管理页面中有些是默认安装的，有些未安装。点击右侧的‘+’按钮可以安装模组，然后点击编辑按钮设置模组参数和状态。

2.布局

已经安装并且状态为‘启用’的模组则可以在页面布局中将有效的模组放置在页面中。
查看布局：后台-规划设计-布局。进入布局页面后会出现前台的所有页面，点击‘编辑’进入某一页面布局编辑可以添加修改模组。

3.自定义编写一个模组

通过研究现有模组与布局的实现过程，我自己编写了一个测试模组，具体没有什么实现意义，不过可以对这个过程有一个直观的了解。我大概把实现的步骤记录一下。

首先添加language，我默认用中文，所以我在admin-language-chinese-module下新建了一个my_module.php 。 代码如下：

<?php
$_['heading_title']    = '我的模板';

$_['text_module']      = '模组';

$_['text_success']     = '成功: 已修改my_module模组！';

$_['entry_status']     = '状态';

然后在admin-controller-module下新建了一个文件my_module.php：

<?php
class Controllermodulemymodule extends Controller {
	public function index() {
		$this->load->language('module/my_module');
		
		$this->document->setTitle($this->language->get('heading_title'));
		
		$this->load->model('setting/setting');
		
		if (($this->request->server['REQUEST_METHOD'] == 'POST') && $this->validate()) {
			$this->model_setting_setting->editSetting('my_module', $this->request->post);
		
			$this->session->data['success'] = $this->language->get('text_success');
		
			$this->response->redirect($this->url->link('extension/module', 'token=' . $this->session->data['token'], 'SSL'));
		}
		
		$data['heading_title'] = $this->language->get('heading_title');
		$data['entry_status'] = $this->language->get('entry_status');
		$data['text_enabled'] = $this->language->get('text_enabled');
		$data['text_disabled'] = $this->language->get('text_disabled');
		
		$data['action'] = $this->url->link('module/my_module', 'token=' . $this->session->data['token'], 'SSL');
		
		$data['cancel'] = $this->url->link('extension/module', 'token=' . $this->session->data['token'], 'SSL');
		
		if (isset($this->request->post['my_module_status'])) {
			$data['my_module_status'] = $this->request->post['my_module_status'];
		} else {
			$data['my_module_status'] = $this->config->get('my_module_status');
		}
		
		
		$data['header'] = $this->load->controller('common/header');
		$data['column_left'] = $this->load->controller('common/column_left');
		$data['footer'] = $this->load->controller('common/footer');
		$this->response->setOutput($this->load->view('module/my_module.tpl', $data));
	}
	protected function validate() {
		if (!$this->user->hasPermission('modify', 'module/account')) {
			$this->error['warning'] = $this->language->get('error_permission');
		}
	
		return !$this->error;
	}
}

然后在admin-view-template-module下新建my_module.tpl 。并写入如下代码：

<?php echo $header; ?><?php echo $column_left; ?>
<div id="content">
  <div class="page-header">
    <div class="container-fluid">
      <div class="pull-right">
        <button type="submit" form="form-account" data-toggle="tooltip" class="btn btn-primary"><i class="fa fa-save"></i></button>
        <a href="<?php echo $cancel; ?>" data-toggle="tooltip" class="btn btn-default"><i class="fa fa-reply"></i></a></div>
      <h1><?php echo $heading_title; ?></h1>
    </div>
  </div>
  <div class="container-fluid">
    <div class="panel panel-default">
      <div class="panel-body">
        <form action="<?php echo $action; ?>" method="post" enctype="multipart/form-data" id="form-account" class="form-horizontal">
          <div class="form-group">
            <label class="col-sm-2 control-label" for="input-status"><?php echo $entry_status; ?></label>
            <div class="col-sm-10">
              <select name="my_module_status" id="input-status" class="form-control">
                <?php if ($my_module_status) { ?>
                <option value="1" selected="selected"><?php echo $text_enabled; ?></option>
                <option value="0"><?php echo $text_disabled; ?></option>
                <?php } else { ?>
                <option value="1"><?php echo $text_enabled; ?></option>
                <option value="0" selected="selected"><?php echo $text_disabled; ?></option>
                <?php } ?>
              </select>
            </div>
          </div>
        </form>
      </div>
    </div>
  </div>
</div>

这时当我重新登录后台查看模组时会发现模组列表中会出现我新建的模组，点击安装会将我新建的模组信息插入到oc_extension表中。点击编辑后显示

的页面就是在view层添加的my_module.tpl页面。将状态改为启用并保存，这时会把编辑的模组信息保存在oc_setting表中。

现在我们在布局页面中已经可以将新建的模组添加到前台页面中了， 但是我们还没有写这个模组的前台显示页面，所以现在刷新前台页面的话估计会报

错（没尝试...）。下面是前台方面的修改。

还是应该先在catalog-language-chinese下新建对应的文件，不过我暂时只要做一个简单的Hello World模组。所以省略这一步。

然后在catalog-controller-module下新建my_module.php。我在这里暂时不做业务处理，只返回页面：

<?php
class Controllermodulemymodule extends Controller {
	public function index() {
		if (file_exists(DIR_TEMPLATE . $this->config->get('config_template') . '/template/module/my_module.tpl')) {
			return $this->load->view($this->config->get('config_template') . '/template/module/my_module.tpl');
		} else {
			return $this->load->view('default/template/module/my_module.tpl');
		}
	}
}

然后在catalog-view-theme-default（或者其他自定义模板）-module下新建my_module.tpl。这里我只做了一个Hello World的显示：

<div style="background:blue; height:50px;">
<h2>Hello World!</h2>
</div>

这样我就完成了一个模组制作的全过程，然后我在布局页面中对Home页面进行编辑，将my_module添加到页面里，位置设为右列。这样刷新前台首页后就能看到新建的模组了。



