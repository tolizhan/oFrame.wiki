<div class="title">
    <h1>了解插件</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        插件使用
    </h2>
    <ul class="block">
        <li>系统默认集成了一些第三方插件</li>
        <li>分前端和后端, 如: 前端 图表 上传 的封装, 后端 Excel Word 的操作</li>
        <li>通过开启框架配置_of.preloaded中的of_base_link_setup项可以启动插件调用</li>
        <li>前端通过 L.open(插件名, 插件参数) 调用对应插件</li>
        <li>后端通过 L::open(插件名) 开启对应插件</li>
    </ul>
    <h2 class="bottomBorder">
        插件集成
    </h2>
    <ul class="block">
        <li>可以将任何一个拥有独立功能的工具集成进来</li>
        <li><a href="gettingStarted-config#preloaded">但符合 Composer 规范的建议直接通过 composer 方式集成</a></li>
        <li>除框架自身集成的插件还可以自定义进行集成</li>
        <li>通过框架配置 _of.link.addin.pConfig 可集成php方式调用的插件, 默认 ROOT_DIR . &#039;/include/application/config.php&#039;</li>
        <li>通过框架配置 _of.link.addin.jConfig 可集成js方式调用的插件, 默认 ROOT_URL . &#039;/include/application/config.js&#039;</li>
    </ul>
    <h2 class="bottomBorder">
        集成php插件
    </h2>
    <ul class="block">
        <li>修改该配置文件的内容集成新插件, 并且不会因框架升级而被覆盖</li>
        <pre>
&lt;?php
$appDir&nbsp;=&nbsp;dirname(__FILE__);

switch&nbsp;($name)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//phpExcel
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;excel&#039;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;PHPExcel&#039;,&nbsp;false)&nbsp;||&nbsp;require&nbsp;$appDir&nbsp;.&nbsp;&#039;/PHPOffice/PHPExcel.php&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;
&nbsp;&nbsp;&nbsp;&nbsp;//phpWord
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;word&#039;&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;PHPWord&#039;,&nbsp;false)&nbsp;||&nbsp;require&nbsp;$appDir&nbsp;.&nbsp;&#039;/PHPOffice/PHPWord.php&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;
&nbsp;&nbsp;&nbsp;&nbsp;//phpSoap
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;soap&#039;&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;nusoap_base&#039;,&nbsp;false)&nbsp;||&nbsp;require&nbsp;$appDir&nbsp;.&nbsp;&#039;/nusoap/nusoap.php&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;
&nbsp;&nbsp;&nbsp;&nbsp;//phpMailer
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;mail&#039;&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;function_exists(&#039;PHPMailerAutoload&#039;)&nbsp;||&nbsp;require&nbsp;$appDir&nbsp;.&nbsp;&#039;/PHPMailer/PHPMailerAutoload.php&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;
&nbsp;&nbsp;&nbsp;&nbsp;//tcPdf
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;pdf&#039;&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;TCPDF&#039;,&nbsp;false)&nbsp;||&nbsp;require&nbsp;$appDir&nbsp;.&nbsp;&#039;/tcpdf/tcpdf.php&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;
&nbsp;&nbsp;&nbsp;&nbsp;//phprpc
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;phprpc&#039;&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;PHPRPC_Client&#039;,&nbsp;false)&nbsp;||
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;PHPRPC_Server&#039;,&nbsp;false)&nbsp;||
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;PHPRPC_Date&#039;,&nbsp;false)&nbsp;||
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;of::event(&#039;of::loadClass&#039;,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;filter&#039;&nbsp;=&gt;&nbsp;&#039;PHPRPC_&#039;,&nbsp;&#039;router&#039;&nbsp;=&gt;&nbsp;strtr(substr($appDir,&nbsp;strlen(ROOT_DIR)),&nbsp;&#039;\\&#039;,&nbsp;&#039;/&#039;)&nbsp;.&nbsp;&#039;/phprpc/PHPRPC_&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),&nbsp;true);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;
}</pre>
    </ul>
    <h2 class="bottomBorder">
        集成JS插件
    </h2>
    <ul class="block">
        <li>修改该配置文件的内容集成新插件, 并且不会因框架升级而被覆盖</li>
        <pre>
//插件访问根路径
var&nbsp;appUrl&nbsp;=&nbsp;config.slice(0,&nbsp;config.lastIndexOf(&#039;/&#039;));

/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;L.open&nbsp;使用的配置文件
&nbsp;*&nbsp;注明&nbsp;:&nbsp;
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;config&nbsp;默认为配置文件路径的字符串,&nbsp;须配置成插件对象的结构&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;插件键&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;path&quot;&nbsp;&nbsp;:&nbsp;插件根目录
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;list&quot;&nbsp;&nbsp;:&nbsp;加载的列表&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;相对path的js或css地址(_开头的为绝对路径或网址)&nbsp;:&nbsp;false=不调用,&nbsp;方法=加载后回调函数,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;ready&quot;&nbsp;:&nbsp;方法=加载js列表前调用
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;init&quot;&nbsp;&nbsp;:&nbsp;方法=加载完成后初始化
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;所有方法接受三个参数&nbsp;:&nbsp;(调用参数,&nbsp;当前配置,&nbsp;插件名),&nbsp;this=指定的window
&nbsp;*&nbsp;作者&nbsp;:&nbsp;Edgar.lee
&nbsp;*/
config&nbsp;=&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&#039;zTree&#039;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//插件根目录
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;path&#039;&nbsp;&nbsp;:&nbsp;appUrl&nbsp;+&nbsp;&#039;/zTree&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//加载的列表
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;list&#039;&nbsp;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;/js/jquery.ztree.core.js&#039;&nbsp;:&nbsp;false,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;/style/zTreeStyle.css&#039;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;false
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//加载前调用
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;ready&#039;&nbsp;:&nbsp;function&nbsp;(p,&nbsp;c)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(!window.jQuery)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;var&nbsp;temp&nbsp;=&nbsp;{};
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;temp[&#039;_&#039;&nbsp;+&nbsp;OF_URL&nbsp;+&nbsp;&#039;/att/link/jquery.js&#039;]&nbsp;=&nbsp;false;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//将jQuery插入到列表最前面
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c.list&nbsp;=&nbsp;L.each(temp,&nbsp;c.list);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(p&nbsp;&amp;&amp;&nbsp;p.expand)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for&nbsp;(var&nbsp;i&nbsp;in&nbsp;p.expand)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c.list[&#039;/js/jquery.ztree.&#039;&nbsp;+p.expand[i]+&nbsp;&#039;.js&#039;]&nbsp;=&nbsp;false;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//加载完调用
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;init&#039;&nbsp;&nbsp;:&nbsp;function&nbsp;()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;this.$.fn.zTree;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
    </ul>
</div>