<div class="title">
    <h1>如何定制不同的架构模式</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        系统的架构模式由系统的需求决定
    </h2>
    <div class="block">
        <h4 class="arguement">通过入口文件设置调度方式</h4>
        <ol>
            <li>由于研发的系统大小不一, 方向不同, 选择一个合适的架构模式是有必要的</li>
            <li>利用服务器路径重写功能, 如 .htaccess 来定制访问方式, 也可以什么都不做</li>
            <li>按架构模式修改入口文件中 of::dispatch 的 类名 参数调用到指定入口类</li>
            <li>入口类同样按架构模式调用其它层类</li>
        </ol>
        <h4 class="arguement">通过修改寻类方式深入定制</h4>
        <ol>
            <li>大部分情况, 我们并不需要通过这种方式来改变框架默认的寻类方式, 当然都有例外</li>
            <li>通过 <a href="helpManual-controller#event">of::event</a>(&#039;of::loadClass&#039;, {}) 接收加载的新类</li>
            <li>通过 <a href="helpManual-controller#link">of::link</a> 注册到 L 类中一些方法</li>
            <li>
                也可通过
                <a href="helpManual-controller#event">of::event</a>(&#039;of::dispatch&#039;, {}) 与 
                <a href="gettingStarted-config#preloaded">设置框架配置预加载</a> 配合封装架构模式
            </li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        框架默认模式
    </h2>
    <div class="block">
        <h4 class="arguement">创建入口 /index.php</h4>
        <pre>
&lt;?php
//加载核心
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//调度代码,&nbsp;<font color="red">这里的&quot;c&quot;参数假设是 &quot;demo_test&quot;, &quot;a&quot;参数为 &quot;index&quot;</font>
if&nbsp;(isset($_GET[&#039;c&#039;]))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//类名,&nbsp;动作,&nbsp;安全校验&nbsp;<font color="red">只要加载类返回 true 就可以通过网络访问</font>
&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;of::dispatch($_GET[&#039;c&#039;],&nbsp;isset($_GET[&#039;a&#039;])&nbsp;?&nbsp;$_GET[&#039;a&#039;]&nbsp;:&nbsp;&#039;index&#039;,&nbsp;true);
&nbsp;&nbsp;&nbsp;&nbsp;//返回数组转成json
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(is_array($result))&nbsp;echo&nbsp;of_base_com_data::json($result);
}
</pre>
        <h4 class="arguement">创建调用文件 /demo/test.php</h4>
        <pre>
&lt;?php
//控制层类名以&nbsp;ctrl_&nbsp;开头
class&nbsp;demo_test&nbsp;extends&nbsp;L&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;通过<font color="red">index.php?c=demo_test</font>访问
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;function&nbsp;index()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;调用成功
&nbsp;&nbsp;&nbsp;&nbsp;}
}
//<font color="red">返回与安全校验相同值时才能调用</font>
return&nbsp;true;</pre>
    </div>
    <h2 class="bottomBorder">
        设计一个MVC模式
    </h2>
    <div class="block">
        <h4 class="arguement">创建入口 /index.php</h4>
        <pre>
&lt;?php
//<font color="red">建立 M层: model, V层: view, C层: ctrl 对应文件夹</font>
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//调度代码,&nbsp;<font color="red">这里的&quot;c&quot;参数假设是 &quot;demo_test&quot;, &quot;a&quot;参数为 &quot;index&quot;</font>
if&nbsp;(isset($_GET[&#039;c&#039;]))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//直接调用&nbsp;ctrl_demo_test&nbsp;实例中的&nbsp;index&nbsp;方法,&nbsp;<font color="red">直接访问 ctrl_ 层, 所以不需要安全校验 null</font>
&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;<a href="helpManual-controller">of::dispatch</a>(<font color="red">&#039;ctrl_&#039;</font>&nbsp;.&nbsp;$_GET[&#039;c&#039;],&nbsp;isset($_GET[&#039;a&#039;])&nbsp;?&nbsp;$_GET[&#039;a&#039;]&nbsp;:&nbsp;&#039;index&#039;,&nbsp;&nbsp;null);
&nbsp;&nbsp;&nbsp;&nbsp;//返回数组转成json
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(is_array($result))&nbsp;echo&nbsp;json_encode($result);
}
</pre>
        <h4 class="arguement">创建控制层 /ctrl/demo/test.php</h4>
        <pre>
&lt;?php
//控制层类名以&nbsp;ctrl_&nbsp;开头
class&nbsp;ctrl_demo_test&nbsp;extends&nbsp;L&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;通过<font color="red">index.php?c=demo_test</font>访问
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;function&nbsp;index()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//调用model方法
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;model_demo_test::index();
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
    </div>
    <h2 class="bottomBorder">
        设计一个HMVC模式
    </h2>
    <div class="block">
        <h4 class="arguement">创建入口 /index.php</h4>
        <pre>
&lt;?php
//<font color="red">建立一个 group 文件后在其内建立 M层: model, V层: view, C层: ctrl 对应文件夹</font>
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//调度代码,&nbsp;这里的&quot;c&quot;参数假设是&nbsp;&quot;group_demo_test&quot;,&nbsp;&quot;a&quot;参数为&nbsp;&quot;index&quot;,&nbsp;<font color="red">group 假定分组</font>
if&nbsp;(isset($_GET[&#039;c&#039;]))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//提取组信息
&nbsp;&nbsp;&nbsp;&nbsp;$temp&nbsp;=&nbsp;explode(&#039;_&#039;,&nbsp;$_GET[&#039;c&#039;],&nbsp;2);
&nbsp;&nbsp;&nbsp;&nbsp;//直接调用&nbsp;group_ctrl_demo_test&nbsp;实例中的&nbsp;index&nbsp;方法,&nbsp;直接访问&nbsp;ctrl&nbsp;层,&nbsp;所以不需要安全校验&nbsp;null
&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;of::dispatch(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$temp[0]&nbsp;.&nbsp;&#039;\\ctrl\\&#039;&nbsp;.&nbsp;strtr($temp[1],&nbsp;&#039;_&#039;,&nbsp;&#039;\\&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isset($_GET[&#039;a&#039;])&nbsp;?&nbsp;$_GET[&#039;a&#039;]&nbsp;:&nbsp;&#039;index&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;null
&nbsp;&nbsp;&nbsp;&nbsp;);
&nbsp;&nbsp;&nbsp;&nbsp;//返回数组转成json
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(is_array($result))&nbsp;echo&nbsp;json_encode($result);
}
</pre>
        <h4 class="arguement">创建控制层 /group/ctrl/demo/test.php</h4>
        <pre>
&lt;?php
namespace&nbsp;group\ctrl\demo;
use&nbsp;group\model;

//<font color="red">注意在命名空间下使用框架要加&quot;\&quot;</font>
class&nbsp;test&nbsp;extends&nbsp;\L&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;通过index.php?c=group_demo_test访问
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;function&nbsp;index()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//调用model方法
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;model\demo\test::index();
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
    </div>
</div>