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
 * 如果加载&#039;/demo/ofControllers.php&#039;的返回值通过check, 便new对象后调用index方法
 * <font color="red">返回 index 方法的返回值</font>
 */
$result = of::dispatch(&#039;demo_ofControllers&#039;, &#039;index&#039;, &#039;allow&#039;);
if( is_array($result) ) {
    echo json_encode($result);                                         //ajax + hmtl 方式开发很有用
}
/**
 * 返回值为{&#039;class&#039;: &#039;demo_ofControllers&#039;, &#039;action&#039; =&gt; &#039;index&#039;}
 */
of::dispatch();
/**
 * 修改调度信息
 */
of::dispatch(&#039;demo_test&#039;, &#039;demo&#039;, false);</pre>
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
                默认值,没读到数据时,设置的值
            </li>
            <li>
                <div class="arguement bottomBorder">action<span>string</span></div>
                附属动作
                <pre class="block"> 
    0=无任何操作
    1=读取到的数据格式化成磁盘路径
    2=读取到的数据格式化成网络路径
    4=本次使用实时配置读取数据</pre>
            </li>
        </ul>
        <pre>
&lt;?php
of::config(&#039;<font color="red">_of</font>.xx.cc&#039;);    //读取<font color="red">框架变量</font>[&#039;xx&#039;][&#039;cc&#039;]的值</pre>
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
 * 框架内部事件说明如下 :
 * of::halt             代码执行结束后回调
 * of::error            自定义异常或错误
 *     触发参数 : 对象=异常对象, 数组=指定错误 {
 *          &quot;code&quot; : 错误代码, 默认 E_USER_NOTICE
 *          &quot;info&quot; : 错误描述, 默认 &quot;Unknown error&quot;
 *          &quot;file&quot; : 文件路径, 默认 代码触发文件
 *          &quot;line&quot; : 错误行数, 默认 代码触发行数
 *     }
 * of::dispatch         调度信息变化时调用
 *     系统参数 : {
 *          &quot;class&quot;  : &amp;调度类名
 *          &quot;action&quot; : &amp;调度方法
 *          &quot;check&quot;  : &amp;校验参数
 *     }
 * of::loadClass        加载新类前调用
 *     自定参数 : {
 *          &quot;classPre&quot; : 类前缀
 *          &quot;mapping&quot;  : 映射前缀,字符串=指定的前缀替换该字符串
 *          &quot;asCall&quot;   : 函数回调,不能与mapping共存
 *          &quot;params&quot;   : 回调参数,用[_]键指定系统参数位置
 *     }
 *     系统参数 : {
 *          &quot;className&quot; : 待加载的类名
 *     }
 * of_view::display     加载视图模板前触发
 *     系统参数 : {
 *          &quot;tplDir&quot;  : &amp;加载的模板路径
 *          &quot;viewObj&quot; : of_view对象
 *     }
 * of_db::rename        重命名指定连接池
 *     系统参数 : {
 *          &quot;oName&quot; : 旧名称
 *          &quot;nName&quot; : 新名称
 *     }
 * of_db::before        sql语句执行前触发
 *     系统参数 : {
 *          &quot;sql&quot;  : &amp;sql语句
 *          &quot;pool&quot; : 连接池键
 *     }
 * of_db::after         sql语句执行后触发
 *     系统参数 : {
 *          &quot;sql&quot;    : &amp;sql语句
 *          &quot;pool&quot;   : 连接池键
 *          &quot;result&quot; : &amp;执行的结果集
 *     }
 * of_db::error         sql出现错误时回调
 *     系统参数 : {
 *          &quot;code&quot; : 错误编码
 *          &quot;info&quot; : 错误信息
 *          &quot;note&quot; : 详细日志
 *          &quot;sql&quot;  : &amp;sql语句
 *          &quot;pool&quot; : 连接池键
 *     }
 * of_base_htmlTpl_engine::compile     <a href="helpManual-htmlTpl">编译模版引擎前触发</a>
 *     系统参数 : {
 *          &quot;tplObj&quot; : &amp;模板的hParse对象
 *          &quot;tplDir&quot; : 模版的磁盘路径
 *     }
 * of_base_error_writeLog::error     <a href="helpManual-error">发生错误时触发</a>
 *     系统参数 : {
 *          &quot;type&quot; : 错误来源, 其中一个(js, php, mysql)
 *          &quot;data&quot; : 错误信息
 *     }
 */

/**
 * 事件列表结构如下(<font color="red">$event为null时会返回对应事件类型的引用</font>) : {
 *     事件类型 : {
 *         &quot;change&quot; : 添加删除时会变true
 *         &quot;list&quot;   : [{
 *             &quot;isCall&quot; : true=是回调类型,false=特殊结构
 *             &quot;event&quot;  : 回调事件
 *             &quot;change&quot; : 新加时会为true
 *         }]
 *     }
 * }
 */</pre>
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
    <h2 id="work" class="bottomBorder arguement">
        of::work($code, $info = &#039;&#039;, $data = array())
        <span class="fontSize">管理工作流程</span>
    </h2>
    <div class="block">
        <div class="box">
            <div class="arguement bottomBorder">参数使用说明</div>
            <pre class="block">
描述 : 管理工作流程, 独立的 时间 队列 错误及事务, 让代码更简洁
     工作可以嵌套, 产生任何错误, 事务都会回滚
     可以使用 try catch 或 回调方式 开始一个工作
     可以获取 当前工作开始时间 与 产生的错误
     可以抛出 工作异常 并通过捕获简化代码逻辑
参数 :
    #开启工作(数组, null)
     code : 监听数据库连接, 产生问题会自动回滚, 数组=[连接池, ...], null=[&quot;default&quot;]
     info : 功能参数
         int=增加数据监控, 0为当前工作, 1=父层工作..., 指定工作不存在便使用当前工作
         框架回调结构=回调模式创建工作, 不需要 try catch
             回调返回 false 时, 则回滚工作, 接收参数 {
                 &quot;result&quot; : &amp;标准结果集
                 &quot;data&quot;   : &amp;标准结果集中的data数据
             }

    #结束工作(布尔)
     code : 完结事务, true=提交, false=回滚

    #抛出异常(数字)
     code : 问题编码, [400, 600)之间的数字
     info : 提示信息
     data : 扩展参数, 一个数组

    #捕捉异常(对象)
     code : 异常对象, 通过 try catch 捕获的异常

    #获取时间(文本)
     code : 固定&quot;time&quot;
     info : 返回时间格式, 默认2=格式化时间, 1=时间戳, 3=[时间戳, 格式化]

    #操作错误(文本)
     code : 固定&quot;error&quot;
     info : 默认true=获取错误, false=清除错误

    #工作信息(文本)
     code : 固定&quot;info&quot;
返回 :
    #开启工作(数组)
     失败抛出异常, 成功 {&quot;code&quot; : 200, &quot;info&quot; : &quot;Successful&quot;, &quot;data&quot; : []}

    #结束工作(布尔)
     失败抛出异常

    #抛出异常(数字)
     抛出工作异常

    #捕捉异常(对象)
     其它异常继续抛出, 为工作异常返回 {
         &quot;code&quot; : 异常状态码
         &quot;info&quot; : 提示信息
         &quot;data&quot; : 问题数据
     }

    #获取时间(&quot;time&quot;)
     返回当前工作的开始时间, 未在工作中抛出异常

    #操作错误(&quot;error&quot;)
     未在工作中依然生效, 没错误返回null, 有错误返回 {
         &quot;code&quot; : 编码,
         &quot;info&quot; : 错误,
         &quot;file&quot; : 路径,
         &quot;line&quot; : 行数,
         ...
     }

    #工作信息(&quot;info&quot;)
     不在工作中返回 null, 反之返回 {&quot;list&quot; : [监听连接池, ...]}
注明 :
     返回的状态码一览表
         500 : 发生内部错误(代码报错)</pre>
            <div class="arguement bottomBorder">常规用法演示</div>
            <pre>
try {
    //开始工作, 会启动&quot;default&quot;事务, 返回 {&quot;code&quot; : 200, &quot;info&quot; : &quot;Successful&quot;, &quot;data&quot; : []}
    $result = of::work(array(&#039;default&#039;));

    //生成一个演示错误
    trigger_error(&#039;产生一个错误&#039;);
    //无错误返回 null, 否则返回 {&quot;code&quot; : 编码, &quot;info&quot; : 错误, &quot;file&quot; : 路径, &quot;line&quot; : 行数, ...}
    echo &#039;是否产生错误: &#039;, of::work(&#039;error&#039;) ? &#039;是&#039; : &#039;否&#039;, &quot;&amp;ltbr&amp;gt\n&quot;;
    //清除当前工作错误
    of::work(&#039;error&#039;, false);

    //不在工作中返回 null, 反之返回 {&quot;list&quot; : [监听连接池, ...]}
    echo &#039;是否在工作中: &#039;, of::work(&#039;info&#039;) ? &#039;是&#039; : &#039;否&#039;, &quot;&amp;ltbr&amp;gt\n&quot;;

    //查询工作时间
    echo &#039;工作开始时间: &#039;, of::work(&#039;time&#039;), &quot;&amp;ltbr&amp;gt\n&quot;;
    echo &#039;工作开始时间戳: &#039;, of::work(&#039;time&#039;, 1), &quot;&amp;ltbr&amp;gt\n&quot;;

    //演示两种不同异常
    of::work(401, &#039;工作异常不会抛错&#039;, array(1, 2, 3));
    throw new Exception(&#039;常规异常会被记录&#039;);

    //完结工作, true=提交事务, false=回滚事务, 失败会抛出常规异常
    of::work(true);
} catch (Exception $e) {
    //捕获异常, 常规异常记录日志, 返回&quot;接口响应结构&quot;
    $result = of::work($e);
}

//打印结果级
print_r($result);</pre>
            <div class="arguement bottomBorder">回调用法演示</div>
            <pre>
//开始工作, 会启动&quot;default&quot;事务, $params 结构 {&quot;result&quot; : &amp;接口响应结构, &quot;data&quot; : &amp;标准结果集中的data数据}
$result = of::work(array(&#039;default&#039;), function ($params) {
    //$params[&#039;result&#039;] 数据 {&quot;code&quot;:200,&quot;info&quot;:&quot;Successful&quot;,&quot;data&quot;:[]}
    echo &#039;实参数据: &#039;, json_encode($params[&#039;result&#039;]), &quot;&amp;ltbr&amp;gt\n&quot;;
    //修改结果集数据
    $params[&#039;data&#039;] = array(1, 2, 3);
    //抛出可捕捉异常
    of::work(401, &#039;工作异常不会抛错&#039;, array(4, 5, 6));
    //返回 false 回滚工作
    return false;
});

//打印结果集 {&quot;code&quot;401,&quot;info&quot;:&quot;工作异常不会抛错&quot;,&quot;data&quot;:[4,5,6]}
echo json_encode($result);</pre>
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
调用函数的信息有四种写法 :
1. 符合 is_callable 格式的, 如 &quot;class::action&quot; 或 [object, action]
2. 每次调用创建对象的格式, 如 [class, action], 会将会创建class的对象
3. 自定义调用的信息 {
    &quot;asCall&quot; : 符合上面两种规范
    &quot;params&quot; : call_user_func_array 格式的参数,用[_]键指定类名位置,默认最后一位 array(
        自定义参数一,
        自定义参数二,
        &#039;_&#039; =&gt; null,    //params的参数会传到此处
        自定义参数三,
}
4. 含&quot;.&quot;的字符串, 会从of::config中读取对应配置后按上述格式解析</pre>
<pre>
//调用静态方法
$call = &#039;action&#039;;
//调用静态方法
$call = &#039;className::action&#039;;
//调用动态方法
$call = array(new className, &#039;action&#039;);
//实例化类后调用动态方法
$call = array(&#039;className&#039;, &#039;action&#039;);
//自定义参数写法
$call = array(
    &#039;asCall&#039; =&gt; 上述四种写法
    &#039;params&#039; =&gt; array(
        自定义参数一,
        &#039;_&#039; =&gt; null,
        自定义参数三
    )
);
//实例演示
function action($a = &#039;a&#039;, $b = &#039;b&#039;, $c = &#039;c&#039;) {
    echo $a, $b, $c;
}
of::callFunc(&#039;action&#039;, &#039;-&#039;);                        //-bc
of::callFunc(array(                                 //m-n
    &#039;asCall&#039; =&gt; &#039;action&#039;,
    &#039;params&#039; =&gt; array(&#039;m&#039;, &#039;_&#039; =&gt; 0, &#039;n&#039;)           //&quot;_&quot;键为&quot;-&quot;参数的位置
), &#039;-&#039;);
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
        &amp;of::syntax($code, $exec = false, $tips = false)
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
                是否执行 false=不执行, true=执行
            </li>
            <li>
                <div class="arguement bottomBorder">tips<span>bool string</span></div>
                是否显示行号源码 false=不显示, true=显示, 字符串=显示指定的代码
            </li>
        </ul>
        <pre>
&lt;?php
/**
 * 语法通过返回 null
 * 语法失败返回 {
 *     &quot;info&quot; : 错误信息
 *     &quot;line&quot; : 错误行数
 *     &quot;tips&quot; : 按 tips 参数显示的代码
 * }
 */
$code = &#039;if&#039;;
of::syntax($code);     // {&quot;info&quot;:&quot;syntax error, unexpected $end, expecting &#039;(&#039;&quot;,&quot;line&quot;:1}
</pre>
    </div>
</div>