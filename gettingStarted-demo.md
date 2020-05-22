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
            <li>htmlLoad html共享(负责静态html实现include功能) <a href="helpManual-htmlTpl#htmlLoad">htmlLoad</a></li>
            <li>html模版引擎(负责无缝将html和php整合) <a href="helpManual-htmlTpl">htmlTpl</a></li>
            <li>js数据填充工具(负责将数据动态填充到界面) <a href="integrated-oFill">oFill</a></li>
            <li>接口规则验证(负责校验数据是否符合指定规矩) <a href="components-data">data::rule</a></li>
            <li>接口测试工具(负责接口单元测试) <a href="helpManual-tool">tool::check</a></li>
            <li>错误日志(负责记录前后端数据库的错误)<a href="helpManual-error">errorLog</a></li>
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
 * 描述 : 控制层共享文件, 控制层文件与类名相同, 以$_GET[&#039;a&#039;]作为方法名(默认index)
 */
//加载核心
require dirname(dirname(__FILE__)) . &#039;/include/of/of.php&#039;;

//已登录
if (of_base_sso_tool::check()) {
    //<font color="red">展示首页界面</font>
    $_GET += array(&#039;c&#039; =&gt; &#039;flow_ctrl_main&#039;, &#039;a&#039; =&gt; &#039;index&#039;);
    //无权访问 <font color="red">sso 中的权限校验, 推荐使用类似 class::action 方式设置权限键, 这样可以统一判断</font>
    of_base_sso_tool::role(&quot;{$_GET[&#039;c&#039;]}::{$_GET[&#039;a&#039;]}&quot;) || $_GET = array(&#039;c&#039; =&gt; &#039;flow_ctrl_main&#039;, &#039;a&#039; =&gt; &#039;unRole&#039;);
//未登录
} else {
    //登录中
    if (
        isset($_GET[&#039;c&#039;]) &amp;&amp; $_GET[&#039;c&#039;] === &#039;flow_ctrl_main&#039; &amp;&amp; 
        isset($_GET[&#039;a&#039;]) &amp;&amp; $_GET[&#039;a&#039;] === &#039;login&#039;
    ) {
        //启动定时器
        of_base_com_timer::timer();
    } else {
        //<font color="red">展示登录界面</font>
        $_GET = array(&#039;c&#039; =&gt; &#039;flow_ctrl_main&#039;, &#039;a&#039; =&gt; &#039;door&#039;);
    }
}

//调度 类名, 动作, <font color="red">安全校验,允许访问的文件返回值必须与此相同,false=不通过</font>
$result = of::dispatch($_GET[&#039;c&#039;], $_GET[&#039;a&#039;], true);
//控制层返回数组时, 转换为 json 结构 <font color="red">接口通信核心</font>
if (is_array($result)) echo of_base_com_data::json($result);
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
 * 描述 : 无权访问界面
 */
public function unRole() {
    //向视图层传入基础数据 title, info
    $this-&gt;view-&gt;title = &#039;无权访问&#039;;
    $this-&gt;view-&gt;info = &#039;您无权访问当前页面, 请联系管理员开通&#039;;
    //通知模版引擎编译
    $this-&gt;display(&#039;/error.html&#039;);
}</pre>
        <h4 class="arguement">模版代码 /view/error.html</h4>
        <pre>
<font color="red">&lt;!-- 简单说, 模版就是使用 html 方式写 php 代码 --&gt;</font>
&lt;h2 class=&quot;font-bold&quot; <font color="red">__html=&quot;$this-&gt;title&quot;</font>&gt;服务器内部错误&lt;/h2&gt;
&lt;div class=&quot;error-desc&quot;&gt;
    <font color="red">&lt;!--&lt;? echo $this-&gt;info; ?&gt;--&gt;</font>服务器好像出错了...
    &lt;br/&gt;&lt;a <font color="red">_href=&quot;/flow/&quot;</font> href=&quot;index-2.html&quot; class=&quot;btn btn-primary m-t&quot;&gt;主页&lt;/a&gt;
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
 * 描述 : 显示登录界面
 */
public function door() {
    //调用 html模版引擎, 编译静态页面
    $this-&gt;display(&#039;/login.html&#039;);
}</pre>
        <h4 class="arguement">登录接口 flow_ctrl_main::login</h4>
        <pre>
&lt;?php<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/demo_login.jpg" class="right">
/**
 * 描述 : 登录帐号
 */
public function login() {
    if (isset($_POST[&#039;user&#039;]) &amp;&amp; isset($_POST[&#039;pwd&#039;]) &amp;&amp; isset($_POST[&#039;captcha&#039;])) {
        //验证通过
        if (of_base_com_com::captcha($_POST[&#039;captcha&#039;])) {
            //校验用户名和密码 <font color="red">调用 sso 接口</font>
            $state = of_base_sso_tool::login(array(
                &#039;user&#039; =&gt; &amp;$_POST[&#039;user&#039;],
                &#039;pwd&#039;  =&gt; &amp;$_POST[&#039;pwd&#039;]
            ));

            //登录成功
            if ($state === true) {
                echo &#039;done&#039;;
            //登录出错
            } else if ($state) {
                echo $state[&#039;msg&#039;];
            //登录失败
            } else {
                echo &#039;帐号密码错误&#039;;
            }
        //验证失败
        } else {
            echo &#039;验证码错误&#039;;
        }
    }
}</pre>
        <h4 class="arguement">单点退出 flow_ctrl_main::logout</h4>
        <pre>
&lt;?php
/**
 * 描述 : 退出帐号
 */
public function logout() {
    //<font color="red">调用 sso 退出</font>
    of_base_sso_tool::logout();
    L::header(ROOT_URL . &#039;/flow/index.php&#039;);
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
 * 描述 : 请求验证, <font color="red">放在构造函数中的验证可以进行单元测试</font>
 */
public function __construct() {
    //定义全局规则
    $rule = array(
        &#039;getMsgs&#039; =&gt; array(
            &#039;get&#039; =&gt; array(
                &#039;size&#039; =&gt; &#039;int&#039;
            )
        )
    );

    L::rule($rule);
}</pre>
        <h4 class="arguement">实现接口 flow_ctrl_main::getMsgs</h4>
        <pre>
&lt;?php
/**
 * 描述 : 获取消息列表
 * 注明 : 
<font color="red"> *      标准响应结构 {
 *          &quot;code&quot; : 正整型, 200 成功, 400 请求参数类型校验失败, 
 *              3xx 半失败半成功, 且有效
 *              4xx 因请求参数导致的错误
 *              5xx 因内部错误导致的问题
 *          &quot;data&quot; : 可扩展的数据数据
 *          &quot;info&quot; : 字符串的响应信息
 *      }</font>
 */
public function getMsgs() {
    $data = array(
        &#039;list&#039; =&gt; array(
            array(
                &#039;img&#039;   =&gt; &#039;/img/a1.jpg&#039;,
                &#039;name&#039;  =&gt; &#039;谨斯里&#039;,
                &#039;title&#039; =&gt; &#039;上传了一个文件&#039;,
                &#039;time&#039;  =&gt; &#039;2014.11.8 12:22&#039;,
                &#039;msgs&#039;  =&gt; &#039;消息1&#039;,
            ), ...
        )
    );
    return array(
        &#039;code&#039; =&gt; 200,
        &#039;data&#039; =&gt; &amp;$data,
        &#039;info&#039; =&gt; &quot;读取成功&quot;
    );
}</pre>
        <h4 class="arguement">数据填充 /flow/view/index.html</h4>
        <pre>
&lt;div id=&quot;ibox&quot; _style=&quot;&#039;display: none;&#039;&quot; class=&quot;ibox-content&quot;&gt;<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/demo_api.jpg" class="right">
    &lt;div name=&quot;list&quot; class=&quot;feed-activity-list&quot;&gt;
        &lt;div class=&quot;feed-element&quot;&gt;
            &lt;img name=&quot;img&quot; class=&quot;pull-left img-circle&quot; src=&quot;&quot;&gt;
            &lt;div class=&quot;media-body &quot;&gt;
                &lt;small name=&quot;time&quot; class=&quot;pull-right&quot;&gt;&lt;/small&gt;
                &lt;strong name=&quot;name&quot;&gt;&lt;/strong&gt; 
                &lt;font name=&quot;title&quot;&gt;&lt;/font&gt;
                &lt;br&gt;
                &lt;small name=&quot;msgs&quot; class=&quot;text-muted&quot;&gt;&lt;/small&gt;
            &lt;/div&gt;
        &lt;/div&gt;
    &lt;/div&gt;
&lt;/div&gt;

&lt;script&gt;
//通过接口填充数据
$.post(ROOT_URL + &#039;/flow/index.php?c=flow_ctrl_main&amp;a=getMsgs&amp;size=5&#039;, function (data) {
    //标准响应结构
    if (data.code === 200) {
        //<font color="red">利用 oFill 填充数据</font>
        L.open(&#039;oFill&#039;)($(&#039;#ibox&#039;).show(), data.data, {
            &#039;call&#039; : {
                &#039;fill&#039; : {
                    &#039;img&#039; : function () {
                        this.value = VIEW_URL + this.value;
                    }
                }
            }
        });
    }
    L.open(&#039;tip&#039;)(&#039;提示消息: &#039; + data.info);
}, &#039;json&#039;);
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
 * 描述 : 接口测试
 */
public function apiTest() {
    //<font color="red">模拟GET, POST, COOKIE 等数据</font>
    //$_POST = array(&#039;aa&#039; =&gt; &#039;123&#039;);
    $error = of_base_tool_test::check(&#039;flow_ctrl_main&#039;, &#039;getMsgs&#039;);

    if ($error) {
        echo &#039;&lt;pre&gt;&#039;;
        echo &#039;flow_ctrl_main::getMsgs    &#039;;
        echo &#039;&lt;a href=&quot;?c=flow_ctrl_main&amp;a=apiTest&amp;size=1&quot; style=&quot;color: red;&quot;&gt;传入size为int的get参数会响应正确信息&lt;/a&gt; &#039;;
        print_r($error);
        echo &#039;&lt;/pre&gt;&#039;;
    } else {
        echo &#039;无数据返回&#039;;
    }
}</pre>
    </div>
    <h2 class="bottomBorder">
        错误提示
    </h2>
    <div class="block">
        <ol>
            <li>在debug模式下,出现错误时会有醒目的<a href="helpManual-error">信息提示</a></li>
            <li>不管是否debug模式,都可以通过访问 <font color="red">框架目录/index.php?c=of_base_error_tool</font> 来查阅以往错误的详细信息</li>
        </ol>
    </div>
</div>