<div class="title">
    <h1>单点登录SSO</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">权限管理</h2>
    <div class="block">
        大部分系统都需要登录及权限管理功能 <a href="gettingStarted-demo#index">综合演示中有使用示例</a><br>
        该单点登录便是集成这两大功能并且实现统一登录登出状态的同步<br>
        这个模块可以独立部署, 也可通过扩展对接LDAP, 实现帐号全局管理<br>
        <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/sso.png" style="width: 100%;">
        <ol>
            <li>系统对接时有两种方式, 接口对接 和 跳转对接, 配置 _of.sso 修改对应参数</li>
            <li>该模块同时拥有用户管理及权限管理 <font color="red">访问路径 OF_URL/include/of/index.php?c=of_base_sso_main&amp;a=index 自动创建数据库</font> 帐号 admin 密码 123456</li>
            <li>包含对&quot;用户&quot;, &quot;域名&quot;, &quot;角色&quot;, &quot;权限&quot;的&quot;添加(xxxAdd)&quot;, &quot;修改(xxxMod)&quot;, &quot;删除(xxxDel)&quot;, &quot;冻结(xxxIce)&quot; 四个功能</li>
            <li>四个功能可以如上图在对应的角色中用json和RegEx来自定义权限范围,其中&quot;name&quot;为分页中的数据键,还包含如下信息</li>
        </ol>
        <pre class="block">
用户&nbsp;:&nbsp;用户ID(id)&nbsp;帐号(name)&nbsp;昵称(nick)&nbsp;标签(lable)
域名&nbsp;:&nbsp;域名ID(id)&nbsp;帐号(name)&nbsp;简称(note)
角色&nbsp;:&nbsp;角色ID(id)&nbsp;键值(name)&nbsp;名称(lable)
权限&nbsp;:&nbsp;权限ID(id)&nbsp;键值(name)&nbsp;名称(lable)

权限演示&nbsp;:
{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;packMod&quot;&nbsp;:&nbsp;{&quot;range&quot;:[{&quot;name&quot;:&quot;/^oa/&quot;,&nbsp;&quot;lable&quot;:&quot;/^oa/&quot;}]},&nbsp;&nbsp;&nbsp;&nbsp;//只能编辑键值为&quot;oa&quot;开头&nbsp;<font color="red">并且</font>&nbsp;名称为&quot;oa&quot;开头&nbsp;的角色
&nbsp;&nbsp;&nbsp;&nbsp;&quot;funcMod&quot;&nbsp;:&nbsp;{&quot;range&quot;:[{&quot;name&quot;:&quot;/^oa/&quot;},&nbsp;{&quot;name&quot;:&quot;/^oa/&quot;}]}&nbsp;&nbsp;&nbsp;&nbsp;//只能编辑键值为&quot;oa&quot;开头&nbsp;<font color="red">或者</font>&nbsp;名称为&quot;oa&quot;开头&nbsp;的角色
}
</pre>
    </div>
    <h2 class="bottomBorder arguement">接口对接</h2>
    <div class="block">
        <ol>
            <li>&quot;接口对接&quot; 方式要将<font color="red">权限管理中将域名帐号设为&quot;前后台对接&quot;</font></li>
            <li>&quot;接口对接&quot; 方式可以自定义登录界面, 但会泄漏密码给对接平台</li>
        </ol>
        <pre>
&lt;?php
if&nbsp;($temp&nbsp;=&nbsp;of_base_sso_tool::check(true))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;登录帐号:&nbsp;&#039;,&nbsp;$temp,&nbsp;&quot;&lt;br&gt;\n&quot;;
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;拥有权限:&nbsp;&#039;,&nbsp;of_base_sso_tool::role(&#039;test&#039;)&nbsp;?&nbsp;&#039;有权&#039;&nbsp;:&nbsp;&#039;无权&#039;,&nbsp;&quot;&lt;br&gt;\n&quot;;
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;后台退出:&nbsp;&#039;,&nbsp;of_base_sso_tool::logout();
//未登录
}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;后台登录:&nbsp;&#039;;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;//登录帐号
&nbsp;&nbsp;&nbsp;&nbsp;$temp&nbsp;=&nbsp;of_base_sso_tool::login(array(&#039;user&#039;&nbsp;=&gt;&nbsp;&#039;admin&#039;,&nbsp;&#039;pwd&#039;&nbsp;=&gt;&nbsp;&#039;123456&#039;));
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;($temp&nbsp;===&nbsp;true)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;成功&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;else&nbsp;if&nbsp;($temp&nbsp;===&nbsp;false)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;失败&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;错误&#039;;&nbsp;print_r($temp);
&nbsp;&nbsp;&nbsp;&nbsp;}
}
</pre>
    </div>
    <h2 class="bottomBorder arguement">跳转对接(推荐)</h2>
    <div class="block">
        <ol>
            <li>&quot;跳转对接&quot; 方式安全快速,所有登录均在SSO系统中完成</li>
            <li>&quot;跳转对接&quot; 方式不需要额外权限,但所有修改功能会受限制</li>
        </ol>
        <pre>
&lt;?php
if&nbsp;($temp&nbsp;=&nbsp;of_base_sso_tool::check(false))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;登录帐号:&nbsp;&#039;,&nbsp;$temp,&nbsp;&quot;&lt;br&gt;\n&quot;;
&nbsp;&nbsp;&nbsp;&nbsp;//echo&nbsp;&#039;拥有权限:&nbsp;&#039;,&nbsp;sso::role(&#039;demo&#039;)&nbsp;?&nbsp;&#039;有权&#039;&nbsp;:&nbsp;&#039;无权&#039;,&nbsp;&quot;&lt;br&gt;\n&quot;;
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;后台退出:&nbsp;&#039;,&nbsp;of_base_sso_tool::logout();
//未登录
}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//跳转登录
&nbsp;&nbsp;&nbsp;&nbsp;header(&#039;Location:&nbsp;&#039;&nbsp;.&nbsp;of_base_sso_tool::login());
}
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        内置方法
        <span class="fontSize"><a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/ssoSdk.zip" target="_blank">下载php单文件封装包</a></span>
    </h2>
    <div class="block">
        <h4 class="arguement">of_base_sso_tool::check($isApi = true, $space = &#039;&#039;)<span>检查登录状态</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">isApi<span>bool</span></div>
            登录类型, false = 跳转登录, true = 接口登录
            <div class="arguement bottomBorder">space<span>string</span></div>
            验证的空间, 指定时会更改默认空间, 默认default
        </div>
        <pre>&lt;?php
of_base_sso_tool::check();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//已登录返回登录帐号&nbsp;未登录返回false
</pre>
    </div>
    <div class="block">
        <h4 class="arguement">of_base_sso_tool::login($args = &#039;&#039;, $space = &#039;&#039;)<span>登录用户</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">args<span>null string true array</span></div>
            null   = 验证当前用户是否登录<br>
            string = 生成跳转模式下跳转的连接<br>
            array  = 接口模式下的登录帐号 <font color="red">需要 &quot;接口对接&quot; 权限</font> {
                &quot;user&quot; : 用户名
                &quot;pwd&quot;  : 登录密码
            }
        </div>
        <div class="box">
            <div class="arguement bottomBorder">space<span>string</span></div>
            指定空间, 默认使用&quot;default&quot;或check设置的值
        </div>
        <pre>&lt;?php
of_base_sso_tool::login();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//true=成功,false=失败,数组=出错{&quot;state&quot;&nbsp;:&nbsp;状态码,&nbsp;&quot;msg&quot;&nbsp;:&nbsp;错误信息}
</pre>
    </div>
    <div class="block">
        <h4 class="arguement">of_base_sso_tool::logout($space = &#039;&#039;)<span>退出登录用户</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">space<span>string</span></div>
            指定空间, 默认使用&quot;default&quot;或check设置的值
        </div>
        <pre>&lt;?php
of_base_sso_tool::logout();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//已登录&nbsp;true&nbsp;未登录&nbsp;false
</pre>
    </div>
    <div class="block">
        <h4 class="arguement">&amp;of_base_sso_tool::user($key = null, $space = &#039;&#039;)<span>获取当前登录用户信息</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">key<span>null string</span></div>
            null = 返回完整的用户信息<br>
            string = 指定返回的信息 &quot;user&quot;=SSO中的用户ID, &quot;name&quot;=用户名, &quot;role&quot;=角色权限包
        </div>
        <div class="box">
            <div class="arguement bottomBorder">space<span>string</span></div>
            指定空间, 默认使用&quot;default&quot;或check设置的值
        </div>
        <pre>&lt;?php
/**
&nbsp;*&nbsp;null=未登录,&nbsp;数组=登录结构&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;user&quot;&nbsp;&nbsp;&nbsp;:&nbsp;SSO中的用户ID
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;&nbsp;&nbsp;:&nbsp;用户名
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;nick&quot;&nbsp;&nbsp;&nbsp;:&nbsp;用户昵称
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;notes&quot;&nbsp;&nbsp;:&nbsp;用户备注
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;role&quot;&nbsp;&nbsp;&nbsp;:&nbsp;角色权限包,&nbsp;如果登录了存在&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;allow&quot;&nbsp;:&nbsp;允许访问接口,当获取拥有权限时存在&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pack&quot;&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;角色名&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;角色自带的数据
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{功能名1:功能名1,&nbsp;功能名2:功能名2...}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;功能名&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;功能自带的数据
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;deny&quot;&nbsp;&nbsp;:&nbsp;拒绝访问接口,当获取没有权限时存在&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pack&quot;&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;角色名&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;角色自带的数据
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{功能名1:功能名1,&nbsp;功能名2:功能名2...}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;功能名&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;功能自带的数据
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;}
&nbsp;*/
of_base_sso_tool::user();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//已登录&nbsp;返回详细数据&nbsp;未登录&nbsp;null
</pre>
    </div>
    <div class="block">
        <h4 class="arguement">of_base_sso_tool::role($role, $space = &#039;&#039;)<span>验证权限</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">role<span>string</span></div>
            验证权限的键值 <font color="red">推进使用 类名::方法@定位 的方式</font>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">space<span>string</span></div>
            指定空间, 默认使用&quot;default&quot;或check设置的值
        </div>
        <pre>&lt;?php
of_base_sso_tool::role(&#039;testRole&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//有权true&nbsp;无权false
</pre>
    </div>
    <div class="block">
        <h4 class="arguement">of_base_sso_tool::func($func, $data = array(), $space = &#039;&#039;)<span>集成功能 <font color="red">需要 &quot;接口对接&quot; 权限</font></span></h4>
        <div class="box">
            <div class="arguement bottomBorder">func<span>string</span></div>
            功能名
        </div>
        <div class="box">
            <div class="arguement bottomBorder">data<span>array</span></div>
            对应功能的数据参数
        </div>
        <div class="box">
            <div class="arguement bottomBorder">space<span>string</span></div>
            指定空间, 默认使用&quot;default&quot;或check设置的值
        </div>
        <pre>&lt;?php
/**
&nbsp;*&nbsp;功能参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;getUser&quot;&nbsp;:&nbsp;获取用户数据&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;user&quot;&nbsp;:&nbsp;要获取的用户
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;setUser&quot;&nbsp;:&nbsp;修改用户数据时&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;user&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;要修改的用户,可以按照&nbsp;oAnswer&nbsp;oPwd&nbsp;space&nbsp;三个任意条件修改数据
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;space&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;按照当前用户修改数据
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;oPwd&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;按照密码修改数据
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;oAnswer&quot;&nbsp;&nbsp;:&nbsp;按照回答修改数据
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pwd&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;密码
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;nick&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;昵称
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;notes&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;用户备注
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;state&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;可用状态,0=冻结,1=启用
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;question&quot;&nbsp;:&nbsp;问题
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;answer&quot;&nbsp;&nbsp;&nbsp;:&nbsp;回答
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;addUser&quot;&nbsp;:&nbsp;添加用户数据时&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;user&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;要添加的用户
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pwd&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;密码
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;nick&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;昵称
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;notes&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;用户备注
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;state&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;可用状态,0=冻结,1=启用
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;question&quot;&nbsp;:&nbsp;问题
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;answer&quot;&nbsp;&nbsp;&nbsp;:&nbsp;回答
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;}
&nbsp;*&nbsp;返回结构&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;getUser&quot;&nbsp;:&nbsp;获取用户数据&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;state&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;200
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;用户名
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;nick&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;昵称
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;notes&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;用户备注
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;question&quot;&nbsp;:&nbsp;问题
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;setUser&quot;&nbsp;:&nbsp;修改用户数据时&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;state&quot;&nbsp;:&nbsp;200
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;msg&quot;&nbsp;&nbsp;&nbsp;:&nbsp;操作成功
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;addUser&quot;&nbsp;:&nbsp;添加用户数据时&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;state&quot;&nbsp;:&nbsp;200
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;msg&quot;&nbsp;&nbsp;&nbsp;:&nbsp;操作成功
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;}
&nbsp;*/
print_r(of_base_sso_tool::func(&#039;getUser&#039;,array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//获取用户找回信息
&nbsp;&nbsp;&nbsp;&nbsp;&#039;user&#039;&nbsp;=&gt;&nbsp;&#039;admin&#039;
)));
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        底层接口
        <span class="fontSize">请求参数均为GET</span>
    </h2>
    <div class="block">
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_main&amp;a=index<span>跳转对接: 用户登录</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">referer</div>
            登录成功后回调地址
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
            <div class="arguement bottomBorder">role</div>
            获取权限(0=不获取权限, 1=拥有的权限, 2=没有的权限, 3=所有的权限)
            <div class="arguement bottomBorder">check</div>
            校验信息(如: 当前SESSION的md5, 有此值返回数据将带有md5字段, 获取 role 必须的选项)
            <div class="arguement bottomBorder">notify</div>
            回调路径(当 space 的帐号登录或退出时, 会调用此帐号通知回调)
            <div class="arguement bottomBorder">cookie</div>
            一般为 session_name=session_id 作为 notify 回调时附带的 cookie
        </div>
        <pre class="block">
返回&nbsp;:&nbsp;POST&nbsp;数据
md5&nbsp;&nbsp;:&nbsp;校验摘要(name有效并且check存在时生成:&nbsp;md5(data&nbsp;+&nbsp;check&nbsp;+&nbsp;域名密码)
data&nbsp;:&nbsp;响应&nbsp;json&nbsp;数据&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;state&quot;&nbsp;&nbsp;:&nbsp;200,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;ticket&quot;&nbsp;:&nbsp;下次使用的票据,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msg&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;提示信息,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;user&quot;&nbsp;&nbsp;&nbsp;:&nbsp;用户ID,&nbsp;如果登录了存在
&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;&nbsp;&nbsp;:&nbsp;用户名,&nbsp;如果登录了存在
&nbsp;&nbsp;&nbsp;&nbsp;&quot;nick&quot;&nbsp;&nbsp;&nbsp;:&nbsp;用户昵称,&nbsp;如果登录了存在
&nbsp;&nbsp;&nbsp;&nbsp;&quot;notes&quot;&nbsp;&nbsp;:&nbsp;用户备注,&nbsp;如果登录了存在
&nbsp;&nbsp;&nbsp;&nbsp;&quot;role&quot;&nbsp;&nbsp;&nbsp;:&nbsp;角色包,&nbsp;如果登录了存在&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;deny&quot;&nbsp;&nbsp;&nbsp;:&nbsp;拒绝访问接口,当获取没有权限时存在&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pack&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;角色名&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;角色自带的数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{功能名1：功能名1，功能名2;功能名2...}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;功能名&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;功能自带的数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;allow&quot;&nbsp;:&nbsp;允许访问接口,当获取拥有权限时存在&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pack&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;角色名&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;角色自带的数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{功能名1：功能名1，功能名2;功能名2...}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;功能名&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;功能自带的数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}
</pre>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_main&amp;a=logout<span>跳转对接: 用户退出</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">referer</div>
            登录成果后回调地址
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
        </div>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_api&amp;a=ticket<span>接口对接: 获取ticket 必须由jsonp方式发起请求</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">callback</div>
            一般 &quot;callback&quot; jsonp 回调 函数
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
        </div>
        <pre class="block">
返回js代码
callback({
&nbsp;&nbsp;&nbsp;&nbsp;&quot;state&quot;&nbsp;&nbsp;:&nbsp;200,&nbsp;200为成功
&nbsp;&nbsp;&nbsp;&nbsp;&quot;ticket&quot;&nbsp;:&nbsp;下次使用的票据,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msg&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;提示信息,&nbsp;state&nbsp;非&nbsp;200&nbsp;时存在
});
</pre>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_api&amp;a=check<span>接口对接: 服务器校验ticket, 并且可以通过其进行登录</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
            <div class="arguement bottomBorder">role</div>
            获取权限(0=不获取权限, 1=拥有的权限, 2=没有的权限, 3=所有的权限)
            <div class="arguement bottomBorder">check</div>
            校验信息(如: 当前SESSION的md5, 有此值返回数据将带有md5字段, 获取 role 必须的选项)
            <div class="arguement bottomBorder">notify</div>
            回调路径(当 space 的帐号登录或退出时, 会调用此帐号通知回调)
            <div class="arguement bottomBorder">cookie</div>
            一般为 session_name=session_id 作为 notify 回调时附带的 cookie
            <div class="arguement bottomBorder">user</div>
            登录帐号(同 pwd 一起, 登录 space 空间, 不填=检验当前帐号)
            <div class="arguement bottomBorder">pwd</div>
            登录密码(同 user 一起, 登录 space 空间, 不填=检验当前帐号)
            <div class="arguement bottomBorder">md5</div>
            校验摘要( md5(join(get参数) + 域名密码 ) )
        </div>
        <pre class="block">
返回json数据&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;state&quot;&nbsp;&nbsp;:&nbsp;200,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;ticket&quot;&nbsp;:&nbsp;下次使用的票据,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msg&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;提示信息,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;user&quot;&nbsp;&nbsp;&nbsp;:&nbsp;用户ID,&nbsp;如果登录了存在
&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;&nbsp;&nbsp;:&nbsp;用户名,&nbsp;如果登录了存在
&nbsp;&nbsp;&nbsp;&nbsp;&quot;nick&quot;&nbsp;&nbsp;&nbsp;:&nbsp;用户昵称,&nbsp;如果登录了存在
&nbsp;&nbsp;&nbsp;&nbsp;&quot;notes&quot;&nbsp;&nbsp;:&nbsp;用户备注,&nbsp;如果登录了存在
&nbsp;&nbsp;&nbsp;&nbsp;&quot;role&quot;&nbsp;&nbsp;&nbsp;:&nbsp;角色包,&nbsp;如果登录了存在&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;deny&quot;&nbsp;&nbsp;&nbsp;:&nbsp;拒绝访问接口,当获取没有权限时存在&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pack&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;角色名&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;角色自带的数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{功能名1：功能名1，功能名2;功能名2...}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;功能名&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;功能自带的数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;allow&quot;&nbsp;:&nbsp;允许访问接口,当获取拥有权限时存在&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pack&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;角色名&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;角色自带的数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{功能名1：功能名1，功能名2;功能名2...}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;func&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;功能名&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;功能自带的数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}
</pre>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_api&amp;a=logout<span>接口对接: 用户退出</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
            <div class="arguement bottomBorder">md5</div>
            校验摘要( md5(join(get参数) + 域名密码 ) )
        </div>
        <pre class="block">
通用的返回结构为&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;state&quot;&nbsp;&nbsp;:&nbsp;200,&nbsp;200为成功
&nbsp;&nbsp;&nbsp;&nbsp;&quot;ticket&quot;&nbsp;:&nbsp;下次使用的票据,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msg&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;提示信息,&nbsp;state&nbsp;非&nbsp;200&nbsp;时存在
}
</pre>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_api&amp;a=func&amp;type=getUser<span>接口对接: 获取用户找回信息</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
            <div class="arguement bottomBorder">user</div>
            找回的用户名
            <div class="arguement bottomBorder">md5</div>
            校验摘要( md5(join(get参数) + 域名密码 ) )
        </div>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_api&amp;a=func&amp;type=setUser<span>接口对接: 修改用户数据</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
            <div class="arguement bottomBorder">user</div>
            要修改的用户,可以按照 oAnswer oPwd space 三个任意条件修改数据
            <div class="arguement bottomBorder">oPwd</div>
            按照密码修改数据
            <div class="arguement bottomBorder">oAnswer</div>
            按照回答修改数据
            <div class="arguement bottomBorder">pwd</div>
            密码
            <div class="arguement bottomBorder">nick</div>
            昵称
            <div class="arguement bottomBorder">state</div>
            可用状态,0=冻结,1=启用
            <div class="arguement bottomBorder">question</div>
            问题
            <div class="arguement bottomBorder">md5</div>
            校验摘要( md5(join(get参数) + 域名密码 ) )
        </div>
    </div>
</div>