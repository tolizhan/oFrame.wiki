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
            <li>框架由<a href="gettingStarted-preface#structure">五个核心文件</a>组成</li>
            <li>其它全部作为框架的模块而存在</li>
            <li>通过调用底层<a href="helpManual-controller#event">事件(钩子)</a>使框架得以运作</li>
            <li>添加新模块便可添加新功能</li>
        </ol>
        <h4 class="arguement">配合四个功能添加新模块</h4>
        <ol>
            <li><a href="extension-structure">扩展开发</a> 可以写一些额外的小功能通过安装的方式改变系统的逻辑</li>
            <li>预先加载可分两个, 一个是通过配置文件中的<a href="gettingStarted-config#preloaded">预先加载代码</a>, 一个是通过<a href="helpManual-controller#link">of::link</a>预先注册L类方法, 来实现一些新功能</li>
            <li>还可通过<a href="helpManual-controller#event">事件监听</a>, 注册系统的或框架的钩子来触发回调, 进行深度的功能开发</li>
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

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$sql&nbsp;=&nbsp;&#039;SELECT&nbsp;&#096;&#039;&nbsp;.&nbsp;join(&#039;&#096;,&nbsp;&#096;&#039;,&nbsp;$index[&#039;data&#039;])&nbsp;.&nbsp;&#039;&#096;&#039;;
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//实例化构造对象
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(is_array($sql))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$result&nbsp;=&nbsp;new&nbsp;self($sql,&nbsp;$key);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//bool,&nbsp;null,&nbsp;string&nbsp;直接查询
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
//<font color="red">修改框架配置文件中的 preloaded 项</font>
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