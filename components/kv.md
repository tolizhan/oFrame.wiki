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
            <li>目前有 files, memcache 和 redis 三种存储方式</li>
            <li>可以通过配置文件 _of.com.kv 来使用不同方式, 支持多连接池</li>
            <li>如果开发更多的存储方式, 要继承 of_base_com_kv 类并实现以下方法</li>
        </ol>
        <pre>
&lt;?php
abstract protected function _connect();                                 //连接到存储结构
abstract protected function _add(&amp;$name, &amp;$value, &amp;$time);              //添加数据, value仅字符串
abstract protected function _del(&amp;$name);                               //删除数据
abstract protected function _set(&amp;$name, &amp;$value, &amp;$time);              //设置数据
abstract protected function _get(&amp;$name);                               //读取数据, value仅字符串
abstract protected function _close();                                   //关闭连接源
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_kv::add($name, $value = &#039;&#039;, $time = 86400, $pool = &#039;default&#039;, $retry = 0)
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">name<span>string</span></div>
            <pre class="block">指定操作的键名, 可为数组 {
    &quot;name&quot;  : 指定键名
    &quot;value&quot; : 默认值, 默认false
    &quot;time&quot;  : 过期时间秒, 默认86400
    &quot;pool&quot;  : 连接池, 默认&#039;default&#039;
    &quot;json&quot;  : 数据是否为json, 默认true,
    &quot;retry&quot; : 尝试重试到成功, 0=不尝试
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
 * 返回值 false=指定键名已存在, true=成功创建
 */
of_base_com_kv::add(&#039;test&#039;, &#039;demo&#039;, 10);             //添加 键为&quot;test&quot;, 值为&quot;demo&quot;, 有效期 10s的数据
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
 * 返回值 false=删除失败, true=删除成功
 */
of_base_com_kv::del(&#039;test&#039;);                //删除 键为&quot;test&quot; 的数据
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_kv::set($name, $value = &#039;&#039;, $time = 86400, $pool = &#039;default&#039;)
        <span class="fontSize">修改数据</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">name<span>string</span></div>
            <pre class="block">指定操作的键名, 可为数组 {
    &quot;name&quot;  : 指定键名
    &quot;value&quot; : 默认值, 默认false
    &quot;time&quot;  : 过期时间秒, 默认86400
    &quot;pool&quot;  : 连接池, 默认&#039;default&#039;
    &quot;json&quot;  : 数据是否为json, 默认true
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
 * 返回值 false=修改失败, true=修改或创建成功
 */
of_base_com_kv::set(&#039;test&#039;, &#039;demo&#039;, 10);             //修改 键为&quot;test&quot;, 值为&quot;demo&quot;, 有效期 10s的数据
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_kv::get($name, $default = false, $pool = &#039;default&#039;)
        <span class="fontSize">查询数据</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">name<span>string</span></div>
            <pre class="block">指定操作的键名, 可为数组 {
    &quot;name&quot;    : 指定键名
    &quot;default&quot; : 默认值, 默认false
    &quot;pool&quot;    : 连接池, 默认&#039;default&#039;
    &quot;json&quot;    : 数据是否为json, 默认true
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
 * 返回值 false=不存在, 数据=数据存在
 */
of_base_com_kv::get(&#039;test&#039;);             //查询 键为&quot;test&quot; 的数据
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
 * 返回原始资源
 */
of_base_com_kv::link();             //如: 返回 memcache 或 redis 实例化对象, files 返回存储路径
</pre>
    </div>
</div>