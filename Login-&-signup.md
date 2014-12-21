非登陆用户相关操作无法执行是不友好的，更好的方案是为游客提供和用户相同的视图，但是操作涉及登陆用户时，则转入登陆页面，用户登陆后，可以自动跳转回原来的页面。

```php
<?php
class User extends CI_Controller {
    public function __construct() {
        parent::__construct();
        /*判断是否登录，判断当前URL是否是auth/login*/
        if ( ! $this->tank_auth->is_logged_in()
                && ( $this->router->fetch_class() != 'auth' && $this->router->fetch_method() != 'login'))
        {
            $redirect = $this->uri->uri_string();
        
            if ( $_SERVER['QUERY_STRING'])
            {
                $redirect .= '?' . $_SERVER['QUERY_STRING'];
            }
            /*跳转到用户登陆页面，指定Login后跳转的URL*/
            redirect('auth/login?redirect='.$redirect);
        }    
    }
    function login()
    {

        if ($this->tank_auth->is_logged_in()) {                                    // logged in
            redirect('/');

        } else {
            //other codes here......
            /*判断是否有redirect信息*/
            $data['redirect'] = isset($_GET['redirect']) ? $_GET['redirect'] : '/';

            if ($this->form_validation->run()) {                                // validation ok
                if ($this->tank_auth->login(
                        $this->form_validation->set_value('login'),
                        $this->form_validation->set_value('password'),
                        $this->form_validation->set_value('remember'),
                        $data['login_by_username'],
                        $data['login_by_email'])) {                                // success
                    redirect($data['redirect']);

                } else {
                    //error handling
                }
            }
            $this->load->view("login_form")
        }
    }
}
```
Note: 在login_form中需要注意，提交表单的form地址：
`echo form_open(site_url("/auth/login?redirect=".$redirect));`
在login_form中需要注意，提交表单的form地址：
`echo form_open(site_url("/auth/login?redirect=".$redirect));`


代码参考 http://www.nowamagic.net/librarys/veda/detail/1935