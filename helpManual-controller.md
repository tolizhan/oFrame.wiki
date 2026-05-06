<div class="title">
    <h1>控制层核心</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">
        of::dispatch($class = null, $action = null, $check = false)
        <span class="fontSize">调度入口, 触发of::dispatch事件</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">class<span>string, null</span></div>
                读取调度或设置类名称, null(默认)=读取调度{&quot;class&quot; : 类名, &quot;action&quot; : 方法}, 字符串=(&quot;class&quot; | &quot;action&quot;)读取调度值
            </li>
            <li>
                <div class="arguement bottomBorder">action<span>string</span></div>
                调用的方法名, <font color="red">null(默认)=读取调度, 字符串=设置方法名</font>
            </li>
            <li>
                <div class="arguement bottomBorder">check</div>
                加载类返回值校验,false=永不通过,null=永远通过
            </li>
        </ul>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;如果加载&#039;/demo/ofControllers.php&#039;的返回值通过check,&nbsp;便new对象后调用index方法
&nbsp;*&nbsp;<font color="red">返回 index 方法的返回值</font>
&nbsp;*/
$result&nbsp;=&nbsp;of::dispatch(&#039;demo_ofControllers&#039;,&nbsp;&#039;index&#039;,&nbsp;&#039;allow&#039;);
if(&nbsp;is_array($result)&nbsp;)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;json_encode($result);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//ajax&nbsp;+&nbsp;hmtl&nbsp;方式开发很有用
}
/**
&nbsp;*&nbsp;返回值为{&#039;class&#039;:&nbsp;&#039;demo_ofControllers&#039;,&nbsp;&#039;action&#039;&nbsp;=&gt;&nbsp;&#039;index&#039;}
&nbsp;*/
of::dispatch();
/**
&nbsp;*&nbsp;修改调度信息
&nbsp;*/
of::dispatch(&#039;demo_test&#039;,&nbsp;&#039;demo&#039;,&nbsp;false);</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of::config($name = null, $default = null, $format = &#039;off&#039;)
        <span class="fontSize">读取config数据, 返回值,失败返回$default</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">name<span>string</span></div>
                配置名,以&#039;.&#039;分割读取深层数据
            </li>
            <li>
                <div class="arguement bottomBorder">default</div>
                默认值,没读到数据时,替换原值做为以后使用
            </li>
            <li>
                <div class="arguement bottomBorder">action<span>string</span></div>
                附属动作
                <pre class="block">&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;0=无任何操作
&nbsp;&nbsp;&nbsp;&nbsp;1=读取到的数据格式化成磁盘路径
&nbsp;&nbsp;&nbsp;&nbsp;2=读取到的数据格式化成网络路径
&nbsp;&nbsp;&nbsp;&nbsp;4=本次使用实时配置读取数据</pre>
            </li>
        </ul>
        <pre>
&lt;?php
of::config(&#039;<font color="red">_of</font>.xx.cc&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//读取<font color="red">框架变量</font>[&#039;xx&#039;][&#039;cc&#039;]的值</pre>
    </div>
    <h2 id="event" class="bottomBorder arguement">
        &amp;of::event($key, $event, $params = null)
        <span class="fontSize">为类提供回调事件, 触发时返回一个数组包含所有触发返回的数据,管理时返回事件数据,其它无返回值</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">key<span>string</span></div>
                事件类型
            </li>
            <li>
                <div class="arguement bottomBorder">event<span>bool, null, asCall</span></div>
                true=触发事件,false=删除事件,null=管理事件,其它=添加事件(符合回调结构)
            </li>
            <li>
                <div class="arguement bottomBorder">format<span>string</span></div>
                添加时=true为特殊结构,删除时=指定删除的回调,触发时=自定义参数[_]键的值,默认null
            </li>
        </ul>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;框架内部事件说明如下&nbsp;:
&nbsp;*&nbsp;of::halt&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;代码执行结束后回调
&nbsp;*&nbsp;of::error&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;自定义异常或错误
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;对象=异常对象,&nbsp;数组=指定错误&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;memo&quot;&nbsp;:&nbsp;作备忘录,&nbsp;默认&nbsp;false=正常抛出错误,&nbsp;true=不算错误仅存日志
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;:&nbsp;错误类型,&nbsp;字符串类型,&nbsp;默认&nbsp;自动判断
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;code&quot;&nbsp;:&nbsp;错误代码,&nbsp;默认&nbsp;E_USER_NOTICE
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;info&quot;&nbsp;:&nbsp;错误描述,&nbsp;默认&nbsp;&quot;Unknown&nbsp;error&quot;
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;file&quot;&nbsp;:&nbsp;文件路径,&nbsp;默认&nbsp;代码触发文件
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;line&quot;&nbsp;:&nbsp;错误行数,&nbsp;默认&nbsp;代码触发行数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;uuid&quot;&nbsp;:&nbsp;错误标识
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;of::config&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;加载框架最新配置时触发,&nbsp;如:&nbsp;of::congif(xxx,&nbsp;yyy,&nbsp;4);
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;config&quot;&nbsp;:&amp;框架配置
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;of::dispatch&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;调度信息变化时调用
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;class&quot;&nbsp;&nbsp;:&nbsp;&amp;调度类名
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;action&quot;&nbsp;:&nbsp;&amp;调度方法
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;check&quot;&nbsp;&nbsp;:&nbsp;&amp;校验参数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;of::loadClass&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;加载新类前调用
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;注册参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;filter&quot;&nbsp;:*匹配的类前缀触发回调
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;router&quot;&nbsp;:&nbsp;路由模式,&nbsp;映射前缀,字符串=类前缀替换该字符串(第一个字符不为&quot;/&quot;时会把&quot;_&quot;替换为&quot;/&quot;做为寻类路径)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;asCall&quot;&nbsp;:&nbsp;回调模式,&nbsp;函数回调,不能与router共存
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;:&nbsp;回调参数,用[_]键指定触发参数位置
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;回调模式下生效&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;:&nbsp;类名
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;code&quot;&nbsp;:&amp;代码,&nbsp;更改执行的代码,&nbsp;null=不更改
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;file&quot;&nbsp;:&amp;路径,&nbsp;更改代码的路径,&nbsp;null=不更改
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;of_view::display&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;加载视图模板前触发
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;tplDir&quot;&nbsp;&nbsp;:&nbsp;&amp;加载的模板路径
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;viewObj&quot;&nbsp;:&nbsp;of_view对象
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;of_db::rename&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;重命名指定连接池
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;oName&quot;&nbsp;:&nbsp;旧名称
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;nName&quot;&nbsp;:&nbsp;新名称
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;of_db::before&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sql语句执行前触发
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;sql&quot;&nbsp;&nbsp;:&nbsp;&amp;sql语句
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;:&nbsp;连接池键
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;of_db::after&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sql语句执行后触发
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;sql&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;&amp;sql语句
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;&nbsp;&nbsp;:&nbsp;连接池键
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;result&quot;&nbsp;:&nbsp;&amp;执行的结果集
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;of_db::error&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sql出现错误时回调
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;code&quot;&nbsp;:&nbsp;错误编码
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;info&quot;&nbsp;:&nbsp;错误信息
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;note&quot;&nbsp;:&nbsp;详细日志
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;sql&quot;&nbsp;&nbsp;:&nbsp;&amp;sql语句
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;:&nbsp;连接池键
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;of_base_htmlTpl_engine::compile&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="gettingStarted-htmlTpl">编译模版引擎前触发</a>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;tplObj&quot;&nbsp;:&nbsp;&amp;模板的hParse对象
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;tplDir&quot;&nbsp;:&nbsp;模版的磁盘路径
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;of_base_error_writeLog::error&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="gettingStarted-error">发生错误时触发</a>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;:&nbsp;错误来源,&nbsp;其中一个(js,&nbsp;php,&nbsp;mysql)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;错误信息
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;回调返回&nbsp;:
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;true=接替日志记录,&nbsp;框架不记录日志
&nbsp;*&nbsp;of_base_com_net::before&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="components-net#netEvent">请求开始前触发</a>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;:&amp;请求参数&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;交互类型(大写字符串)可以是&nbsp;OPTIONS,GET,HEAD,POST,PUT,DELETE,TRACE
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;报文主体数据(字符串)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;get&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;get数据(字符串)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cookie&quot;&nbsp;&nbsp;:&nbsp;cookie数据(字符串)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;header&quot;&nbsp;&nbsp;:&nbsp;自定义头信息(字符串)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;timeout&quot;&nbsp;:&nbsp;[连接超时,&nbsp;响应超时]
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;url&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;访问路径(字符串)

&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;其它调用调用参数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;of_base_com_net::after&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="components-net#netEvent">请求结束后触发</a>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;触发参数&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;:&amp;请求参数,&nbsp;同&quot;of_base_com_net::before事件&quot;结构
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;result&quot;&nbsp;:&amp;请求结果,&nbsp;同&quot;of_base_com_net::request&quot;响应结构
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*/

/**
&nbsp;*&nbsp;事件列表结构如下(<font color="red">$event为null时会返回对应事件类型的引用</font>)&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;事件类型&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;change&quot;&nbsp;:&nbsp;添加删除时会变true
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;list&quot;&nbsp;&nbsp;&nbsp;:&nbsp;[{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;isCall&quot;&nbsp;:&nbsp;true=是回调类型,false=特殊结构
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;event&quot;&nbsp;&nbsp;:&nbsp;回调事件
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;change&quot;&nbsp;:&nbsp;新加时会为true
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}]
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;}
&nbsp;*/</pre>
        <pre>
&lt;?php
//演示通过&#039;of::loadClass&#039;事件生成一个新的事件
of::event(&#039;of::loadClass&#039;,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;filter&#039;&nbsp;=&gt;&nbsp;&#039;of_base_com_timer&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;function&nbsp;($params)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//读取源代码
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$params[&#039;code&#039;]&nbsp;||&nbsp;$params[&#039;code&#039;]&nbsp;=&nbsp;file_get_contents(OF_DIR&nbsp;.&nbsp;&#039;/base/com/timer.php&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//定位修改方法
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$temp&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//定位到getCron方法
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;strpos($params[&#039;code&#039;],&nbsp;&#039;getCron()&nbsp;{&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//准备注入的事件
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;of::event(__METHOD__,&nbsp;true,&nbsp;array(\&#039;cron\&#039;&nbsp;=&gt;&nbsp;&amp;$cron));&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//将事件注入到return前的位置
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$params[&#039;code&#039;]&nbsp;=&nbsp;preg_replace(&quot;@^(.{{$temp[0]}}.*?)(return)@s&quot;,&nbsp;&quot;\${1}{$temp[1]}}\${2}&quot;,&nbsp;$params[&#039;code&#039;]);
&nbsp;&nbsp;&nbsp;&nbsp;}
));</pre>
    </div>
    <h2 id="link" class="bottomBorder arguement">
        of::link($name, $args, $code, $static = true)
        <span class="fontSize">注册L类的方法, 在预加载完成后生成</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">name<span>string</span></div>
                方法名, 可以用 &amp;name 来表示返回引用
            </li>
            <li>
                <div class="arguement bottomBorder">args<span>string</span></div>
                参数列表, 参考 create_function
            </li>
            <li>
                <div class="arguement bottomBorder">code<span>string</span></div>
                方法体, 参考 create_function
            </li>
            <li>
                <div class="arguement bottomBorder">static<span>bool</span></div>
                是否为静态函数, true=静态, false=动态
            </li>
        </ul>
    </div>
    <h2 class="bottomBorder arguement">
        of::error($data = true, $info = null)
        <span class="fontSize">记录最后一次错误</span>
    </h2>
    <div class="block">
        <div class="box">
            <div class="arguement bottomBorder">参数使用说明</div>
            <pre class="block">
描述&nbsp;:&nbsp;记录最后一次错误
参数&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;#自定义错误(布尔|对象|数组)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;data&nbsp;:&nbsp;默认true=读取错误,&nbsp;false=删除错误,&nbsp;对象=异常对象,&nbsp;数组=指定错误&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;memo&quot;&nbsp;:&nbsp;作备忘录,&nbsp;默认&nbsp;false=正常抛出错误,&nbsp;true=不算错误仅存日志,&nbsp;str=相当{&quot;memo&quot;:true,&quot;type&quot;:str}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;:&nbsp;错误类型,&nbsp;字符串类型,&nbsp;默认&nbsp;自动判断
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;code&quot;&nbsp;:&nbsp;错误代码,&nbsp;默认&nbsp;E_USER_NOTICE
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;info&quot;&nbsp;:&nbsp;错误描述,&nbsp;默认&nbsp;&quot;Unknown&nbsp;error&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;file&quot;&nbsp;:&nbsp;文件路径,&nbsp;默认&nbsp;代码触发文件
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;line&quot;&nbsp;:&nbsp;错误行数,&nbsp;默认&nbsp;代码触发行数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;#接管错误处理(xxx,&nbsp;布尔)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;data&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info=true时,&nbsp;接管错误,&nbsp;传框架回调结构,&nbsp;接收&quot;指定错误|异常对象|null结束&quot;参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;还可以通过重新设置&#039;of::halt&#039;,&nbsp;&#039;of_db::error&#039;及内置错误异常来更深入处理错误
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info=false时,&nbsp;直接存储错误,&nbsp;符合自定义错误数组格式
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;通过接管错误回调处理后,&nbsp;调用of::error(自定义错误数组格式,&nbsp;false)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info&nbsp;:&nbsp;true=接管错误处理,&nbsp;false=直接存储错误</pre>
        </div>
    </div>
    <h2 id="work" class="bottomBorder arguement">
        of::work($code, $info = &#039;&#039;, $data = array())
        <span class="fontSize">管理工作流程</span>
    </h2>
    <div class="block">
        <div class="box">
            <div class="arguement bottomBorder">参数使用说明</div>
            <pre class="block">
描述&nbsp;:&nbsp;管理工作流程,&nbsp;独立的&nbsp;时间&nbsp;队列&nbsp;错误及事务,&nbsp;让代码更简洁
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;工作可以嵌套,&nbsp;产生任何错误,&nbsp;事务都会回滚,&nbsp;<font color="red">避免无意的嵌套, 每个工作都会占用独立数据库连接资源</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;可以使用&nbsp;try&nbsp;catch&nbsp;或&nbsp;回调方式&nbsp;开始一个工作
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;可以获取&nbsp;当前工作开始时间&nbsp;与&nbsp;产生的错误
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;可以抛出&nbsp;工作异常&nbsp;并通过捕获简化代码逻辑
参数&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;#开启工作(数组,&nbsp;null)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;code&nbsp;:&nbsp;监听数据库连接,&nbsp;产生问题会自动回滚,&nbsp;数组=[连接池,&nbsp;...],&nbsp;null=自动监听
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info&nbsp;:&nbsp;功能参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int=增加数据监控,&nbsp;0为当前工作,&nbsp;1=父层工作...,&nbsp;指定工作不存在抛出异常
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;框架回调结构=回调模式创建工作,&nbsp;不需要&nbsp;try&nbsp;catch,&nbsp;回调接收(params)参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;result&quot;&nbsp;:&nbsp;&amp;标准结果集
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;&nbsp;:&nbsp;&amp;标准结果集中的data数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;false&nbsp;时,&nbsp;回滚工作,&nbsp;等同&nbsp;of::work(200,&nbsp;&#039;Successful&#039;,&nbsp;params[&#039;data&#039;])
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;array&nbsp;时,&nbsp;赋值data,&nbsp;等同&nbsp;params[&#039;data&#039;]&nbsp;=&nbsp;array;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;data&nbsp;:&nbsp;null=启动集成工作,&nbsp;统一监听子孙工作事务,&nbsp;启动时自动设置自动监听

&nbsp;&nbsp;&nbsp;&nbsp;#结束工作(布尔)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;code&nbsp;:&nbsp;完结事务,&nbsp;true=提交,&nbsp;false=回滚

&nbsp;&nbsp;&nbsp;&nbsp;#抛出异常(数字)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;code&nbsp;:&nbsp;问题编码,&nbsp;[400,&nbsp;600)之间的数字
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info&nbsp;:&nbsp;提示信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;data&nbsp;:&nbsp;扩展参数,&nbsp;一个数组

&nbsp;&nbsp;&nbsp;&nbsp;#捕捉异常(对象)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;code&nbsp;:&nbsp;异常对象,&nbsp;通过&nbsp;try&nbsp;catch&nbsp;捕获的异常

&nbsp;&nbsp;&nbsp;&nbsp;#获取时间(文本)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;code&nbsp;:&nbsp;固定&quot;time&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info&nbsp;:&nbsp;返回时间格式,&nbsp;默认2=格式化时间,&nbsp;1=时间戳,&nbsp;3=[时间戳,&nbsp;格式化,&nbsp;时区标识,&nbsp;格林时差]

&nbsp;&nbsp;&nbsp;&nbsp;#操作错误(文本)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;code&nbsp;:&nbsp;固定&quot;error&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info&nbsp;:&nbsp;默认true=获取错误,&nbsp;false=清除错误

&nbsp;&nbsp;&nbsp;&nbsp;#全局排除监听(文本)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;code&nbsp;:&nbsp;固定&quot;block&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info&nbsp;:&nbsp;排查的监听列表,&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;数据库连接池&quot;&nbsp;:&nbsp;true=排除,&nbsp;false=移除
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;#工作信息(文本)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;code&nbsp;:&nbsp;固定&quot;info&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info&nbsp;:&nbsp;获取指定&quot;info&quot;信息,&nbsp;默认=3(1&nbsp;|&nbsp;2),&nbsp;1=工作ID,&nbsp;2=监听数据库,&nbsp;4=注入回调信息

&nbsp;&nbsp;&nbsp;&nbsp;#延迟回调(文本)&nbsp;<font color="red">在工作事务提交前按队列顺序执行</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;code&nbsp;:&nbsp;固定&quot;defer&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info&nbsp;:&nbsp;回调方法接收参数结构&nbsp;{&quot;wuid&quot;&nbsp;:&nbsp;工作ID,&nbsp;&quot;isOk&quot;&nbsp;:&nbsp;true=最终提交&nbsp;false=最终回滚}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;true&nbsp;=&nbsp;读取指定标识的回调
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;false&nbsp;=&nbsp;删除指定标识的回调
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;框架回调结构&nbsp;=&nbsp;不开启工作直接回调,&nbsp;若报错将影响当前工作执行结果
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&quot;onWork&quot;&nbsp;:&nbsp;监听数据库,&nbsp;&quot;asCall&quot;&nbsp;:&nbsp;框架回调,&nbsp;&quot;params&quot;&nbsp;:o回调参数}&nbsp;=&nbsp;在新工作中回调
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;data&nbsp;:&nbsp;回调唯一标识,&nbsp;默认=随机标识,&nbsp;字符串=指定标识

&nbsp;&nbsp;&nbsp;&nbsp;#完成回调(文本)&nbsp;<font color="red">在工作事务提交后按队列顺序执行</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;code&nbsp;:&nbsp;固定&quot;done&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info&nbsp;:&nbsp;回调方法接收参数结构&nbsp;{&quot;wuid&quot;&nbsp;:&nbsp;工作ID,&nbsp;&quot;isOk&quot;&nbsp;:&nbsp;true=最终提交&nbsp;false=最终回滚}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;true&nbsp;=&nbsp;读取指定标识的回调
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;false&nbsp;=&nbsp;删除指定标识的回调
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;框架回调结构&nbsp;=&nbsp;不开启工作直接回调,&nbsp;若报错将影响父级工作执行结果
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&quot;onWork&quot;&nbsp;:&nbsp;监听数据库,&nbsp;&quot;asCall&quot;&nbsp;:&nbsp;框架回调,&nbsp;&quot;params&quot;&nbsp;:o回调参数}&nbsp;=&nbsp;在新工作中回调
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;data&nbsp;:&nbsp;回调唯一标识,&nbsp;默认=随机标识,&nbsp;字符串=指定标识
返回&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;#开启工作(数组)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;失败抛出异常,&nbsp;成功&nbsp;{&quot;code&quot;&nbsp;:&nbsp;200,&nbsp;&quot;info&quot;&nbsp;:&nbsp;&quot;Successful&quot;,&nbsp;&quot;data&quot;&nbsp;:&nbsp;[]}

&nbsp;&nbsp;&nbsp;&nbsp;#结束工作(布尔)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;失败抛出异常

&nbsp;&nbsp;&nbsp;&nbsp;#抛出异常(数字)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;抛出工作异常

&nbsp;&nbsp;&nbsp;&nbsp;#捕捉异常(对象)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;其它异常继续抛出,&nbsp;为工作异常返回&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;code&quot;&nbsp;:&nbsp;异常状态码
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;info&quot;&nbsp;:&nbsp;提示信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;问题数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;#获取时间(&quot;time&quot;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回当前工作的开始时间,&nbsp;未在工作中抛出异常

&nbsp;&nbsp;&nbsp;&nbsp;#操作错误(&quot;error&quot;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;未在工作中依然生效,&nbsp;没错误返回null,&nbsp;有错误返回&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;code&quot;&nbsp;:&nbsp;编码,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;info&quot;&nbsp;:&nbsp;错误,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;file&quot;&nbsp;:&nbsp;路径,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;line&quot;&nbsp;:&nbsp;行数,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;#全局排除监听(&quot;block&quot;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;排查的监听列表&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;数据库连接池&quot;&nbsp;:&nbsp;true
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;#工作信息(&quot;info&quot;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;不在工作中返回&nbsp;null
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;指定项存在,&nbsp;返回项信息,&nbsp;单项返回值,&nbsp;多项返回数组&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&quot;wuid&quot;&nbsp;&nbsp;:&nbsp;工作ID,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&quot;list&quot;&nbsp;&nbsp;:&nbsp;[监听连接池,&nbsp;...],
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&quot;defer&quot;&nbsp;:&amp;{回调ID&nbsp;:&nbsp;回调信息,&nbsp;...}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&quot;done&quot;&nbsp;&nbsp;:&amp;{回调ID&nbsp;:&nbsp;回调信息,&nbsp;...}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;#延迟回调(&quot;defer&quot;)
&nbsp;&nbsp;&nbsp;&nbsp;#完成回调(&quot;done&quot;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;info为true时,&nbsp;返回回调信息,&nbsp;不存在返回null,&nbsp;不在工作中抛出异常
注明&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回的状态码一览表
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;500&nbsp;:&nbsp;发生内部错误(代码报错)</pre>
            <div class="arguement bottomBorder">回调用法演示(推荐)</div>
            <pre>
//开始工作,&nbsp;动态开启SQL事务,&nbsp;$params&nbsp;结构&nbsp;{&quot;result&quot;&nbsp;:&nbsp;&amp;接口响应结构,&nbsp;&quot;data&quot;&nbsp;:&nbsp;&amp;标准结果集中的data数据}
$result&nbsp;=&nbsp;of::work(null,&nbsp;function&nbsp;($params)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//$params[&#039;result&#039;]&nbsp;数据&nbsp;{&quot;code&quot;:200,&quot;info&quot;:&quot;Successful&quot;,&quot;data&quot;:[]}
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;实参数据:&nbsp;&#039;,&nbsp;json_encode($params[&#039;result&#039;]),&nbsp;&quot;&amp;ltbr&amp;gt\n&quot;;
&nbsp;&nbsp;&nbsp;&nbsp;//修改结果集数据
&nbsp;&nbsp;&nbsp;&nbsp;$params[&#039;data&#039;]&nbsp;=&nbsp;array(1,&nbsp;2,&nbsp;3);

&nbsp;&nbsp;&nbsp;&nbsp;//生成一个演示错误
&nbsp;&nbsp;&nbsp;&nbsp;trigger_error(&#039;产生一个错误&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;//无错误返回&nbsp;null,&nbsp;否则返回&nbsp;{&quot;code&quot;&nbsp;:&nbsp;编码,&nbsp;&quot;info&quot;&nbsp;:&nbsp;错误,&nbsp;&quot;file&quot;&nbsp;:&nbsp;路径,&nbsp;&quot;line&quot;&nbsp;:&nbsp;行数,&nbsp;...}
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;是否产生错误:&nbsp;&#039;,&nbsp;of::work(&#039;error&#039;)&nbsp;?&nbsp;&#039;是&#039;&nbsp;:&nbsp;&#039;否&#039;,&nbsp;&quot;&amp;ltbr&amp;gt\n&quot;;
&nbsp;&nbsp;&nbsp;&nbsp;//清除当前工作错误,&nbsp;<font color="red">of::error(bool)等同of::work(&#039;error&#039;,bool)</font>
&nbsp;&nbsp;&nbsp;&nbsp;of::work(&#039;error&#039;,&nbsp;false);

&nbsp;&nbsp;&nbsp;&nbsp;//添加延迟调用到工作结束前(依然在事务中)
&nbsp;&nbsp;&nbsp;&nbsp;of::work(&#039;defer&#039;,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;onWork&#039;&nbsp;=&gt;&nbsp;array(),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;&#039;var_dump&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;\n&lt;br&gt;执行延迟回调:&nbsp;&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;),&nbsp;__METHOD__);

&nbsp;&nbsp;&nbsp;&nbsp;//添加完成调用到工作结束前(在父级工作中)
&nbsp;&nbsp;&nbsp;&nbsp;of::work(&#039;done&#039;,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;onWork&#039;&nbsp;=&gt;&nbsp;of::work(&#039;info&#039;,&nbsp;&#039;list&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;&#039;var_dump&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;\n&lt;br&gt;执行完成回调:&nbsp;&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;),&nbsp;__METHOD__);

&nbsp;&nbsp;&nbsp;&nbsp;//不在工作中返回&nbsp;null,&nbsp;反之返回&nbsp;{&quot;list&quot;&nbsp;:&nbsp;[监听连接池,&nbsp;...]}
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;是否在工作中:&nbsp;&#039;,&nbsp;of::work(&#039;info&#039;)&nbsp;?&nbsp;&#039;是&#039;&nbsp;:&nbsp;&#039;否&#039;,&nbsp;&quot;&amp;ltbr&amp;gt\n&quot;;

&nbsp;&nbsp;&nbsp;&nbsp;//查询工作时间
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;工作开始时间:&nbsp;&#039;,&nbsp;of::work(&#039;time&#039;),&nbsp;&quot;&amp;ltbr&amp;gt\n&quot;;
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;工作开始时间戳:&nbsp;&#039;,&nbsp;of::work(&#039;time&#039;,&nbsp;1),&nbsp;&quot;&amp;ltbr&amp;gt\n&quot;;

&nbsp;&nbsp;&nbsp;&nbsp;//抛出可捕捉异常
&nbsp;&nbsp;&nbsp;&nbsp;of::work(401,&nbsp;&#039;工作异常不会抛错&#039;,&nbsp;array(4,&nbsp;5,&nbsp;6));
&nbsp;&nbsp;&nbsp;&nbsp;//返回&nbsp;false&nbsp;回滚工作,&nbsp;<font color="red">不写产生错误时回滚</font>,&nbsp;返回&nbsp;array&nbsp;等同赋值到&nbsp;$params[&#039;data&#039;]
&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;false;
});

//打印结果集&nbsp;{&quot;code&quot;401,&quot;info&quot;:&quot;工作异常不会抛错&quot;,&quot;data&quot;:[4,5,6]}
echo&nbsp;json_encode($result);</pre>
            <div class="arguement bottomBorder">常规用法演示</div>
            <pre>
try&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//开始工作,&nbsp;会启动&quot;default&quot;事务,&nbsp;返回&nbsp;{&quot;code&quot;&nbsp;:&nbsp;200,&nbsp;&quot;info&quot;&nbsp;:&nbsp;&quot;Successful&quot;,&nbsp;&quot;data&quot;&nbsp;:&nbsp;[]}
&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;of::work(array(&#039;default&#039;));

&nbsp;&nbsp;&nbsp;&nbsp;//演示两种不同异常
&nbsp;&nbsp;&nbsp;&nbsp;of::work(401,&nbsp;&#039;工作异常不会抛错&#039;,&nbsp;array(1,&nbsp;2,&nbsp;3));
&nbsp;&nbsp;&nbsp;&nbsp;throw&nbsp;new&nbsp;Exception(&#039;常规异常会被记录&#039;);

&nbsp;&nbsp;&nbsp;&nbsp;//完结工作,&nbsp;true=提交事务,&nbsp;false=回滚事务,&nbsp;失败会抛出常规异常
&nbsp;&nbsp;&nbsp;&nbsp;of::work(true);
}&nbsp;catch&nbsp;(Exception&nbsp;$e)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//捕获异常,&nbsp;常规异常记录日志,&nbsp;返回&quot;接口响应结构&quot;
&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;of::work($e);
}

//打印结果级
echo&nbsp;&#039;&lt;br&gt;工作完成结果:&nbsp;&#039;;
print_r($result);</pre>
        </div>
    </div>
    <h2 class="bottomBorder arguement">
        &amp;of::slashesDeep(&amp;$data, $func = &#039;addslashes&#039;)
        <span class="fontSize">深度加/删反斜杠, 返回 $data 引用</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">data<span>string, array</span></div>
                指定替换的数据
            </li>
            <li>
                <div class="arguement bottomBorder">func<span>string</span></div>
                addslashes=添加反斜线, stripslashes=删除反斜线
            </li>
        </ul>
    </div>
    <h2 class="bottomBorder arguement">
        &amp;of::arrayReplaceRecursive(&amp;$baseData, &amp;$replace)
        <span class="fontSize">深度替换属性, 返回$baseData</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">baseData</div>
                被替换的数据
            </li>
            <li>
                <div class="arguement bottomBorder">replace</div>
                替换的数据
            </li>
        </ul>
    </div>
    <h2 id="callFunc" class="bottomBorder arguement">
        of::callFunc(&amp;$call, $params = null, $return = error)
        <span class="fontSize">回调函数, 返回 调用函数 返回的数据</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">call<span>array, 一般来自监听事件</span></div>
                <pre class="block">
调用函数的信息有四种写法&nbsp;:
1.&nbsp;符合&nbsp;is_callable&nbsp;格式的,&nbsp;如&nbsp;匿名方法,&nbsp;&quot;class::action&quot;&nbsp;或&nbsp;[object,&nbsp;action]
2.&nbsp;每次调用创建对象的格式,&nbsp;如&nbsp;[class,&nbsp;action],&nbsp;会将会创建class的对象
3.&nbsp;自定义调用的信息&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;asCall&quot;&nbsp;:&nbsp;符合上面两种规范
&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;:&nbsp;call_user_func_array&nbsp;格式的参数,用[_]键指定类名位置,默认最后一位&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;自定义参数一,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;自定义参数二,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;_&#039;&nbsp;=&gt;&nbsp;null,&nbsp;&nbsp;&nbsp;&nbsp;//params的参数会传到此处
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;自定义参数三,
}
4.&nbsp;含&quot;.&quot;的字符串,&nbsp;会从of::config中读取对应配置后按上述格式解析,&nbsp;配合<a href="gettingStarted-config#dynamic">动态配置</a>更灵活</pre>
                <pre>
//调用函数
$call&nbsp;=&nbsp;&#039;action&#039;;
//调用静态方法
$call&nbsp;=&nbsp;&#039;className::action&#039;;
//调用动态方法
$call&nbsp;=&nbsp;array(new&nbsp;className,&nbsp;&#039;action&#039;);
//实例化类后调用动态方法
$call&nbsp;=&nbsp;array(&#039;className&#039;,&nbsp;&#039;action&#039;);
//自定义参数写法
$call&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;上述四种写法
&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;自定义参数一,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;_&#039;&nbsp;=&gt;&nbsp;null,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;自定义参数三
&nbsp;&nbsp;&nbsp;&nbsp;)
);
//实例演示
function&nbsp;action($a&nbsp;=&nbsp;&#039;a&#039;,&nbsp;$b&nbsp;=&nbsp;&#039;b&#039;,&nbsp;$c&nbsp;=&nbsp;&#039;c&#039;)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;$a,&nbsp;$b,&nbsp;$c;
}
of::callFunc(&#039;action&#039;,&nbsp;&#039;-&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//输出:&nbsp;-bc
of::callFunc(array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//输出:&nbsp;m-n
&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;&#039;action&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array(&#039;m&#039;,&nbsp;&#039;_&#039;&nbsp;=&gt;&nbsp;0,&nbsp;&#039;n&#039;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&quot;_&quot;键为&quot;-&quot;参数的位置
),&nbsp;&#039;-&#039;);
</pre>
            </li>
            <li>
                <div class="arguement bottomBorder">params<span>一般来自触发事件</span></div>
                传入到 [_] 位置的参数
            </li>
            <li>
                <div class="arguement bottomBorder">return</div>
                指定无法回调的返回值, 不指定调用失败时报错
            </li>
        </ul>
    </div>
    <h2 class="bottomBorder arguement">
        of::formatPath($path, $prefix)
        <span class="fontSize">格式化路径</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">path<span>string</span></div>
                指定格式化的路径,&#039;_&#039;开头的去掉&#039;_&#039;,其它字符以加上指定前缀,数组则以回调的返回值为值
            </li>
            <li>
                <div class="arguement bottomBorder">prefix<span>string</span></div>
                path不以&#039;_&#039;开头字符串的前缀
            </li>
        </ul>
    </div>
    <h2 class="bottomBorder arguement">
        &amp;of::getArrData($key, &amp;$data = null, $default = null, $extends = 0)
        <span class="fontSize">通过字符串获取数组深度数据</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">key<span>string, array</span></div>
                null(默认)=返回 data, 字符串=以&quot;.&quot;作为分隔符表示数组深度, 数组=以数组的方式代替传参[key, data, default, isEscape]
            </li>
            <li>
                <div class="arguement bottomBorder">data<span>array</span></div>
                被查找的数组
            </li>
            <li>
                <div class="arguement bottomBorder">default<span>mixed</span></div>
                没查找到的代替值(null)
            </li>
            <li>
                <div class="arguement bottomBorder">extends<span>int</span></div>
                扩展参数, 使用&quot;|&quot;连接多个功能, 0(默认)=不转义, 1=以&quot;`&quot;作为key的转义字符, 2=默认值赋值到原数据
            </li>
        </ul>
    </div>
    <h2 class="bottomBorder arguement">
        &amp;of::syntax($code, $exec = false, $tips = false, &amp;$data = null)
        <span class="fontSize">校验php语法</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">code<span>string</span></div>
                检查的代码, 符合 eval 的规范
            </li>
            <li>
                <div class="arguement bottomBorder">exec<span>bool</span></div>
                是否执行 false=不执行, true=执行, 字符串=执行且指定文件路径
            </li>
            <li>
                <div class="arguement bottomBorder">tips<span>bool string</span></div>
                是否显示行号源码 false=不显示, true=显示
            </li>
            <li>
                <div class="arguement bottomBorder">data<span>mixed</span></div>
                执行时返回的数据
            </li>
        </ul>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;语法通过返回&nbsp;null
&nbsp;*&nbsp;语法失败返回&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;info&quot;&nbsp;:&nbsp;错误信息
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;line&quot;&nbsp;:&nbsp;错误行数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;tips&quot;&nbsp;:&nbsp;按&nbsp;tips&nbsp;参数显示的代码
&nbsp;*&nbsp;}
&nbsp;*/
of::syntax(&#039;if&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;{&quot;info&quot;:&quot;syntax&nbsp;error,&nbsp;unexpected&nbsp;$end,&nbsp;expecting&nbsp;&#039;(&#039;&quot;,&quot;line&quot;:1}
of::syntax(&#039;echo&nbsp;__FILE__;&#039;,&nbsp;&#039;file.php&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&nbsp;file.php
</pre>
    </div>
</div>