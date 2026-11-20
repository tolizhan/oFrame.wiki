<div class="title">
    <h1>K-V 数据存储</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">
        操作说明
    </h2>
    <div class="block">
        <ol>
            <li>文件夹 /of/accy/com/kv 下存储着不同方式的对接文件</li>
            <li>目前有 files, memcache 和 redis(单点 集群 分布式) 三种存储方式</li>
            <li>可以通过配置文件 <a href="gettingStarted-config#ofConfig">_of.com.kv</a> 来使用不同方式, 支持多连接池</li>
            <li>如果开发更多的存储方式, 要继承 of_base_com_kv 类并实现以下方法</li>
            <li><font color="red">&quot;defalut&quot;默认存在, 未设置时使用&quot;files&quot;方式</font></li>
            <li><font color="red">&quot;_ofSelf&quot;为框架是使用, 不同系统不能共用存储, 未设置时配置同&quot;defalut&quot;, 性能不足时会影响功能, 如: 消息队列, 数据库监控</font></li>
        </ol>
        <pre>
&lt;?php
abstract&nbsp;protected&nbsp;function&nbsp;_connect();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//连接到存储结构
abstract&nbsp;protected&nbsp;function&nbsp;_add(&amp;$name,&nbsp;&amp;$value,&nbsp;&amp;$time);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//添加数据,&nbsp;value仅字符串
abstract&nbsp;protected&nbsp;function&nbsp;_del(&amp;$name);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//删除数据
abstract&nbsp;protected&nbsp;function&nbsp;_set(&amp;$name,&nbsp;&amp;$value,&nbsp;&amp;$time);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//设置数据
abstract&nbsp;protected&nbsp;function&nbsp;_get(&amp;$name);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//读取数据,&nbsp;value仅字符串
abstract&nbsp;protected&nbsp;function&nbsp;_close();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//关闭连接源
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_kv::add($name, $value = &#039;&#039;, $time = 86400, $pool = &#039;default&#039;, $retry = 0)
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">name<span>string</span></div>
            <pre class="block">指定操作的键名,&nbsp;可为数组&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;&nbsp;:&nbsp;指定键名
&nbsp;&nbsp;&nbsp;&nbsp;&quot;value&quot;&nbsp;:&nbsp;默认值,&nbsp;默认false
&nbsp;&nbsp;&nbsp;&nbsp;&quot;time&quot;&nbsp;&nbsp;:&nbsp;过期时间秒,&nbsp;默认86400,&nbsp;0为永久有效
&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;&nbsp;:&nbsp;连接池,&nbsp;默认&#039;default&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&quot;json&quot;&nbsp;&nbsp;:&nbsp;数据是否为json,&nbsp;默认true,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;retry&quot;&nbsp;:&nbsp;尝试重试到成功,&nbsp;0=不尝试
}</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">value<span>string, array</span></div>
            添加的数据
        </li>
        <li>
            <div class="arguement bottomBorder">time<span>int</span></div>
            过期时间, 可以是时间戳, 也可以指定秒数, 0=永不过期
        </li>
        <li>
            <div class="arguement bottomBorder">pool<span>string</span></div>
            连接池
        </li>
        <li>
            <div class="arguement bottomBorder">retry<span>int</span></div>
            尝试重试到成功, 0=不尝试, 正数=尝试不超过秒数(可以是小数)
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;返回值&nbsp;false=指定键名已存在,&nbsp;true=成功创建
&nbsp;*/
of_base_com_kv::add(&#039;test&#039;,&nbsp;&#039;demo&#039;,&nbsp;10);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//添加&nbsp;键为&quot;test&quot;,&nbsp;值为&quot;demo&quot;,&nbsp;有效期&nbsp;10s的数据
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_kv::del($name, $pool = &#039;default&#039;)
        <span class="fontSize">删除数据</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">name<span>string</span></div>
            指定操作的键名
        </li>
        <li>
            <div class="arguement bottomBorder">pool<span>string</span></div>
            连接池
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;返回值&nbsp;false=删除失败,&nbsp;true=删除成功
&nbsp;*/
of_base_com_kv::del(&#039;test&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//删除&nbsp;键为&quot;test&quot;&nbsp;的数据
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_kv::set($name, $value = &#039;&#039;, $time = 86400, $pool = &#039;default&#039;)
        <span class="fontSize">修改数据</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">name<span>string</span></div>
            <pre class="block">指定操作的键名,&nbsp;可为数组&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;&nbsp;:&nbsp;指定键名
&nbsp;&nbsp;&nbsp;&nbsp;&quot;value&quot;&nbsp;:&nbsp;默认值,&nbsp;默认false
&nbsp;&nbsp;&nbsp;&nbsp;&quot;time&quot;&nbsp;&nbsp;:&nbsp;过期时间秒,&nbsp;默认86400,&nbsp;0为永久有效
&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;&nbsp;:&nbsp;连接池,&nbsp;默认&#039;default&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&quot;json&quot;&nbsp;&nbsp;:&nbsp;数据是否为json,&nbsp;默认true
}</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">value<span>string, array</span></div>
            添加的数据
        </li>
        <li>
            <div class="arguement bottomBorder">time<span>int</span></div>
            过期时间, 可以是时间戳, 也可以指定秒数, 0=永不过期
        </li>
        <li>
            <div class="arguement bottomBorder">pool<span>string</span></div>
            连接池
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;返回值&nbsp;false=修改失败,&nbsp;true=修改或创建成功
&nbsp;*/
of_base_com_kv::set(&#039;test&#039;,&nbsp;&#039;demo&#039;,&nbsp;10);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//修改&nbsp;键为&quot;test&quot;,&nbsp;值为&quot;demo&quot;,&nbsp;有效期&nbsp;10s的数据
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_kv::get($name, $default = false, $pool = &#039;default&#039;)
        <span class="fontSize">查询数据</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">name<span>string</span></div>
            <pre class="block">指定操作的键名,&nbsp;可为数组&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;指定键名
&nbsp;&nbsp;&nbsp;&nbsp;&quot;default&quot;&nbsp;:&nbsp;默认值,&nbsp;默认false
&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;连接池,&nbsp;默认&#039;default&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&quot;json&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;数据是否为json,&nbsp;默认true
}</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">pool<span>string</span></div>
            连接池
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;返回值&nbsp;false=不存在,&nbsp;数据=数据存在
&nbsp;*/
of_base_com_kv::get(&#039;test&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//查询&nbsp;键为&quot;test&quot;&nbsp;的数据
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_kv::link($pool = &#039;default&#039;)
        <span class="fontSize">获取原始资源, 通过此函数做更多特性操作</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">pool<span>string</span></div>
            连接池
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;返回原始资源,&nbsp;失败返回false
&nbsp;*&nbsp;redis节点间无联动,&nbsp;使用事务时注意:
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;watch监听与multi操作的键不在同节点时无法触发回滚
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;multi同时操作不同节点键会分别向各节点提交事务
&nbsp;*/
of_base_com_kv::link();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//如:&nbsp;返回&nbsp;memcache&nbsp;或&nbsp;redis&nbsp;实例化对象,&nbsp;files&nbsp;返回存储路径
</pre>
    </div>
</div>