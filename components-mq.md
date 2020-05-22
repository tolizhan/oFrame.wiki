<div class="title">
    <h1>消息队列</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">
        使用说明
    </h2>
    <div class="block">
        <ol>
            <li>支持消息的增删改重试机制及键区分</li>
            <li>每条消息可同步复制多个队列</li>
            <li>通过配置 _of.com.mq 来设置连接池</li>
            <li>通过配置 _of.com.mq.连接池.queues 来设置队列</li>
            <li>通过配置 _of.com.mq.连接池.adapter 来使用不同消息队列</li>
            <li>访问 框架路径/?c=of_base_com_mq 进入控制台监控或热重启操作</li>
        </ol>
        <pre class="nocode">
连接池配置结构(_of.com.mq) : {
    消息队列池名 : {
        &quot;adapter&quot; : 适配器,
        &quot;params&quot;  : 调度参数 {
        },
        &quot;bindDb&quot;  : 事务数据库连接池名, 跟其提交或回滚,
        &quot;queues&quot;  : 生产消息时会同时发给队列, 队列的磁盘配置文件路径
    }, ...
}

连接池配置结构(_of.com.mq.连接池.queues) : {
    队列名 : {
        &quot;mode&quot; : 队列模式, null=生产及消费,false=仅生产,true=仅消费,
        &quot;keys&quot; : 消费消息时回调结构 {
            消息键 : 不存在的键将被抛弃 {
                &quot;cNum&quot;   : 并发数量, <font color="red">每个分布系统会分别开启设置的并发数</font>,
                &quot;check&quot;  : 自动重载消息队列触发函数,
                    true=(默认)校验&quot;消费回调&quot;加载的文件变动,
                    false=仅校验队列配置文件变动,
                    字符串=以&quot;@&quot;开头的正则忽略路径(软链接使用真实路径), 如: &quot;@/ctrl/@i&quot;
                &quot;memory&quot; : 单个并发未释放内存积累过高后自动重置, 单位M, 默认50, 0=不限制
                &quot;call&quot;   : 回调结构, <font color="red">返回值决定消息的处理方式</font>
                    返回 true=成功删除消息
                    返回 false=失败稍后重试
                    返回 数字=指定秒数后重试
                    返回 其它=抛出错误稍后重试
            }, ...
        }
    }, ...
} 或当多个队列池指定到同个文件时, 可按如下方式配置 {
    <font color="red">队列池</font> : {
        队列名 : {
            &quot;mode&quot; : 队列模式, null=生产及消费,false=仅生产,true=仅消费,
            &quot;keys&quot; : 消费消息时回调结构 {
                消息键 : 不存在的键将被抛弃 {
                    &quot;cNum&quot;   : 并发数量,
                    &quot;check&quot;  : 自动重载消息队列触发函数,
                        true=(默认)校验&quot;消费回调&quot;加载的文件变动,
                        false=仅校验队列配置文件变动,
                        字符串=以&quot;@&quot;开头的正则忽略路径(软链接使用真实路径), 如: &quot;@/ctrl/@i&quot;
                    &quot;memory&quot; : 单个并发未释放内存积累过高后自动重置, 单位M, 默认50, 0=不限制
                    &quot;call&quot;   : 回调结构
                        返回 true=成功删除消息
                        返回 false=失败稍后重试
                        返回 数字=指定秒数后重试
                        返回 其它=抛出错误稍后重试
                }, ...
            }
        }, ...
    }
}</pre>
        <ol start="6">
            <li>消费回调统一的回调参数与返回值</li>
        </ol>
        <pre class="nocode">
回调参数(_of.com.mq.连接池.queues.队列名.keys.消息键.call) : {
    &quot;pool&quot;  : 指定消息队列池,
    &quot;queue&quot; : 队列名称,
    &quot;key&quot;   : 消息键,
    &quot;data&quot;  :x消息数据, _fire 函数实现
    &quot;this&quot;  : 当前并发信息 {
        &quot;cMd5&quot; : 回调唯一值
        &quot;cCid&quot; : 当前并发值
    }
    &quot;msgId&quot; : 消息ID
    &quot;count&quot; : 调用计数, 首次为 1
}
返回值(_of.com.mq.连接池.queues.队列名.keys.消息键.call) :
    返回 true=成功删除消息
    返回 false=失败稍后重试
    返回 数字=指定秒数后重试
    返回 其它=抛出错误稍后重试</pre>
        <ol start="7">
            <li>mysql 方式的消息队列</li>
        </ol>
        <pre class="nocode">
mysql 配置结构(_of.com.mq) : {
    消息队列池名 : {
        &quot;adapter&quot; : &quot;mysql&quot;,
        &quot;params&quot;  : 调度参数 {
            &quot;dbPool&quot; : _of.db 的连接池
            &quot;vHost&quot;  : 虚拟主机, 不同主机下的同名队列互不冲突, 默认=&quot;&quot;
        }
    }, ...
}

CREATE TABLE `_of_com_mq` (
    `mark` char(35) NOT NULL COMMENT &#039;消息唯一ID(虚拟主机+队列名称+消息类型+消息ID)&#039;,
    `vHost` char(50) NOT NULL COMMENT &#039;虚拟主机&#039;,
    `queue` char(50) NOT NULL COMMENT &#039;队列名称&#039;,
    `type` char(50) NOT NULL COMMENT &#039;消息类型&#039;,
    `msgId` char(100) NOT NULL COMMENT &#039;消息ID&#039;,
    `data` mediumtext NOT NULL COMMENT &#039;队列数据&#039;,
    `syncCount` int(11) NOT NULL COMMENT &#039;已同步次数&#039;,
    `updateTime` timestamp NOT NULL DEFAULT &#039;2000-01-01 00:00:00&#039; COMMENT &#039;消息最后更新时间&#039;,
    `createTime` timestamp NOT NULL DEFAULT &#039;2000-01-01 00:00:00&#039; COMMENT &#039;消息首次创建时间&#039;,
    `syncLevel` int(11) NOT NULL COMMENT &#039;同步等级, 数值越大优先级越低&#039;,
    `lockTime` timestamp NOT NULL DEFAULT &#039;2000-01-01 00:00:00&#039; COMMENT &#039;锁定时间, 每 syncLevel * 5 分钟重试&#039;,
    `lockMark` char(32) NOT NULL COMMENT &#039;锁定时生成的唯一ID&#039;,
    PRIMARY KEY (`type`,`mark`) USING BTREE,
    KEY `常规排序搜索` (`type`,`lockTime`,`queue`) USING BTREE
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT=&#039;消息队列表&#039;
/*!50100 PARTITION BY KEY (`type`) PARTITIONS 251 */;

<a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/mqMysqlUpdate.zip">下载 of &lt; 200228 mysql模式消息队列升级包: </a>两种升级方式选其一
    1. 停机升级: <font color="red">停止WEB服务 -&gt; 执行升级前SQL -&gt; 执行升级后SQL -&gt; 升级框架 -&gt; 开启WEB服务</font>
    2. 无缝升级: <font color="red">执行升级前SQL -&gt; 升级框架 -&gt; 重载队列 -&gt; 执行升级后SQL</font>
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_mq::set($keys, $data = null, $pool = &#039;default&#039;, $bind = null)
        <span class="fontSize">设置消息队列</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">keys<span>string array</span></div>
            消息定位<br>
事务操作: null=开启事务, true=提交事务, false=回滚事务<br>
生产消息: 字符串=指定消息类型, 数组=[消息类型, 消息ID(null=自动生成), 延迟秒数]
        </li>
        <li>
            <div class="arguement bottomBorder">data</div>
            消息数据<br>
事务操作: 代替 pool 参数, 指定消息队列池<br>
生产消息: null=删除 [消息类型, 消息ID] 指定的信息, 其它=消息数据(包括数组)
        </li>
        <li>
            <div class="arguement bottomBorder">pool<span>string</span></div>
            消息队列池<br>
事务操作: 代替 bind 参数, 指定数据库连接池<br>
生产消息: 指定消息队列池
        </li>
        <li>
            <div class="arguement bottomBorder">bind<span>string null</span></div>
            事务数据库<br>
事务操作:  被 pool 代替, null=默认绑定, &quot;&quot;=内部事务<br>
生产消息: &quot;&quot;=绑定到内部事务, 字符串=绑定数据池同步事务
        </li>
        <pre>
#_of.com.mq 配置结构
array(
    //消息队列池
    &#039;exchange&#039; =&gt; array(
        //适配器
        &#039;adapter&#039; =&gt; &#039;mysql&#039;,
        //调度参数
        &#039;params&#039;  =&gt; array(
            &#039;dbPool&#039; =&gt; &#039;default&#039;
        ),
        //绑定事务数据库
        &#039;bindDb&#039;  =&gt; &#039;default&#039;,
        //队列列表
        &#039;queues&#039;  =&gt; <font color="red">&#039;/demo/queue/queue.php&#039;</font>
    )
)

#/demo/queue/queue.php 配置结构
return array(
    //生产消息时会同时发给个队列
    &#039;queue1&#039; =&gt; array(
        //队列模式, null=生产及消费, false=仅生产, true=仅消费
        &#039;mode&#039; =&gt; null,
        //消费消息时回调结构
        &#039;keys&#039; =&gt; array(
            //不存在的键将被抛弃
            &#039;key&#039; =&gt; array(
                &#039;cNum&#039; =&gt; 3,
                &#039;call&#039; =&gt; &#039;demo_index::mqTest&#039;
            ),
            &#039;key1&#039; =&gt; array(
                &#039;cNum&#039; =&gt; 1,
                &#039;call&#039; =&gt; &#039;demo_index::mqTest&#039;
            )
        )
    ),
    &#039;queue2&#039; =&gt; array(
        //队列模式, null=生产及消费, false=仅生产, true=仅消费
        &#039;mode&#039; =&gt; null,
        //消费消息时回调结构
        &#039;keys&#039; =&gt; array(
            //不存在的键将被抛弃
            &#039;key&#039; =&gt; array(
                &#039;cNum&#039; =&gt; 4,
                &#039;call&#039; =&gt; &#039;demo_index::mqTest&#039;
            )
        )
    )
);

#demo_index::mqTest 代码
/**
 * 描述 : 演示消息队列
 */
public function mqTest($params = null) {
    //触发消息队列
    if ($params) {
        file_put_contents(
            ROOT_DIR . OF_DATA . &#039;/mqTest.txt&#039;, 
            time() . print_r($params, true),
            FILE_APPEND | LOCK_EX
        );
        return true;
    //生产消息队列
    } else {
        if (of::config(&#039;_of.com.mq.exchange&#039;)) {
            echo &#039;异步并发消息回调将在此文件中写入数据: &#039;,
                ROOT_DIR . OF_DATA . &#039;/mqTest.txt&#039;;
            L::sql(null);
            //queue1 与 queue2 将同时收到信息
            of_base_com_mq::set(array(&#039;key&#039;, &#039;消息ID&#039;), &#039;消息信息(可传数组)&#039;, &#039;exchange&#039;);
            //因 queue2 没有 key1 键, 所以仅 queue1 会收到信息
            of_base_com_mq::set(array(&#039;key1&#039;, &#039;消息ID&#039;), &#039;消息信息(可传数组)&#039;, &#039;exchange&#039;);
            L::sql(true);
        } else {
            echo &#039;<font color="red">先取消/demo/config.php下_of.com.mq的注释</font>&#039;;
        }
    }
}

#web 访问 demo_index::mqTest 将会在 OF_DATA/mqTest.txt 输出
<span>1518646689Array
(
    [pool] =&gt; exchange
    [queue] =&gt; queue1
    [key] =&gt; key
    [data] =&gt; 消息信息
    [this] =&gt; 当前并发信息 (
        [cMd5] =&gt; 回调唯一值
        [cCid] =&gt; 当前并发值
    )
    [msgId] =&gt; 消息ID
    [count] =&gt; 调用计数, 首次为 1
)
1518646689Array
(
    [pool] =&gt; exchange
    [queue] =&gt; queue2
    [key] =&gt; key
    [data] =&gt; 消息信息
    [this] =&gt; 当前并发信息 (
        [cMd5] =&gt; 回调唯一值
        [cCid] =&gt; 当前并发值
    )
    [msgId] =&gt; 消息ID
    [count] =&gt; 调用计数, 首次为 1
)</span>
</pre>
    </ul>
    <h2 class="bottomBorder arguement">
        二次开发
    </h2>
    <div class="block">
        <ol>
            <li>文件夹 /of/accy/com/mq 下存储着不同方式的对接文件</li>
            <li>目前有已封装 mysql </li>
            <li>可以通过配置文件 _of.com.mq 来使用不同方式, 支持多连接池</li>
            <li>如果开发更多的存储方式, 要继承 of_base_com_mq 类并实现以下方法</li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">
        abstract protected function _init($fire)
        <span class="fontSize">初始队列</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">fire<span>array</span></div>
            队列定位 <pre class="block">{
    &quot;pool&quot; : 消息的队列池
    &quot;bind&quot; : 绑定的数据库池
}</pre>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        abstract protected function _sets(&amp;$msgs)
        <span class="fontSize">设置消息, 成功返回true, 失败返回false</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">msgs<span>array</span></div>
            需要设置的消息集合 <pre class="block">[{
    &quot;keys&quot;  : 消息定位 [消息类型, 消息主键],
    &quot;data&quot;  : 消息数据, null=删除 keys 指定的信息, 其它=消息数据(包括数组)
    &quot;pool&quot;  : 指定消息队列池,
    &quot;bind&quot;  : &quot;&quot;=绑定到手动事务, 字符串=绑定数据池同步事务
    &quot;queue&quot; : 队列名称
}, ...]</pre>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        abstract protected function _fire(&amp;$calll, &amp;$data)
        <span class="fontSize">触发消息队列, 根据回调响应值执行对应动作</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">call<span>string array</span></div>
            符合回调结构
        </li>
        <li>
            <div class="arguement bottomBorder">data<span>array</span></div>
            需要设置的消息集合, call的回调参数 <pre class="block">{
    &quot;pool&quot;  : 指定消息队列池,
    &quot;queue&quot; : 队列名称,
    &quot;key&quot;   : 消息键,
    &quot;data&quot;  :x消息数据, _fire 函数实现
    &quot;this&quot;  : 当前并发信息 {
        &quot;cMd5&quot; : 回调唯一值
        &quot;cCid&quot; : 并发ID, 从1-n
    }
    &quot;msgId&quot; : 消息ID
    &quot;count&quot; : 调用计数, 首次为 1
}</pre>
        </li>
    </ul>
    <div class="block">
        <pre class="block">返回结构: [{
    &quot;result&quot; : 响应结果
        true=成功, 删除队列
        false=失败, 稍后重试, 每5次报错一次
        数字=指定秒数后重试
        其它=抛出错误, 稍后重试
    &quot;count&quot;  : 调用计数
    &quot;params&quot; : 调用参数
}, ...]</pre>
    </div>
    <h2 class="bottomBorder arguement">
        abstract protected function _begin()
        <span class="fontSize">开启事务, 成功返回 true, 失败返回 false</span>
    </h2>
    <h2 class="bottomBorder arguement">
        abstract protected function _commit($type)
        <span class="fontSize">提交事务, 成功返回 true, 失败返回 false</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">type<span>string</span></div>
            &quot;before&quot;=提交开始回调, &quot;after&quot;=提交结束回调
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        abstract protected function _rollBack($type)
        <span class="fontSize">事务回滚, 成功返回 true, 失败返回 false</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">type<span>string</span></div>
            &quot;before&quot;=回滚开始回调, &quot;after&quot;=回滚结束回调
        </li>
    </ul>
</div>