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
&nbsp;&nbsp;&nbsp;&nbsp;&quot;js&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;在网页</pre></li></ul></div>