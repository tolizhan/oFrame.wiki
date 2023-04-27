<div class="title">
    <h1>内置方法</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        $this-&gt;_getConst([string $key = null])
    </h2>
    <ul class="block">
        <li>
            <h4 class="arguement">获取扩展类内置常量</h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$key<span>指定获取的常量值,null返回所有常量,未找到返回null</span></div>
                    可以获取的常量 : <pre class="block">
{
&nbsp;&nbsp;&nbsp;&nbsp;&#039;file&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;代替扩展类中__FILE__魔术常量,如&nbsp;L::getText(&#039;使用语言包&#039;,&nbsp;array(&#039;file&#039;&nbsp;=&gt;&nbsp;<font color="red">$this-&gt;_getConst(&#039;__FILE__&#039;)</font>,&nbsp;&#039;line&#039;&nbsp;=&gt;&nbsp;__LINE__))
&nbsp;&nbsp;&nbsp;&nbsp;&#039;eKey&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;当前扩展的扩展键
&nbsp;&nbsp;&nbsp;&nbsp;&#039;eDbPre&#039;&nbsp;&nbsp;&nbsp;:&nbsp;当前扩展的数据库前缀
&nbsp;&nbsp;&nbsp;&nbsp;&#039;eDir&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;当前扩展根目录的磁盘路径
&nbsp;&nbsp;&nbsp;&nbsp;&#039;eUrl&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;当前扩展根目录的网络路径
&nbsp;&nbsp;&nbsp;&nbsp;&#039;sDir&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;当前扩展存储目录的磁盘路径
&nbsp;&nbsp;&nbsp;&nbsp;&#039;sUrl&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;当前扩展存储目录的网络路径
&nbsp;&nbsp;&nbsp;&nbsp;&#039;matchUri&#039;&nbsp;:&nbsp;当前匹配的页面地址
}</pre>
                </li>
            </ul>
        </li>
        <li>
            <h4 class="arguement">自动识别__FILE__魔术常量</h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$key<span>传递 __FILE__ 魔术常量时</span></div>
                    由于类文件特殊的编译方式导致__FILE__不能在类文件中正确使用,可以使用下列方法自动转换 : 
                    <pre class="block">
在扩展类中调用&nbsp;:&nbsp;$this-&gt;_getConst(__FILE__)&nbsp;===&nbsp;$this-&gt;_getConst(&#039;file&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;_getConst(__FILE__)&nbsp;!==&nbsp;__FILE__;
常规脚本中调用&nbsp;:&nbsp;$this-&gt;_getConst(__FILE__)&nbsp;!==&nbsp;$this-&gt;_getConst(&#039;file&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;_getConst(__FILE__)&nbsp;===&nbsp;__FILE__;</pre>
                </li>
            </ul>
        </li>
    </ul>
    <h2 class="bottomBorder">
        $this-&gt;_getExUrl(string $a[, array $params = array()])
    </h2>
    <ul class="block">
        <li>
            <h4 class="arguement">返回动态扩展独享页面地址,使用前要在<a href="extension-deploy">配置文件</a>matches下填写对应的匹配扩展页面</h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$a<span>指定匹配a参数</span></div>
                    值必须在匹配页面中存在才有效
                </li>
                <li>
                    <div class="arguement bottomBorder">$params<span>自定义get参数</span></div>
                    其中e默认内当前扩展键,也可以指定其它扩展键
                </li>
            </ul><pre>
//生成动态页面地址(一个仅由本扩展使用的地址)
echo&nbsp;$this-&gt;_getExUrl(&#039;sd&#039;);</pre>
        </li>
    </ul>
    <h2 class="bottomBorder">
        $this-&gt;_loadClass($className[, $isNew = true[, $eKey = null]])
    </h2>
    <ul class="block">
        <li>
            <h4 class="arguement">加载扩展类</h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$className<span>相对类名</span></div>
                    指定要调用类文件的<a href="extension-structure">相对类名</a>
                </li>
                <li>
                    <div class="arguement bottomBorder">$isNew<span>是否创建对象</span></div>
                    默认true=创建,false=返回完整类名
                </li>
                <li>
                    <div class="arguement bottomBorder">$eKey<span>扩展键</span></div>
                    默认为当前扩展键,也可以指定其它扩展键
                </li>
            </ul><pre>
//加载扩展类演示
$this-&gt;_loadClass(&#039;main_demo&#039;)&nbsp;&nbsp;&nbsp;&nbsp;//加载并编译/main/demo.php类文件
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&gt;callTest();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//调用callTest方法</pre>
        </li>
    </ul>
    <h2 class="bottomBorder">
        $this-&gt;_loadFile(string|array $path[, $fileExtend = null])
    </h2>
    <ul class="block">
        <li>
            <h4 class="arguement">以不同方式加载文件</h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$path<span>加载文件路径</span></div>
                    以当前扩展根目录的&#039;/xx/xxx&#039;格式路径
                </li>
                <li>
                    <div class="arguement bottomBorder">$fileExtend<span>强制文件扩展名,默认null自动识别扩展名</span></div>
                    php=include方式加载并返回php返回值; js=打印script标签,自带两个属性(<font color="red">eUrl:扩展路径, eKey:扩展键</font>),并激活语言包; css=打印link标签; 其他=打印网络路径
                </li>
            </ul><pre>
//加载文件演示
$this-&gt;_loadFile(&#039;/main/loadFileTest.php&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//加载并返回代码值
$this-&gt;_loadFile(&#039;/main/loadFileTest.php&#039;,&nbsp;&#039;dir&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//打印网络路径
$this-&gt;_loadFile(&#039;/main/loadFileTest.php&#039;,&nbsp;&#039;css&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//指定css方式加载
$this-&gt;_loadFile(array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//匹配加载
&nbsp;&nbsp;&nbsp;&nbsp;&#039;/main/loadFileTest.js&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;/main/loadFileTest.php&#039;
));</pre>
        </li>
    </ul>
    <h2 class="bottomBorder">
        &nbsp;$this-&gt;_shareData($command = null)
    </h2>
    <ul class="block">
        <li>
            <h4 class="arguement">操作共享数据(可以理解为简陋的数据库),以引用方式返回数据</h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$command<span>操作命令</span></div>
                    null=共享方式读取数据, true=独享方式读取数据(加锁), false=(解锁)
                    将返回的引用数据设为null,会重新读取数据,否则读取缓存数据
                </li>
            </ul><pre>
//sharedData演示
$data&nbsp;=&nbsp;&amp;$this-&gt;_shareData();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//读取原始数据&nbsp;{&#039;test&#039;&nbsp;:&nbsp;&#039;原始数据&#039;}&nbsp;假设值
$data[&#039;test&#039;]&nbsp;=&nbsp;&#039;演示数据&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//修改缓存数据&nbsp;{&#039;test&#039;&nbsp;:&nbsp;&#039;演示数据&#039;}&nbsp;本次会话中数据是共享的,但不允许保存
$this-&gt;_shareData();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//读取缓存数据&nbsp;{&#039;test&#039;&nbsp;:&nbsp;&#039;演示数据&#039;}
$data&nbsp;=&nbsp;null;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//重置缓存数据&nbsp;null
$this-&gt;_shareData();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//读取原始数据&nbsp;{&#039;test&#039;&nbsp;:&nbsp;&#039;原始数据&#039;}
$data[&#039;test&#039;]&nbsp;=&nbsp;&#039;演示数据&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//修改缓存数据&nbsp;{&#039;test&#039;&nbsp;:&nbsp;&#039;演示数据&#039;}
$this-&gt;_shareData(true);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//加锁原始数据&nbsp;{&#039;test&#039;&nbsp;:&nbsp;&#039;原始数据&#039;}&nbsp;只有加锁后才允许保存
$data[&#039;test&#039;]&nbsp;=&nbsp;&#039;测试数据&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//修改缓存数据&nbsp;{&#039;test&#039;&nbsp;:&nbsp;&#039;测试数据&#039;}&nbsp;本次会话中数据是共享的,并且允许保存
$temp&nbsp;=&nbsp;$this-&gt;_shareData(false);&nbsp;&nbsp;&nbsp;&nbsp;//解锁保存数据&nbsp;{&#039;test&#039;&nbsp;:&nbsp;&#039;测试数据&#039;}
echo&nbsp;$temp&nbsp;?&nbsp;&#039;成功&#039;&nbsp;:&nbsp;&#039;失败&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//缓存数据是数组&nbsp;且&nbsp;保存成功&nbsp;?&nbsp;true&nbsp;:&nbsp;false
print_r($data);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//打印数据&nbsp;&nbsp;&nbsp;&nbsp;{&#039;test&#039;&nbsp;:&nbsp;&#039;测试数据&#039;}</pre>
        </li>
    </ul>
    <h2 class="bottomBorder">
        &nbsp;&amp;$this-&gt;_sql($sql, $key = &#039;default&#039;)
    </h2>
    <ul class="block">
        <li>
            <h4 class="arguement">获取数据连接或执行sql</h4>
            <div class="box">
                <div class="arguement bottomBorder">$sql<span>string, null, true, false</span></div>
                字符串 = 执行传入的sql, null = 开启事务, true = 提交事务, false = 回滚事务
            </div>
            <div class="box">
                <div class="arguement bottomBorder">key<span>string</span></div>
                多池区分符, 指定 框架配置[&#039;db&#039;] 中的键或者 of_db::setPool 设置的键
            </div><pre>
//执行sql演示
$ePrefix&nbsp;=&nbsp;$this-&gt;_getConst(&#039;eDbPre&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//当前扩展的数据库前缀
print_r($this-&gt;_sql(&quot;SELECT&nbsp;*&nbsp;FROM&nbsp;&#096;{<font color="#FF0000">$ePrefix</font>}cc&#096;&quot;));&nbsp;&nbsp;&nbsp;&nbsp;//使用扩展数据库
print_r($this-&gt;_sql(&#039;SELECT&nbsp;&quot;sql演示&quot;&nbsp;test&#039;));&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//使用常规数据库</pre>
        </li>
    </ul>
    <h2 id="hook" class="bottomBorder">
        &nbsp;$this-&gt;_addHook(string $type, string|array $callback[, $params = null])
    </h2>
    <ul class="block">
        <li>
            <h4 class="arguement">添加钩子</h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$type<span>钩子类型</span></div>
                    私有钩子以&#039;_&#039;开头,内置钩子以&#039;::&#039;开头,其余为公有钩子<br>
                </li>
                <li>
                    <div class="arguement bottomBorder">$callback<span>触发时调用的方法</span></div>
                    支持&#039;相对类名::方法名&#039;,[&#039;相对类名&#039;, &#039;方法名&#039;],[对象,&#039;方法名&#039;]格式
                </li>
                <li>
                    <div class="arguement bottomBorder">$params<span>自定义参数,由callback第二个参数接收,null=默认</span></div>
                    钩子不会出现两个相同的$callback,后一个$params会覆盖前一个
                </li>
            </ul><pre>
//钩子演示
$this-&gt;_addHook(&#039;ss&#039;,&nbsp;array($this,&nbsp;&#039;callbackPublicHookTest&#039;),&nbsp;array(&#039;自定义公有参数&#039;));&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//添加公有钩子
$this-&gt;_addHook(&#039;_s&#039;,&nbsp;array($this,&nbsp;&#039;callbackPrivateHookTest&#039;),&nbsp;array(&#039;自定义私有钩子参数&#039;));&nbsp;&nbsp;&nbsp;&nbsp;//添加私有钩子</pre>
        </li>
    </ul>
    <h2 id="hook" class="bottomBorder">
        &nbsp;$this-&gt;_fireHook(string $type[, $params = null])
    </h2>
    <ul class="block">
        <li>
            <h4 class="arguement">触发钩子</h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$type<span>钩子类型</span></div>
                    无法触发其它扩展的私有类型钩子<br>
                    <font color="red">::halt</font> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 页面运行结束时触发<br>
                    <font color="red">::sqlBefore</font> &nbsp; 执行sql前触发<br>
                    <font color="red">::sqlAfter</font> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 执行sql后触发<br>
                    <font color="red">::view</font> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 加载模板文件时触发
                </li>
                <li>
                    <div class="arguement bottomBorder">$params<span>传递参数</span></div>
                    由触发方法的第一个参数接收,默认为null<br>
                    <font color="red">::halt</font> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {&#039;parse&#039; : 接受一个参数的方法(str=返回响应的字符串,obj=将响应字符串解析并返回<a href="components-hParse">hParse</a>对象)}<br>
                    <font color="red">::sqlBefore</font> &nbsp;&nbsp;&nbsp; {&#039;sql&#039; : &amp;执行的sql语句, &#039;key&#039; : 连接池}<br>
                    <font color="red">::sqlAfter</font> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {&#039;sql&#039; : &amp;执行的sql语句, &#039;result&#039; : &amp;返回的结果集, &#039;key&#039; : 连接池}<br>
                    <font color="red">::view</font> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {&#039;tplDir&#039; : &amp;加载的模板路径, &#039;viewObj&#039; : 传递到模板路径中的参数对象}
                </li>
            </ul><pre>
//钩子演示
$this-&gt;_fireHook(&#039;ss&#039;,&nbsp;array(&#039;触发时公有参数&#039;));&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//触发公有钩子
$this-&gt;_fireHook(&#039;_s&#039;,&nbsp;array(&#039;触发时私有钩子参数&#039;));&nbsp;&nbsp;&nbsp;&nbsp;//触发私有钩子</pre>
        </li>
    </ul>
    <h2 id="hook" class="bottomBorder">
        &nbsp;$this-&gt;_removeHook(string $type[, string|array $callback = null, [, $params = null]])
    </h2>
    <ul class="block">
        <li>
            <h4 class="arguement">移除钩子</h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$type<span>钩子类型</span></div>
                    无法移除其它扩展的钩子<br>
                </li>
                <li>
                    <div class="arguement bottomBorder">$callback<span>移除指定的回调钩子</span></div>
                    支持&#039;相对类名::方法名&#039;,[&#039;相对类名&#039;, &#039;方法名&#039;],[对象,&#039;方法名&#039;]格式<br>
                    默认会移除当前扩展指定钩子的全部方法
                </li>
                <li>
                    <div class="arguement bottomBorder">$index<span>引用数据</span></div>
                    结构为{&#039;callbackParse&#039; : 解析的移除回调}
                </li>
            </ul><pre>
//钩子演示
$this-&gt;_removeHook(&#039;ss&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//移除全部钩子
$this-&gt;_removeHook(&#039;_s&#039;,&nbsp;array($this,&nbsp;&#039;callbackPrivateHookTest&#039;));&nbsp;&nbsp;&nbsp;&nbsp;//移除指定钩子</pre>
        </li>
    </ul>
</div>