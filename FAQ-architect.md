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
    <h2 id="route" class="bottomBorder">
        设计一个route模式
    </h2>
    <div class="block">
        <h4 class="arguement">创建路由封装文件 /core/route.php</h4>
        <pre>
&lt;?php
//<font color="red">路由核心, 这里做一个深入演示, 有很多方法解决类似问题</font>
class&nbsp;core_route&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//当前路由
&nbsp;&nbsp;&nbsp;&nbsp;private&nbsp;static&nbsp;$route&nbsp;=&nbsp;&#039;&#039;;

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;初始化
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;static&nbsp;function&nbsp;init()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//注入快捷方法到L类,&nbsp;用来切换路由
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;of::link(&#039;route&#039;,&nbsp;&#039;$route&nbsp;=&nbsp;null&#039;,&nbsp;&#039;core_route::route($route);&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//重写寻类规则
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;of::event(&#039;of::loadClass&#039;,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;filter&#039;&nbsp;=&gt;&nbsp;&#039;&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;&#039;core_route::loadClass&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;));
&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;切换或读取路由
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;参数&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;route&nbsp;:&nbsp;指定路由键
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;返回&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回当前路由键
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;static&nbsp;function&nbsp;route(&amp;$route)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$temp&nbsp;=&nbsp;self::$route;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;($route&nbsp;!==&nbsp;null)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//保存路由键
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;self::$route&nbsp;=&nbsp;$route;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">设置视图层</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$_COOKIE[&#039;of_view&#039;][&#039;viewPath&#039;]&nbsp;=&nbsp;&#039;/&#039;&nbsp;.&nbsp;$route&nbsp;.&nbsp;&#039;/view&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;$temp;
&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;路由寻类
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;参数&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;params&nbsp;:&nbsp;系统参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;:&nbsp;类名
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;code&quot;&nbsp;:&amp;代码,&nbsp;更改执行的代码,&nbsp;null=不更改
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;file&quot;&nbsp;:&amp;路径,&nbsp;更改代码的路径,&nbsp;null=不更改
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;static&nbsp;function&nbsp;loadClass($params)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//路由以开启&nbsp;&amp;&amp;&nbsp;代码未被加载
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(self::$route&nbsp;&amp;&amp;&nbsp;$params[&#039;code&#039;]&nbsp;===&nbsp;null)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$file&nbsp;=&nbsp;self::$route&nbsp;.&nbsp;&#039;_&#039;&nbsp;.&nbsp;$params[&#039;className&#039;];
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$file&nbsp;=&nbsp;str_replace(array(&#039;_&#039;,&nbsp;&#039;\\&#039;),&nbsp;&#039;/&#039;,&nbsp;$file);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$file&nbsp;=&nbsp;ROOT_DIR&nbsp;.&nbsp;&#039;/&#039;&nbsp;.&nbsp;$file&nbsp;.&nbsp;&#039;.php&#039;;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//指定文件路径
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$params[&#039;file&#039;]&nbsp;=&nbsp;$file;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//指定代码内容
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$params[&#039;code&#039;]&nbsp;=&nbsp;file_get_contents($file);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}

core_route::init();
</pre>
        <h4 class="arguement">框架配置文件设置预加载类</h4>
        <pre>
&lt;?php
//修改框架配置文件中的&nbsp;preloaded&nbsp;项
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;//预先装载类
&nbsp;&nbsp;&nbsp;&nbsp;&#039;preloaded&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//加载路由
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;core_route&#039;
&nbsp;&nbsp;&nbsp;&nbsp;)
);
</pre>
        <h4 class="arguement">创建入口 /index.php</h4>
        <pre>
&lt;?php
//<font color="red">建立一个 route 文件后在其内建立 M层: model, V层: view, C层: ctrl 对应文件夹</font>
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//调度代码,&nbsp;这里的&quot;c&quot;参数假设是&nbsp;&quot;route_demo_test&quot;,&nbsp;&quot;a&quot;参数为&nbsp;&quot;index&quot;,&nbsp;<font color="red">route 假定路由文件夹</font>
if&nbsp;(isset($_GET[&#039;c&#039;]))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//提取组信息
&nbsp;&nbsp;&nbsp;&nbsp;$temp&nbsp;=&nbsp;explode(&#039;_&#039;,&nbsp;$_GET[&#039;c&#039;],&nbsp;2);
&nbsp;&nbsp;&nbsp;&nbsp;//设置路由
&nbsp;&nbsp;&nbsp;&nbsp;L::route($temp[0]);
&nbsp;&nbsp;&nbsp;&nbsp;//直接调用&nbsp;route_ctrl_demo_test&nbsp;实例中的&nbsp;index&nbsp;方法,&nbsp;直接访问&nbsp;ctrl_&nbsp;层,&nbsp;所以不需要安全校验&nbsp;null
&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;of::dispatch(&#039;ctrl_&#039;&nbsp;.&nbsp;$temp[1],&nbsp;isset($_GET[&#039;a&#039;])&nbsp;?&nbsp;$_GET[&#039;a&#039;]&nbsp;:&nbsp;&#039;index&#039;,&nbsp;null);
&nbsp;&nbsp;&nbsp;&nbsp;//返回数组转成json
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(is_array($result))&nbsp;echo&nbsp;json_encode($result);
}
</pre>
        <h4 class="arguement">创建控制层 /route/ctrl/demo/test.php</h4>
        <pre>
&lt;?php
//控制层类名以&nbsp;ctrl_&nbsp;开头
class&nbsp;ctrl_demo_test&nbsp;extends&nbsp;L&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;通过index.php?c=group_demo_test访问
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;function&nbsp;index()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//调用视图层
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;display();
&nbsp;&nbsp;&nbsp;&nbsp;}
}
</pre>
    </div>
</div>