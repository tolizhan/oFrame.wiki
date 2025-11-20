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
            <li>访问 框架路径/?c=of_base_com_mq 进入控制台监控或热重启操作</li>
            <li>异常的消息会转储到磁盘并在自动恢复, 异常恢复前控制台可查看</li>
            <li>通过配置 _of.com.mq 来设置连接池</li>
            <li>通过配置 _of.com.mq.连接池.queues 来设置队列</li>
            <li>通过配置 _of.com.mq.连接池.adapter 来使用不同消息队列</li>
            <li>通过配置 _of.com.mq.连接池.moveMq 无缝切换消息队列</li>
            <pre class="nocode">
连接池配置结构(_of.com.mq)&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;消息队列池名&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;adapter&quot;&nbsp;:&nbsp;适配器,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;&nbsp;:&nbsp;调度参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;moveMq&quot;&nbsp;&nbsp;:o迁移队列时设置,&nbsp;原队列池P改名oP,&nbsp;配置新队列池P.moveMq&nbsp;=&nbsp;oP,&nbsp;直到oP全部消费后移除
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cNum&quot;&nbsp;:&nbsp;并发数量,&nbsp;数字=每台分布系统相同,&nbsp;数组=指定不同分布系统并发数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;数字键(分布系统自动排序从0开始小于等于键时生效)&nbsp;:&nbsp;生效的并发数,&nbsp;例如:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3(首先0-3四台分布系统生效)&nbsp;:&nbsp;1(这四台分布系统启动一个并发),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6(接着4-6三台分布系统生效)&nbsp;:&nbsp;0(这三台分布系统不启动),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7(最后仅7这台分布系统生效)&nbsp;:&nbsp;2(这台分布系统启动两并发,&nbsp;之后都不启动)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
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
            <li>消费回调统一的回调参数与返回值</li>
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots=1时&nbsp;:&nbsp;调用计数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots&gt;1时&nbsp;:&nbsp;[调用计数,&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgId&quot;&nbsp;:&nbsp;消息ID列表
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots=1时&nbsp;:&nbsp;消息ID
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots&gt;1时&nbsp;:&nbsp;[消息ID,&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;:x消息数据,&nbsp;_fire&nbsp;函数实现
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots=1时&nbsp;:&nbsp;消息数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lots&gt;1时&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息ID&nbsp;:&nbsp;消息数据,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgs&quot;&nbsp;&nbsp;:&nbsp;消息列表&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息ID&nbsp;:&nbsp;单条消息&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgId&quot;&nbsp;:&nbsp;消息ID
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;count&quot;&nbsp;:&nbsp;调用计数,&nbsp;首次为&nbsp;1
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;:&nbsp;消息数据,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;uTime&quot;&nbsp;:&nbsp;更新时间戳
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;}
}
<font color="red">返回值(_of.com.mq.连接池.queues.队列名.keys.消息键.call)</font>&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;true=成功删除消息
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;false=失败稍后重试
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;数字=五年内秒数为xx后秒重试,&nbsp;其它为指定时间戳重试
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;其它=抛出错误稍后重试
&nbsp;&nbsp;&nbsp;&nbsp;返回&nbsp;<a href="helpManual-tool#check">接口响应结构</a>=&quot;code&quot;&nbsp;&lt;&nbsp;400为true,&nbsp;反之为false
&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">注意 回调不能使用类似exit的方式结束回调, 会导致消费进程重启, 降低消费速度</font></pre>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">
        队列方式
    </h2>
    <div class="block">
        <ol>
            <li>redis 方式的消息队列</li>
            <pre class="nocode">
<font color="red">切换redis步骤
1. 搭建redis分布式节点(不建议集群)
2. 通过slotNum方法计算节点分槽(使消息可以分配均匀)
3. 修改mq配置中mqSlot为计算的分槽结果
4. 迁移消息队列需要配置 moveMq
</font>

redis&nbsp;配置结构(_of.com.mq)&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;消息队列池名&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">//配置Redis时建议配置 maxmemory, 内存满时只会拒绝服务不会导致服务崩溃</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;adapter&quot;&nbsp;:&nbsp;&quot;redis&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;&nbsp;:&nbsp;调度参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;vHost&quot;&nbsp;&nbsp;:&nbsp;虚拟主机,&nbsp;不同主机下的同名队列互不冲突,&nbsp;默认=&quot;&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;kvPool&quot;&nbsp;:&nbsp;_of.com.kv&nbsp;的redis连接池,&nbsp;建议使用混合型持久化
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mqSlot&quot;&nbsp;:&nbsp;生产与消费分槽,&nbsp;两项一维数组,&nbsp;如[生产分槽[0,&nbsp;1],&nbsp;消费分槽[0,&nbsp;1,&nbsp;2]]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">其作用是将消息均衡分布到各节点</font>,&nbsp;每项对应一个分槽
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;选择合适的数字或字符串让每个节点有一个分槽就是最优的方式
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;第0项数组代表生产分槽,&nbsp;总个数代表总分槽数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;自动分槽(推荐),&nbsp;设置为空数组&nbsp;且&nbsp;kvPool类型为分布式模式时生效,&nbsp;如:&nbsp;[]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;手动分槽,&nbsp;通过手册中&quot;计算分槽数字&quot;方法生成一维数组,&nbsp;如:&nbsp;[1,&nbsp;2]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;第1项数组代表消费分槽,&nbsp;要覆盖生产分槽所有项,&nbsp;仅手动分槽有效,&nbsp;自动分槽不用设置
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;当生产分槽调整时,&nbsp;要包含调整前所有项,&nbsp;待分槽自动调整完后,&nbsp;改为生产分槽
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">注意: 以下情况必须使用&quot;moveMq&quot;进行迁移, 否则会丢消息</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.&nbsp;kvPool节点数量或顺序变化时
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.&nbsp;手动分槽下,&nbsp;kvPool域名变动时
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.&nbsp;手动分槽与自动分槽方式切换时
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
}

/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;计算分槽数字
&nbsp;*&nbsp;参数&nbsp;:
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;host&nbsp;:&nbsp;测试地址,&nbsp;格式&nbsp;[host:port,&nbsp;...]
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pwd&nbsp;&nbsp;:&nbsp;测试密码
&nbsp;*&nbsp;打印&nbsp;:
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;输出num个数的分槽数字
&nbsp;*&nbsp;作者&nbsp;:&nbsp;Edgar.lee
&nbsp;*/
function&nbsp;slotNum($host,&nbsp;$pwd)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;of_base_com_kv::pool($pool&nbsp;=&nbsp;uniqid(),&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;adapter&#039;&nbsp;=&gt;&nbsp;&#039;redis&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;type&#039;&nbsp;=&gt;&nbsp;&#039;distributed&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;host&#039;&nbsp;=&gt;&nbsp;$host,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;auth&#039;&nbsp;=&gt;&nbsp;$pwd,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;db&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;0,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;));

&nbsp;&nbsp;&nbsp;&nbsp;$i&nbsp;=&nbsp;0;
&nbsp;&nbsp;&nbsp;&nbsp;$num&nbsp;=&nbsp;count(array_unique($host));
&nbsp;&nbsp;&nbsp;&nbsp;$redis&nbsp;=&nbsp;of_base_com_kv::link($pool);

&nbsp;&nbsp;&nbsp;&nbsp;do&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$h&nbsp;=&nbsp;$redis-&gt;_target($i);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isset($list[$h])&nbsp;||&nbsp;$list[$h]&nbsp;=&nbsp;$i;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;++$i;
&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;while&nbsp;(count($list)&nbsp;&lt;&nbsp;$num);

&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;join(&#039;,&nbsp;&#039;,&nbsp;$list);
}
slotNum(array(&#039;xxx:6379&#039;,&nbsp;...),&nbsp;&#039;****&#039;);

/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;获取redis消息队列运行信息
&nbsp;*&nbsp;参数&nbsp;:
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;params&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;match&quot;&nbsp;&nbsp;&nbsp;:o正则匹配队列标识,&nbsp;以@开头匹配&quot;队列池.队列名.消息键&quot;结构,&nbsp;默认false不过滤
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mqSlot&quot;&nbsp;&nbsp;:o过滤队列分槽列表,&nbsp;默认false=全部消息(消费分槽),&nbsp;true=升级中的(生产与消费分槽差集)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;total&quot;&nbsp;&nbsp;&nbsp;:o是否统计消息总数,&nbsp;默认false不统计,&nbsp;true=统计
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;overdue&quot;&nbsp;:o是否统计可消费数,&nbsp;默认false不统计,&nbsp;true=统计
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;failNo&quot;&nbsp;&nbsp;:o是否统计失败总数,&nbsp;默认false不统计,&nbsp;true=统计
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;failed&quot;&nbsp;&nbsp;:o读取最大失败消息,&nbsp;默认0不查询,&nbsp;&gt;0为最大长度
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;recent&quot;&nbsp;&nbsp;:o读取即将消费消息,&nbsp;默认0不查询,&nbsp;&gt;0为最大长度
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgList&quot;&nbsp;:o读取消息主键列表,&nbsp;默认[]不额外查询,&nbsp;额外查询结构&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;队列标识(队列池.队列名.消息键)&nbsp;:&nbsp;[消息主键,&nbsp;...],
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;....
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;返回&nbsp;:
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;队列标识,&nbsp;队列池.队列名.消息键&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mqName&quot;&nbsp;&nbsp;:&nbsp;消息名称,&nbsp;虚拟机.队列名.消息键
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mqSlot&quot;&nbsp;&nbsp;:&nbsp;队列槽列表&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;虚拟机.队列名.消息键.槽编码&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;total&quot;&nbsp;&nbsp;&nbsp;:&nbsp;消息总数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;overdue&quot;&nbsp;:&nbsp;可消费数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;failNo&quot;&nbsp;&nbsp;:&nbsp;失败总数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;total&quot;&nbsp;&nbsp;&nbsp;:&nbsp;消息总数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;overdue&quot;&nbsp;:&nbsp;可消费数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;failNo&quot;&nbsp;&nbsp;:&nbsp;失败总数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息ID&nbsp;:&nbsp;{},&nbsp;...
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;recent&quot;&nbsp;&nbsp;:&nbsp;消费列表&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息ID&nbsp;:&nbsp;{},&nbsp;...
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgList&quot;&nbsp;:&nbsp;消息属性汇总列表&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息ID&nbsp;:&nbsp;消息属性&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgId&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;消息ID,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;消息数据,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;syncCount&quot;&nbsp;&nbsp;:o失败次数,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;syncLevel&quot;&nbsp;&nbsp;:&nbsp;同步等级(更新消息时重置),
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;planTime&quot;&nbsp;&nbsp;&nbsp;:o计划时间戳(不存在时为删除),
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;updateTime&quot;&nbsp;:&nbsp;更新时间戳,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;lockTime&quot;&nbsp;&nbsp;&nbsp;:o锁定时间戳(在此范围内不执行),
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;lockMark&quot;&nbsp;&nbsp;&nbsp;:o锁定标记(防止执行超时被其它消费)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;作者&nbsp;:&nbsp;Edgar.lee
&nbsp;*/
of_accy_com_mq_redis::getMqInfo($params&nbsp;=&nbsp;array());</pre>
            <li>mysql 方式的消息队列</li>
            <pre class="nocode">
mysql&nbsp;配置结构(_of.com.mq)&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;消息队列池名&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;adapter&quot;&nbsp;:&nbsp;&quot;mysql&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;&nbsp;:&nbsp;调度参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;vHost&quot;&nbsp;&nbsp;:&nbsp;虚拟主机,&nbsp;不同主机下的同名队列互不冲突,&nbsp;默认=&quot;&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;dbPool&quot;&nbsp;:&nbsp;_of.db&nbsp;的连接池
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
}

CREATE&nbsp;TABLE&nbsp;&#096;_of_com_mq&#096;&nbsp;(
&nbsp;&nbsp;&nbsp;&nbsp;&#096;mark&#096;&nbsp;char(35)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;消息唯一ID(虚拟主机+队列名称+消息类型+消息ID)&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#096;vHost&#096;&nbsp;char(50)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;虚拟主机&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#096;queue&#096;&nbsp;char(50)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;队列名称&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#096;type&#096;&nbsp;char(50)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;消息类型&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#096;msgId&#096;&nbsp;char(100)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;消息ID&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#096;data&#096;&nbsp;mediumtext&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;队列数据&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#096;syncCount&#096;&nbsp;int(11)&nbsp;UNSIGNED&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;已同步次数&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#096;createTime&#096;&nbsp;timestamp&nbsp;NOT&nbsp;NULL&nbsp;DEFAULT&nbsp;&#039;2000-01-01&nbsp;00:00:00&#039;&nbsp;COMMENT&nbsp;&#039;生成时间&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#096;updateTime&#096;&nbsp;timestamp&nbsp;NOT&nbsp;NULL&nbsp;DEFAULT&nbsp;&#039;2000-01-01&nbsp;00:00:00&#039;&nbsp;COMMENT&nbsp;&#039;消费时间,&nbsp;2001为删除&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#096;syncLevel&#096;&nbsp;int(11)&nbsp;UNSIGNED&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;同步等级,&nbsp;数值越大优先级越低&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#096;lockTime&#096;&nbsp;timestamp&nbsp;NOT&nbsp;NULL&nbsp;DEFAULT&nbsp;&#039;2000-01-01&nbsp;00:00:00&#039;&nbsp;COMMENT&nbsp;&#039;锁定时间,&nbsp;每&nbsp;syncLevel&nbsp;*&nbsp;5&nbsp;分钟重试&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#096;lockMark&#096;&nbsp;char(32)&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;锁定时生成的唯一ID&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY&nbsp;KEY&nbsp;(&#096;type&#096;,&#096;mark&#096;)&nbsp;USING&nbsp;BTREE,
&nbsp;&nbsp;&nbsp;&nbsp;KEY&nbsp;&#096;idx_consumer&#096;&nbsp;(&#096;lockTime&#096;,&#096;type&#096;,&#096;queue&#096;)&nbsp;USING&nbsp;BTREE
)&nbsp;ENGINE=InnoDB&nbsp;DEFAULT&nbsp;CHARSET=utf8mb4&nbsp;COMMENT=&#039;消息队列表&#039;
PARTITION&nbsp;BY&nbsp;KEY&nbsp;(&#096;type&#096;)&nbsp;PARTITIONS&nbsp;251;

<a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/mqMysqlUpdate.zip">下载 of &lt; 200228 mysql模式消息队列升级包: </a>两种升级方式选其一
&nbsp;&nbsp;&nbsp;&nbsp;1.&nbsp;停机升级:&nbsp;<font color="red">停止WEB服务 -&gt; 执行升级前SQL -&gt; 执行升级后SQL -&gt; 升级框架 -&gt; 开启WEB服务</font>
&nbsp;&nbsp;&nbsp;&nbsp;2.&nbsp;无缝升级:&nbsp;<font color="red">执行升级前SQL -&gt; 升级框架 -&gt; 重载队列 -&gt; 执行升级后SQL</font>
</pre>
        </ol>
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
            <li>目前有已封装 <font color="red">mysql redis</font></li>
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
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgs&quot;&nbsp;&nbsp;:&nbsp;消息列表&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息ID&nbsp;:&nbsp;单条消息&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgId&quot;&nbsp;:&nbsp;消息ID
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;count&quot;&nbsp;:&nbsp;调用计数,&nbsp;首次为&nbsp;1
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;:&nbsp;消息数据,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;uTime&quot;&nbsp;:&nbsp;更新时间戳
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;...
}

<font color="red">在_fire实现的方法中调用of_base_com_mq::callback来执行消息队列</font>
$result&nbsp;=&nbsp;of_base_com_mq::callback(_fire的$call参数,&nbsp;_fire的$data参数&nbsp;+&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgs&quot;&nbsp;&nbsp;:&nbsp;消息列表&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;消息ID&nbsp;:&nbsp;单条消息&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgId&quot;&nbsp;:&nbsp;消息ID
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;count&quot;&nbsp;:&nbsp;调用计数,&nbsp;首次为&nbsp;1
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;:&nbsp;消息数据,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;uTime&quot;&nbsp;:&nbsp;更新时间戳
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;...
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
&nbsp;&nbsp;&nbsp;&nbsp;&quot;msgs&quot;&nbsp;&nbsp;:&nbsp;消息数据列表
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