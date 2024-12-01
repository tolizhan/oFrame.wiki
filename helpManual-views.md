<div class="title">
    <h1>视图层核心</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">
        of_view::inst()
        <span class="fontSize">获取实例化对象, 全框架是同一对象</span>
    </h2>
    <div class="block">
        <pre>
&lt;?php
of_view::inst()&nbsp;===&nbsp;of_view::inst();</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_view::path($isUrl = false)
        <span class="fontSize">读取视图路径</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">isUrl<span>string</span></div>
            false=读取磁盘目录,true=网络路径<br>
            <font color="red">第一次读取时</font>通过 $_COOKIE[&#039;of_view&#039;][&#039;viewPath&#039;] 或 of::config(&#039;_of.view.tplPath&#039;) 初始化
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
//模拟通过程序切换视图模版路径
$_COOKIE[&#039;of_view&#039;][&#039;viewPath&#039;]&nbsp;=&nbsp;&#039;/views&#039;;
//读取模版磁盘路径
of_view::path(false)&nbsp;===&nbsp;ROOT_DIR&nbsp;.&nbsp;&#039;/views&#039;;
//读取模版网络路径
of_view::path(true)&nbsp;===&nbsp;ROOT_URL&nbsp;.&nbsp;&#039;/views&#039;;</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_view::display($tpl = null)
        <span class="fontSize">加载模板页面, 触发of_view::display事件</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">tpl<span>string</span></div>
            模板名,默认调度方法名.视图扩展名<br>
            &#039;/&#039;开头=相对当前视根目录<br>
            &#039;_&#039;开头=完整的磁盘目录<br>
            其它 &nbsp; =相对当前视根目录的调度类结构路径
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        of_view::head($params = array(), $data = null)
        <span class="fontSize">打印通用HTML头</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">params<span>array, string</span></div>
            <pre class="block">
一个打印的相关信息,如果=false则打印HTML尾信息,&nbsp;array=打印HTML头信息{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;title&quot;&nbsp;&nbsp;:&nbsp;网页的标题
&nbsp;&nbsp;&nbsp;&nbsp;&quot;js&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;在网页&lt;/body&gt;前加载js路径,&nbsp;以/view/js为根目录
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;string&nbsp;=&nbsp;相当&nbsp;[string]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array&nbsp;=&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;指定防重判断键,&nbsp;不指定用值做判断&nbsp;:&nbsp;js路径,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&quot;css&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;在网页&lt;head&gt;中加载css路径,&nbsp;以/view/css为根目录,&nbsp;同&quot;js&quot;结构
&nbsp;&nbsp;&nbsp;&nbsp;&quot;head&quot;&nbsp;&nbsp;&nbsp;:&nbsp;在网页&lt;head&gt;中写入文本,&nbsp;&quot;_/&quot;开头通过include加载,&nbsp;同&quot;js&quot;结构
&nbsp;&nbsp;&nbsp;&nbsp;&quot;body&quot;&nbsp;&nbsp;&nbsp;:&nbsp;在网页&lt;body&gt;中写入属性,&nbsp;同&quot;js&quot;结构
&nbsp;&nbsp;&nbsp;&nbsp;&quot;before&quot;&nbsp;:&nbsp;在网页&lt;body&gt;后写入文本,&nbsp;同&quot;js&quot;结构
&nbsp;&nbsp;&nbsp;&nbsp;&quot;after&quot;&nbsp;&nbsp;:&nbsp;在网页&lt;/body&gt;前写入文本,&nbsp;同&quot;js&quot;结构
}</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">data<span>string, array</span></div>
            当 params 为数组键时(title, js, ...), 单独添加对应类型数据结构
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
of_view::head(&#039;js&#039;,&nbsp;&#039;/demo.js&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//在php文件中使用,加载&nbsp;of_view::path(true)&nbsp;.&nbsp;&#039;/js/demo.js&#039;&nbsp;文件
of_view::head(array(&#039;title&#039;&nbsp;=&gt;&nbsp;&#039;演示标题&#039;));&nbsp;&nbsp;&nbsp;&nbsp;//在模板文件中使用,<font color="red">会输出html头</font>
</pre>
    </div>
</div>