<div class="title">
    <h1>php L类</h1>
</div>
<div class="content">
    <h2 class="bottomBorder"> L类作用 </h2>
    <div class="block">
        作为框架的辅助类, 起到类似快捷方式的作用, 可以在预加载中调用 
        <a href="helpManual-controller#link">of::link</a> 
        添加方法
        <br>
        <font color="red">框架配置preloaded加入&quot;of_base_link_setup&quot;来集成一些常用方法, 如下:</font>
    </div>
    <h2 class="bottomBorder arguement">内置方法</h2>
    <ul class="block">
        <li>
            <span class="arguement"> 
                session($type = true) 
                <span>开关SESSION</span>
            </span>
            <div class="box">
                <div class="arguement bottomBorder">type<span>bool</span></div>
                true=开启, false=关闭
            </div>
        </li>
        <li>
            <span class="arguement">
                &amp;getText($string, $params = null)
                <span>获取翻译文本, <a href="gettingStarted-language#phpGetText">参看多语言包</a></span>
            </span>
            <div class="box">
                <div class="arguement bottomBorder">string<span>string</span></div>
                指定需要翻译的文本
            </div>
            <div class="box">
                <div class="arguement bottomBorder">params<span>array</span></div>
                相关复选参数
            </div>
        </li>
        <li>
            <span class="arguement">
                &amp;json($data, $mode = 1)
                <span>安全的json, <a href="components-data#json">详细</a></span>
            </span>
            <div class="box">
                <div class="arguement bottomBorder">data<span>string, array</span></div>
                编码或解码的数据
            </div>
            <div class="box">
                <div class="arguement bottomBorder">mode<span>int</span></div>
                <pre class="block">
位运算操作选项
0=解码
&nbsp;&nbsp;&nbsp;&nbsp;2=解码前去掉反斜杠
1=编码
&nbsp;&nbsp;&nbsp;&nbsp;2=编码后添加反斜杠</pre>
            </div>
        </li>
        <li>
            <span class="arguement">
                uniqid($prefix = &#039;&#039;, $isShow = true, $minLen = 3)
                <span>获取更具唯一性的ID, <a href="components-str#uniqid">详细</a></span>
            </span>
            <div class="box">
                <div class="arguement bottomBorder">prefix<span>string</span></div>
                编码前缀, 不同前缀并发互不影响, &#039;&#039;=全局32位小写唯一编码, 其它=系统级可排序唯一短编码
            </div>
            <div class="box">
                <div class="arguement bottomBorder">isShow<span>int, bool, string</span></div>
                <pre class="block">
功能操作
数字&nbsp;&nbsp;&nbsp;=&nbsp;代替minLen参数,
布尔&nbsp;&nbsp;&nbsp;=&nbsp;显示前缀,&nbsp;true=显示,&nbsp;false=隐藏
字符串&nbsp;=&nbsp;时间结构,&nbsp;用&quot;\&quot;转义,&nbsp;默认&quot;ymdHis&quot;,&nbsp;如:&nbsp;&quot;\y\m\dymd-&quot;</pre>
            </div>
            <div class="box">
                <div class="arguement bottomBorder">minLen<span>int</span></div>
                自增值最小长度, prefix不为空时有效, 默认3
            </div>
        </li>
        <li>
            <span class="arguement"> 
                work($code, $info = &#039;&#039;, $data = array()) 
                <span>
                    工作流 of::work 映射方法 
                    <a href="helpManual-controller#work">详细</a>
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
//如&nbsp;<a href="gettingStarted-demo#login">模块层 $this-&gt;display();</a>,&nbsp;实际上调用的就是
L::display(&#039;viewTest&#039;,&nbsp;self::path()&nbsp;.&nbsp;&#039;/tpl/demo/ofControllers&#039;);
?&gt;</pre>
        <li id="sql">
            <span class="arguement"> &amp;sql($sql, $key = &#039;default&#039;) <span>获取数据连接或执行sql <a href="helpManual-dbLink#sql">详细</a></span> </span>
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
L::sql(&#039;SELECT&nbsp;1&nbsp;a&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//结果集&nbsp;array(array(&#039;a&#039;&nbsp;=&gt;&nbsp;&#039;1&#039;));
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
//假设&nbsp;$_GET[&#039;a&#039;][&#039;b&#039;]&nbsp;===&nbsp;&#039;1&#039;;
L::get(&#039;a&#039;,&nbsp;&#039;none&#039;)&nbsp;==&nbsp;array(&#039;b&#039;&nbsp;=&gt;&nbsp;&#039;1&#039;);
L::get(&#039;a.b&#039;,&nbsp;&#039;none&#039;)&nbsp;===&nbsp;&#039;1&#039;;
L::get(&#039;a.c&#039;,&nbsp;&#039;none&#039;)&nbsp;===&nbsp;&#039;none&#039;;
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
L::cookie(&#039;a[b]&#039;,&nbsp;&#039;5&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//设置$_COOKIE[&#039;a&#039;][&#039;b&#039;]&nbsp;=&nbsp;&#039;5&#039;;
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
/*&nbsp;返回&nbsp;:
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mode=bool&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;保存并返回在服务器中的缓存内容
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mode=字符串&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;保存并返回在服务器中的缓存内容,&nbsp;同时输出pool缓冲池的内容
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mode=null&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;返回并清空缓冲内容
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mode=null,pool=false时&nbsp;:&nbsp;返回当期状态&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mode&quot;&nbsp;:&nbsp;缓存状态,bool
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;:&nbsp;当前缓存池
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*/
echo&nbsp;&#039;php缓存控制示例&#039;;
L::buffer(false);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//输出&nbsp;&quot;php缓存控制示例&quot;,&nbsp;关闭缓存,&nbsp;下面的输出和同缓冲池的内容直接发送
for($i&nbsp;=&nbsp;0;&nbsp;$i&nbsp;&lt;&nbsp;3;&nbsp;++$i)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;sleep(1);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//睡眠1秒
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;$i;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//每个1秒,&nbsp;浏览器会收到&nbsp;$i,&nbsp;<font color="red">在win下nts版本 或 webServer有二级缓存时, 不起作用</font>
}
L::buffer(true,&nbsp;&#039;aa&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//下面的输出将保留在&quot;aa&quot;缓存池里
echo&nbsp;&#039;111&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&quot;111&quot;待存如&quot;aa&quot;,&nbsp;&quot;aa&quot;缓存池里目前是&quot;&quot;
L::buffer(true,&nbsp;&#039;bb&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//下面的输出将保留在&quot;bb&quot;缓存池里,&nbsp;返回最近输出内容&quot;111&quot;,&nbsp;&quot;aa&quot;缓存池里目前是&quot;111&quot;
echo&nbsp;&#039;xxx&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&quot;111&quot;待存如&quot;bb&quot;,&nbsp;&quot;bb&quot;缓存池里目前是&quot;&quot;
L::buffer(&#039;ooo&#039;,&nbsp;&#039;aa&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&quot;ooo&quot;将代替&quot;xxx&quot;被存入&quot;bb&quot;中,&nbsp;返回&quot;xxx&quot;,&nbsp;&quot;bb&quot;缓存池里目前是&quot;ooo&quot;
echo&nbsp;&#039;222&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&quot;222&quot;待存如&quot;aa&quot;,&nbsp;&quot;aa&quot;缓存池里目前是&quot;111&quot;
$aa&nbsp;=&nbsp;L::buffer(true,&nbsp;&#039;bb&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//下面的输出将保留在&quot;bb&quot;缓存池里,&nbsp;返回内容&quot;222&quot;,&nbsp;&quot;aa&quot;缓存池里目前是&quot;111222&quot;
echo&nbsp;&#039;333&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&quot;333&quot;待存如&quot;bb&quot;,&nbsp;&quot;bb&quot;缓存池里目前是&quot;ooo&quot;
$bb&nbsp;=&nbsp;L::buffer(true,&nbsp;&#039;aa&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//下面的输出将保留在&quot;aa&quot;缓存池里,&nbsp;&quot;333&quot;被存入&quot;bb&quot;中,&nbsp;返回&quot;333&quot;,&nbsp;&quot;bb&quot;缓存池里目前是&quot;ooo333&quot;
echo&nbsp;&#039;444&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&quot;444&quot;待存如&quot;aa&quot;,&nbsp;&quot;aa&quot;缓存池里目前是&quot;111222&quot;
$cc&nbsp;=&nbsp;L::buffer(true,&nbsp;&#039;&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">只有&quot;&quot;的缓存池作为系统默认输出</font>,&nbsp;返回&quot;444&quot;,&nbsp;&quot;aa&quot;缓存池里目前是&quot;111222444&quot;
echo&nbsp;&#039;&lt;br&gt;&#039;;
echo&nbsp;&#039;变量aa&nbsp;bb&nbsp;cc内容为:&nbsp;&#039;,&nbsp;$aa,&nbsp;&#039;-&#039;,&nbsp;$bb,&nbsp;&#039;-&#039;,&nbsp;$cc,&nbsp;&#039;&lt;br&gt;&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//222-333-444
echo&nbsp;&#039;aa缓存池的完整内容:&nbsp;&#039;,&nbsp;L::buffer(null,&nbsp;&#039;aa&#039;),&nbsp;&#039;&lt;br&gt;&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//111222444,&nbsp;&quot;aa&quot;缓存池里目前是&quot;&quot;
echo&nbsp;&#039;bb缓存池的完整内容:&nbsp;&#039;,&nbsp;L::buffer(null,&nbsp;&#039;bb&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//ooo333,&nbsp;&quot;bb&quot;缓存池里目前是&quot;&quot;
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
&nbsp;&nbsp;&nbsp;&nbsp;调度的方法名&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$GLOBALS&nbsp;中的get&nbsp;post等键名&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;符合&nbsp;<a href="components-data#rule">of_base_com_data::rule</a>&nbsp;规则
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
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
$rule&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;getMsgs&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;get&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;size&#039;&nbsp;=&gt;&nbsp;&#039;int&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;)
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
&nbsp;*&nbsp;以下代码等同于
&nbsp;*&nbsp;$obj&nbsp;=&nbsp;new&nbsp;of_base_com_str;
&nbsp;*&nbsp;$obj-&gt;strsub(&#039;我a是m&#039;,&nbsp;2)&nbsp;===&nbsp;&#039;是m&#039;;
&nbsp;*/
$this-&gt;_str-&gt;strsub(&#039;我a是m&#039;,&nbsp;2)&nbsp;===&nbsp;&#039;是m&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//按字符截取UTF8字符串,<a href="components-common">详细参看 &quot;组件使用&quot; 章节</a>
?&gt;</pre>
    </div>
    <h2 class="bottomBorder arguement">插件调用<span class="fontSize">通过 <a href="integrated-phpAddin">L::open 打开</a> &quot;/addin/config.php&quot; 加载对应插件</span></h2>
    <ul class="block">
        <li> 
            <pre>
&lt;?php&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;&quot;/addin/config.php&quot;&nbsp;配置文件
switch(&nbsp;$name&nbsp;)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;excel&#039;:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//phpExcel
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;PHPExcel&#039;,&nbsp;false)&nbsp;||&nbsp;require&nbsp;OF_DIR&nbsp;.&nbsp;&#039;/addin/PHPOffice/PHPExcel.php&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;word&#039;&nbsp;:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//phpWord
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;PHPWord&#039;,&nbsp;false)&nbsp;||&nbsp;require&nbsp;OF_DIR&nbsp;.&nbsp;&#039;/addin/PHPOffice/PHPWord.php&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;soap&#039;&nbsp;:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//phpSoap
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;nusoap_base&#039;,&nbsp;false)&nbsp;||&nbsp;require&nbsp;OF_DIR&nbsp;.&nbsp;&#039;/addin/nusoap/nusoap.php&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;mail&#039;&nbsp;:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//phpMailer
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;function_exists(&#039;PHPMailerAutoload&#039;)&nbsp;||&nbsp;require&nbsp;OF_DIR&nbsp;.&nbsp;&#039;/addin/PHPMailer/PHPMailerAutoload.php&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;pdf&#039;&nbsp;:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//tcPdf
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;TCPDF&#039;,&nbsp;false)&nbsp;||&nbsp;require&nbsp;OF_DIR&nbsp;.&nbsp;&#039;/addin/tcpdf/tcpdf.php&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;case&nbsp;&#039;phprpc&#039;&nbsp;:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//phprpc
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;PHPRPC_Client&#039;,&nbsp;false)&nbsp;||&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;PHPRPC_Server&#039;,&nbsp;false)&nbsp;||&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;class_exists(&#039;PHPRPC_Date&#039;,&nbsp;false)&nbsp;||&nbsp;of::event(&#039;of::loadClass&#039;,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;filter&#039;&nbsp;=&gt;&nbsp;&#039;PHPRPC_&#039;,&nbsp;&#039;router&#039;&nbsp;=&gt;&nbsp;substr(OF_DIR,&nbsp;strlen(ROOT_DIR))&nbsp;.&nbsp;&#039;/addin/phprpc/phprpc_&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),&nbsp;true);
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
                <span>触发公有钩子 <a href="extension-structure">参看扩展开发</a></span>
            </span>
        </li>
        <li>
            <span class="arguement">
                &amp;getHtmlTpl($params)
                <span>获取html模板的编译文件路径 <a href="gettingStarted-htmlTpl">参看模板引擎</a></span>
            </span>
        </li>
    </ul>
</div>