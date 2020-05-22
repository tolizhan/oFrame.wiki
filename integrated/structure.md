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
        <li><a href="../gettingStarted/config.md#preloaded">但符合 Composer 规范的建议直接通过 composer 方式集成</a></li>
        <li>除框架自身集成的插件还可以自定义进行集成</li>
        <li>通过框架配置 _of.link.addin.pConfig 可集成php方式调用的插件, 默认 OF_DIR . &#039;/addin/config.php&#039;</li>
        <li>通过框架配置 _of.link.addin.jConfig 可集成js方式调用的插件, 默认 OF_URL . &#039;/addin/config.js&#039;</li>
    </ul>
    <h2 class="bottomBorder">
        集成php插件
    </h2>
    <ul class="block">
        <li>修改 _of.link.addin.pConfig 到系统路径, 并拷贝 OF_DIR/addin/config.php 到此</li>
        <li>修改该配置文件的内容集成新插件, 并且不会因框架升级而被覆盖</li>
        <pre>
&lt;?php
switch ($name) {
    //phpExcel
    case &#039;excel&#039;:
        class_exists(&#039;PHPExcel&#039;, false) || require OF_DIR . &#039;/addin/PHPOffice/PHPExcel.php&#039;;
        break;
    //phpWord
    case &#039;word&#039; :
        class_exists(&#039;PHPWord&#039;, false) || require OF_DIR . &#039;/addin/PHPOffice/PHPWord.php&#039;;
        break;
    //phpSoap
    case &#039;soap&#039; :
        class_exists(&#039;nusoap_base&#039;, false) || require OF_DIR . &#039;/addin/nusoap/nusoap.php&#039;;
        break;
    //phpMailer
    case &#039;mail&#039; :
        function_exists(&#039;PHPMailerAutoload&#039;) || require OF_DIR . &#039;/addin/PHPMailer/PHPMailerAutoload.php&#039;;
        break;
    //tcPdf
    case &#039;pdf&#039; :
        class_exists(&#039;TCPDF&#039;, false) || require OF_DIR . &#039;/addin/tcpdf/tcpdf.php&#039;;
        break;
    //phprpc
    case &#039;phprpc&#039; :
        class_exists(&#039;PHPRPC_Client&#039;, false) || 
        class_exists(&#039;PHPRPC_Server&#039;, false) || 
        class_exists(&#039;PHPRPC_Date&#039;, false) || 
        of::event(&#039;of::loadClass&#039;, array(
            &#039;classPre&#039; =&gt; &#039;PHPRPC_&#039;, &#039;mapping&#039; =&gt; substr(OF_DIR, strlen(ROOT_DIR)) . &#039;/addin/phprpc/PHPRPC_&#039;
        ));
        break;
}</pre>
    </ul>
    <h2 class="bottomBorder">
        集成JS插件
    </h2>
    <ul class="block">
        <li>修改 _of.link.addin.jConfig 到系统路径, 并拷贝 OF_DIR/addin/config.js 到此</li>
        <li>修改该配置文件的内容集成新插件, 并且不会因框架升级而被覆盖</li>
        <pre>
/**
 * 描述 : L.open 使用的配置文件
 * 结构 : {
 *      插件键 : {
 *          &quot;list&quot;  : 加载的js列表 {
 *              js或css地址 : false=不调用, 方法=加载后回调函数,
 *              ...
 *          },
 *          &quot;ready&quot; : 方法=加载js列表前调用
 *          &quot;init&quot;  : 方法=加载完成后初始化
 *      }
 *  }
 * 注明 : 
 *      每个方法执行时会得到三个参数(调用参数, 当前配置, 插件名), this=指定的window
 */
{
    &#039;zTree&#039; : {
        &#039;list&#039;  : {
            &#039;/zTree/js/jquery.ztree.core.js&#039; : false,
            &#039;/zTree/style/zTreeStyle.css&#039;    : false
        },
        //加载前调用
        &#039;ready&#039; : function (p, c) {
            if( p &amp;&amp; p.expand ) {
                for(var i in p.expand) {
                    c.list[&#039;/zTree/js/jquery.ztree.&#039; +p.expand[i]+ &#039;.js&#039;] = false;
                }
            }
        },
        //加载完调用
        &#039;init&#039;  : function () {
            return this.$.fn.zTree;
        }
    }
}</pre>
    </ul>
</div>