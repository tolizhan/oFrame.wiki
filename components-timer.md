<div class="title">
    <h1>计划任务</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        使用说明
    </h2>
    <div class="block">
        <ol>
            <li>对于计划任务, 大部分时候我们依赖系统 <a href="gettingStarted-deploy#access">通过CLI方式实现</a>, 如: linux crontab</li>
            <li>而一些情况下, 当需要动态生成异步并发操作时, 我们可以使用 &quot;动态计划任务&quot;</li>
            <li>另一些情况下, 需要并发或失败重试操作时, 我们可以使用 &quot;静态计划任务&quot;</li>
            <li>修复框架配置_of.com.timer.mode切换启动异步任务方式</li>
        </ol>
    </div>
    <h2 id="normal" class="bottomBorder arguement">
        动态计划任务
        <span class="fontSize">在代码执行时动态调用</span>
    </h2>
    <div class="block">
        <h4 class="arguement">of_base_com_timer::task($params, &amp;$taskObj = null)<span></span></h4>
        <div class="box">
            <div class="arguement bottomBorder">params<span>array</span></div>
            <pre class="block">任务参数&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;#动态任务,&nbsp;未指定taskObj参数
&nbsp;&nbsp;&nbsp;&nbsp;&quot;time&quot;&nbsp;:&nbsp;执行时间,&nbsp;五年内秒数=xx后秒执行,&nbsp;其它=指定时间
&nbsp;&nbsp;&nbsp;&nbsp;&quot;call&quot;&nbsp;:&nbsp;框架标准的回调&nbsp;<font color="red">接收 &quot;自身&quot; 数组做系统参数,可以修改其变量,如try,达到定时执行效果 </font>
&nbsp;&nbsp;&nbsp;&nbsp;&quot;cNum&quot;&nbsp;:&nbsp;并发数量,&nbsp;0=不设置,&nbsp;n=最大值,&nbsp;[]=指定并发ID(最小值1)
&nbsp;&nbsp;&nbsp;&nbsp;&quot;try&quot;&nbsp;&nbsp;:&nbsp;尝试相隔秒数,&nbsp;&quot;call&quot;返回false时会隔首个数字秒后重试,&nbsp;默认[],&nbsp;如:[60,&nbsp;100,&nbsp;...],
&nbsp;&nbsp;&nbsp;&nbsp;&quot;logs&quot;&nbsp;:&nbsp;调试日志,&nbsp;默认关闭,&nbsp;参考<a href="#log">#开启调试日志.data参数设置</a>,&nbsp;数字=&quot;#开启调试日志.data.mode&quot;参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">注意: 未指定&quot;cNum&quot;时须指定&quot;#开启调试日志.data.mark&quot;才能生效</font>

&nbsp;&nbsp;&nbsp;&nbsp;#单子任务,&nbsp;taskObj返回任务对象
&nbsp;&nbsp;&nbsp;&nbsp;&quot;call&quot;&nbsp;:&nbsp;框架标准的回调
&nbsp;&nbsp;&nbsp;&nbsp;&quot;logs&quot;&nbsp;:&nbsp;调试日志,&nbsp;默认关闭,&nbsp;设置时须指定mark&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mark&quot;&nbsp;:&nbsp;调试标识,&nbsp;确保同一时间为唯一值,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;#多子任务,&nbsp;taskObj返回&nbsp;{任务标识&nbsp;:&nbsp;任务对象,&nbsp;...}
&nbsp;&nbsp;&nbsp;&nbsp;&quot;list&quot;&nbsp;:&nbsp;任务列表&nbsp;{任务标识&nbsp;:&nbsp;框架回调结构,&nbsp;...}
&nbsp;&nbsp;&nbsp;&nbsp;&quot;cNum&quot;&nbsp;:&nbsp;最大并行任务数量
&nbsp;&nbsp;&nbsp;&nbsp;&quot;logs&quot;&nbsp;:&nbsp;调试日志,&nbsp;默认关闭,&nbsp;设置时须指定mark&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mark&quot;&nbsp;:&nbsp;调试标识,&nbsp;确保同一时间为唯一值,&nbsp;单个子任务的调试标识为&nbsp;&quot;调试标识.任务标识&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">&amp;taskObj</div>
            <pre class="block">任务对象,&nbsp;指定时为任务模式,&nbsp;<a href="helpManual-swoole">swoole环境下性能更高</a></pre>
        </div>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;<font color="red">本函数内部会自动运行定时器, 如果定时器进程经常被系统杀死,</font>
&nbsp;*&nbsp;<font color="red">可以在常用页面使用of_base_com_timer::timer()手动运行</font>
&nbsp;*&nbsp;_of.com.timer&nbsp;为计划任务的配置
&nbsp;*&nbsp;<font color="red">如果 _of.com.timer.task.adapter 为 mysql, 需要下面的语句创建表, 也可以在 time 上做分区</font>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CREATE&nbsp;TABLE&nbsp;&#096;_of_com_timer&#096;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#096;hash&#096;&nbsp;char(50)&nbsp;NOT&nbsp;NULL&nbsp;DEFAULT&nbsp;&#039;&#039;&nbsp;COMMENT&nbsp;&#039;唯一标识符(十六进制时间戳+回调序列化的md5)&#039;,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#096;time&#096;&nbsp;int(11)&nbsp;NOT&nbsp;NULL&nbsp;DEFAULT&nbsp;&#039;0&#039;&nbsp;COMMENT&nbsp;&#039;执行时间戳&#039;,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#096;task&#096;&nbsp;mediumtext&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;存储调用数据{&quot;call&quot;:回调结构,&quot;try&quot;:尝试次数}&#039;,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY&nbsp;KEY&nbsp;(&#096;hash&#096;),
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY&nbsp;&#096;idx_time&#096;&nbsp;(&#096;time&#096;)&nbsp;USING&nbsp;BTREE
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)&nbsp;ENGINE=InnoDB&nbsp;DEFAULT&nbsp;CHARSET=utf8mb4&nbsp;COMMENT=&#039;框架计划任务存储列表&#039;;
&nbsp;*/
of_base_com_timer::task(array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;time&#039;&nbsp;=&gt;&nbsp;600,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//十分钟后触发回调
&nbsp;&nbsp;&nbsp;&nbsp;&#039;call&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;&#039;demo_index::index&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//回调方法,<font color="red">返回 false 认为失败</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array(&#039;自定义参数1&#039;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//自定义参数,
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;cNum&#039;&nbsp;=&gt;&nbsp;3,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//有且仅有3个并发一起执行
&nbsp;&nbsp;&nbsp;&nbsp;&#039;try&#039;&nbsp;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;100,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//失败后100s重试
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;90&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//再失败90s重试
&nbsp;&nbsp;&nbsp;&nbsp;)
));
</pre>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;获取回调任务返回信息
&nbsp;*/
of_base_com_timer::task(array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;call&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;&#039;demo_index::index&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//回调方法,<font color="red">会回传返回值</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array(&#039;自定义参数1&#039;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//自定义参数,
&nbsp;&nbsp;&nbsp;&nbsp;),
),&nbsp;$taskObj);

/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;获取任务结果
&nbsp;*&nbsp;参数&nbsp;:
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;wait&nbsp;:&nbsp;最大尝试时间(秒),&nbsp;默认86400(24小时),&nbsp;0=尝试一次
&nbsp;*&nbsp;返回&nbsp;:
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;false=任务运行中,&nbsp;true=任务中途退出(exit&nbsp;throw&nbsp;kill),&nbsp;array=任务正常返回&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;result&quot;&nbsp;:&nbsp;任务返回的结果
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*/
var_dump($taskObj-&gt;result());
</pre>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;获取回调任务返回信息
&nbsp;*/
of_base_com_timer::task(array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;list&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;a&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;&#039;demo_index::index&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array(&#039;自定义参数1&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;b&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;&#039;demo_index::index&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array(&#039;自定义参数1&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;cNum&#039;&nbsp;=&gt;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最大同时执行list中的一个任务
),&nbsp;$list);

print_r($list);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//{&quot;a&quot;&nbsp;:&nbsp;obj,&nbsp;&quot;b&quot;&nbsp;:&nbsp;obj}
echo&nbsp;time(),&nbsp;&quot;\n&quot;;
foreach&nbsp;($list&nbsp;as&nbsp;$k&nbsp;=&gt;&nbsp;&amp;$v)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;var_dump($v-&gt;result());
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;time(),&nbsp;&quot;\n&quot;;
}
</pre>
    </div>
    <h2 id="static" class="bottomBorder arguement">
        静态计划任务
        <span class="fontSize">写在配置文件 &quot;_of.com.timer.cron.path&quot; 中指定的路径中</span>
    </h2>
    <div class="block">
        <pre>
&lt;?php
/**<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/components/timer_cronLogs.png" style="height: 300px; float: right;">
&nbsp;*&nbsp;<font color="red">OF_URL/index.php?c=of_base_com_timer 激活计划任务</font>
&nbsp;*&nbsp;<font color="red">call 与 try 参考 of_base_com_timer::task 动态计划任务</font>
&nbsp;*&nbsp;<font color="red">time 参数 符合 linux crontab 语法定义, &quot;* * * * *&quot; 分 时 日 月 星期(0-6 0为星期日)</font>
&nbsp;*&nbsp;&quot;*&nbsp;*&nbsp;*&nbsp;*&nbsp;*&quot;&nbsp;每1分钟执行一次
&nbsp;*&nbsp;&quot;3,15&nbsp;*&nbsp;*&nbsp;*&nbsp;*&quot;&nbsp;每小时的第3和第15分钟执行
&nbsp;*&nbsp;&quot;3,15&nbsp;8-11&nbsp;*&nbsp;*&nbsp;*&quot;&nbsp;上午8点到11点的第3和第15分钟执行
&nbsp;*&nbsp;&quot;3,15&nbsp;8-11&nbsp;<font color="#800">*/2</font>&nbsp;*&nbsp;*&quot;&nbsp;每隔两天的上午8点到11点的第3和第15分钟执行
&nbsp;*&nbsp;&quot;3,15&nbsp;8-11&nbsp;*&nbsp;*&nbsp;1&quot;&nbsp;每个星期一的上午8点到11点的第3和第15分钟执行
&nbsp;*&nbsp;&quot;30&nbsp;21&nbsp;*&nbsp;*&nbsp;*&quot;&nbsp;每晚的21:30执行
&nbsp;*&nbsp;&quot;45&nbsp;4&nbsp;1,10,22&nbsp;*&nbsp;*&quot;&nbsp;每月1、10、22日的4:45执行
&nbsp;*&nbsp;&quot;45&nbsp;4&nbsp;-1&nbsp;*&nbsp;*&quot;&nbsp;<font color="red">负数为倒数, 每月最后一天的4:45执行</font>
&nbsp;*&nbsp;&quot;0&nbsp;2&nbsp;*&nbsp;*&nbsp;6,0&quot;&nbsp;每周六、周日的2:00执行
&nbsp;*&nbsp;&quot;*&nbsp;2&nbsp;*&nbsp;*&nbsp;6,0&quot;&nbsp;<font color="red">每周六、周日的2:00-2:59每分钟执行一次</font>
&nbsp;*&nbsp;&quot;0&nbsp;20-7/2&nbsp;*&nbsp;*&nbsp;*&quot;&nbsp;晚上8点到早上7点之间,&nbsp;每隔2小时执行
&nbsp;*/
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//可以定义键值
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;time&#039;&nbsp;=&gt;&nbsp;&#039;*/2&nbsp;*/5,1,*,14-30/3&nbsp;*&nbsp;*&nbsp;1&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//符合&nbsp;linux&nbsp;crontab&nbsp;语法定义
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;call&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;&#039;demo_ofControllers::cc&#039;,&nbsp;&nbsp;&nbsp;//回调方法,返回&nbsp;false&nbsp;认为失败
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array(&#039;自定义参数1&#039;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//自定义参数,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;cNum&#039;&nbsp;=&gt;&nbsp;3,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//有且仅有3个并发一起执行
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;try&#039;&nbsp;&nbsp;=&gt;&nbsp;array(60,&nbsp;120,&nbsp;300),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;logs&#039;&nbsp;=&gt;&nbsp;1,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//调试日志,&nbsp;默认关闭,&nbsp;参考<a href="#normal">#动态任务</a>
&nbsp;&nbsp;&nbsp;&nbsp;)
);
</pre>
    </div>
    <h2 id="task" class="bottomBorder arguement">
        计划任务回调
        <span class="fontSize">动态与静态计划任务回调结构统一</span>
    </h2>
    <div class="block">
        <div class="box">
            <div class="arguement bottomBorder">call方法接收的触发参数结构</div>
            <pre class="block">{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;call&quot;&nbsp;:&nbsp;框架标准的回调,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;time&quot;&nbsp;:&nbsp;执行时间,&nbsp;时间戳,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;cNum&quot;&nbsp;:&nbsp;并发数量,&nbsp;0=不设置,&nbsp;n=最大并发
&nbsp;&nbsp;&nbsp;&nbsp;&quot;try&quot;&nbsp;&nbsp;:&nbsp;尝试相隔秒数
&nbsp;&nbsp;&nbsp;&nbsp;&quot;this&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cMd5&quot;&nbsp;:o回调唯一值,&nbsp;并发时存在
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cCid&quot;&nbsp;:o并发ID,&nbsp;从1开始,&nbsp;并发时存在
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mark&quot;&nbsp;:o数据回传标识,&nbsp;存在时标识回传,&nbsp;子任务存在
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;:&nbsp;任务类型,&nbsp;1=定时器,&nbsp;2=静态任务,&nbsp;4=动态任务,&nbsp;8=单子任务,&nbsp;16=多子任务
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        </div>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_timer::data($data = true, $cIds = null, $call = null)
        <span class="fontSize">为并发提供共享数据</span>
    </h2>
    <div class="block">
        <div class="box">
            <div class="arguement bottomBorder">data<span>null bool array</span></div>
            <pre class="block">
读写数据,&nbsp;仅可操作自身或未运行进程数据
&nbsp;&nbsp;&nbsp;&nbsp;null=不读数据,&nbsp;仅关注运行状态使用
&nbsp;&nbsp;&nbsp;&nbsp;true=读取数据
&nbsp;&nbsp;&nbsp;&nbsp;false=清空读取,&nbsp;读取数据后清空原始数据
&nbsp;&nbsp;&nbsp;&nbsp;数组=单层替换,&nbsp;将数组键的值替换对应共享数据键的值</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">cIds<span>null int bool array</span></div>
            <pre class="block">
指定任务中的并发ID
&nbsp;&nbsp;&nbsp;&nbsp;null=读取自身
&nbsp;&nbsp;&nbsp;&nbsp;数字=指定并发ID
&nbsp;&nbsp;&nbsp;&nbsp;数组=多个并发ID,&nbsp;[并发ID,&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;true=正在运行
&nbsp;&nbsp;&nbsp;&nbsp;false=包括停止</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">call<span>null string array</span></div>
            <pre class="block">
指定任务ID
&nbsp;&nbsp;&nbsp;&nbsp;null=读取自身
&nbsp;&nbsp;&nbsp;&nbsp;&#039;/&#039;开头字符串=指定任务ID
&nbsp;&nbsp;&nbsp;&nbsp;符合框架回调结构=指定任务的回调</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">返回</div>
            <pre class="block">
{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;info&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;并发ID,&nbsp;从小到大排序&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;isRun&quot;&nbsp;:&nbsp;是否运行,&nbsp;true=运行,&nbsp;false=停止
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;sort&quot;&nbsp;&nbsp;:&nbsp;在返回列表中的位置,&nbsp;从0开始
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;:&nbsp;并发所存修改前的数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
}</pre>
        </div>
        <pre>
//在并发回调方法中调用
print_r(of_base_com_timer::data());&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//读取当前任务当前并发的存储数据
print_r(of_base_com_timer::data(null,&nbsp;true));&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//读取当前任务运行并发的存储数据
print_r(of_base_com_timer::data(null,&nbsp;false));&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//读取当前任务所有并发的存储数据

//假设通过&nbsp;of_base_com_timer::info(1)&nbsp;获取的任务ID为&nbsp;$id
print_r(of_base_com_timer::data(null,&nbsp;true,&nbsp;&#039;/&#039;&nbsp;.&nbsp;$id));&nbsp;&nbsp;&nbsp;//读取指定任务运行并发的存储数据
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_timer::info($type)
        <span class="fontSize">获取当期运行的信息</span>
    </h2>
    <div class="block">
        <div class="box">
            <div class="arguement bottomBorder">type<span>int</span></div>
            <div class="block">
                读取类型(可叠加), 1=并发的任务, 2=分布定时器, 4=当前任务
            </div>
            <pre>
&lt;?php
/**
&nbsp;*&nbsp;type为1时&nbsp;:&nbsp;并发的任务&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;任务ID&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;call&quot;&nbsp;:&nbsp;统一回调结构
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;list&quot;&nbsp;:&nbsp;运行的任务列表&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;并发ID&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;addr&quot;&nbsp;:&nbsp;运行的服务器IP
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;time&quot;&nbsp;:&nbsp;任务启动时间戳
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;}
&nbsp;*&nbsp;type为2时&nbsp;:&nbsp;分布定时器&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;节点名称&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;nodeAddr&quot;&nbsp;:&nbsp;节点IP地址
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;nodeTime&quot;&nbsp;:&nbsp;启动时间,&nbsp;<font color="red">若出现与部署时间差距较大, 可能是当前主机的系统异常重启</font>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;nodeSort&quot;&nbsp;:&nbsp;在返回列表中的位置,&nbsp;从0开始
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;sortTime&quot;&nbsp;:&nbsp;排序时间,&nbsp;每次nodeSort变更时更新,&nbsp;<font color="red">若出现与nodeTime差距较大, 可能是其它节点或&quot;_ofSelf&quot;服务异常</font>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;prevSort&quot;&nbsp;:&nbsp;列表位置变更前的位置,&nbsp;未变更为-1,&nbsp;<font color="red">若出现比nodeSort小的情况, 可能是_ofSelf的K-V被第三方改写的问题</font>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;}
&nbsp;*&nbsp;type为4时&nbsp;:&nbsp;获取当前任务,&nbsp;null=当前不在异步中,&nbsp;array={
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;task&quot;&nbsp;:&nbsp;同task任务参数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cArg&quot;&nbsp;:&nbsp;并发参数,&nbsp;数组=启动并发&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cMd5&quot;&nbsp;:o回调唯一值,&nbsp;并发时存在
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cCid&quot;&nbsp;:o并发ID,&nbsp;从1开始,&nbsp;并发时存在
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mark&quot;&nbsp;:o数据回传标识,&nbsp;存在时标识回传,&nbsp;子任务存在
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;:&nbsp;任务类型,&nbsp;1=定时器,&nbsp;2=静态任务,&nbsp;4=动态任务,&nbsp;8=单子任务,&nbsp;16=多子任务
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;}
&nbsp;*&nbsp;type其它时&nbsp;:&nbsp;如1|2|4为7时&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;concurrent&quot;&nbsp;&nbsp;:&nbsp;type为1的结构,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;taskTrigger&quot;&nbsp;:&nbsp;type为2的结构,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;nowTaskInfo&quot;&nbsp;:&nbsp;type为4的结构
&nbsp;*&nbsp;}
&nbsp;*/
print_r(of_base_com_timer::info(7));

/**
&nbsp;*&nbsp;输出如下&nbsp;:
&nbsp;*&nbsp;Array
&nbsp;*&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[concurrent]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[305e58827000c31d7249a297790aa22f]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[call]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0]&nbsp;=&gt;&nbsp;ctrl_index
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1]&nbsp;=&gt;&nbsp;asyn
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[list]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[time]&nbsp;=&gt;&nbsp;1702286340
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[taskTrigger]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[da3c61c0c3bd31efcb4c17d5b2d754d5]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[nodeAddr]&nbsp;=&gt;&nbsp;127.0.0.1
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[nodeTime]&nbsp;=&gt;&nbsp;1702286078
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[nodeSort]&nbsp;=&gt;&nbsp;0
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[sortTime]&nbsp;=&gt;&nbsp;1702286078
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[prevSort]&nbsp;=&gt;&nbsp;-1
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[nowTaskInfo]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[call]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[time]&nbsp;=&gt;&nbsp;1702286340
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[call]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0]&nbsp;=&gt;&nbsp;ctrl_index
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1]&nbsp;=&gt;&nbsp;asyn
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[cNum]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0]&nbsp;=&gt;&nbsp;1
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[try]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0]&nbsp;=&gt;&nbsp;60
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1]&nbsp;=&gt;&nbsp;120
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2]&nbsp;=&gt;&nbsp;300
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[cArg]&nbsp;=&gt;&nbsp;Array
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[cMd5]&nbsp;=&gt;&nbsp;305e58827000c31d7249a297790aa22f
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[cCid]&nbsp;=&gt;&nbsp;1
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[type]&nbsp;=&gt;&nbsp;2
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;*&nbsp;)
&nbsp;*/
</pre>
        </div>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_timer::renew($preg = true, $eTip = &#039;&#039;)
        <span class="fontSize">判断已加载文件是否有更新</span>
    </h2>
    <div class="block">
        <div class="box">
            <div class="arguement bottomBorder">preg<span>true string</span></div>
            <pre class="block">忽略校验的正则,&nbsp;true=全校验,&nbsp;字符串=以&quot;@&quot;开头的正则忽略路径</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">eTip<span>string</span></div>
            <pre class="block">有更新时抛出错误,&nbsp;&quot;&quot;=不抛出,&nbsp;字符串=抛出的错误信息</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">返回</div>
            <pre class="block">true=有变动,&nbsp;false=未变动</pre>
        </div>
    </div>
    <h2 id="log" class="bottomBorder arguement">
        of_base_com_timer::log($name, $data = array())
        <span class="fontSize">记录调试信息</span>
    </h2>
    <div class="block">
        <div class="box">
            <pre class="block prettyprint prettyprinted">
#开启调试日志
name&nbsp;:&nbsp;固定null
data&nbsp;:&nbsp;调试参数,&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;mark&quot;&nbsp;:&nbsp;调试标识,&nbsp;唯一字符串,&nbsp;并发任务下默认为&nbsp;&quot;{$cArg[&#039;cMd5&#039;]}.{$cArg[&#039;cCid&#039;]}&quot;,&nbsp;非并发未指定该值不生效,&nbsp;<font color="red">如图进入控制台中输入&quot;mark&quot;查询</font>
&nbsp;&nbsp;&nbsp;&nbsp;&quot;addr&quot;&nbsp;:&nbsp;服务器IP,&nbsp;默认&nbsp;$_SERVER[&#039;SERVER_ADDR&#039;]
&nbsp;&nbsp;&nbsp;&nbsp;&quot;mode&quot;&nbsp;:&nbsp;调试模式,&nbsp;默认&nbsp;1=自动日志,&nbsp;2=回溯日志,&nbsp;3=1|2日志
&nbsp;&nbsp;&nbsp;&nbsp;&quot;size&quot;&nbsp;:&nbsp;调用深度,&nbsp;默认&nbsp;1&nbsp;-&nbsp;count(debug_backtrace()),&nbsp;会删掉trace后几位的回溯
&nbsp;&nbsp;&nbsp;&nbsp;&quot;call&quot;&nbsp;:&nbsp;日志回调,&nbsp;每次添加日志时会回调,&nbsp;默认&nbsp;null,&nbsp;回调参数结构&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;:&nbsp;调试名称,&nbsp;本次调用的名称,&nbsp;一个字符串,&nbsp;&quot;.&quot;为用户定义,&nbsp;&quot;_&quot;为系统定义,&nbsp;其它为自动日志
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;logs&quot;&nbsp;:&amp;调试日志&nbsp;{<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/components/timer_traceLogs.png" style="height: 300px; float: right;">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;debug&quot;&nbsp;:&nbsp;调试数据&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;调试名称&nbsp;:&nbsp;每次调用将对应名称记录移到日志最后&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;count&quot;&nbsp;&nbsp;&nbsp;:&nbsp;调用次数,&nbsp;每次调用相同名称会累加,&nbsp;1=首次调用
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;memory&quot;&nbsp;&nbsp;:&nbsp;内存占用,&nbsp;示例:&nbsp;2M
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;timeout&quot;&nbsp;:&nbsp;执行超时,&nbsp;ini_get(&#039;max_execution_time&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;logTime&quot;&nbsp;:&nbsp;调试时间,&nbsp;示例:&nbsp;2018-01-01&nbsp;00:00:00
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;logData&quot;&nbsp;:&nbsp;调试数据,&nbsp;建议是数组
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;trace&quot;&nbsp;:&nbsp;调用回溯&nbsp;{}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}

#记录调试日志
name&nbsp;:&nbsp;调试名称,
&nbsp;&nbsp;&nbsp;&nbsp;str=用户级,&nbsp;每次调用将对应名称前面加&quot;.&quot;
&nbsp;&nbsp;&nbsp;&nbsp;arr=系统级[调试名称],&nbsp;原样记录,&nbsp;可作特定功能使用,&nbsp;建议前缀使用&quot;_&quot;
data&nbsp;:&nbsp;调试数据,&nbsp;建议是数组,&nbsp;会记录到对应名称的日志中</pre>
        </div>
        <div class="box">开启中返回调试标识, 未开启或二次开启返回null</div>
        <pre>
&lt;?php
//开启调试日志
$mark&nbsp;=&nbsp;of_base_com_timer::log(null,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;mark&#039;&nbsp;=&gt;&nbsp;&#039;testMark&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">确保同一时间为唯一值, 最后一次更新后一天过期</font>
&nbsp;&nbsp;&nbsp;&nbsp;&#039;call&#039;&nbsp;=&gt;&nbsp;function&nbsp;($params)&nbsp;{print_r($params);},&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//$params.logs.debug._init.logData&nbsp;可查看启动参数
&nbsp;&nbsp;&nbsp;&nbsp;&#039;mode&#039;&nbsp;=&gt;&nbsp;1&nbsp;|&nbsp;2
));
var_dump($mark);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//输出&nbsp;testMark

//记录调试日志
$temp&nbsp;=&nbsp;of_base_com_timer::log(&#039;abc&#039;,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;data&#039;&nbsp;=&gt;&nbsp;array(&#039;testData&#039;)
));
var_dump($temp);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//输出&nbsp;testMark</pre>
    </div>
    <h2 class="bottomBorder arguement">
        二次开发
    </h2>
    <div class="block">
        <ol>
            <li>文件夹 /of/accy/com/timer 下存储着不同方式的异步任务对接文件</li>
            <li>目前有已封装 <font color="red">default swoole</font></li>
            <li>
                可以通过配置文件 _of.com.timer.fork.adapter 设置,
                <a href="helpManual-swoole">参考配置方式</a>
            </li>
            <li>开发更多的存储方式, 要实现以下方法</li>
        </ol>
        <h4 class="arguement bottomBorder">public static function fork($params)<span>启动异步任务</span></h4>
        <div class="block">
            <div class="box">
                <div class="arguement bottomBorder">params<span>array</span></div>
                <pre class="block">接收参数结构&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;asCall&quot;&nbsp;:&nbsp;回调方法,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;:&nbsp;[
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;自定义参数,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&quot;type&quot;&nbsp;:&nbsp;任务类型(<a href="#task">同计划任务回调结构中的&quot;type&quot;</a>),&nbsp;...}
&nbsp;&nbsp;&nbsp;&nbsp;]
}</pre>
            </div>
        </div>
    </div>
</div>