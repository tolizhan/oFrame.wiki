<div class="title">
    <h1>怎么在系统的基础上扩展底层功能</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        只需要添加新的模块
    </h2>
    <div class="block">
        <h4 class="arguement">框架本身便是模块组成的</h4>
        <ol>
            <li>框架由<a href="../gettingStarted/preface.md#structure">五个核心文件</a>组成</li>
            <li>其它全部作为框架的模块而存在</li>
            <li>通过调用底层<a href="../helpManual/controller.md#event">事件(钩子)</a>使框架得以运作</li>
            <li>添加新模块便可添加新功能</li>
        </ol>
        <h4 class="arguement">配合四个功能添加新模块</h4>
        <ol>
            <li><a href="../extension/structure.md">扩展开发</a> 可以写一些额外的小功能通过安装的方式改变系统的逻辑</li>
            <li>预先加载可分两个, 一个是通过配置文件中的<a href="../gettingStarted/config.md#preloaded">预先加载代码</a>, 一个是通过<a href="../helpManual/controller.md#link">of::link</a>预先注册L类方法, 来实现一些新功能</li>
            <li>还可通过<a href="../helpManual/controller.md#event">事件监听</a>, 注册系统的或框架的钩子来触发回调, 进行深度的功能开发</li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        借用SQL构造器的一个例子
    </h2>
    <div class="block">
        <h4 class="arguement">创建构造核心文件 of/base/sqlQuery/builder.php</h4>
        <pre>
&lt;?php
/**
 * 描述 : sql请求构造器演示类
 */
class of_base_sqlQuery_builder {
    private $params = array();

    /**
     * 描述 : 构造函数
     * 参数 :
     *     &amp;data : 构造数据
     *     &amp;pool : 连接池
     */
    public function __construct(&amp;$data, &amp;$pool) {
        $this-&gt;params[&#039;data&#039;] = &amp;$data;
        $this-&gt;params[&#039;pool&#039;] = &amp;$pool;
    }

    /**
     * 描述 : 指定操作表名
     * 参数 :
     *      table
     * 返回 :
     *      当前对象
     */
    public function &amp;from($table) {
        $this-&gt;params[&#039;table&#039;] = &amp;$table;
        return $this;
    }

    /**
     * 描述 : 指定操作条件
     * 参数 :
     *      where
     * 返回 :
     *      当前对象
     */
    public function &amp;where($where) {
        $this-&gt;params[&#039;where&#039;] = &amp;$where;
        return $this;
    }

    /**
     * 描述 : 执行查询操作
     * 参数 :
     *      limit
     * 返回 :
     *      当前对象
     */
    public function &amp;select($limit = null) {
        $index = &amp;$this-&gt;params;

        $sql = &#039;SELECT `&#039; . join(&#039;`, `&#039;, $index[&#039;data&#039;]) . &#039;`&#039;;
        $sql .= &#039; FROM &#039; . $index[&#039;table&#039;];
        empty($index[&#039;where&#039;]) || $sql .= &#039; WHERE &#039; . $index[&#039;where&#039;];
        $limit === null || $sql .= &#039; LIMIT &#039; . $limit;
        return of_db::sql($sql, $index[&#039;pool&#039;]);
    }

    /**
     * 描述 : 消息初始化
     * 返回 :
     *      参数为数组时返回构造对象, 其它返回执行结果
     */
    public static function &amp;init(&amp;$sql, &amp;$key) {
        //实例化构造对象
        if (is_array($sql)) {
            $result = new self($sql, $key);
        //bool, null, string 直接查询
        } else {
            $result = &amp;of_db::sql($sql, $key);
        }

        return $result;
    }
}

//<font color="red">注册快捷方法, 重写SQL执行方式</font>
of::link(&#039;&amp;sql&#039;, &#039;$sql, $key = \&#039;default\&#039;&#039;, &#039;return of_base_sqlQuery_builder::init($sql, $key);&#039;);
</pre>
        <h4 class="arguement">框架配置文件设置预加载类</h4>
        <pre>
&lt;?php
//<font color="red">修改框架配置文件中的 preloaded 项</font>
return array(
    //预先装载类
    &#039;preloaded&#039;   =&gt; array(
        //加载SQL构造器
        &#039;of_base_sqlQuery_builder &#039;
    )
);
</pre>
        <h4 class="arguement">调用演示</h4>
        <pre>
&lt;?php
$data = L::sql(array(&#039;id&#039;, &#039;name&#039;))
    -&gt;from(&#039;_of_sso_func&#039;)
    -&gt;where(&#039;id &gt; 1&#039;)
    -&gt;select(&#039;2, 3&#039;);
print_r($data);</pre>
    </div>
</div>