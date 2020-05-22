<div class="title">
    <h1>为什么控制层类文件要返回true</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        这是防止非法访问的方法之一
    </h2>
    <div class="block">
        <h4 class="arguement">框架有多处安全限制</h4>
        <ol>
            <li>大概分三类, 输入输出数据安全, 请求意图访问限制, 安全风险功能</li>
            <li>一类: 系统会对请求参数做防注入处理, 对发送视图层参数做XSS编码处理</li>
            <li>二类: 包括控制层返回值和分页请求等位置只有通过安全校验才能访问</li>
            <li>三类: 对错误日志 扩展管理 多语言管理 生产环境需输入密码才能访问</li>
        </ol>
        <h4 class="arguement">控制层返回true并不是必须的</h4>
        <ol>
            <li>控制层的返回值与 <a href="helpManual-controller">of::dispatch()</a> 第三个参数相同时才可访问</li>
            <li>但第三个参数为 null 时除外, 它会允许访问任何类</li>
            <li>我们可以自定义规则, 比如当是控制层时, 为null, 否则设置 false 来达到目的</li>
            <li>当控制层返回 false 时, 不管如何都是禁止访问的</li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        这个MVC的写法不需要进行安全校验
    </h2>
    <div class="block">
        <h4 class="arguement">创建入口 /index.php</h4>
        <pre>
&lt;?php
//<font color="red">建立 M层: model, V层: view, C层: ctrl 对应文件夹</font>
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//调度代码,&nbsp;<font color="red">这里的&quot;c&quot;参数假设是 &quot;ctrl_test&quot;, &quot;a&quot;参数为 &quot;index&quot;</font>
if&nbsp;(isset($_GET[&#039;c&#039;]))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//初始化&nbsp;action&nbsp;参数
&nbsp;&nbsp;&nbsp;&nbsp;empty($_GET[&#039;a&#039;])&nbsp;&amp;&amp;&nbsp;$_GET[&#039;a&#039;]&nbsp;=&nbsp;&#039;index&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;//直接调用&nbsp;ctrl_test&nbsp;实例中的&nbsp;index&nbsp;方法,&nbsp;<font color="red">只允许访问 ctrl_ 层, 所以不需要安全校验 null</font>
&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;<a href="helpManual-controller">of::dispatch</a>($_GET[&#039;c&#039;],&nbsp;$_GET[&#039;a&#039;],&nbsp;<font color="red">strncmp(&#039;ctrl_&#039;, $_GET[&#039;c&#039;], 5) ? false : null</font>);
&nbsp;&nbsp;&nbsp;&nbsp;//返回数组转成json
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(is_array($result))&nbsp;echo&nbsp;json_encode($result);
}
</pre>
        <h4 class="arguement">创建控制层 /ctrl/test.php</h4>
        <pre>
&lt;?php
//控制层类名以&nbsp;ctrl_&nbsp;开头
class&nbsp;ctrl_test&nbsp;extends&nbsp;L&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;通过<font color="red">index.php?c=ctrl_test</font>访问
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;function&nbsp;index()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//调用model方法
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;model_demo_test::index();
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
    </div>
</div>