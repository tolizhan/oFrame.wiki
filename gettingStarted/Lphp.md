<div class="title">
    <h1>php L类</h1>
</div>
<div class="content">
    <h2 class="bottomBorder"> L类作用 </h2>
    <div class="block">
        作为框架的辅助类, 起到类似快捷方式的作用, 可以在预加载中调用 
        <a href="../helpManual/controller.md#link">of::link</a> 
        添加方法
        <br>
        <font color="red">框架配置preloaded加入&quot;of_base_link_setup&quot;来集成一些常用方法, 如下:</font>
    </div>
    <h2 class="bottomBorder arguement">内置方法</h2>
    <ul class="block">
        <li>
            <span class="arguement"> 
                work($code, $info = &#039;&#039;, $data = array()) 
                <span>
                    工作流 of::work 映射方法 
                    <a href="../helpManual/controller.md#work">详细</a>
                </span>
            </span>
            <div class="box">
                <div class="arguement bottomBorder">code<span>null, array, string, bool, number</span></div>
                of::work 对应参数
            </div>
            <div class="box">
                <div class="arguement bottomBorder">info<span>null, array, string, bool, number</span></div>
                of::work 对应参数
            </div>
            <div class="box">
                <div class="arguement bottomBorder">data<span>null, array, string, bool, number</span></div>
                of::work 对应参数
            </div>
        </li>
        <li> <span class="arguement"> display($tpl = null, $dir = null) <span>输出页面 of_view::display 映射方法</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">tpl<span>string</span></div>
                <div class="block">
                    模板名,默认调度方法名(不带扩展名)
                </div>
                <div class="arguement bottomBorder">dir<span>string</span></div>
                <div class="block">
                    相对磁盘根路径,默认相对视图根目录的调度类结构相同
                </div>
            </div>
        </li>
        <pre>
&lt;?php
//如 <a href="demo.md#login">模块层 $this-&gt;display();</a>, 实际上调用的就是
L::display(&#039;viewTest&#039;, self::path() . &#039;/tpl/demo/ofControllers&#039;);
?&gt;</pre>
        <li id="sql">
            <span class="arguement"> &amp;sql($sql, $key = &#039;default&#039;) <span>获取数据连接或执行sql <a href="../helpManual/dbLink.md#sql">详细</a></span> </span>
            <div class="box">
                <div class="arguement bottomBorder">sql<span>string, null, true, false</span></div>
                <div class="block">
                    字符串 = 执行传入的sql, null = 开启事务, true = 提交事务, false = 回滚事务
                </div>
            </div>
            <div class="box">
                <div class="arguement bottomBorder">key<span>string</span></div>
                多池区分符, 指定 框架配置[&#039;db&#039;] 中的键或者 of_db::setPool 设置的键
            </div>
        </li>
        <pre>
&lt;?php
L::sql(&#039;SELECT 1 a&#039;);                  //结果集 array(array(&#039;a&#039; =&gt; &#039;1&#039;));
?&gt;</pre>
        <li> <span class="arguement"> &amp;get($key = null, $default = null) <span>获取get数据</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">key<span>string</span></div>
                <div class="block">
                    用&quot;.&quot;分割数组层级的字符串
                </div>
                <div class="arguement bottomBorder">default</div>
                <div class="block">
                    数据不存在返回的数据
                </div>
            </div>
        </li>
        <pre>
&lt;?php
//假设 $_GET[&#039;a&#039;][&#039;b&#039;] === &#039;1&#039;;
L::get(&#039;a&#039;, &#039;none&#039;) == array(&#039;b&#039; =&gt; &#039;1&#039;);
L::get(&#039;a.b&#039;, &#039;none&#039;) === &#039;1&#039;;
L::get(&#039;a.c&#039;, &#039;none&#039;) === &#039;none&#039;;
?&gt;</pre>
        <li> <span class="arguement"> &amp;post($key = null, $default = null) <span>获取post数据</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">key<span>string</span></div>
                <div class="block">
                    用&quot;.&quot;分割数组层级的字符串
                </div>
                <div class="arguement bottomBorder">default</div>
                <div class="block">
                    数据不存在返回的数据
                </div>
            </div>
        </li>
        <li> <span class="arguement"> cookie($name, $value = null, $expire = null, $path = &#039;/&#039;, $domain = null, $secure = false, $httpOnly = false) <span>设定cookie</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">name<span>string</span></div>
                <div class="block">
                    指定cookie名称
                </div>
                <div class="arguement bottomBorder">value<span>string</span></div>
                <div class="block">
                    指定cookie值,null=删除
                </div>
                <div class="arguement bottomBorder">expire<span>string, int</span></div>
                <div class="block">
                    过期时间,数字=指定x秒后过期,时间=过期时间,默认关闭浏览器过期
                </div>
                <div class="arguement bottomBorder">path<span>string</span></div>
                <div class="block">
                    有效路径,默认&#039;/&#039;根路径
                </div>
                <div class="arguement bottomBorder">domain<span>string</span></div>
                <div class="block">
                    有效域,默认当前域
                </div>
                <div class="arguement bottomBorder">secure<span>bool</span></div>
                <div class="block">
                    true=只在https下有效,false(默认)=不限制
                </div>
                <div class="arguement bottomBorder">httpOnly<span>bool</span></div>
                <div class="block">
                    仅能通过http协议访问,如js等禁止访问,false(默认)=不限制,true=限制访问
                </div>
            </div>
        </li>
        <pre>
&lt;?php
L::cookie(&#039;a[b]&#039;, &#039;5&#039;);        //设置$_COOKIE[&#039;a&#039;][&#039;b&#039;] = &#039;5&#039;;
?&gt;</pre>
        <li> <span class="arguement"> &amp;buffer($mode = true, $pool = null) <span>输出缓冲控制</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">mode</div>
                <div class="block">
                    true=永久缓冲,false=关闭缓冲,null=清除缓冲,字符串=添加缓存内容
                </div>
                <div class="arguement bottomBorder">pool</div>
                <div class="block">
                    null=使用上次级别,字符串=对应缓冲池
                </div>
            </div>
        </li>
        <pre>
&lt;?php
/* 返回 :
 *      mode=bool              : 保存并返回在服务器中的缓存内容
 *      mode=字符串            : 保存并返回在服务器中的缓存内容, 同时输出pool缓冲池的内容
 *      mode=null              : 返回并清空缓冲内容
 *      mode=null,pool=false时 : 返回当期状态 {
 *          &quot;mode&quot; : 缓存状态,bool
 *          &quot;pool&quot; : 当前缓存池
 *      }
 */
echo &#039;php缓存控制示例&#039;;
L::buffer(false);                       //输出 &quot;php缓存控制示例&quot;, 关闭缓存, 下面的输出和同缓冲池的内容直接发送
for($i = 0; $i &lt; 3; ++$i) {
    sleep(1);                           //睡眠1秒
    echo $i;                            //每个1秒, 浏览器会收到 $i, <font color="red">在win下nts版本 或 webServer有二级缓存时, 不起作用</font>
}
L::buffer(true, &#039;aa&#039;);                  //下面的输出将保留在&quot;aa&quot;缓存池里
echo &#039;111&#039;;                             //&quot;111&quot;待存如&quot;aa&quot;, &quot;aa&quot;缓存池里目前是&quot;&quot;
L::buffer(true, &#039;bb&#039;);                  //下面的输出将保留在&quot;bb&quot;缓存池里, 返回最近输出内容&quot;111&quot;, &quot;aa&quot;缓存池里目前是&quot;111&quot;
echo &#039;xxx&#039;;                             //&quot;111&quot;待存如&quot;bb&quot;, &quot;bb&quot;缓存池里目前是&quot;&quot;
L::buffer(&#039;ooo&#039;, &#039;aa&#039;);                 //&quot;ooo&quot;将代替&quot;xxx&quot;被存入&quot;bb&quot;中, 返回&quot;xxx&quot;, &quot;bb&quot;缓存池里目前是&quot;ooo&quot;
echo &#039;222&#039;;                             //&quot;222&quot;待存如&quot;aa&quot;, &quot;aa&quot;缓存池里目前是&quot;111&quot;
$aa = L::buffer(true, &#039;bb&#039;);            //下面的输出将保留在&quot;bb&quot;缓存池里, 返回内容&quot;222&quot;, &quot;aa&quot;缓存池里目前是&quot;111222&quot;
echo &#039;333&#039;;                             //&quot;333&quot;待存如&quot;bb&quot;, &quot;bb&quot;缓存池里目前是&quot;ooo&quot;
$bb = L::buffer(true, &#039;aa&#039;);            //下面的输出将保留在&quot;aa&quot;缓存池里, &quot;333&quot;被存入&quot;bb&quot;中, 返回&quot;333&quot;, &quot;bb&quot;缓存池里目前是&quot;ooo333&quot;
echo &#039;444&#039;;                             //&quot;444&quot;待存如&quot;aa&quot;, &quot;aa&quot;缓存池里目前是&quot;111222&quot;
$cc = L::buffer(true, &#039;&#039;);              //<font color="red">只有&quot;&quot;的缓存池作为系统默认输出</font>, 返回&quot;444&quot;, &quot;aa&quot;缓存池里目前是&quot;111222444&quot;
echo &#039;&lt;br&gt;&#039;;
echo &#039;变量aa bb cc内容为: &#039;, $aa, &#039;-&#039;, $bb, &#039;-&#039;, $cc, &#039;&lt;br&gt;&#039;;     //222-333-444
echo &#039;aa缓存池的完整内容: &#039;, L::buffer(null, &#039;aa&#039;), &#039;&lt;br&gt;&#039;;       //111222444, &quot;aa&quot;缓存池里目前是&quot;&quot;
echo &#039;bb缓存池的完整内容: &#039;, L::buffer(null, &#039;bb&#039;);               //ooo333, &quot;bb&quot;缓存池里目前是&quot;&quot;
?&gt;</pre>
        <li>
            <span class="arguement"> header($code, $text = null) <span>发送头信息</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">code<span>string, int</span></div>
                <div class="block">
                    数字=指定状态码,字符串=指定头信息
                </div>
                <div class="arguement bottomBorder">text<span>string, int, bool</span></div>
                <div class="block">
                    text为字符串=指定头信息,text为布尔=指定是否可替换,text为数字=指定code跳转状态码
                </div>
            </div>
        </li>
        <li>
            <span class="arguement"> rule(&amp;$rule, $exit = true) <span>请求参数规则验证</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">rule<span>array</span></div>
                <div class="block">
                    验证的规则 <pre class="block">{
    调度的方法名 : {
        $GLOBALS 中的get post等键名 : {
            符合 <a href="../components/data.md#rule">of_base_com_data::rule</a> 规则
        }
    }
}</pre>
                </div>
                <div class="arguement bottomBorder">exit<span>bool</span></div>
                <div class="block">
                    校验失败是否停止, true=停止, false=返回
                </div>
            </div>
        </li>
        <pre>
&lt;?php
//定义全局规则
$rule = array(
    &#039;getMsgs&#039; =&gt; array(
        &#039;get&#039; =&gt; array(
            &#039;size&#039; =&gt; &#039;int&#039;
        )
    )
);

<font color="red">//无返回, 校验失败直接 exit 并输出标准json响应结构</font>
L::rule($rule);</pre>
    </ul>
    <h2 class="bottomBorder arguement">组件调用</h2>
    <div class="block">
        <ol>
            <li>当L被继承时可以快速创建/base/com/中的对象</li>
            <li>通过 $this-&gt;_组件的文件名(不带扩展名) 来创建对象</li>
        </ol>
        <pre>
&lt;?php
/**
 * 以下代码等同于
 * $obj = new of_base_com_str;
 * $obj-&gt;strsub(&#039;我a是m&#039;, 2) === &#039;是m&#039;;
 */
$this-&gt;_str-&gt;strsub(&#039;我a是m&#039;, 2) === &#039;是m&#039;;        //按字符截取UTF8字符串,<a href="../components/common.md">详细参看 &quot;组件使用&quot; 章节</a>
?&gt;</pre>
    </div>
    <h2 class="bottomBorder arguement">插件调用<span class="fontSize">通过 <a href="../integrated/phpAddin.md">L::open 打开</a> &quot;/addin/config.php&quot; 加载对应插件</span></h2>
    <ul class="block">
        <li> 
            <pre>
&lt;?php    // &quot;/addin/config.php&quot; 配置文件
switch( $name ) {
    case &#039;excel&#039;:                                                                                                       //phpExcel
        class_exists(&#039;PHPExcel&#039;, false) || require OF_DIR . &#039;/addin/PHPOffice/PHPExcel.php&#039;;
    case &#039;word&#039; :                                                                                                       //phpWord
        class_exists(&#039;PHPWord&#039;, false) || require OF_DIR . &#039;/addin/PHPOffice/PHPWord.php&#039;;
    case &#039;soap&#039; :                                                                                                       //phpSoap
        class_exists(&#039;nusoap_base&#039;, false) || require OF_DIR . &#039;/addin/nusoap/nusoap.php&#039;;
    case &#039;mail&#039; :                                                                                                       //phpMailer
        function_exists(&#039;PHPMailerAutoload&#039;) || require OF_DIR . &#039;/addin/PHPMailer/PHPMailerAutoload.php&#039;;
    case &#039;pdf&#039; :                                                                                                        //tcPdf
        class_exists(&#039;TCPDF&#039;, false) || require OF_DIR . &#039;/addin/tcpdf/tcpdf.php&#039;;
    case &#039;phprpc&#039; :                                                                                                     //phprpc
        class_exists(&#039;PHPRPC_Client&#039;, false) || 
        class_exists(&#039;PHPRPC_Server&#039;, false) || 
        class_exists(&#039;PHPRPC_Date&#039;, false) || of::event(&#039;of::loadClass&#039;, array(
            &#039;classPre&#039; =&gt; &#039;PHPRPC_&#039;, &#039;mapping&#039; =&gt; substr(OF_DIR, strlen(ROOT_DIR)) . &#039;/addin/phprpc/phprpc_&#039;
        ), true);
}</pre>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        模块方法
        <span class="fontSize">只有对应模块启用才可以使用的方法</span>
    </h2>
    <ul class="block">
        <li>
            <span class="arguement">
                fireHook($type, $params = null)
                <span>触发公有钩子 <a href="../extension/structure.md">参看扩展开发</a></span>
            </span>
        </li>
        <li>
            <span class="arguement">
                &amp;getText($string, $params = null) 
                <span>获取翻译文本, <a href="language.md#phpGetText">参看多语言包</a></span>
            </span>
        </li>
        <li>
            <span class="arguement">
                &amp;getHtmlTpl($params)
                <span>获取html模板的编译文件路径 <a href="../helpManual/htmlTpl.md">参看模板引擎</a></span>
            </span>
        </li>
    </ul>
</div>