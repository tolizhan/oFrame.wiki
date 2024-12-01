<div class="title">
    <h1>综合演示</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        演示说明
    </h2>
    <div class="block">
        <h4 class="arguement">框架思想 <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/design.pps">ppt</a></h4>
        <ol>
            <li>
                以框架衔接各技术边界, 降低成本, 提高效率
                <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/demo_design.png" class="right">
            </li>
            <li>从研发到测试, 并行解决方案</li>
            <li>上下层透明, 易于数据分布, 方便环境扩展</li>
        </ol>
        <h4 class="arguement">演示部署</h4>
        <ol>
            <li>
                下载演示代码 <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/demo.zip">demo</a><br>
                解压到项目根目录 /flow 中<br>
                修改框架配置文件: &#039;config&#039; =&gt; &#039;/flow/config.php&#039;
            </li>
            <li>安装单点登录 sso<br>
                配置框架配置文件: &#039;db&#039; 连接一个数据库<br>
                访问 /include/of/?c=of_base_sso_main 并登录 admin 123456 自动创建数据库<br>
                修改系统分页中&quot;sso&quot;中 &quot;对接&quot; 下拉为 &quot;前后台对接&quot;, 点击保存
            </li>
            <li>访问 /flow/index.php<br>
                用 sso 里的帐号 admin 123456 进行登录
            </li>
        </ol>
        <h4 class="arguement">涉及功能</h4>
        <ol>
            <li>单点登录系统(负责帐号及权限管理) <a href="helpManual-sso">sso</a></li>
            <li>htmlLoad html共享(负责静态html实现include功能) <a href="gettingStarted-htmlTpl#htmlLoad">htmlLoad</a></li>
            <li>html模版引擎(负责无缝将html和php整合) <a href="gettingStarted-htmlTpl">htmlTpl</a></li>
            <li>js数据填充工具(负责将数据动态填充到界面) <a href="integrated-oFill">oFill(仅演示, 正式使用Vue)</a></li>
            <li>接口规则验证(负责校验数据是否符合指定规矩) <a href="components-data">data::rule</a></li>
            <li>接口测试工具(负责接口单元测试) <a href="helpManual-tool">tool::check</a></li>
            <li>错误日志(负责记录前后端数据库的错误)<a href="gettingStarted-error">errorLog</a></li>
        </ol>
    </div>
    <h2 id="index" class="bottomBorder">
        入口讲解
    </h2>
    <div class="block">
        <h4 class="arguement">/flow/index.php</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;控制层共享文件,&nbsp;控制层文件与类名相同,&nbsp;以$_GET[&#039;a&#039;]作为方法名(默认index)
&nbsp;*/
//加载核心
require&nbsp;dirname(dirname(__FILE__))&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//已登录
if&nbsp;(of_base_sso_tool::check())&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">展示首页界面</font>
&nbsp;&nbsp;&nbsp;&nbsp;$_GET&nbsp;+=&nbsp;array(&#039;c&#039;&nbsp;=&gt;&nbsp;&#039;flow_ctrl_main&#039;,&nbsp;&#039;a&#039;&nbsp;=&gt;&nbsp;&#039;index&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;//无权访问&nbsp;<font color="red">sso 中的权限校验, 推荐使用类似 class::action 方式设置权限键, 这样可以统一判断</font>
&nbsp;&nbsp;&nbsp;&nbsp;of_base_sso_tool::role(&quot;{$_GET[&#039;c&#039;]}::{$_GET[&#039;a&#039;]}&quot;)&nbsp;||&nbsp;$_GET&nbsp;=&nbsp;array(&#039;c&#039;&nbsp;=&gt;&nbsp;&#039;flow_ctrl_main&#039;,&nbsp;&#039;a&#039;&nbsp;=&gt;&nbsp;&#039;unRole&#039;);
//未登录
}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//登录中
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isset($_GET[&#039;c&#039;])&nbsp;&amp;&amp;&nbsp;$_GET[&#039;c&#039;]&nbsp;===&nbsp;&#039;flow_ctrl_main&#039;&nbsp;&amp;&amp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isset($_GET[&#039;a&#039;])&nbsp;&amp;&amp;&nbsp;$_GET[&#039;a&#039;]&nbsp;===&nbsp;&#039;login&#039;
&nbsp;&nbsp;&nbsp;&nbsp;)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//启动定时器
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;of_base_com_timer::timer();
&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">展示登录界面</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$_GET&nbsp;=&nbsp;array(&#039;c&#039;&nbsp;=&gt;&nbsp;&#039;flow_ctrl_main&#039;,&nbsp;&#039;a&#039;&nbsp;=&gt;&nbsp;&#039;door&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;}
}

//调度&nbsp;类名,&nbsp;动作,&nbsp;<font color="red">安全校验,允许访问的文件返回值必须与此相同,false=不通过</font>
$result&nbsp;=&nbsp;of::dispatch($_GET[&#039;c&#039;],&nbsp;$_GET[&#039;a&#039;],&nbsp;true);
//控制层返回数组时,&nbsp;转换为&nbsp;json&nbsp;结构&nbsp;<font color="red">接口通信核心</font>
if&nbsp;(is_array($result))&nbsp;echo&nbsp;of_base_com_data::json($result);
</pre>
    </div>
    <h2 id="error" class="bottomBorder">
        无权访问
    </h2>
    <div class="block">
        <h4 class="arguement">展示界面 flow_ctrl_main::unRole</h4>
        <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/demo_error.jpg" class="right">
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;无权访问界面
&nbsp;*/
public&nbsp;function&nbsp;unRole()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//向视图层传入基础数据&nbsp;title,&nbsp;info
&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;view-&gt;title&nbsp;=&nbsp;&#039;无权访问&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;view-&gt;info&nbsp;=&nbsp;&#039;您无权访问当前页面,&nbsp;请联系管理员开通&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;//通知模版引擎编译
&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;display(&#039;/error.html&#039;);
}</pre>
        <h4 class="arguement">模版代码 /view/error.html</h4>
        <pre>
<font color="red">&lt;!-- 简单说, 模版就是使用 html 方式写 php 代码 --&gt;</font>
&lt;h2&nbsp;class=&quot;font-bold&quot;&nbsp;<font color="red">__html=&quot;$this-&gt;title&quot;</font>&gt;服务器内部错误&lt;/h2&gt;
&lt;div&nbsp;class=&quot;error-desc&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">&lt;!--&lt;? echo $this-&gt;info; ?&gt;--&gt;</font>服务器好像出错了...
&nbsp;&nbsp;&nbsp;&nbsp;&lt;br/&gt;&lt;a&nbsp;<font color="red">_href=&quot;/flow/&quot;</font>&nbsp;href=&quot;index-2.html&quot;&nbsp;class=&quot;btn&nbsp;btn-primary&nbsp;m-t&quot;&gt;主页&lt;/a&gt;
&lt;/div&gt;</pre>
    </div>
    <h2 id="login" class="bottomBorder">
        登录界面
    </h2>
    <div class="block">
        <h4 class="arguement">单点登录 flow_ctrl_main::door</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;显示登录界面
&nbsp;*/
public&nbsp;function&nbsp;door()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//调用&nbsp;html模版引擎,&nbsp;编译静态页面
&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;display(&#039;/login.html&#039;);
}</pre>
        <h4 class="arguement">登录接口 flow_ctrl_main::login</h4>
        <pre>
&lt;?php<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/demo_login.jpg" class="right">
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;登录帐号
&nbsp;*/
public&nbsp;function&nbsp;login()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(isset($_POST[&#039;user&#039;])&nbsp;&amp;&amp;&nbsp;isset($_POST[&#039;pwd&#039;])&nbsp;&amp;&amp;&nbsp;isset($_POST[&#039;captcha&#039;]))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//验证通过
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(of_base_com_com::captcha($_POST[&#039;captcha&#039;]))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//校验用户名和密码&nbsp;<font color="red">调用 sso 接口</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$state&nbsp;=&nbsp;of_base_sso_tool::login(array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;user&#039;&nbsp;=&gt;&nbsp;&amp;$_POST[&#039;user&#039;],
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;pwd&#039;&nbsp;&nbsp;=&gt;&nbsp;&amp;$_POST[&#039;pwd&#039;]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;));

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//登录成功
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;($state&nbsp;===&nbsp;true)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;done&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//登录出错
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;else&nbsp;if&nbsp;($state)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;$state[&#039;msg&#039;];
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//登录失败
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;帐号密码错误&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//验证失败
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;验证码错误&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        <h4 class="arguement">单点退出 flow_ctrl_main::logout</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;退出帐号
&nbsp;*/
public&nbsp;function&nbsp;logout()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">调用 sso 退出</font>
&nbsp;&nbsp;&nbsp;&nbsp;of_base_sso_tool::logout();
&nbsp;&nbsp;&nbsp;&nbsp;L::header(ROOT_URL&nbsp;.&nbsp;&#039;/flow/index.php&#039;);
}</pre>
    </div>
    <h2 class="bottomBorder">
        接口演示
    </h2>
    <div class="block">
        <h4 class="arguement">请求验证 flow_ctrl_main::__construct</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;请求验证,&nbsp;<font color="red">放在构造函数中的验证可以进行单元测试</font>
&nbsp;*/
public&nbsp;function&nbsp;__construct()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//定义全局规则
&nbsp;&nbsp;&nbsp;&nbsp;$rule&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;getMsgs&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;get&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;size&#039;&nbsp;=&gt;&nbsp;&#039;int&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;);

&nbsp;&nbsp;&nbsp;&nbsp;L::rule($rule);
}</pre>
        <h4 class="arguement">实现接口 flow_ctrl_main::getMsgs</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;获取消息列表
&nbsp;*&nbsp;注明&nbsp;:&nbsp;
<font color="red"> *      标准响应结构 {
 *          &quot;code&quot; : 正整型, 200 成功, 400 请求参数类型校验失败, 
 *              3xx 半失败半成功, 且有效
 *              4xx 因请求参数导致的错误
 *              5xx 因内部错误导致的问题
 *          &quot;data&quot; : 可扩展的数据数据
 *          &quot;info&quot; : 字符串的响应信息
 *      }</font>
&nbsp;*/
public&nbsp;function&nbsp;getMsgs()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;$data&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;list&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;img&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;/img/a1.jpg&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;name&#039;&nbsp;&nbsp;=&gt;&nbsp;&#039;谨斯里&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;title&#039;&nbsp;=&gt;&nbsp;&#039;上传了一个文件&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;time&#039;&nbsp;&nbsp;=&gt;&nbsp;&#039;2014.11.8&nbsp;12:22&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;msgs&#039;&nbsp;&nbsp;=&gt;&nbsp;&#039;消息1&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;);
&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;code&#039;&nbsp;=&gt;&nbsp;200,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;data&#039;&nbsp;=&gt;&nbsp;&amp;$data,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;info&#039;&nbsp;=&gt;&nbsp;&quot;读取成功&quot;
&nbsp;&nbsp;&nbsp;&nbsp;);
}</pre>
        <h4 class="arguement">数据填充 /flow/view/index.html</h4>
        <pre>
&lt;div&nbsp;id=&quot;ibox&quot;&nbsp;_style=&quot;&#039;display:&nbsp;none;&#039;&quot;&nbsp;class=&quot;ibox-content&quot;&gt;<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/demo_api.jpg" class="right">
&nbsp;&nbsp;&nbsp;&nbsp;&lt;div&nbsp;name=&quot;list&quot;&nbsp;class=&quot;feed-activity-list&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;div&nbsp;class=&quot;feed-element&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;img&nbsp;name=&quot;img&quot;&nbsp;class=&quot;pull-left&nbsp;img-circle&quot;&nbsp;src=&quot;&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;div&nbsp;class=&quot;media-body&nbsp;&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;small&nbsp;name=&quot;time&quot;&nbsp;class=&quot;pull-right&quot;&gt;&lt;/small&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;strong&nbsp;name=&quot;name&quot;&gt;&lt;/strong&gt;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;font&nbsp;name=&quot;title&quot;&gt;&lt;/font&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;br&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;small&nbsp;name=&quot;msgs&quot;&nbsp;class=&quot;text-muted&quot;&gt;&lt;/small&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/div&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/div&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/div&gt;
&lt;/div&gt;

&lt;script&gt;
//通过接口填充数据
$.post(ROOT_URL&nbsp;+&nbsp;&#039;/flow/index.php?c=flow_ctrl_main&amp;a=getMsgs&amp;size=5&#039;,&nbsp;function&nbsp;(data)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//标准响应结构
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(data.code&nbsp;===&nbsp;200)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">利用 oFill 填充数据</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;L.open(&#039;oFill&#039;)($(&#039;#ibox&#039;).show(),&nbsp;data.data,&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;call&#039;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;fill&#039;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;img&#039;&nbsp;:&nbsp;function&nbsp;()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this.value&nbsp;=&nbsp;VIEW_URL&nbsp;+&nbsp;this.value;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;});
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;L.open(&#039;tip&#039;)(&#039;提示消息:&nbsp;&#039;&nbsp;+&nbsp;data.info);
},&nbsp;&#039;json&#039;);
&lt;/script&gt;</pre>
    </div>
    <h2 class="bottomBorder">
        接口测试
    </h2>
    <div class="block">
        <h4 class="arguement">请求验证 flow_ctrl_main::apiTest</h4>
        <pre>
&lt;?php<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/demo_test.jpg" class="right">
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;接口测试
&nbsp;*/
public&nbsp;function&nbsp;apiTest()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">模拟GET, POST, COOKIE 等数据</font>
&nbsp;&nbsp;&nbsp;&nbsp;//$_POST&nbsp;=&nbsp;array(&#039;aa&#039;&nbsp;=&gt;&nbsp;&#039;123&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;$error&nbsp;=&nbsp;of_base_tool_test::check(&#039;flow_ctrl_main&#039;,&nbsp;&#039;getMsgs&#039;);

&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;($error)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;&lt;pre&gt;&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;flow_ctrl_main::getMsgs&nbsp;&nbsp;&nbsp;&nbsp;&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;&lt;a&nbsp;href=&quot;?c=flow_ctrl_main&amp;a=apiTest&amp;size=1&quot;&nbsp;style=&quot;color:&nbsp;red;&quot;&gt;传入size为int的get参数会响应正确信息&lt;/a&gt;&nbsp;&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print_r($error);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;&lt;/pre&gt;&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;无数据返回&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
    </div>
    <h2 class="bottomBorder">
        错误提示
    </h2>
    <div class="block">
        <ol>
            <li>在debug模式下,出现错误时会有醒目的<a href="gettingStarted-error">信息提示</a></li>
            <li>不管是否debug模式,都可以通过访问 <font color="red">框架目录/index.php?c=of_base_error_tool</font> 来查阅以往错误的详细信息</li>
        </ol>
    </div>
</div>