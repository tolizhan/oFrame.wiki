<div class="title">
    <h1>入门演示</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        演示准备
    </h2>
    <div class="block">
        <ol>
            <li>按<a href="gettingStarted-deploy">正式部署</a>完成操作后, 根目录仅有include, index.php 和 license.txt</li>
            <li>在index.php同级分别创建 model view ctrl 文件夹, 形成一个MVC架构模式</li>
            <li>当然也可以使用<a href="FAQ-architect">其它模式</a></li>
            <li>
                访问时, 控制层类名不是&quot;serv&quot;和&quot;of&quot;开头的, 默认会开启session,
                详见 <a href="gettingStarted-config#ofConfig">框架配置_of.session.autoStart</a>
                与 <a href="helpManual-session">框架会话</a>
            </li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">
        Hello World
        <span class="fontSize">一个面向过程的小脚本</span>
    </h2>
    <div class="block">
        <h4 class="arguement">创建入口文件 /test.php 文件</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;入口文件,&nbsp;支持面向过程开发
&nbsp;*/
//框架唯一入口
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//调用<a href="components-str">文本封装</a>生成唯一值
echo&nbsp;of_base_com_str::uniqid(),&nbsp;&quot;&lt;br&gt;\n&quot;;
//调用<a href="gettingStarted-Lphp">快捷方法</a>查询SQL语句
print_r(L::sql(&#039;SELECT&nbsp;1&#039;));</pre>
        <h4 class="arguement">运行 /test.php 结果如下</h4>
        <pre class="nocode">
fe6583ee08684d9587bac3b5b564f883
Array&nbsp;(&nbsp;[0]&nbsp;=&gt;&nbsp;Array&nbsp;(&nbsp;[1]&nbsp;=&gt;&nbsp;1&nbsp;)&nbsp;)</pre>
    </div>
    <h2 class="bottomBorder arguement">
        常规演示
        <span class="fontSize">中小系统推荐使用</span>
    </h2>
    <div class="block">
        <h4 class="arguement">创建模型层 /model/test.php</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;模型层,&nbsp;类的命名方式&nbsp;<a href="gettingStarted-preface#note">规范注意第4条</a>
&nbsp;*/
class&nbsp;model_test&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;返回传递前端的参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;static&nbsp;function&nbsp;argv()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;&#039;后台参数传递到视图层&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        <h4 class="arguement">创建控制层 /ctrl/test.php 文件</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;控制层
&nbsp;*/
class&nbsp;ctrl_test&nbsp;extends&nbsp;<font color="red">L</font>&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//L内提供了快速访问的方法,如数据库,语言包,组件等静态方法&nbsp;继承后使用更方便
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;在入口文件中我们定义了默认请求方法为index
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;index()&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//通过<font color="red">index.php?c=ctrl_test</font>访问
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;这个默认的加载方法&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;使用视图层
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;view()&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//通过<font color="red">index.php?c=ctrl_test&amp;a=view</font>访问
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;view-&gt;argA&nbsp;=&nbsp;model_test::argv();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//向视图层传递数据,没继承L,可以操作&nbsp;<a href="helpManual-views">of_view::inst()</a>&nbsp;返回的对象
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;view-&gt;argB&nbsp;=&nbsp;of_base_com_str::uniqid();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//生成唯一值
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;view-&gt;argC&nbsp;=&nbsp;&#039;&lt;input&gt;&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">属性不带下划线的<a href="helpManual-xssFilter">会被编码</a></font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;view-&gt;_argD&nbsp;=&nbsp;&#039;&lt;input&gt;&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">属性带下划线的不会被编码</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">$this-&gt;display(&#039;/test.html&#039;);</font>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//加载视图模板,映射的方法是&nbsp;of_view::display(模板路径)
&nbsp;&nbsp;&nbsp;&nbsp;}
}
<font color="red">return true;</font>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//安全校验,允许访问的文件返回值必须与控制层校验值相同</pre>
        <h4 class="arguement">创建视图层 /view/test.html</h4>
        <pre>
&lt;!doctype&nbsp;html&gt;
&lt;html&gt;
&lt;head&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;meta&nbsp;charset=&quot;UTF-8&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;title&gt;使用<a href="gettingStarted-htmlTpl">模板引擎</a>作为试图&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;input&nbsp;_value=&quot;$this-&gt;argA&quot;&nbsp;value=&quot;编译前&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;input&nbsp;_value=&quot;$this-&gt;argB&quot;&nbsp;value=&quot;唯一值&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;!--&lt;?
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;$this-&gt;argC,&nbsp;$this-&gt;_argD;
&nbsp;&nbsp;&nbsp;&nbsp;?&gt;--&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
        <h4 class="arguement">运行 /?c=ctrl_test&amp;a=view 结果如下</h4>
        <pre><input value="后台参数传递到视图层" type="text"><input value="2e079e57bb7bfbbc74e2727069f3745d" type="text">&lt;input&gt;<input type="text"></pre>
    </div>
    <h2 class="bottomBorder arguement">
        命名空间
        <span class="fontSize">大型系统推荐使用</span>
    </h2>
    <div class="block">
        <h4 class="arguement">修改入口文件 /index.php</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;控制层共享文件,&nbsp;控制层文件与类名相同,&nbsp;以$_GET[&#039;a&#039;]作为方法名(默认index)
&nbsp;*/
//加载核心
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//调度代码
if&nbsp;(isset($_GET[&#039;c&#039;]))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//类名,&nbsp;动作,&nbsp;安全校验
&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;of::dispatch(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;strtr($_GET[&#039;c&#039;],&nbsp;&#039;_&#039;,&nbsp;&#039;\\&#039;),&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">改成使用命名方式调用</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isset($_GET[&#039;a&#039;])&nbsp;?&nbsp;$_GET[&#039;a&#039;]&nbsp;:&nbsp;&#039;index&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PHP_SAPI&nbsp;===&nbsp;&#039;cli&#039;&nbsp;?&nbsp;null&nbsp;:&nbsp;true
&nbsp;&nbsp;&nbsp;&nbsp;);
&nbsp;&nbsp;&nbsp;&nbsp;//返回数组转成json
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(is_array($result))&nbsp;echo&nbsp;\of\base\com\data::json($result);&nbsp;&nbsp;&nbsp;//<font color="red">依然可以是 of_base_com_data 方式调用</font>
}</pre>
        <h4 class="arguement">创建模型层 /model/test.php</h4>
        <pre>
&lt;?php
namespace&nbsp;model;
/**
&nbsp;*&nbsp;模型层
&nbsp;*/
class&nbsp;test&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;返回传递前端的参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;static&nbsp;function&nbsp;argv()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;&#039;后台参数传递到视图层&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        <h4 class="arguement">创建控制层 /ctrl/test.php 文件</h4>
        <pre>
&lt;?php
namespace&nbsp;ctrl;
use&nbsp;of\base\com\str;

/**
&nbsp;*&nbsp;控制层
&nbsp;*/
class&nbsp;test&nbsp;extends&nbsp;<font color="red">\L</font>&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//L是根命名空间,&nbsp;故需要用&quot;\&quot;
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;定义的默认请求方法为index
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;index()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;这个默认的加载方法&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;使用视图层
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;view()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;view-&gt;argA&nbsp;=&nbsp;\model\test::argv();
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;view-&gt;argB&nbsp;=&nbsp;str::uniqid();
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;display(&#039;/test.html&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;}
}
return&nbsp;true;</pre>
        <h4 class="arguement">创建视图层 /view/test.html</h4>
        <pre>
&lt;!doctype&nbsp;html&gt;
&lt;html&gt;
&lt;head&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;meta&nbsp;charset=&quot;UTF-8&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;title&gt;使用<a href="gettingStarted-htmlTpl">模板引擎</a>作为试图&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;input&nbsp;_value=&quot;$this-&gt;argA&quot;&nbsp;value=&quot;编译前&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;input&nbsp;_value=&quot;$this-&gt;argB&quot;&nbsp;value=&quot;唯一值&quot;&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
        <h4 class="arguement">运行 /?c=ctrl_test&amp;a=view 结果如下</h4>
        <pre><input value="后台参数传递到视图层" type="text"><input value="2e079e57bb7bfbbc74e2727069f3745d" type="text"></pre>
    </div>
</div>