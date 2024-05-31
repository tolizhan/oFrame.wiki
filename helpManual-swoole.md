<div class="title">
    <h1>Swoole</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">环境部署</h2>
    <div class="block">
        <ol>
            <li>版本要求 php &gt;= 7.1 swoole &gt;= 4.4 <font color="red">尽量使用高版本</font> <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/swoole.pps">实现方式</a></li>
            <li>除sockets与swoole必须的扩展外, 尽量减少扩展降低可能的冲突, 并留意扩展是否可协程化</li>
            <li>建议通过<a href="https://wiki.swoole.com/#/http_server?id=httpserver">代理方式</a>, ngnix转发php到swoole</li>
            <li>通过修改框架配置文件, 来保持程序始终运行在Swoole环境中</li>
            <li>启动命令&quot;[sudo -u 用户名 [空格分隔的&quot;key=val&quot;环境变量]] php swoole.php [conf:启动配置绝对路径]&quot;, []项可选</li>
            <li><a href="https://wiki.swoole.com/#/server/methods?id=reload">安全停止和重启命令</a> &quot;kill -[15|10] pid&quot;</li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">配置文件</h2>
    <div class="block">
        <div class="arguement bottomBorder">框架配置</div>
        <pre>
//强制使用网络方式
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//监听端口,&nbsp;默认8888
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;port&#039;&nbsp;=&gt;&nbsp;8888,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//工作进程超过该内存会安全重启,&nbsp;支持K&nbsp;M&nbsp;G单位(如:&nbsp;1G),&nbsp;默认0不限制
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;memory&#039;&nbsp;=&gt;&nbsp;0,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//工作进程超过该时间会安全重启,&nbsp;单位秒,&nbsp;默认0不限制
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;cycle&#039;&nbsp;=&gt;&nbsp;0,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//健康检查网址,&nbsp;可用于初始化,&nbsp;约10s一次(如:&nbsp;http://127.0.0.1:8888/include/of/index.php),&nbsp;默认&quot;&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;health&#039;&nbsp;=&gt;&nbsp;&#039;&#039;,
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//协程函数范围,&nbsp;默认全覆盖,&nbsp;<a href="https://wiki.swoole.com/#/runtime?id=%e9%80%89%e9%a1%b9">选项参考</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;hook_flags&#039;&nbsp;=&gt;&nbsp;SWOOLE_HOOK_ALL&nbsp;|&nbsp;SWOOLE_HOOK_CURL,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//服务启动进程数,&nbsp;默认CPU核数,&nbsp;框架限制每个进程同时处理100个请求
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;worker_num&#039;&nbsp;=&gt;&nbsp;swoole_cpu_num(),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//请求分发策略,&nbsp;1=单请求过高推荐(占内存高,&nbsp;可配合max_request平衡内存),&nbsp;2=各请求均匀推荐(占内存低)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;dispatch_mode&#039;&nbsp;=&gt;&nbsp;1,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最大任务数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;max_request&#039;&nbsp;=&gt;&nbsp;1000,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//协程抢占式调度,&nbsp;默认false关闭,&nbsp;若为true对密集运算的协程更友好(需更多CPU资源)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;enable_preemptive_scheduler&#039;&nbsp;=&gt;&nbsp;false,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最大数据包
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;package_max_length&#039;&nbsp;=&gt;&nbsp;ini_get(&#039;post_max_size&#039;)的字节数,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//更多参考<a href="https://wiki.swoole.com/#/server/setting">TCP/UDP</a>与<a href="https://wiki.swoole.com/#/http_server?id=%e9%85%8d%e7%bd%ae%e9%80%89%e9%a1%b9">HTTP</a>配置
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
        <div class="arguement bottomBorder">Swoole的优势不在于单个请求而在于传输协议与并发任务</div>
        <pre class="box">
单个请求的效率提升基本无感知,&nbsp;甚至可能因为过多协程的调度导致执行速度更慢
每个Swoole进程可同时响应多个请求(框架限制为100),&nbsp;Ngnix与其相比需要启动更多php进程
Swoole支持的传输协议与并发任务是切实改变开发思维的壮举,&nbsp;当然这些也需要资源的加持
</pre>
        <div class="arguement bottomBorder">脚本超时的设置值为实际时间, 包含数据库, 网络等操作时间, 可能需部分优化</div>
        <pre class="box">
可以通过两种方式优化
1.&nbsp;调整启动配置&nbsp;phpIni.max_execution_time&nbsp;的默认值
2.&nbsp;通过&nbsp;set_time_limit(int)&nbsp;或&nbsp;ini_set(&#039;max_execution_time&#039;,&nbsp;int)&nbsp;动态设置

<a href="https://www.php.net/manual/zh/function.set-time-limit.php#refsect1-function.set-time-limit-notes">php官网说明如下</a>
set_time_limit()函数和配置指令max_execution_time只影响脚本本身执行的时间。
任何发生在诸如使用system()的系统调用，流操作，数据库操作等脚本的执行时间不包括其中。
在Windows上为实际执行时间。
</pre>
        <div class="arguement bottomBorder">若存在全局静态调用&quot;前后包含若干&#039;_&#039;的init方法&quot;, 则仅做类初始化使用, 不可有参数不可有输出</div>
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
        <div class="arguement bottomBorder">仅实现pcntl_signal和pcntl_signal_dispatch两个方法且仅处理SIGTERM信号</div>
        <pre>
&lt;?php
//安装SIGTERM信号处理器
pcntl_signal(15,&nbsp;function&nbsp;($signo)&nbsp;{})&nbsp;:
//恢复linux进程对SIGTERM信号处理
pcntl_signal(15,&nbsp;SIG_DFL);
//检查信号
pcntl_signal_dispatch();
</pre>
        <div class="arguement bottomBorder">&amp;swoole::data($name, $data = array()) 进程内共享数据</div>
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">name<span>string</span></div>
                数据名称
            </li>
            <li>
                <div class="arguement bottomBorder">data<span>array</span></div>
                初始数据, 默认空数组
            </li>
        </ul>
        <pre>
&lt;?php
//引用返回,&nbsp;多协程初始化数据
$data&nbsp;=&nbsp;&amp;swoole::data(&#039;test&#039;,&nbsp;array(&#039;init&#039;&nbsp;=&gt;&nbsp;0));
//多协程初始化动作(无锁方式实现)
++$data[&#039;init&#039;]&nbsp;===&nbsp;1&nbsp;?&nbsp;初始化动作&nbsp;:&nbsp;$data[&#039;init&#039;]&nbsp;=&nbsp;1;
</pre>
        <div class="arguement bottomBorder">swoole::fork($call, $mode = 1) 创建一个&quot;加载框架且不超时&quot;的协程回调<span><font color="red">建议应用层使用<a href="components-timer#normal">任务方式</a>编程保持兼容性</font></span></div>
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">call<span>callback</span></div>
                符合callback结构的回调, 包含协程逻辑, 可以是匿名函数
            </li>
            <li>
                <div class="arguement bottomBorder">mode<span>int</span></div>
                <pre class="block">协程模式
&nbsp;&nbsp;&nbsp;&nbsp;1=工作协程,&nbsp;启动快,&nbsp;可共享变量,&nbsp;过多影响调度速度,&nbsp;适合跨协程操作的任务
&nbsp;&nbsp;&nbsp;&nbsp;2=独立进程,&nbsp;启动慢,&nbsp;支持更多&quot;工作协程&quot;,&nbsp;适合运行长时间的任务
&nbsp;&nbsp;&nbsp;&nbsp;4=共享进程,&nbsp;启动快,&nbsp;支持少量&quot;工作协程&quot;,&nbsp;适合运行短时间的任务</pre>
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
</pre>
    </div>
</div>