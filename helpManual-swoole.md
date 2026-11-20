<div class="title">
    <h1>Swoole</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">环境部署</h2>
    <div class="block">
        <ol>
            <li>版本要求 php &gt;= 7.1 swoole &gt;= 4.4 <font color="red">尽量使用高版本 系统代码不用调整</font> <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/swoole.pps">实现方式</a></li>
            <li>除sockets与swoole必须的扩展外, 尽量减少扩展降低可能的冲突, 并留意扩展是否可协程化</li>
            <li>通过修改框架配置文件, 来保持程序始终运行在Swoole环境中</li>
            <li>启动命令&quot;[sudo -u 用户名 [空格分隔的&quot;key=val&quot;环境变量]] php swoole.php [open:指定服务<font color="red">(优于conf.system.open)</font>] [conf:绝对路径或JSON配置]&quot; &gt;&gt; log &amp;, []项可选</li>
            <li><a href="https://wiki.swoole.com/zh-cn/#/server/methods?id=reload">安全停止和重启命令</a> &quot;kill -[15|10] pid&quot;</li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">配置文件</h2>
    <div class="block">
        <div class="arguement bottomBorder">框架配置</div>
        <pre>
//强制使用网络方式,&nbsp;保证网络&quot;异步请求回调&quot;也在Swoole中
_of.com.net.isCli&nbsp;=&nbsp;false;
//异步请求网络,&nbsp;<font color="red">注意端口正确</font>
_of.com.net.async&nbsp;=&nbsp;&#039;http://127.0.0.1:8888/&#039;;
//swoole异步任务方式
_of.com.timer.fork.adapter&nbsp;=&nbsp;&#039;swoole&#039;;
</pre>
        <div class="arguement bottomBorder">启动配置<span>如&quot;conf:/var/www/xxx.php&quot;</span></div>
        <pre>
&lt;?php
//以下为默认配置
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;//系统配置
&nbsp;&nbsp;&nbsp;&nbsp;&#039;system&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//开启服务,&nbsp;默认支持http的WebSocket协议服务,&nbsp;绝对路径则为自定义服务(如:&nbsp;/var/www/html/test.php&nbsp;参考下方demo)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;open&#039;&nbsp;=&gt;&nbsp;&#039;WebSocket&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//监听端口,&nbsp;默认8888
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;port&#039;&nbsp;=&gt;&nbsp;8888,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//工作进程超过该时间会安全重启,&nbsp;单位秒,&nbsp;默认0不限制
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;cycle&#039;&nbsp;=&gt;&nbsp;0,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//工作进程超过该内存会安全重启,&nbsp;支持K&nbsp;M&nbsp;G单位(如:&nbsp;1G),&nbsp;默认0不限制
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;memory&#039;&nbsp;=&gt;&nbsp;0,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//启动配置的绝对路径,&nbsp;仅在启动参数conf为json格式中生效,&nbsp;json中配置优先级高于路径中配置,&nbsp;如&quot;conf:{&#039;system&#039;:{&#039;config&#039;:&#039;/var/www/xxx.php&#039;}}&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;config&#039;&nbsp;=&gt;&nbsp;&#039;&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//健康检查网址,&nbsp;可用于初始化,&nbsp;约10s一次(如:&nbsp;http://127.0.0.1:8888/include/of/index.php),&nbsp;默认&quot;&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;health&#039;&nbsp;=&gt;&nbsp;&#039;&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//路由规则,&nbsp;格式不含GET的路径后再与GET合并,&nbsp;参考preg_replace前两参数,&nbsp;如:&nbsp;{&quot;@^(/[^/]+)/.*$@&quot;&nbsp;:&nbsp;&quot;$1.php?a=1&quot;,&nbsp;...}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;routes&#039;&nbsp;=&gt;&nbsp;array(),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//自定义初始化列表,&nbsp;会在每个协程加载框架完成时执行,&nbsp;[框架回调结构,&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;reinit&#039;&nbsp;=&gt;&nbsp;array(),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//自定义常量
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;define&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//系统根路径,&nbsp;默认为swoole.php所在的目录
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;ROOT_DIR&#039;&nbsp;=&gt;&nbsp;__DIR__,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//框架根路径
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;OF_DIR&#039;&nbsp;=&gt;&nbsp;__DIR__&nbsp;.&nbsp;&#039;/include/of&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;//服务配置
&nbsp;&nbsp;&nbsp;&nbsp;&#039;server&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//启动协程化(无法修改)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;enable_coroutine&#039;&nbsp;=&gt;&nbsp;true,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//安全重启最大等待时间(s),&nbsp;超时强杀
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;max_wait_time&#039;&nbsp;=&gt;&nbsp;86400,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//协程函数范围,&nbsp;默认全覆盖,&nbsp;<a href="https://wiki.swoole.com/zh-cn/#/runtime?id=%e9%80%89%e9%a1%b9">选项参考</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;hook_flags&#039;&nbsp;=&gt;&nbsp;SWOOLE_HOOK_ALL&nbsp;|&nbsp;SWOOLE_HOOK_CURL,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//服务启动进程数,&nbsp;默认CPU核数,&nbsp;框架限制每个进程同时处理1000个请求
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;worker_num&#039;&nbsp;=&gt;&nbsp;swoole_cpu_num(),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//错误日志记录等级
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;log_level&#039;&nbsp;=&gt;&nbsp;SWOOLE_LOG_WARNING,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//协程抢占式调度,&nbsp;默认false关闭,&nbsp;若为true对密集运算的协程更友好(需更多CPU资源)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;enable_preemptive_scheduler&#039;&nbsp;=&gt;&nbsp;false,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//清理1天内未发送请求的客户端
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;heartbeat_check_interval&#039;&nbsp;=&gt;&nbsp;43200,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//配置输出缓存区内存尺寸
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;buffer_output_size&#039;&nbsp;=&gt;&nbsp;PHP_INT_MAX,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最大数据包
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;package_max_length&#039;&nbsp;=&gt;&nbsp;ini_get(&#039;post_max_size&#039;)的字节数,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//更多参考<a href="https://wiki.swoole.com/zh-cn/#/server/setting">TCP/UDP</a>与<a href="https://wiki.swoole.com/zh-cn/#/http_server?id=%e9%85%8d%e7%bd%ae%e9%80%89%e9%a1%b9">HTTP</a>配置
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;//替代PHP配置,&nbsp;如max_execution_time在cli模式下永远是0,&nbsp;因此设置到这里
&nbsp;&nbsp;&nbsp;&nbsp;&#039;phpIni&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//请求响应超时时间,&nbsp;默认30s,&nbsp;等同set_time_limit(30),&nbsp;<font color="red">此值为包含网络等操作的实际执行时间</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;max_execution_time&#039;&nbsp;=&gt;&nbsp;30,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//协程静态变量最大内存空间
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;memory_limit&#039;&nbsp;=&gt;&nbsp;ini_get(&#039;memory_limit&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//日期时间函数使用的默认时区
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;date.timezone&#039;&nbsp;=&gt;&nbsp;date_default_timezone_get()
&nbsp;&nbsp;&nbsp;&nbsp;)
);
</pre>
    </div>
    <h2 class="bottomBorder arguement">解释说明</h2>
    <div class="block">
        <div class="arguement bottomBorder">Swoole的优势不在于单个请求而在于通信协议与并发任务</div>
        <pre class="box">
单个请求的效率提升基本无感知,&nbsp;甚至可能因为过多协程的调度导致执行速度更慢
每个Swoole进程可同时响应多个请求(框架限制为1000),&nbsp;Ngnix与其相比需要启动更多php进程
Swoole支持的通信协议与并发任务是切实改变开发思维的壮举,&nbsp;当然这些也需要资源的加持
</pre>
        <div class="arguement bottomBorder">脚本超时的设置值为实际时间, 包含数据库, 网络等操作时间, 可能需部分优化</div>
        <pre class="box">
<a href="https://www.php.net/set_time_limit#refsect1-function.set-time-limit-notes">php官网说明如下</a>
set_time_limit()函数和配置指令max_execution_time只影响脚本本身执行的时间。
任何发生在诸如使用system()的系统调用，流操作，数据库操作等脚本的执行时间不包括其中。
在Windows上为实际执行时间。

<font color="red">Swoole与Windows行为一致, 默认情况下是无需设置的</font>
1.&nbsp;计划任务永不超时
2.&nbsp;消息队列每条是2小时超时,&nbsp;超过分秒级应该改造队列
3.&nbsp;网络请求若调整执行时间,&nbsp;应设置在ctrl层或入口文件

可以通过两种方式优化
1.&nbsp;调整启动配置&nbsp;phpIni.max_execution_time&nbsp;的默认值
2.&nbsp;通过&nbsp;set_time_limit(int)&nbsp;或&nbsp;ini_set(&#039;max_execution_time&#039;,&nbsp;int)&nbsp;动态设置
</pre>
        <div class="arguement bottomBorder">
            <font color="red">因常驻内存的原因, 自动寻类加载的文件仅会运行一次</font>
            若文件包含全局调用, 需改到&quot;前后包含若干&#039;_&#039;的init方法中&quot;(不可有参数不可有输出) 或 配置reinit参数
        </div>
        <pre>
&lt;?php
//全局的,&nbsp;无参数&nbsp;=&gt;&nbsp;正常运行
class::init();
//全局的,&nbsp;无参数&nbsp;=&gt;&nbsp;正常运行
class::__init_();
//非全局(在方法或类中),&nbsp;有参数&nbsp;=&gt;&nbsp;正常运行
function&nbsp;()&nbsp;{class::init(1);}
//全局的,&nbsp;有参数&nbsp;=&gt;&nbsp;运行报错
class::init(1);
//全局的,&nbsp;无参数&nbsp;=&gt;&nbsp;正常运行,&nbsp;<font color="red">但不正确, 每次请求都不会判断而执行init, 应把条件放在init中</font>
if&nbsp;(true)&nbsp;{class::init();}
//同时也意味着其它初始化作用的方法名无效&nbsp;=&gt;&nbsp;<font color="red">无法每次运行</font>,&nbsp;这类情况可配置reinit参数
class::abcd();
</pre>
        <div class="arguement bottomBorder">信号处理仅实现pcntl_signal和pcntl_signal_dispatch两个方法的SIGTERM信号</div>
        <pre>
&lt;?php
//安装SIGTERM信号处理器
pcntl_signal(15,&nbsp;function&nbsp;($signo)&nbsp;{})&nbsp;:
//恢复linux进程对SIGTERM信号处理
pcntl_signal(15,&nbsp;SIG_DFL);
//检查信号
pcntl_signal_dispatch();
</pre>
        <div class="arguement bottomBorder">&amp;swoole::data($name, $data = array(), $time = 86400) 进程内共享数据</div>
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">name<span>string</span></div>
                数据名称
            </li>
            <li>
                <div class="arguement bottomBorder">data<span>array</span></div>
                初始数据, 默认[]=创建(data首次默认值, time每次都生效), true=读取, false=删除
            </li>
            <li>
                <div class="arguement bottomBorder">time<span>int</span></div>
                过期时间, data为数组时生效, 默认86400=一天有效, 0=永不过期
            </li>
        </ul>
        <pre>
&lt;?php
//引用返回,&nbsp;多协程初始化数据
$data&nbsp;=&nbsp;&amp;swoole::data(&#039;test&#039;,&nbsp;array(&#039;init&#039;&nbsp;=&gt;&nbsp;0));
//多协程初始化动作(无锁方式实现)
++$data[&#039;init&#039;]&nbsp;===&nbsp;1&nbsp;?&nbsp;初始化动作&nbsp;:&nbsp;$data[&#039;init&#039;]&nbsp;=&nbsp;1;
</pre>
        <div class="arguement bottomBorder">swoole::fork($call, $mode = 1, $data = array()) 创建一个&quot;加载框架且不超时&quot;的协程回调<span><font color="red">建议应用层使用<a href="components-timer#normal">任务方式</a>编程保持兼容性</font></span></div>
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">call<span>callback</span></div>
                符合框架回调结构, 包含协程逻辑
                <font color="red">回调中调用of::dispatch()返回{&quot;class&quot; : &quot;swoole&quot;, &quot;action&quot; : &quot;fork&quot;}数组</font>
            </li>
            <li>
                <div class="arguement bottomBorder">mode<span>int</span></div>
                <pre class="block">协程模式
&nbsp;&nbsp;&nbsp;&nbsp;1=工作协程,&nbsp;启动快,&nbsp;可共享变量,&nbsp;过多影响调度速度,&nbsp;适合跨协程操作的任务
&nbsp;&nbsp;&nbsp;&nbsp;2=独立进程,&nbsp;启动慢,&nbsp;支持更多&quot;工作协程&quot;,&nbsp;适合运行长时间的任务
&nbsp;&nbsp;&nbsp;&nbsp;4=共享进程,&nbsp;启动快,&nbsp;支持少量&quot;工作协程&quot;,&nbsp;适合运行短时间的任务</pre>
            </li>
            <li>
                <div class="arguement bottomBorder">data<span>array</span></div>
                <pre class="block">mode为1时生效&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;space&quot;&nbsp;:&amp;当协程运行时被设置为协程ID,&nbsp;引用传值,&nbsp;默认无引用
&nbsp;&nbsp;&nbsp;&nbsp;&quot;requ&quot;&nbsp;&nbsp;:&nbsp;指定请求信息,&nbsp;符合<a href="https://wiki.swoole.com/zh-cn/#/http_server?id=swoolehttprequest">Swoole\Http\Request</a>属性的对象,&nbsp;默认父协程的请求信息
&nbsp;&nbsp;&nbsp;&nbsp;&quot;argv&quot;&nbsp;&nbsp;:&nbsp;指定call的触发参数,&nbsp;参考of::callFunc,&nbsp;默认无参数
}</pre>
            </li>
        </ul>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;运行的协程在收到SIGTERM信号后
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.&nbsp;定时器会立刻退出
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.&nbsp;SIG_DFL默认处理方式的go协程会等到sleep时退出
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.&nbsp;其它处理方式会在调用pcntl_signal_dispatch时安全退出
&nbsp;*/
swoole::fork(array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//符合框架的回调结构
&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;$call,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array($data)
));

//模拟一个含两个必要属性的requ对象,&nbsp;还可以添加get&nbsp;post等参数
$requ&nbsp;=&nbsp;new&nbsp;stdClass;
$requ-&gt;server&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;path_info&#039;&nbsp;=&gt;&nbsp;&#039;/index.php&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;remote_addr&#039;&nbsp;=&gt;&nbsp;$serv-&gt;getClientInfo($fd)[&#039;remote_ip&#039;]
);
//指定请求信息回调演示
swoole::fork($call,&nbsp;1,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;requ&#039;&nbsp;=&gt;&nbsp;$requ
));
</pre>
    </div>
    <h2 class="bottomBorder arguement">应用开发</h2>
    <div class="block">
        <div class="arguement bottomBorder">HTTP应用开发</div>
        <pre class="box">
1.&nbsp;兼容原开发方式,&nbsp;部署同Apache和Ngnix相同,&nbsp;启动Swoole后便可应用
2.&nbsp;建议Swoole仅作为应用服务器,&nbsp;<a href="https://wiki.swoole.com/zh-cn/#/http_server?id=httpserver">用Ngnix做代理</a>,&nbsp;转发动态的php请求
</pre>
        <div class="arguement bottomBorder">WebSocket应用开发</div>
        <pre class="box">
1.&nbsp;WebSocket连接时先加载入口文件,&nbsp;需返回至少包含&quot;info&quot;的回调数组,&nbsp;{&quot;init&quot;&nbsp;:&nbsp;初始回调,&nbsp;&quot;info&quot;&nbsp;:&nbsp;信息回调,&nbsp;&quot;done&quot;&nbsp;:&nbsp;结束回调}
2.&nbsp;回调符合框架回调结构,&nbsp;每个回调触发时可正常读取连接时的参数(如:&nbsp;$_GET),&nbsp;同时接收一个数组参数,&nbsp;结构如下
&nbsp;&nbsp;&nbsp;&nbsp;init({&quot;link&quot;&nbsp;:&nbsp;连接ID,&nbsp;&quot;resp&quot;&nbsp;:&nbsp;响应对象})
&nbsp;&nbsp;&nbsp;&nbsp;info({&quot;link&quot;&nbsp;:&nbsp;连接ID,&nbsp;&quot;resp&quot;&nbsp;:&nbsp;响应对象,&nbsp;&quot;info&quot;&nbsp;:&nbsp;<a href="https://wiki.swoole.com/zh-cn/#/websocket_server?id=websocket%e6%95%b0%e6%8d%ae%e5%b8%a7%e5%b8%a7%e7%b1%bb">信息对象</a>})
&nbsp;&nbsp;&nbsp;&nbsp;done({&quot;link&quot;&nbsp;:&nbsp;连接ID})
3.&nbsp;响应对象包含两个方法
&nbsp;&nbsp;&nbsp;&nbsp;push(string&nbsp;|&nbsp;array&nbsp;|&nbsp;信息对象&nbsp;$data,&nbsp;$code&nbsp;=&nbsp;<a href="https://wiki.swoole.com/zh-cn/#/websocket_server?id=%E6%95%B0%E6%8D%AE%E5%B8%A7%E7%B1%BB%E5%9E%8B">WEBSOCKET_OPCODE_TEXT</a>)&nbsp;推送信息,&nbsp;数组参数转会为json,&nbsp;成功返回true,&nbsp;失败返回false
&nbsp;&nbsp;&nbsp;&nbsp;close()&nbsp;发送关闭帧并关闭连接,&nbsp;成功返回true,&nbsp;失败返回false
4.&nbsp;支持文本ping&nbsp;pong帧处理,&nbsp;受open_websocket_ping_frame或open_websocket_pong_frame参数影响,&nbsp;自动响应数据
&nbsp;&nbsp;&nbsp;&nbsp;{&quot;ping&quot;&nbsp;:&nbsp;&quot;pong&quot;,&nbsp;&quot;Ping&quot;&nbsp;:&nbsp;&quot;Pong&quot;,&nbsp;&quot;PING&quot;&nbsp;:&nbsp;&quot;PONG&quot;}
</pre>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;info是必须的,&nbsp;否则会直接关闭连接,&nbsp;init和done是可选的
&nbsp;*&nbsp;假设文件路径&nbsp;/test.php,&nbsp;先进行登录验证等操作
&nbsp;*/
&nbsp;return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;//连接成功回调
&nbsp;&nbsp;&nbsp;&nbsp;&#039;init&#039;&nbsp;=&gt;&nbsp;function&nbsp;($params)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$params[&#039;resp&#039;]-&gt;push(print_r($params,&nbsp;true));
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;//接受信息回调
&nbsp;&nbsp;&nbsp;&nbsp;&#039;info&#039;&nbsp;=&gt;&nbsp;function&nbsp;($params)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//发送信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$params[&#039;resp&#039;]-&gt;push(print_r($params,&nbsp;true));
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//关闭连接
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$params[&#039;resp&#039;]-&gt;close();
&nbsp;&nbsp;&nbsp;&nbsp;}
);
?&gt;

&lt;script&gt;
//创建连接,&nbsp;注意端口
var&nbsp;websocket&nbsp;=&nbsp;new&nbsp;WebSocket(&#039;ws://127.0.0.1:8888/test.php&#039;);
//连接成功回调
websocket.onopen&nbsp;=&nbsp;function&nbsp;(evt)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;console.log(&quot;Connected&nbsp;to&nbsp;WebSocket&nbsp;server.&quot;);
&nbsp;&nbsp;&nbsp;&nbsp;//连接成功后发送信息
&nbsp;&nbsp;&nbsp;&nbsp;websocket.send(&#039;hello&#039;);
};
//接受信息回调
websocket.onmessage&nbsp;=&nbsp;function&nbsp;(evt)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;console.log(&#039;Retrieved&nbsp;data&nbsp;from&nbsp;server:&nbsp;&#039;&nbsp;+&nbsp;evt.data);
};
//关闭连接回调
websocket.onclose&nbsp;=&nbsp;function&nbsp;(evt)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;console.log(&quot;Disconnected&quot;);
};
//出现错误回调
websocket.onerror&nbsp;=&nbsp;function&nbsp;(evt,&nbsp;e)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;console.log(&#039;Error&nbsp;occured:&nbsp;&#039;&nbsp;+&nbsp;evt.data);
};
&lt;/script&gt;
</pre>
        <div class="arguement bottomBorder">自定义服务</div>
        <pre class="box">
1.&nbsp;自定义服务完整的Swoole服务代码写在独立的文件中<font color="red">并返回服务对象</font>,&nbsp;如:&nbsp;/var/www/html/demo.php
2.&nbsp;服务代码中调用$GLOBALS中的&quot;system&nbsp;server&nbsp;phpIni&quot;分别对应配置文件中的数据,&nbsp;键名可扩展
3.&nbsp;可以调用swoole类的私有方法和属性,&nbsp;如:&nbsp;self::request($requ,&nbsp;null);
4.&nbsp;参考swoole.php中&quot;webSocket&quot;方法的代码能更容易实现大部分自定义服务的逻辑
5.&nbsp;通过命令行启动自定义服务,&nbsp;如:&nbsp;php&nbsp;swoole.php&nbsp;&quot;open:/var/www/html/demo.php&quot;
</pre>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;演示http服务
&nbsp;*&nbsp;假设文件路径&nbsp;/var/www/html/demo.php
&nbsp;*/
$serv&nbsp;=&nbsp;new&nbsp;Swoole\Http\Server(&#039;0.0.0.0&#039;,&nbsp;$GLOBALS[&#039;system&#039;][&#039;port&#039;],&nbsp;SWOOLE_PROCESS);
//请求回调
$serv-&gt;on(&#039;request&#039;,&nbsp;function&nbsp;($requ,&nbsp;$resp)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//调用私有方法,&nbsp;处理请求信息
&nbsp;&nbsp;&nbsp;&nbsp;self::request($requ,&nbsp;$resp);
});
<font color="red">//返回服务</font>
return&nbsp;$serv;

##############################################################################################################
########服务开发的具体实现思路总体分五步,&nbsp;客户端连接执行前三步,&nbsp;接到消息执行第四步,&nbsp;关闭连接执行第五步########
##############################################################################################################
//第一步拼接一个<a href="https://wiki.swoole.com/zh-cn/#/http_server?id=swoolehttprequest">requ请求对象</a>,&nbsp;如:
$requ&nbsp;=&nbsp;new&nbsp;stdClass;
$requ-&gt;server&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;//入口文件
&nbsp;&nbsp;&nbsp;&nbsp;&#039;path_info&#039;&nbsp;=&gt;&nbsp;&#039;/index.php&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;//客户端IP
&nbsp;&nbsp;&nbsp;&nbsp;&#039;remote_addr&#039;&nbsp;=&gt;&nbsp;$serv-&gt;getClientInfo($fd)[&#039;remote_ip&#039;]
);

//第二步调用swoole::request加载入口文件并保存入口文件返回的回调函数,&nbsp;如:
$call&nbsp;=&nbsp;self::request($requ,&nbsp;null);

//第三步封装一个响应对象,&nbsp;为应用层提供交互功能,&nbsp;并把上述数据保存到静态变量中,&nbsp;如:
$resp&nbsp;=&nbsp;new&nbsp;stdClass;

//第四步在接到客户端消息时,&nbsp;通过指定请求信息和触发参数的方式创建协程回调,&nbsp;如:
self::fork($call,&nbsp;1,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;//指定请求头
&nbsp;&nbsp;&nbsp;&nbsp;&#039;requ&#039;&nbsp;=&gt;&nbsp;$requ,
&nbsp;&nbsp;&nbsp;&nbsp;//触发参数,&nbsp;内容自定义,&nbsp;如:&nbsp;{&quot;link&quot;&nbsp;:&nbsp;连接标识,&nbsp;&quot;resp&quot;&nbsp;:&nbsp;响应对象,&nbsp;&quot;info&quot;&nbsp;:&nbsp;客户消息}
&nbsp;&nbsp;&nbsp;&nbsp;&#039;argv&#039;&nbsp;=&gt;&nbsp;array(&#039;link&#039;&nbsp;=&gt;&nbsp;$frame-&gt;fd,&nbsp;&#039;resp&#039;&nbsp;=&gt;&nbsp;$resp,&nbsp;&#039;info&#039;&nbsp;=&gt;&nbsp;$frame)
));

//第五步在关闭连接时清理连接标识对应的数据,&nbsp;如:
unset($requ,&nbsp;$call,&nbsp;$resp);
</pre>
    </div>
</div>