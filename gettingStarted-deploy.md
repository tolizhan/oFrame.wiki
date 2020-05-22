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
            <li>部署一个php &gt;= 5.2的网络环境</li>
            <li>下载框架代码 <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/gettingStarted/https:/github.com/tolizhan/oFrame/">https://github.com/tolizhan/oFrame/</a> 或 <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/gettingStarted/https:/gitee.com/tolizhan/oFrame/">https://gitee.com/tolizhan/oFrame/</a></li>
            <li>解压到任意可访问的路径 <font color="red">Linux下 创建 /data 文件, 给 -R 可读写权限</font></li>
            <li>访问框架根目录, 显示界面并且没有红色报错便部署成功</li>
        </ol>
        <h4 class="arguement">正式部署</h4>
        <ol start="0">
            <li>打开框架配置/include/of/config.php</li>
            <li>修改config键值为null <font color="red">目的是删除 demo 对框架的重写</font></li>
            <li>修改db键值连接一个数据库</li>
            <li>根据实际需求开关 preloaded 中对应的模块</li>
            <li>删除/demo文件夹</li>
            <li>若为分布式架构, 将各节点/data文件夹挂载到同一个目录</li>
            <li><font color="red">如没特殊需求, 以下三项可忽略</font></li>
            <li>框架可放在任意路径下,也可以改名,这里我们确定在&quot;/include/of&quot;</li>
            <li>修改rootDir键值为strtr(substr(__FILE__, 0, -22), &#039;\\&#039;, &#039;/&#039;) <font color="red">目的是定义磁盘根路径到 &quot;/include/of&quot;</font></li>
            <li>修改rootUrl键值 <font color="red">若rootDir为挂载路径, 将导致rootUrl自动计算出错, 此时需要指定</font></li>
        </ol>
        <h4 id="access" class="arguement">系统访问</h4>
        <ol>
            <li>URL格式可以通过系统入口定制<br>
                如: /index.php?c=控制类&amp;a=方法名 或 /index.php/控制类/方法名 等</li>
            <li>CLI模式可以通过&quot;$GLOBALS键值:url编码&quot;来设置超全局变量 <font color="red">可通过 _TZ指定时区, _IP指定IP, _RL指定ROOT_URL</font><br>
                如: php /index.php &quot;_TZ:Europe/London&quot; &quot;get:c=demo_index&amp;a=index&quot; &quot;post:test=demo&quot; 设置$GLOBALS[&#039;_GET&#039;] 和 $GLOBALS[&#039;_POST&#039;]值</li>
        </ol>
        <h4 class="arguement">框架升级</h4>
        <ol>
            <li>
                用新版框架替换旧版不包含配置的全部文件
                <font color="red">(注意删除新版中不存在的文件)</font>
            </li>
            <li>查看旧版到新版本号的变更日志 changelog.txt</li>
            <li>按照日志中&quot;-&quot;开头的变化从低到高版升级当前系统</li>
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
 * 加载并初始化框架 <font color="red">of.php是该框架唯一入口</font>
 * 系统可以设置多个入口文件, 每个文件仅加载 ROOT_DIR/of.php 便好
 * 加载成功后可直接调用封装方法, 如: of_base_com_str::uniqid()
 */
require dirname(__FILE__) . &#039;/include/of/of.php&#039;;
</pre>
        <h4 class="arguement">调度入口 of::dispatch</h4>
        <pre>
&lt;?php
/**
 * 项目的请求方式可以多种多样,甚至是面向过程方式开发,这个文件的功能是将请求信息转化为标准方式,并做一些如用户验证等附加动作
 * 下面定义请求方式为$_GET[&#039;c&#039;]是请求类,$_GET[&#039;a&#039;]是请求的方法
 */
require dirname(__FILE__) . &#039;/include/of/of.php&#039;;

//调度代码
if (isset($_GET[&#039;c&#039;])) {
    //类名, 动作, 安全校验<font color="red">(调用的类文件返回值必须与此值相同才可通过, null=不验证, false=不通过)</font>
    $result = <a href="helpManual-controller">of::dispatch</a>($_GET[&#039;c&#039;], isset($_GET[&#039;a&#039;]) ? $_GET[&#039;a&#039;] : &#039;index&#039;,  true);
    //返回数组转成json
    if (is_array($result)) echo json_encode($result);
}</pre>
    </div>
    <h2 class="bottomBorder arguement">
        配置数据库
        <span class="fontSize">OF_DIR/config.php</span>
    </h2>
    <div class="block">
        <h4 class="arguement">单库连接配置</h4>
        <ol class="pad">
            <pre class="block">
&lt;?php
return array(
    ...
    //数据库连接池
    &#039;db&#039; =&gt; array(
        //数据库连接方式(mysqlPdo, mysqli, mysql)
        &#039;adapter&#039;        =&gt; &#039;mysqli&#039;,
        //数据库连接参数
        &#039;params&#039;         =&gt; array(
            //数据库地址
            &#039;host&#039;       =&gt; &#039;127.0.0.1&#039;,
            //数据库端口
            &#039;port&#039;       =&gt; 3306,
            //数据库帐号
            &#039;user&#039;       =&gt; &#039;root&#039;,
            //数据库密码
            &#039;password&#039;   =&gt; &#039;admin&#039;,
            //默认数据库
            &#039;database&#039;   =&gt; &#039;test&#039;,
            //默认字符集
            &#039;charset&#039;    =&gt; &#039;utf8&#039;,
            //数据库时区, 默认true=框架时区, false=数据库时区, &quot;&plusmn;00:00&quot;=指定时区
            &#039;timezone&#039;   =&gt; true,
            //设置隔离级别, &quot;&quot;=跟随系统, &quot;READ UNCOMMITTED&quot;, &quot;READ COMMITTED&quot;, &quot;READ COMMITTED&quot;, &quot;SERIALIZABLE&quot;
            &#039;isolation&#039;  =&gt; &#039;READ COMMITTED&#039;,
            //是否长连接, true=长连接, false=短连接
            &#039;persistent&#039; =&gt; false
        )
    ),
    ...
)</pre></ol>
        <h4 class="arguement">读写混合配置</h4>
        <ol class="pad">
            <pre class="block">
&lt;?php
return array(
    ...
    //数据库连接池
    &#039;db&#039; =&gt; array(
        //在可用的连接中随机读取一个作为连接
        array(单库配置的结构),
        array(单库配置的结构),
        ...
    ),
    ...
)</pre>
        </ol>
        <h4 class="arguement">读写分离配置</h4>
        <ol class="pad">
            <pre class="block">
&lt;?php
return array(
    ...
    //数据库连接池
    &#039;db&#039; =&gt; array(
        //自动分析读写规则
        &#039;write&#039; =&gt; array(单配或混合配置结构),
        &#039;read&#039;  =&gt; array(单配或混合配置结构),
    ),
    ...
)</pre>
        </ol>
        <h4 class="arguement">多库连接配置</h4>
        <ol class="pad">
            <pre class="block">
&lt;?php
return array(
    ...
    //数据库连接池
    &#039;db&#039; =&gt; array(
        //&#039;default&#039;为默认连接源
        连接池 =&gt; 以上所有写法结构
        ...
    ),
    ...
)</pre>
        </ol>
        <pre>
&lt;?php
/**
 * 在系统根目录创建 /test.php 文件
 */
require dirname(__FILE__) . &#039;/include/of/of.php&#039;;

//使用default连接池 打印结果集 array(array(&#039;a&#039; =&gt; &#039;1&#039;));
print_r(<a href="gettingStarted-Lphp#sql">L::sql</a>(&#039;SELECT 1 a&#039;));

//使用test连接池 打印结果集 array(array(&#039;b&#039; =&gt; &#039;2&#039;));
print_r(<a href="gettingStarted-Lphp#sql">L::sql</a>(&#039;SELECT 2 b&#039;, &#039;test&#039;));
</pre>
    </div>
</div>