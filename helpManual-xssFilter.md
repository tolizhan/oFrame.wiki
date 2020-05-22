<div class="title">
    <h1>XSS 防御</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        框架配置[&#039;preloaded&#039;][] 中添加 &#039;of_base_xssFilter_main&#039; 启动
    </h2>
    <div class="block">
        框架内置会将所有请求数据进行防注入处理( &quot; -&gt; \&quot; ),但并不会对输出数据进行任何编码处理,<br>
        当启动 &#039;of_base_xssFilter_main&#039; 模块后,会编码(htmlspecialchars)视图对象中属性名非&quot;_&quot;开始的所有子数据的<font color="red">字符串键和值</font>,<br>
        是否开启该模块取决于项目需求及开发方式,但不管如何,花样之多的XSS都是我们时时要注意的问题
    </div>
    <h2 class="bottomBorder">
        开发演示
    </h2>
    <div class="block">
        <pre>
&lt;?php
class&nbsp;demo&nbsp;extends&nbsp;L&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;test()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;view-&gt;attr&nbsp;=&nbsp;array(&#039;k&quot;ey&#039;&nbsp;=&gt;&nbsp;&quot;&lt;&gt;&quot;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//编码为&nbsp;array(&#039;k&amp;quot;ey&#039;&nbsp;=&gt;&nbsp;&quot;&amp;lt;&amp;gt;&quot;),&nbsp;<font color="red">只会编码字符串</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;view-&gt;<font color="red">_</font>attr&nbsp;=&nbsp;array(&#039;k&quot;ey&#039;&nbsp;=&gt;&nbsp;&quot;&lt;&gt;&quot;);&nbsp;&nbsp;&nbsp;&nbsp;//因为&quot;_&quot;开始的属性名,所以不会编码
&nbsp;&nbsp;&nbsp;&nbsp;}
}
?&gt;</pre>
    </div>
    <h2 class="bottomBorder arguement">
        XSS 详细描述
        <span class="fontSize"><a href="helpManual-http:-www.freebuf.com-articles-web-9977" target="_blank">原文地址</a></span>
    </h2>
    <div class="block">
        <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/xssFilter_dom.png" style="width: 100%;">
    </div>
</div>