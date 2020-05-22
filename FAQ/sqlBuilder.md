<div class="title">
    <h1>为什么框架没有SQL构造器</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        常规方案不能解决全部问题
    </h2>
    <div class="block">
        <h4 class="arguement">大部分解决方案是这样的</h4>
        <ol>
            <li>实例化一个对象, 然后按照SQL的结构调用对应方法, 要求调用时要知道如何写SQL</li>
            <li>不断连贯操作的方法调用, 不仅要学习一种语法, 而且浪费性能</li>
            <li>简单的构造调用不如一条SQL语法简洁, 复杂的构造调用不如一条SQL可读性强</li>
            <li>使用这样的构造器, 难道只是为了一句&quot;面向对象&quot;吗?</li>
        </ol>
        <h4 class="arguement">而我们更倾向这样的</h4>
        <ol>
            <li>一个类似 ORM 的, 却不是面向对象的, 而是面向数据的</li>
            <li>使用起来, 像是给一个封装好的方法传递参数</li>
            <li>一个真正的, 不需要知道SQL结构, 只需照顾业务需求的</li>
            <li>或许应该叫它 DRM(Data Relational Mapping)</li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        实现一个常规解决方案的例子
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
        //<font color="red">实例化构造对象</font>
        if (is_array($sql)) {
            $result = new self($sql, $key);
        //<font color="red">bool, null, string 直接查询</font>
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
//修改框架配置文件中的 preloaded 项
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