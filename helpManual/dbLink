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
 key  : 连接池名称
 pool : 连接参数, 若key已创建过, 便不起作用, 与_of.db 配置结构相同

#读取连接池(null)
 key  : 连接池名称

#查询事务层次(文本), 每开启事务会加一, 完结事务会减一
 key  : 连接池名称
 pool : 固定&quot;level&quot;

#检查连接是否正常(文本)
 key  : 连接池名称
 pool : 固定&quot;ping&quot;

#查询事务最终提交状态(文本), 当SQL执行失败, 状态自动改false
 key  : 连接池名称
 pool : 固定&quot;state&quot;
 val  : 默认null=读取状态, false=强制最终回滚

#重命名指定连接池(文本)
 key  : 连接池名称
 pool : 固定&quot;rename&quot;
 val  : 新连接池名, 若新名已存在, 则会替换

#克隆连接池(文本)
 key  : 连接池名称
 pool : 固定&quot;clone&quot;
 val  : 克隆连接池名, 若名称已存在, 会将原连接改名唯一值

#关闭并删除指定连接池(文本)
 key  : 连接池名称
 pool : 固定&quot;clean&quot;
 val  : 清理方式, 默认null=全部清理, 1=仅清理事务</pre>
            <div class="arguement bottomBorder">对应返回</div>
            <pre class="block">
#创建连接池(数组)
#读取连接池(null)
 返回连接池结构, 如果失败则报错并结束脚本

#查询事务层次(&quot;level&quot;)
 不在事务中返回0, 一层事务返回1, ...

#检查连接是否正常(&quot;ping&quot;)
 连接正常返回true, 反之false

#查询事务最终提交状态(&quot;state&quot;)
 最终提交事务true, 反之false

#克隆连接池(&quot;clone&quot;)
 若克隆名已存在, 返回原连接改名的唯一值</pre>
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
 * 描述 : 执行sql语句,根据不同语句返回不同结果
 *      sql : 字符串 = 执行传入的sql
 *            null   = 开启事务, <font color="red">支持嵌套事务</font>
 *            true   = 提交事务,
 *            false  = 回滚事务, <font color="red">若子事务回滚,则父事务也回滚,而非Savepoint方式</font>
 *      key : 连接池区分符, 默认=default
 * 返回 :
 *      sql为字符串时 : <font color="red">若SQL执行失败, 则所在的事务最终会回滚</font>
 *          存储类,返回三维数组    CALL
 *          查询类,返回二维数组    SELECT
 *          插入类,返回插入ID      INSERT
 *          删改类,返回影响行数    UPDATE
 *      sql为其它时 : 成功返回 true, 失败返回 false
 */
of_db::sql(&#039;SELECT 1 a&#039;);                       //使用默认连接池查询SQL
of_db::sql(&#039;SELECT 1 a&#039;, &#039;test&#039;);               //使用test连接池查询SQL
of_db::sql(&#039;<font color="red">/*call*/</font>SELECT 1 a;SELECT 2 b&#039;);    //使用CALL模式,返回三维数组</pre>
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