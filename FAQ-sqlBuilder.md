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
            <li>一个类似 ORM(JPA, Hibernate, Mybatis) 的, 却是面向数据的</li>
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
&nbsp;*&nbsp;描述&nbsp;:&nbsp;sql请求构造器演示类
&nbsp;*/
class&nbsp;of_base_sqlQuery_builder&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;private&nbsp;$params&nbsp;=&nbsp;array();

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;构造函数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;参数&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;data&nbsp;:&nbsp;构造数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;pool&nbsp;:&nbsp;连接池
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;__construct(&amp;$data,&nbsp;&amp;$pool)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;params[&#039;data&#039;]&nbsp;=&nbsp;&amp;$data;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;params[&#039;pool&#039;]&nbsp;=&nbsp;&amp;$pool;
&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;指定操作表名
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;参数&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;table
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;返回&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;当前对象
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;&amp;from($table)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;params[&#039;table&#039;]&nbsp;=&nbsp;&amp;$table;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;$this;
&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;指定操作条件
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;参数&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;where
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;返回&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;当前对象
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;&amp;where($where)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;params[&#039;where&#039;]&nbsp;=&nbsp;&amp;$where;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;$this;
&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;执行查询操作
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;参数&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;limit
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;返回&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;当前对象
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;&amp;select($limit&nbsp;=&nbsp;null)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$index&nbsp;=&nbsp;&amp;$this-&gt;params;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$sql&nbsp;=&nbsp;&#039;SELECT&nbsp;`&#039;&nbsp;.&nbsp;join(&#039;`,&nbsp;`&#039;,&nbsp;$index[&#039;data&#039;])&nbsp;.&nbsp;&#039;`&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$sql&nbsp;.=&nbsp;&#039;&nbsp;FROM&nbsp;&#039;&nbsp;.&nbsp;$index[&#039;table&#039;];
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;empty($index[&#039;where&#039;])&nbsp;||&nbsp;$sql&nbsp;.=&nbsp;&#039;&nbsp;WHERE&nbsp;&#039;&nbsp;.&nbsp;$index[&#039;where&#039;];
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$limit&nbsp;===&nbsp;null&nbsp;||&nbsp;$sql&nbsp;.=&nbsp;&#039;&nbsp;LIMIT&nbsp;&#039;&nbsp;.&nbsp;$limit;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;of_db::sql($sql,&nbsp;$index[&#039;pool&#039;]);
&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;消息初始化
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;返回&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;参数为数组时返回构造对象,&nbsp;其它返回执行结果
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;static&nbsp;function&nbsp;&amp;init(&amp;$sql,&nbsp;&amp;$key)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">实例化构造对象</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(is_array($sql))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;new&nbsp;self($sql,&nbsp;$key);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">bool, null, string 直接查询</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;&amp;of_db::sql($sql,&nbsp;$key);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;$result;
&nbsp;&nbsp;&nbsp;&nbsp;}
}

//<font color="red">注册快捷方法, 重写SQL执行方式</font>
of::link(&#039;&amp;sql&#039;,&nbsp;&#039;$sql,&nbsp;$key&nbsp;=&nbsp;\&#039;default\&#039;&#039;,&nbsp;&#039;return&nbsp;of_base_sqlQuery_builder::init($sql,&nbsp;$key);&#039;);
</pre>
        <h4 class="arguement">框架配置文件设置预加载类</h4>
        <pre>
&lt;?php
//修改框架配置文件中的&nbsp;preloaded&nbsp;项
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;//预先装载类
&nbsp;&nbsp;&nbsp;&nbsp;&#039;preloaded&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//加载SQL构造器
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;of_base_sqlQuery_builder&nbsp;&#039;
&nbsp;&nbsp;&nbsp;&nbsp;)
);
</pre>
        <h4 class="arguement">调用演示</h4>
        <pre>
&lt;?php
$data&nbsp;=&nbsp;L::sql(array(&#039;id&#039;,&nbsp;&#039;name&#039;))
&nbsp;&nbsp;&nbsp;&nbsp;-&gt;from(&#039;_of_sso_func&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;-&gt;where(&#039;id&nbsp;&gt;&nbsp;1&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;-&gt;select(&#039;2,&nbsp;3&#039;);
print_r($data);</pre>
    </div>
</div>