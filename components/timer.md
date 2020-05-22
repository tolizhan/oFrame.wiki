<div class="title">
    <h1>计划任务</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        使用场景
    </h2>
    <div class="block">
        <ol>
            <li>对于计划任务, 大部分时候我们依赖系统 <a href="../gettingStarted/deploy.md#access">通过CLI方式实现</a>, 如: linux crontab</li>
            <li>而一些情况下, 当需要动态生成异步并发操作时, 我们可以使用 &quot;动态计划任务&quot;</li>
            <li>另一些情况下, 需要并发或失败重试操作时, 我们可以使用 &quot;静态计划任务&quot;</li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">
        动态计划任务
        <span class="fontSize">在代码执行时动态调用</span>
    </h2>
    <div class="block">
        <h4 class="arguement">of_base_com_timer::task($params)<span></span></h4>
        <div class="box">
            <div class="arguement bottomBorder">params<span>array</span></div>
            <pre class="block">任务参数  {
    &#039;time&#039; : 执行时间, 五年内的秒数=xx后秒执行, 其它=指定时间戳或时间格式
    &#039;call&#039; : 框架标准的回调 <font color="red">接收 &quot;自身&quot; 数组做系统参数,可以修改其变量,如try,达到定时执行效果 </font>
    &#039;cNum&#039; : 并发数量, 0=不设置, n=最大并发
    &#039;try&#039;  : 尝试相隔秒数, 默认[], 如:[100, 100, ...]
}</pre>
        </div>
        <pre>
&lt;?php
/**
 * <font color="red">本函数内部会自动运行定时器, 如果定时器进程经常被系统杀死,</font>
 * <font color="red">可以在常用页面使用of_base_com_timer::timer()手动运行</font>
 * _of.com.timer 为计划任务的配置
 * <font color="red">如果 _of.com.timer.adapter 为 mysql, 需要下面的语句创建表, 也可以在 time 上做分区</font>
 *      CREATE TABLE `_of_com_timer` (
 *          `hash` char(50) CHARACTER SET utf8 NOT NULL DEFAULT &#039;&#039; COMMENT &#039;唯一标识符(十六进制时间戳+回调序列化的md5)&#039;,
 *          `task` mediumtext CHARACTER SET utf8 NOT NULL COMMENT &#039;存储调用数据{&quot;call&quot;:回调结构,&quot;try&quot;:尝试次数}&#039;,
 *          `time` int(11) NOT NULL DEFAULT &#039;0&#039; COMMENT &#039;执行时间戳&#039;,
 *          PRIMARY KEY (`hash`),
 *          KEY `根据时间查询执行范围` (`time`) USING BTREE
 *      ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT=&#039;框架计划任务存储列表&#039;;
 */
of_base_com_timer::task(array(
    &#039;time&#039; =&gt; 600,                                  //十分钟后触发回调
    &#039;call&#039; =&gt; array(
        &#039;asCall&#039; =&gt; &#039;demo_index::index&#039;,            //回调方法,<font color="red">返回 false 认为失败</font>
        &#039;params&#039; =&gt; array(&#039;自定义参数1&#039;)            //自定义参数,
    ),
    &#039;cNum&#039; =&gt; 3,                                    //有且仅有3个并发一起执行
    &#039;try&#039;  =&gt; array(
        100,                                        //失败后100s重试
        90                                          //再失败90s重试
    )
));
</pre>
    </div>
    <h2 id="static" class="bottomBorder arguement">
        静态计划任务
        <span class="fontSize">写在配置文件 &quot;_of.com.timer.cron.path&quot; 中指定的路径中</span>
    </h2>
    <div class="block">
        <pre>
&lt;?php
/**
 * <font color="red">OF_URL/index.php?c=of_base_com_timer 激活计划任务</font>
 * <font color="red">call 与 try 参考 of_base_com_timer::task 动态计划任务</font>
 * <font color="red">time 参数 符合 linux crontab 语法定义, &quot;* * * * *&quot; 分 时 日 月 星期(0-6 0为星期日)</font>
 * &quot;* * * * *&quot; 每1分钟执行一次
 * &quot;3,15 * * * *&quot; 每小时的第3和第15分钟执行
 * &quot;3,15 8-11 * * *&quot; 上午8点到11点的第3和第15分钟执行
 * &quot;3,15 8-11 <font color="#800">*/2</font> * *&quot; 每隔两天的上午8点到11点的第3和第15分钟执行
 * &quot;3,15 8-11 * * 1&quot; 每个星期一的上午8点到11点的第3和第15分钟执行
 * &quot;30 21 * * *&quot; 每晚的21:30执行
 * &quot;45 4 1,10,22 * *&quot; 每月1、10、22日的4:45执行
 * &quot;0 2 * * 6,0&quot; 每周六、周日的2:00执行
 * &quot;* 2 * * 6,0&quot; <font color="red">每周六、周日的2:00-2:59每分钟执行一次</font>
 * &quot;0 20-7/2 * * *&quot; 晚上8点到早上7点之间, 每隔2小时执行
 */
return array(
    array(                                                  //可以定义键值
        &#039;time&#039; =&gt; &#039;*/2 */5,1,*,14-30/3 * * 1&#039;,              //符合 linux crontab 语法定义
        &#039;call&#039; =&gt; array(
            &#039;asCall&#039; =&gt; &#039;demo_ofControllers::cc&#039;,           //回调方法,返回 false 认为失败
            &#039;params&#039; =&gt; array(&#039;自定义参数1&#039;)                //自定义参数,
        ),
        &#039;cNum&#039; =&gt; 3,                                        //有且仅有3个并发一起执行
        &#039;try&#039;  =&gt; array(60, 120, 300)
    )
);
</pre>
    </div>
    <h2 id="static" class="bottomBorder arguement">
        计划任务回调
        <span class="fontSize">动态与静态计划任务回调结构统一</span>
    </h2>
    <div class="block">
        <div class="box">
            <div class="arguement bottomBorder">call方法接收的触发参数结构</div>
            <pre class="block">{
    &quot;call&quot; : 框架标准的回调,
    &quot;time&quot; : 执行时间, 时间戳,
    &quot;cNum&quot; : 并发数量, 0=不设置, n=最大并发
    &quot;try&quot;  : 尝试相隔秒数
    &quot;this&quot; : {
        &quot;cMd5&quot; : 回调唯一值
        &quot;cCid&quot; : 并发ID, 从1-n
    }
}</pre>
        </div>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_timer::data($data = null, $cIds = null, $call = null)
        <span class="fontSize">为并发回调提供共享数据</span>
    </h2>
    <div class="block">
        <div class="box">
            <div class="arguement bottomBorder">data<span>null bool array</span></div>
            <pre class="block">
读写数据
    null=无锁读取
    false=清空读取, 读取数据后清空原始数据
    true=写锁读取, 读取数据同时加独享锁, 指针在最后位置
    数组=单层替换, 将数组键的值替换对应共享数据键的值</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">cIds<span>null int bool array</span></div>
            <pre class="block">
指定任务中的并发ID
    null=读取自身
    数字=指定并发ID
    数组=多个并发ID, [并发ID, ...]
    true=正在运行
    false=包括停止</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">call<span>null string array</span></div>
            <pre class="block">
指定任务ID
    null=读取自身
    &#039;/&#039;开头字符串=指定任务ID
    符合框架回调结构=指定任务的回调</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">返回</div>
            <pre class="block">
{
    &quot;info&quot; : {
        并发ID, 从小到大排序 : {
            &quot;isRun&quot; : 是否运行, true=运行, false=停止
            &quot;sort&quot;  : 在返回列表中的位置, 从0开始
            &quot;wRes&quot;  : 写资源, data为true时有效
            &quot;data&quot;  : 并发所存数据
        }, ...
}</pre>
        </div>
        <pre>
//在并发回调方法中调用
print_r(of_base_com_timer::data());                         //读取当前任务当前并发的存储数据
print_r(of_base_com_timer::data(null, true));               //读取当前任务运行并发的存储数据
print_r(of_base_com_timer::data(null, false));              //读取当前任务所有并发的存储数据

//假设通过 of_base_com_timer::info(1) 获取的任务ID为 $id
print_r(of_base_com_timer::data(null, true, &#039;/&#039; . $id));   //读取指定任务运行并发的存储数据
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
                读取类型(可叠加), 1=并发的任务, 2=分布定时器
            </div>
            <pre>
&lt;?php
/**
 * type为1时 : 并发的任务 {
 *     任务ID : {
 *         &quot;call&quot; : 统一回调结构
 *         &quot;list&quot; : 运行的任务列表 {
 *             并发ID : {
 *                 &quot;datetime&quot;  : 任务启动时间
 *                 &quot;timestamp&quot; : 任务启动时间戳
 *             }
 *         }
 *     }
 * }
 * type为2时 : 分布定时器 {
 *     服务器IP : {}
 * }
 * type其它时 : 如1+2为3时 {
 *     &quot;concurrent&quot;  : type为1的结构,
 *     &quot;taskTrigger&quot; : type为2的结构
 * }
 */
print_r(of_base_com_timer::info(1));

/**
 * 输出如下 :
 * Array
 * (
 *     [53a2e00814d465a1eb2871f015206318] =&gt; Array
 *         (
 *             [call] =&gt; Array
 *                 (
 *                     [asCall] =&gt; of_base_com_mq::fireQueue
 *                     [params] =&gt; Array
 *                         (
 *                             [0] =&gt; Array
 *                                 (
 *                                     [fire] =&gt; Array
 *                                         (
 *                                             [pool] =&gt; exchange
 *                                             [queue] =&gt; queue1
 *                                             [key] =&gt; key
 *                                         )
 *                                 )
 *                         )
 *                 )
 *             [list] =&gt; Array
 *                 (
 *                     [1] =&gt; Array
 *                         (
 *                             [datetime] =&gt; 2018-04-06 18:25:03
 *                             [timestamp] =&gt; 1523010303
 *                         )
 *                     [2] =&gt; Array
 *                         (
 *                             [datetime] =&gt; 2018-04-06 18:25:03
 *                             [timestamp] =&gt; 1523010303
 *                         )
 *                     [3] =&gt; Array
 *                         (
 *                             [datetime] =&gt; 2018-04-06 18:25:01
 *                             [timestamp] =&gt; 1523010301
 *                         )
 *                 )
 *         )
 * )
 */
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
            <pre class="block">忽略校验的正则, true=全校验, 字符串=以&quot;@&quot;开头的正则忽略路径</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">eTip<span>string</span></div>
            <pre class="block">有更新时抛出错误, &quot;&quot;=不抛出, 字符串=抛出的错误信息</pre>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">返回</div>
            <pre class="block">true=有变动, false=未变动</pre>
        </div>
    </div>
</div>