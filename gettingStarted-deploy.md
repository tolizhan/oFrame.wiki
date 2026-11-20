<div class="title">
    <h1>部署说明</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        框架部署
    </h2>
    <div class="block">
        <h4 class="arguement">测试部署</h4>
        <ol>
            <li>部署一个php &gt;= 5.2的网络环境, <a href="helpManual-swoole">若需Swoole环境另见</a></li>
            <li>下载框架代码 <a href="https://github.com/tolizhan/oFrame/">https://github.com/tolizhan/oFrame/</a> 或 <a href="https://gitee.com/tolizhan/oFrame/">https://gitee.com/tolizhan/oFrame/</a></li>
            <li>解压到任意可访问的路径 <font color="red">Linux下 创建 /data 文件, 给 -R 可读写权限</font></li>
            <li>访问框架根目录, 显示界面并且没有红色报错便部署成功</li>
        </ol>
        <h4 class="arguement">正式部署</h4>
        <ol start="0">
            <li>打开框架配置/include/of/config.php</li>
            <li>修改config键值为null <font color="red">目的是删除 demo 对框架的重写</font></li>
            <li>修改debug键值, <font color="red">生产环境一定要改为&quot;字符串&quot;密码, 防止生产环境敏感信息泄漏, <a href="FAQ-management">带密码访问控制台</a></font></li>
            <li>修改db键值连接一个数据库, 建议K-V使用非files方式</li>
            <li>根据实际需求开关 preloaded 中对应的模块</li>
            <li>删除/demo文件夹</li>
            <li>若为<a href="FAQ-issue#scaling">分布式架构</a>, 将各节点/data文件夹挂载到同一个共享目录</li>
            <li><font color="red">如没特殊需求, 以下项可忽略</font></li>
            <li>框架可放在任意路径下, 如果改名, 需同步修改ofDir键值, 这里我们确定在&quot;/include/of&quot;</li>
            <li>修改配置ofDir为&quot;/include/of&quot;, 修改rootDir键值为strtr(substr(__FILE__, 0, -22), &#039;\\&#039;, &#039;/&#039;) <font color="red">目的是定义磁盘根路径到 &quot;/include/of&quot;</font></li>
            <li>修改rootUrl键值 <font color="red">若rootDir为挂载路径, 将导致rootUrl自动计算出错, 此时需要指定</font></li>
        </ol>
        <h4 id="access" class="arguement">系统访问</h4>
        <ol>
            <li>URL格式可以通过系统入口定制<br>
                如: /index.php?c=控制类&amp;a=方法名 或 /index.php/控制类/方法名 等</li>
            <li>CLI模式可以通过&quot;$GLOBALS键值:url编码&quot;来设置超全局变量 <font color="red">可通过 _TZ指定时区, _IP指定服务器IP, _RL指定ROOT_URL</font><br>
                如: php /index.php &quot;_TZ:Europe/London&quot; &quot;get:c=demo_index&amp;a=index&quot; &quot;post:test=demo&quot; 设置$GLOBALS[&#039;_GET&#039;] 和 $GLOBALS[&#039;_POST&#039;]值</li>
        </ol>
        <h4 class="arguement">框架升级</h4>
        <ol>
            <li>
                用新版框架替换旧版不包含配置的全部文件
                <font color="red">(注意删除新版中不存在的文件)</font>
            </li>
            <li>查看旧版到新版本号的变更日志 changelog.txt</li>
            <li>按照日志中&quot;-&quot;开头的不兼容点, 从低到高版升级当前系统</li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">
        入口文件
        <span class="fontSize">/index.php 详细查看<a href="gettingStarted-introduction">入门演示</a>和<a href="gettingStarted-demo">综合演示</a></span>
    </h2>
    <div class="block">
        <h4 class="arguement">框架入口 OF_DIR/of.php</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;加载并初始化框架&nbsp;<font color="red">of.php是该框架唯一入口</font>
&nbsp;*&nbsp;系统可以设置多个入口文件,&nbsp;每个文件仅加载&nbsp;ROOT_DIR/of.php&nbsp;便好
&nbsp;*&nbsp;加载成功后可直接调用封装方法,&nbsp;如:&nbsp;of_base_com_str::uniqid()
&nbsp;*/
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;
</pre>
        <h4 class="arguement">调度入口 of::dispatch</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;项目的请求方式可以多种多样,甚至是面向过程方式开发,这个文件的功能是将请求信息转化为标准方式,并做一些如用户验证等附加动作
&nbsp;*&nbsp;下面定义请求方式为$_GET[&#039;c&#039;]是请求类,$_GET[&#039;a&#039;]是请求的方法
&nbsp;*/
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//调度代码
if&nbsp;(isset($_GET[&#039;c&#039;]))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//类名,&nbsp;动作,&nbsp;安全校验<font color="red">(调用的类文件返回值必须与此值相同才可通过, null=不验证, false=不通过)</font>
&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;<a href="helpManual-controller">of::dispatch</a>($_GET[&#039;c&#039;],&nbsp;isset($_GET[&#039;a&#039;])&nbsp;?&nbsp;$_GET[&#039;a&#039;]&nbsp;:&nbsp;&#039;index&#039;,&nbsp;&nbsp;true);
&nbsp;&nbsp;&nbsp;&nbsp;//返回数组转成json
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(is_array($result))&nbsp;echo&nbsp;json_encode($result);
}</pre>
    </div>
    <h2 id="db" class="bottomBorder arguement">
        配置数据库
        <span class="fontSize">OF_DIR/config.php</span>
    </h2>
    <div class="block">
        <h4 class="arguement">单库连接配置</h4>
        <ol class="pad">
            <pre class="block">
&lt;?php
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;//数据库连接池
&nbsp;&nbsp;&nbsp;&nbsp;&#039;db&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//数据库连接方式(mysqlPdo,&nbsp;mysqli,&nbsp;mysql,&nbsp;polar,&nbsp;tidb,&nbsp;mssqlPdo)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;adapter&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;mysqli&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//数据库连接参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//数据库地址
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;host&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;127.0.0.1&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//数据库端口
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;port&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;3306,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//数据库帐号
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;user&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;root&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//数据库密码
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;password&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;admin&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//默认数据库
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;database&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;test&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//默认字符集
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;charset&#039;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;utf8mb4&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//数据库时区,&nbsp;配合timestamp类型实现跨时区同步,&nbsp;默认true=框架时区,&nbsp;false=数据库时区,&nbsp;&quot;&plusmn;00:00&quot;=指定时区
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;timezone&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;true,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//设置隔离级别,&nbsp;&quot;&quot;=跟随系统,&nbsp;&quot;READ&nbsp;UNCOMMITTED&quot;,&nbsp;&quot;READ&nbsp;COMMITTED&quot;,&nbsp;&quot;READ&nbsp;COMMITTED&quot;,&nbsp;&quot;SERIALIZABLE&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;isolation&#039;&nbsp;&nbsp;=&gt;&nbsp;&#039;READ&nbsp;COMMITTED&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//是否长连接,&nbsp;true=长连接,&nbsp;false=短连接
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;persistent&#039;&nbsp;=&gt;&nbsp;false
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;...
)</pre></ol>
        <h4 class="arguement">读写混合配置</h4>
        <ol class="pad">
            <pre class="block">
&lt;?php
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;//数据库连接池
&nbsp;&nbsp;&nbsp;&nbsp;&#039;db&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//在可用的连接中随机读取一个作为连接
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array(单库配置的结构),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array(单库配置的结构),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;...
)</pre>
        </ol>
        <h4 class="arguement">读写分离配置</h4>
        <ol class="pad">
            <pre class="block">
&lt;?php
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;//数据库连接池
&nbsp;&nbsp;&nbsp;&nbsp;&#039;db&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">不在事务中的查询类型使用读数据库, 其它使用写数据库</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;write&#039;&nbsp;=&gt;&nbsp;array(单配或混合配置结构),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;read&#039;&nbsp;&nbsp;=&gt;&nbsp;array(单配或混合配置结构),
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;...
)</pre>
        </ol>
        <h4 class="arguement">多库连接配置</h4>
        <ol class="pad">
            <pre class="block">
&lt;?php
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;//数据库连接池
&nbsp;&nbsp;&nbsp;&nbsp;&#039;db&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&#039;default&#039;为默认连接源
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;default&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;array(以上单连接池写法),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;非默认连接池&#039;&nbsp;=&gt;&nbsp;array(以上单连接池写法),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;...
)</pre>
        </ol>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;在系统根目录创建&nbsp;/test.php&nbsp;文件
&nbsp;*/
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//使用default连接池&nbsp;打印结果集&nbsp;array(array(&#039;a&#039;&nbsp;=&gt;&nbsp;&#039;1&#039;));
print_r(<a href="gettingStarted-Lphp#sql">L::sql</a>(&#039;SELECT&nbsp;1&nbsp;a&#039;));

//使用test连接池&nbsp;打印结果集&nbsp;array(array(&#039;b&#039;&nbsp;=&gt;&nbsp;&#039;2&#039;));
print_r(<a href="gettingStarted-Lphp#sql">L::sql</a>(&#039;SELECT&nbsp;2&nbsp;b&#039;,&nbsp;&#039;test&#039;));
</pre>
    </div>
</div>