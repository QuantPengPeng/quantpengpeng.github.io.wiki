### 1. 在formspree.io注册账号并创建表单，之后我们会得到个链接如https://formspree.io/XXXXXX  
![表单创建及链接获取](images/formspree.io私信功能设置/表单创建获取链接.png)  

### 2. formspree相当于一个第三方平台帮我们把表单信息提交发送到我们指定的邮箱里，从hugo\www\themes\hugo-strata-theme\layouts\partials\contact.html中可见如下Html代码，从中可知我们需要将所得到链接中的后缀填到红框处，以实现将用户填写的表单信息post出去，并借助formspree推送到我们指定邮箱中  
![表单创建及链接获取](images/formspree.io私信功能设置/contact_html.png)  

### 3. 将所需填入的链接后缀码放置到\hugo\www\config.toml中的指定红框处，如下所示，注意我们在注册账号的时候其实是绑定了指定发送邮箱的，如我的为1983591408@qq.com：
![config_toml配置](images/formspree.io私信功能设置/config_toml.png)  

### 4. 在表单中做如下输入可见成功收到客户提交的信息了  
![发信](images/formspree.io私信功能设置/发信.png)   
![回馈](images/formspree.io私信功能设置/回馈.png)   

>参考文献：https://blog.csdn.net/weixin_40758850/article/details/93398106
