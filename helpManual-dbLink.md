<div class="title">
    <h1>数据库连接</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">内置方法</h2>
    <div class="block">
        <h4 class="arguement">&amp;of_db::pool($key, $pool = null, $value = null)<span>读取/设置连接池</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">参数使用</div>
            <pre class="block">
#创建连接池(数组)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;连接参数,&nbsp;若key已创建过,&nbsp;便不起作用,&nbsp;与_of.db&nbsp;配置结构相同

#读取连接池(null)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称

#查询事务层次(文本),&nbsp;每开启事务会加一,&nbsp;完结事务会减一
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;level&quot;

#检查连接是否正常(文本)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;ping&quot;

#查询事务最终提交状态(文本),&nbsp;当SQL执行失败,&nbsp;状态自动改false
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;state&quot;
&nbsp;val&nbsp;&nbsp;:&nbsp;默认null=读取状态,&nbsp;false=强制最终回滚

#重命名指定连接池(文本)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;rename&quot;
&nbsp;val&nbsp;&nbsp;:&nbsp;新连接池名,&nbsp;若新名已存在,&nbsp;则会替换

#克隆连接池(文本)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;clone&quot;
&nbsp;val&nbsp;&nbsp;:&nbsp;新连接池名,&nbsp;若名称已存在,&nbsp;会将原连接改名唯一值

#关闭并删除指定连接池(文本)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;clean&quot;
&nbsp;val&nbsp;&nbsp;:&nbsp;清理方式,&nbsp;默认null=全部清理,&nbsp;1=仅清理事务

#读取运行连接信息
&nbsp;key&nbsp;&nbsp;:&nbsp;固定null</pre>
            <div class="arguement bottomBorder">对应返回</div>
            <pre class="block">
#创建连接池(数组)
#读取连接池(null)
&nbsp;返回连接池结构,&nbsp;如果失败则报错并结束脚本

#查询事务层次(&quot;level&quot;)
&nbsp;不在事务中返回0,&nbsp;一层事务返回1,&nbsp;...

#检查连接是否正常(&quot;ping&quot;)
&nbsp;连接正常返回true,&nbsp;反之false

#查询事务最终提交状态(&quot;state&quot;)
&nbsp;最终提交事务true,&nbsp;反之false

#克隆连接池(&quot;clone&quot;)
&nbsp;若克隆名已存在,&nbsp;返回原连接改名的唯一值

#读取运行连接信息(key为null时)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;连接名称&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;level&quot;&nbsp;:&nbsp;同查询事务层次(&quot;level&quot;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;state&quot;&nbsp;:&nbsp;同查询事务最终提交状态(&quot;state&quot;)
&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
}</pre>
        </div>
    </div>
    <ul id="sql" class="block">
        <li>
            <h4 class="arguement">&amp;of_db::sql($sql, $key = &#039;default&#039;)<span>执行sql语句,根据不同语句返回不同结果</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">sql<span>string</span></div>
                一条SQL语句
            </div>
            <div class="box">
                <div class="arguement bottomBorder">key<span>string</span></div>
                指定 框架配置[&#039;db&#039;] 中的键或者 of_db::pool 设置的键
            </div>
            <pre>&lt;?php
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;执行sql语句,根据不同语句返回不同结果
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sql&nbsp;:&nbsp;字符串&nbsp;=&nbsp;执行传入的sql
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;null&nbsp;&nbsp;&nbsp;=&nbsp;开启事务,&nbsp;<font color="red">支持嵌套事务</font>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;true&nbsp;&nbsp;&nbsp;=&nbsp;提交事务,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;false&nbsp;&nbsp;=&nbsp;回滚事务,&nbsp;<font color="red">若子事务回滚,则父事务也回滚,而非Savepoint方式</font>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key&nbsp;:&nbsp;连接池区分符,&nbsp;默认=default
&nbsp;*&nbsp;返回&nbsp;:
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sql为字符串时&nbsp;:&nbsp;<font color="red">若SQL执行失败, 则所在的事务最终会回滚</font>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;存储类,返回三维数组&nbsp;&nbsp;&nbsp;&nbsp;CALL
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;查询类,返回二维数组&nbsp;&nbsp;&nbsp;&nbsp;SELECT
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;插入类,返回插入ID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;INSERT
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;删改类,返回影响行数&nbsp;&nbsp;&nbsp;&nbsp;UPDATE
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sql为其它时&nbsp;:&nbsp;成功返回&nbsp;true,&nbsp;失败返回&nbsp;false
&nbsp;*/
of_db::sql(&#039;SELECT&nbsp;1&nbsp;a&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//使用默认连接池查询SQL
of_db::sql(&#039;SELECT&nbsp;1&nbsp;a&#039;,&nbsp;&#039;test&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//使用test连接池查询SQL
of_db::sql(&#039;<font color="red">/*call*/</font>SELECT&nbsp;1&nbsp;a;SELECT&nbsp;2&nbsp;b&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//使用CALL模式,返回三维数组</pre>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">接口对接</h2>
    <div class="block">
        <ol>
            <li>是通过不同方式连接不同数据的方案</li>
            <li>对接文件存储在 OF_DIR . &#039;/accy/db&#039; 下</li>
            <li>所有对接文件继承 of_db 类</li>
            <li>对接文件可以调用 $this-&gt;params 获取连接参数</li>
            <li><font color="red">对接文件要实现以下方法</font></li>
        </ol>
    </div>
    <div class="block">
        <h4 class="arguement">abstract protected function _connect();<span>连接到数据库</span></h4>
        <h4 class="arguement">abstract protected function _close();<span>关闭连接源</span></h4>
        <h4 class="arguement">abstract protected function _ping();<span>检查连接是否正常, true=已连接, false=未连接</span></h4>
        <h4 class="arguement">abstract protected function _error();<span>
            读取当前错误,返回 {&quot;code&quot; : 错误编码, &quot;info&quot; : 错误信息, &quot;note&quot; : 详细日志);<br>
            <font color="red">在死锁时, 可使用 PROCESS 权限, 将死锁日志记录到&quot;详细日志&quot;中</font>
        </span></h4>
        <h4 class="arguement">abstract protected function _affectedRows();<span>查看影响行数</span></h4>
        <h4 class="arguement">abstract protected function _lastInsertId();<span>获取最后插入ID</span></h4>
        <h4 class="arguement">abstract protected function _begin();<span>开启事务, <font color="red">成功返回true, 失败抛出异常</font></span></h4>
        <h4 class="arguement">abstract protected function _commit();<span>提交事务</span></h4>
        <h4 class="arguement">abstract protected function _rollBack();<span>事务回滚</span></h4>
        <h4 class="arguement">abstract protected function _free();<span>释放内存</span></h4>
        <h4 class="arguement">abstract protected function _query(&amp;$sql);<span>执行sql语句, 成功返回true, 失败返回false</span></h4>
        <h4 class="arguement">abstract protected function &amp;_fetch();<span>读取一行数据, 失败返回空数组</span></h4>
        <h4 class="arguement">abstract protected function &amp;_fetchAll();<span>读取全部数据, 失败返回空数组</span></h4>
    </div>
</div>