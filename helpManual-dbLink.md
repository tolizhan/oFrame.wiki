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
#读取运行连接信息(key为null)
&nbsp;key&nbsp;&nbsp;:&nbsp;固定null

#创建连接池(pool为数组)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;连接参数,&nbsp;若key已创建过,&nbsp;便不起作用,&nbsp;与_of.db&nbsp;配置结构相同

#读取连接池(pool为null)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称

#查询事务层次(pool为&quot;level&quot;),&nbsp;每开启事务会加一,&nbsp;完结事务会减一
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;level&quot;

#查询事务最终提交状态(pool为&quot;state&quot;),&nbsp;当SQL执行失败,&nbsp;状态自动改false
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;state&quot;
&nbsp;val&nbsp;&nbsp;:&nbsp;默认null=读取状态,&nbsp;false=强制最终回滚

#查询连接信息(pool为&quot;info&quot;)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;info&quot;

#检查连接是否正常(pool为&quot;ping&quot;)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;ping&quot;
&nbsp;val&nbsp;&nbsp;:&nbsp;默认null=未连接返回false,&nbsp;true=初始化连接

#重命名指定连接池(pool为&quot;rename&quot;)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;rename&quot;
&nbsp;val&nbsp;&nbsp;:&nbsp;新连接池名,&nbsp;若新名已存在,&nbsp;则会替换

#克隆连接池(pool为&quot;clone&quot;)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;clone&quot;
&nbsp;val&nbsp;&nbsp;:&nbsp;新连接池名,&nbsp;若名称已存在,&nbsp;会将原连接改名唯一值

#关闭并删除指定连接池(pool为&quot;clean&quot;)
&nbsp;key&nbsp;&nbsp;:&nbsp;连接池名称
&nbsp;pool&nbsp;:&nbsp;固定&quot;clean&quot;
&nbsp;val&nbsp;&nbsp;:&nbsp;清理方式,&nbsp;默认null=销毁连接池,&nbsp;1=仅关闭连接</pre>
            <div class="arguement bottomBorder">对应返回</div>
            <pre class="block">
#读取运行连接信息(key为null时)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;连接名称&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;level&quot;&nbsp;:&nbsp;嵌套的层次,&nbsp;数据库未连接为&nbsp;0
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;state&quot;&nbsp;:&nbsp;嵌套未回滚,&nbsp;数据库未连接为&nbsp;null
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;tzId&quot;&nbsp;&nbsp;:&nbsp;时区标识符,&nbsp;数据库未连接为&nbsp;&#039;&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
&nbsp;}

#创建连接池(pool为数组)
&nbsp;$instList.连接池名.pool&nbsp;结构

#读取连接池(pool为null)
&nbsp;key有效返回$instList.连接池名.pool&nbsp;结构,&nbsp;否则报错

#查询事务层次(pool为&quot;level&quot;)
&nbsp;不在事务中返回0,&nbsp;一层事务返回1,&nbsp;...

#查询事务最终提交状态(pool为&quot;state&quot;)
&nbsp;不在事务中null,&nbsp;最终提交事务true,&nbsp;反之false

#查询连接信息(pool为&quot;info&quot;)
&nbsp;数据库未连接为&nbsp;null,&nbsp;已连接返回&nbsp;key为null&nbsp;结构

#检查连接是否正常(pool为&quot;ping&quot;)
&nbsp;连接正常返回true,&nbsp;反之false

#克隆连接池(pool为&quot;clone&quot;)
&nbsp;若克隆名($val)已存在,&nbsp;返回原连接改名的唯一值,&nbsp;否则为null</pre>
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
    <h2 class="bottomBorder arguement">错误跟踪</h2>
    <div class="block">
        <h4 class="arguement">
            框架配置 db.xxx.params.errorTrace 开关
        </h4>
        <div class="box">
            <pre class="block">
/*
&nbsp;*&nbsp;错误跟踪(errorTrace)配置结构&nbsp;:&nbsp;数字=记录所有加锁SQL的前n条,&nbsp;数组=[
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//默认n=0关闭,&nbsp;n&gt;0记录前n条加锁SQL,&nbsp;n&lt;0不记录SQL
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//正则匹配加锁SQL,&nbsp;针对性跟踪表有利于提升系统性能
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;@.@&#039;
&nbsp;*&nbsp;]
&nbsp;*/</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">跟踪超时错误代码逻辑(需mysql &gt;= 5.5 和 PROCESS权限)</div>
            <pre class="block">
/*
&nbsp;*&nbsp;锁超时被阻列表结构错误日志&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;requestId&quot;&nbsp;:&nbsp;请求被阻的连接ID
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;lockInfo&quot;&nbsp;&nbsp;:&nbsp;阻塞信息结构&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;被阻时间@阻塞ID&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;rWait&quot;&nbsp;:&nbsp;被阻ID等待时间
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;bInfo&quot;&nbsp;:&nbsp;递归阻塞,&nbsp;同阻塞结构
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;lockSqls&quot;&nbsp;&nbsp;:&nbsp;阻塞ID执行SQL&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;阻塞ID&nbsp;:&nbsp;加锁的SQL清单,&nbsp;最大数量由errorTrace配置控制&nbsp;[
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;执行时间&nbsp;&gt;&nbsp;执行SQL,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;lockTrace&quot;&nbsp;:&nbsp;阻塞逻辑跟踪&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;阻塞ID&nbsp;:&nbsp;代码执行逻辑,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;}
&nbsp;*/
<font color="red">以下日志说明 :</font>
1.&nbsp;连接&quot;114&quot;在&quot;2020-09-05&nbsp;13:37:21&quot;被连接&quot;112&quot;阻塞了&quot;9&quot;秒
2.&nbsp;连接&quot;112&quot;在&quot;2020-09-05&nbsp;13:37:10&quot;被连接&quot;110&quot;阻塞了&quot;8&quot;秒
3.&nbsp;连接&quot;112&quot;在&quot;2020-09-05&nbsp;13:37:20&quot;被连接&quot;111&quot;阻塞了&quot;10&quot;秒
Array(
&nbsp;&nbsp;&nbsp;&nbsp;[requestId]&nbsp;=&gt;&nbsp;114
&nbsp;&nbsp;&nbsp;&nbsp;[lockInfo]&nbsp;=&gt;&nbsp;Array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2020-09-05&nbsp;13:37:21@112]&nbsp;=&gt;&nbsp;Array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[rWait]&nbsp;=&gt;&nbsp;9
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[bInfo]&nbsp;=&gt;&nbsp;Array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2020-09-05&nbsp;13:37:10@110]&nbsp;=&gt;&nbsp;Array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[rWait]&nbsp;=&gt;&nbsp;8
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2020-09-05&nbsp;13:37:20@111]&nbsp;=&gt;&nbsp;Array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[rWait]&nbsp;=&gt;&nbsp;10
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;)
)</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">跟踪死锁错误代码逻辑(需mysql &gt;= 5.0 和 PROCESS权限)</div>
            <pre class="block">
/*
&nbsp;*&nbsp;死锁冲突列表结构错误日志&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;requestId&quot;&nbsp;:&nbsp;当前回滚连接ID
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;lockSqls&quot;&nbsp;&nbsp;:&nbsp;冲突ID执行SQL&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;冲突ID&nbsp;:&nbsp;加锁的SQL清单,&nbsp;最大数量由errorTrace配置控制&nbsp;[
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;执行时间&nbsp;&gt;&nbsp;执行SQL,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;lockTrace&quot;&nbsp;:&nbsp;冲突逻辑跟踪&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;冲突ID&nbsp;:&nbsp;代码执行逻辑,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;lockLogs&quot;&nbsp;&nbsp;:&nbsp;死锁日志文本
&nbsp;*&nbsp;}
&nbsp;*/</pre>
        </div>
    </div>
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
        <h4 class="arguement">abstract protected function _ping($mode);<span>检查连接是否正常, false=判断并延长时效, true=非事务尝试重连</span></h4>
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