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
连接池配置结构(_of.com.mq)&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;消息队列池名&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;adapter&quot;&nbsp;:&nbsp;适配器,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;&nbsp;:&nbsp;调度参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;bindDb&quot;&nbsp;&nbsp;:&nbsp;事务数据库连接池名,&nbsp;跟其提交或回滚,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;queues&quot;&nbsp;&nbsp;:&nbsp;生产消息时会同时发给队列,&nbsp;队列的磁盘配置文件路径
&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
}

连接池配置结构(_of.com.mq.连接池.queues)&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;队列名&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mode&quot;&nbsp;&nbsp;&nbsp;:&nbsp;队列模式,&nbsp;null=生产及消费,false=仅生产,true=仅消费,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;check&quot;&nbsp;&nbsp;:&nbsp;自动重载消息队列触发函数,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;true=(默认)校验&quot;消费回调&quot;加载的文件变动,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;false=仅校验队列配置文件变动,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;字符串=以&quot;@&quot;开头的正则忽略路径(软链接使用真实路径),&nbsp;如:&nbsp;&quot;@/ctrl/@i&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;memory&quot;&nbsp;:&nbsp;单个并发分配内存积累过高后自动重置,&nbsp;单位M,&nbsp;默认50,&nbsp;0=不限制
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;keys&quot;&nbsp;&nbsp;&nbsp;:&nbsp;消费消息时回调结构&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息键&nbsp;:&nbsp;不存在的键将被抛弃&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;lots&quot;&nbsp;:&nbsp;批量消费,&nbsp;1=单条消费,&nbsp;&gt;1=一次消费最多数量(消息变成一维数组)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cNum&quot;&nbsp;:&nbsp;并发数量,&nbsp;<font color="red">每个分布系统会分别开启设置的并发数</font>,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;call&quot;&nbsp;:&nbsp;回调结构,&nbsp;<font color="red">返回值决定消息的处理方式</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;true=成功删除消息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;false=失败稍后重试
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;数字=五年内秒数为xx后秒重试,&nbsp;其它为指定时间戳重试
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;其它=抛出错误稍后重试
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;接口响应结构=&quot;code&quot;&nbsp;&lt;&nbsp;400为true,&nbsp;反之为false
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
}&nbsp;或当多个队列池指定到同个文件时,&nbsp;可按如下方式配置&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">队列池</font>&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;队列名&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mode&quot;&nbsp;&nbsp;&nbsp;:&nbsp;队列模式,&nbsp;null=生产及消费,false=仅生产,true=仅消费,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;check&quot;&nbsp;&nbsp;:&nbsp;自动重载消息队列触发函数,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;true=(默认)校验&quot;消费回调&quot;加载的文件变动,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;false=仅校验队列配置文件变动,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;字符串=以&quot;@&quot;开头的正则忽略路径(软链接使用真实路径),&nbsp;如:&nbsp;&quot;@/ctrl/@i&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;memory&quot;&nbsp;:&nbsp;单个并发分配内存积累过高后自动重置,&nbsp;单位M,&nbsp;默认50,&nbsp;0=不限制
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;keys&quot;&nbsp;&nbsp;&nbsp;:&nbsp;消费消息时回调结构&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息键&nbsp;:&nbsp;不存在的键将被抛弃&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;lots&quot;&nbsp;:&nbsp;批量消费,&nbsp;1=单条消费,&nbsp;&gt;1=一次消费最多数量(消息变成一维数组)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cNum&quot;&nbsp;:&nbsp;并发数量,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;call&quot;&nbsp;:&nbsp;回调结构
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;true=成功删除消息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;false=失败稍后重试
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;数字=五年内秒数为xx后秒重试,&nbsp;其它为指定时间戳重试
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;其它=抛出错误稍后重试
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;接口响应结构=&quot;code&quot;&nbsp;&lt;&nbsp;400为true,&nbsp;反之为false
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        <ol start="6">
            <li>消费回调统一的回调参数与返回值</li>
        </ol>
        <pre class="nocode">
回调参数(_of.com.mq.连接池.queues.队列名.keys.消息键.call)&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;&nbsp;:&nbsp;指定消息队列池,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;queue&quot;&nbsp;:&nbsp;队列名称,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;key&quot;&nbsp;&nbsp;&nbsp;:&nbsp;消息键,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;lots&quot;&nbsp;&nbsp;:&nbsp;批量消费数量,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;this&quot;&nbsp;&nbsp;:&nbsp;当前并发信息&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cMd5&quot;&nbsp;:&nbsp;回调唯一值
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cCid&quot;&nbsp;:&nbsp;当前并发值
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&quot;count&quot;&nbsp;:&nbsp;调用计数,&nbsp;首次为&nbsp;1
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgId&quot;&nbsp;:&nbsp;消息ID列表
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots=1时&nbsp;:&nbsp;消息ID
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots&gt;1时&nbsp;:&nbsp;[消息ID,&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;:x消息数据,&nbsp;_fire&nbsp;函数实现
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots=1时&nbsp;:&nbsp;消息数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots&gt;1时&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息ID&nbsp;:&nbsp;消息数据,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
}
<font color="red">返回值(_of.com.mq.连接池.queues.队列名.keys.消息键.call)</font>&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;true=成功删除消息
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;false=失败稍后重试
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;数字=五年内秒数为xx后秒重试,&nbsp;其它为指定时间戳重试
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;其它=抛出错误稍后重试
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;<a href="helpManual-tool#check">接口响应结构</a>=&quot;code&quot;&nbsp;&lt;&nbsp;400为true,&nbsp;反之为false</pre>
        <ol start="7">
            <li>mysql 方式的消息队列</li>
        </ol>
        <pre class="nocode">
mysql&nbsp;配置结构(_of.com.mq)&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;消息队列池名&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;adapter&quot;&nbsp;:&nbsp;&quot;mysql&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;&nbsp;:&nbsp;调度参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;dbPool&quot;&nbsp;:&nbsp;_of.db&nbsp;的连接池
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;vHost&quot;&nbsp;&nbsp;:&nbsp;虚拟主机,&nbsp;不同主机下的同名队列互不冲突,&nbsp;默认=&quot;&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
}

CREATE&nbsp;TABLE&nbsp;`_of_com_mq`&nbsp;(
&nbsp;&nbsp;&nbsp;&nbsp;`mark`&nbsp;char(35)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;消息唯一ID(虚拟主机+队列名称+消息类型+消息ID)&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;`vHost`&nbsp;char(50)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;虚拟主机&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;`queue`&nbsp;char(50)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;队列名称&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;`type`&nbsp;char(50)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;消息类型&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;`msgId`&nbsp;char(100)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;消息ID&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;`data`&nbsp;mediumtext&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;队列数据&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;`syncCount`&nbsp;int(11)&nbsp;UNSIGNED&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;已同步次数&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;`createTime`&nbsp;timestamp&nbsp;NOT&nbsp;NULL&nbsp;DEFAULT&nbsp;&#039;2000-01-01&nbsp;00:00:00&#039;&nbsp;COMMENT&nbsp;&#039;生成时间&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;`updateTime`&nbsp;timestamp&nbsp;NOT&nbsp;NULL&nbsp;DEFAULT&nbsp;&#039;2000-01-01&nbsp;00:00:00&#039;&nbsp;COMMENT&nbsp;&#039;消费时间,&nbsp;2001为删除&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;`syncLevel`&nbsp;int(11)&nbsp;UNSIGNED&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;同步等级,&nbsp;数值越大优先级越低&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;`lockTime`&nbsp;timestamp&nbsp;NOT&nbsp;NULL&nbsp;DEFAULT&nbsp;&#039;2000-01-01&nbsp;00:00:00&#039;&nbsp;COMMENT&nbsp;&#039;锁定时间,&nbsp;每&nbsp;syncLevel&nbsp;*&nbsp;5&nbsp;分钟重试&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;`lockMark`&nbsp;char(32)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;锁定时生成的唯一ID&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY&nbsp;KEY&nbsp;(`type`,`mark`)&nbsp;USING&nbsp;BTREE,
&nbsp;&nbsp;&nbsp;&nbsp;KEY&nbsp;`idx_consumer`&nbsp;(`lockTime`,`type`,`queue`)&nbsp;USING&nbsp;BTREE
)&nbsp;ENGINE=InnoDB&nbsp;DEFAULT&nbsp;CHARSET=utf8&nbsp;COMMENT=&#039;消息队列表&#039;
/*!50100&nbsp;PARTITION&nbsp;BY&nbsp;KEY&nbsp;(`type`)&nbsp;PARTITIONS&nbsp;251&nbsp;*/;

<a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/mqMysqlUpdate.zip">下载 of &lt; 200228 mysql模式消息队列升级包: </a>两种升级方式选其一
&nbsp;&nbsp;&nbsp;&nbsp;1.&nbsp;停机升级:&nbsp;<font color="red">停止WEB服务 -&gt; 执行升级前SQL -&gt; 执行升级后SQL -&gt; 升级框架 -&gt; 开启WEB服务</font>
&nbsp;&nbsp;&nbsp;&nbsp;2.&nbsp;无缝升级:&nbsp;<font color="red">执行升级前SQL -&gt; 升级框架 -&gt; 重载队列 -&gt; 执行升级后SQL</font>
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_mq::set($keys, $data = null, $pool = &#039;default&#039;, $bind = null)
        <span class="fontSize">设置消息队列</span>
    </h2>
    <ul class="block">
        <li>
            <pre class="block">
事务操作&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;keys&nbsp;:&nbsp;null=开启事务,&nbsp;true=提交事务,&nbsp;false=回滚事务
&nbsp;&nbsp;&nbsp;&nbsp;data&nbsp;:&nbsp;指定消息队列池
&nbsp;&nbsp;&nbsp;&nbsp;pool&nbsp;:&nbsp;指定数据库连接池
生产消息,&nbsp;单条模式&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;keys&nbsp;:&nbsp;字符串=指定消息类型,&nbsp;数组=[消息类型,&nbsp;消息ID,&nbsp;延迟秒数]
&nbsp;&nbsp;&nbsp;&nbsp;data&nbsp;:&nbsp;null=删除&nbsp;[消息类型,&nbsp;消息ID]&nbsp;指定的信息,&nbsp;其它=消息数据
&nbsp;&nbsp;&nbsp;&nbsp;pool&nbsp;:&nbsp;指定消息队列池
&nbsp;&nbsp;&nbsp;&nbsp;bind&nbsp;:&nbsp;&quot;&quot;=绑定到内部事务,&nbsp;字符串=绑定数据池同步事务
生产消息,&nbsp;批量模式&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;keys&nbsp;:&nbsp;批量消息,&nbsp;[{&quot;keys&quot;&nbsp;:&nbsp;单条模式keys结构,&nbsp;&quot;data&quot;&nbsp;:&nbsp;单条模式data结构},&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;data&nbsp;:&nbsp;指定消息队列池
&nbsp;&nbsp;&nbsp;&nbsp;pool&nbsp;:&nbsp;指定数据库连接池</pre>
        </li>
        <pre>
#_of.com.mq&nbsp;配置结构
array(
&nbsp;&nbsp;&nbsp;&nbsp;//消息队列池
&nbsp;&nbsp;&nbsp;&nbsp;&#039;exchange&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//适配器
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;adapter&#039;&nbsp;=&gt;&nbsp;&#039;mysql&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//调度参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;dbPool&#039;&nbsp;=&gt;&nbsp;&#039;default&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//绑定事务数据库
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;bindDb&#039;&nbsp;&nbsp;=&gt;&nbsp;&#039;default&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//队列列表
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;queues&#039;&nbsp;&nbsp;=&gt;&nbsp;<font color="red">&#039;/demo/queue/queue.php&#039;</font>
&nbsp;&nbsp;&nbsp;&nbsp;)
)

#/demo/queue/queue.php&nbsp;配置结构
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;//生产消息时会同时发给多队列
&nbsp;&nbsp;&nbsp;&nbsp;&#039;queue1&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//队列模式,&nbsp;null=生产及消费,&nbsp;false=仅生产,&nbsp;true=仅消费
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;mode&#039;&nbsp;=&gt;&nbsp;null,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//消费消息时回调结构
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;keys&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//不存在的键将被抛弃
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;key&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;cNum&#039;&nbsp;=&gt;&nbsp;3,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;call&#039;&nbsp;=&gt;&nbsp;&#039;demo_index::mqTest&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;key1&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;cNum&#039;&nbsp;=&gt;&nbsp;1,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;call&#039;&nbsp;=&gt;&nbsp;&#039;demo_index::mqTest&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;queue2&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//队列模式,&nbsp;null=生产及消费,&nbsp;false=仅生产,&nbsp;true=仅消费
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;mode&#039;&nbsp;=&gt;&nbsp;null,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//消费消息时回调结构
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;keys&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//不存在的键将被抛弃
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;key&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;cNum&#039;&nbsp;=&gt;&nbsp;4,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;call&#039;&nbsp;=&gt;&nbsp;&#039;demo_index::mqTest&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;)
);

#demo_index::mqTest&nbsp;代码
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;演示消息队列
&nbsp;*/
public&nbsp;function&nbsp;mqTest($params&nbsp;=&nbsp;null)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//触发消息队列
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;($params)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;file_put_contents(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ROOT_DIR&nbsp;.&nbsp;OF_DATA&nbsp;.&nbsp;&#039;/mqTest.txt&#039;,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;time()&nbsp;.&nbsp;print_r($params,&nbsp;true),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FILE_APPEND&nbsp;|&nbsp;LOCK_EX
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;true;
&nbsp;&nbsp;&nbsp;&nbsp;//生产消息队列
&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(of::config(&#039;_of.com.mq.exchange&#039;))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;异步并发消息回调将在此文件中写入数据:&nbsp;&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ROOT_DIR&nbsp;.&nbsp;OF_DATA&nbsp;.&nbsp;&#039;/mqTest.txt&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;L::sql(null);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//批量创建消息队列,&nbsp;queue1&nbsp;与&nbsp;queue2&nbsp;将同时收到信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;of_base_com_mq::set(array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array(&#039;keys&#039;&nbsp;=&gt;&nbsp;&#039;key&#039;,&nbsp;&#039;data&#039;&nbsp;=&gt;&nbsp;array(1,&nbsp;2,&nbsp;3)),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array(&#039;keys&#039;&nbsp;=&gt;&nbsp;array(&#039;key&#039;),&nbsp;&#039;data&#039;&nbsp;=&gt;&nbsp;array(4,&nbsp;5,&nbsp;6)),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array(&#039;keys&#039;&nbsp;=&gt;&nbsp;array(&#039;key1&#039;,&nbsp;&#039;延迟ID&#039;,&nbsp;600),&nbsp;&#039;data&#039;&nbsp;=&gt;&nbsp;&#039;消息信息(可传数组)&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),&nbsp;&#039;exchange&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//因&nbsp;queue2&nbsp;没有&nbsp;key1&nbsp;键,&nbsp;所以仅&nbsp;queue1&nbsp;会收到信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;of_base_com_mq::set(array(&#039;key1&#039;,&nbsp;&#039;消息ID&#039;),&nbsp;&#039;消息信息(可传数组)&#039;,&nbsp;&#039;exchange&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;L::sql(true);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;<font color="red">先取消/demo/config.php下_of.com.mq的注释</font>&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}

#web&nbsp;访问&nbsp;demo_index::mqTest&nbsp;将会在&nbsp;OF_DATA/mqTest.txt&nbsp;输出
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
            <li>开发更多的存储方式, 要继承 of_base_com_mq 类并实现以下方法</li>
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
&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;:&nbsp;消息的队列池
&nbsp;&nbsp;&nbsp;&nbsp;&quot;bind&quot;&nbsp;:&nbsp;绑定的数据库池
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
&nbsp;&nbsp;&nbsp;&nbsp;&quot;keys&quot;&nbsp;&nbsp;:&nbsp;消息定位&nbsp;[消息类型,&nbsp;消息主键],
&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;:&nbsp;消息数据,&nbsp;null=删除&nbsp;keys&nbsp;指定的信息,&nbsp;其它=消息数据(包括数组)
&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;&nbsp;:&nbsp;指定消息队列池,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;bind&quot;&nbsp;&nbsp;:&nbsp;&quot;&quot;=绑定到手动事务,&nbsp;字符串=绑定数据池同步事务
&nbsp;&nbsp;&nbsp;&nbsp;&quot;queue&quot;&nbsp;:&nbsp;队列名称
},&nbsp;...]</pre>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        abstract protected function _fire(&amp;$calll, $data)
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
&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;&nbsp;:&nbsp;指定消息队列池,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;queue&quot;&nbsp;:&nbsp;队列名称,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;key&quot;&nbsp;&nbsp;&nbsp;:&nbsp;消息键,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;lots&quot;&nbsp;&nbsp;:&nbsp;批量消费数量,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;this&quot;&nbsp;&nbsp;:&nbsp;当前并发信息&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cMd5&quot;&nbsp;:&nbsp;回调唯一值
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cCid&quot;&nbsp;:&nbsp;并发ID,&nbsp;从1-n
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&quot;count&quot;&nbsp;:x调用计数,&nbsp;首次为&nbsp;1
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgId&quot;&nbsp;:x消息ID列表
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots=1时&nbsp;:&nbsp;消息ID
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots&gt;1时&nbsp;:&nbsp;[消息ID,&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;:x消息数据,&nbsp;_fire&nbsp;函数实现
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots=1时&nbsp;:&nbsp;消息数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots&gt;1时&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息ID&nbsp;:&nbsp;消息数据,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
}

<font color="red">在_fire实现的方法中调用of_base_com_mq::callback来执行消息队列</font>
$result&nbsp;=&nbsp;of_base_com_mq::callback(_fire的$call参数,&nbsp;_fire的$data参数&nbsp;+&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&quot;count&quot;&nbsp;:&nbsp;调用计数,&nbsp;首次为&nbsp;1,&nbsp;取批量消息中最大值
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgId&quot;&nbsp;:&nbsp;消息ID列表,&nbsp;_fire&nbsp;函数实现&nbsp;[消息ID,&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;:&nbsp;消息数据,&nbsp;_fire&nbsp;函数实现&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息ID&nbsp;:&nbsp;消息数据,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;}
));
<font color="red">同时 $result 的三个返回值, 要去实现</font>
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;true=成功删除消息
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;false=失败稍后重试
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;数字=五年内秒数为xx后秒重试,&nbsp;其它为指定时间戳重试
</pre>
        </li>
    </ul>
    <div class="block">
        返回结构: true=已匹配到消息, false=未匹配到消息
    </div>
    <h2 class="bottomBorder arguement">
        abstract protected function _quit(&amp;$data)
        <span class="fontSize">触发消息队列意外退出时回调</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">data<span>array</span></div>
            回调参数结构 <pre class="block">{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;pool&quot;&nbsp;&nbsp;:&nbsp;指定消息队列池,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;queue&quot;&nbsp;:&nbsp;队列名称,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;key&quot;&nbsp;&nbsp;&nbsp;:&nbsp;消息键,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;this&quot;&nbsp;&nbsp;:&nbsp;当前并发信息&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cMd5&quot;&nbsp;:&nbsp;回调唯一值
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cCid&quot;&nbsp;:&nbsp;当前并发值
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgId&quot;&nbsp;:&nbsp;消息ID
&nbsp;&nbsp;&nbsp;&nbsp;&quot;count&quot;&nbsp;:&nbsp;调用计数,&nbsp;首次为&nbsp;1
&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;:&nbsp;消息数据
}</pre>
        </li>
    </ul>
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