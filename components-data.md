<div class="title">
    <h1>数据封装</h1>
</div>
<div class="content">
    <h2 id="json" class="bottomBorder arguement">
        of_base_com_data::json($data, $mode = 1)
        <span class="fontSize">安全的json</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">data<span>string, array</span></div>
            编码或解码的数据
        </li>
        <li>
            <div class="arguement bottomBorder">mode<span>int</span></div>
            <pre class="block">
位运算操作选项
0=解码
&nbsp;&nbsp;&nbsp;&nbsp;2=解码前去掉反斜杠
1=编码
&nbsp;&nbsp;&nbsp;&nbsp;2=编码后添加反斜杠</pre>
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;返回编码解码后的数据
&nbsp;*/
$data&nbsp;=&nbsp;&#039;&lt;script&gt;&quot;嗨&quot;&#039;;
json_encode($data);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&quot;&lt;script&gt;\&quot;\u55e8\&quot;&quot;

$result&nbsp;=&nbsp;of_base_com_data::json($data,&nbsp;1);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&quot;&quot;\u003Cscript\u003E\&quot;嗨\&quot;&quot;
of_base_com_data::json($result,&nbsp;0);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&lt;script&gt;&quot;嗨&quot;

//添加反斜线
$result&nbsp;=&nbsp;of_base_com_data::json($data,&nbsp;1&nbsp;|&nbsp;2);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//\&quot;\\u003Cscript\\u003E\\\&quot;嗨\\\&quot;\&quot;
of_base_com_data::json($result,&nbsp;0&nbsp;|&nbsp;2);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&lt;script&gt;&quot;嗨&quot;
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_data::digest($data)
        <span class="fontSize">计算数据的唯一摘要值</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">data</div>
            指定计算的数据
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
//键的顺序不同结果相同
of_base_com_data::digest(array(&#039;a&#039;&nbsp;=&gt;&nbsp;1,&nbsp;&#039;b&#039;&nbsp;=&gt;&nbsp;2));&nbsp;&nbsp;&nbsp;&nbsp;//ef8ba71070086c47bd785b4271d1fb54
of_base_com_data::digest(array(&#039;b&#039;&nbsp;=&gt;&nbsp;2,&nbsp;&#039;a&#039;&nbsp;=&gt;&nbsp;1));&nbsp;&nbsp;&nbsp;&nbsp;//ef8ba71070086c47bd785b4271d1fb54
</pre>
    </div>
    <h2 id="lock" class="bottomBorder arguement">
        of_base_com_data::lock($name, $lock = 2, $argv = array())
        <span class="fontSize">为并发流程创建独占通道, 工作中的锁会随工作结束而解锁</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">name<span>string</span></div>
            锁通道标识
        </li>
        <li>
            <div class="arguement bottomBorder">lock<span>int</span></div>
            文件加锁方式 1=共享锁, 2=独享锁, 3=解除锁, 4=非堵塞(LOCK_NB)
        </li>
        <li>
            <div class="arguement bottomBorder">argv<span>array</span></div>
            操作参数 {&quot;space&quot; : 命名空间, 默认&quot;&quot;, 空间之间同名锁冲突}
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;成功返回true,&nbsp;失败返回false
&nbsp;*&nbsp;使用&quot;2&nbsp;|&nbsp;4&quot;方式尝试加独享锁
&nbsp;*&nbsp;<font color="red">配置_of.com.data.lock调整分布式锁属性</font>
&nbsp;*/
of_base_com_data::lock(&#039;group::demo&#039;,&nbsp;2);&nbsp;&nbsp;&nbsp;//打开demo标识独享锁
of_base_com_data::lock(&#039;group::demo&#039;,&nbsp;3);&nbsp;&nbsp;&nbsp;//关闭demo标识独享锁</pre>
        <!-- <pre>
        &lt;?php
        /**
         * 通过配置_of.com.data.lock切换磁盘锁模式
         * 默认files文件模式, 配置mysql模式的例子如下
         * 在支持"READ UNCOMMITTED"的数据库中创建表结构
         * 框架会克隆dbPool连接, 自动修改隔离级别
         */
        CREATE TABLE `_of_com_data_lock_mysql` (
            `nMd5` char(32) NOT NULL COMMENT '加锁名的md5',
            `uuid` char(28) NOT NULL COMMENT '唯一排序, UUID方法生成, 锁操作使用',
            `type` tinyint(1) NOT NULL COMMENT '加锁类型, 1=读锁, 2=写锁',
            `mark` char(32) NOT NULL COMMENT '加锁代码生成的唯一标识, 代码定位',
            `info` char(255) NOT NULL COMMENT '加锁名的前255备注信息',
            PRIMARY KEY (`nMd5`,`uuid`) USING BTREE,
            KEY `idx_markSearch` (`mark`,`nMd5`) USING BTREE,
            KEY `idx_typeSearch` (`nMd5`,`type`,`uuid`) USING BTREE
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='协同加锁表';
        
        //框架配置文件
        _of.com.data.lock => array(
            //适配文件 of_accy_com_data_lock_xxx
            'adapter' => 'mysql',
            //对应的配置
            'params'  => array(
                //多个_of.db连接池可分布, 类mysql数据库需支持"READ UNCOMMITTED"隔离级别
                'dbPool' => array('default'),
                //是否使用变量方式, true=是(性能更高), false=否(类mysql不兼容时设置)
                "useVar" => true
            )
        )
        
        //监控锁信息, 首先要修改RU隔离级别, 然后通过SQL查询
        SET SESSION TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
        SELECT * FROM `_of_com_data_lock_mysql`;</pre> -->
    </div>
    <h2 id="rule" class="bottomBorder arguement">
        of_base_com_data::rule(&amp;$data, $rule)
        <span class="fontSize">数据格式校验</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">data<span>array</span></div>
            待填充校验的数据
        </li>
        <li>
            <div class="arguement bottomBorder">rule<span>array</span></div>
            校验规则
            <pre class="block">
{
&nbsp;&nbsp;&nbsp;&nbsp;节点键,&nbsp;&quot;.&quot;与&quot;*&quot;为关键词,&nbsp;&quot;&#096;&quot;为转义字符的分割键名&nbsp;:&nbsp;参数结构如下,&nbsp;字符串代表数组的type&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;值的类型&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;数组=验证子节点键{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;子节点键&nbsp;:&nbsp;同&quot;值的类型&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;@&quot;开头字符串=正则验证,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;字符串=内置类型
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;int&quot;&nbsp;&nbsp;&nbsp;:&nbsp;整形,&nbsp;argv参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;idem&quot;&nbsp;:&nbsp;类型一致,&nbsp;默认false,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;min&quot;&nbsp;&nbsp;:&nbsp;最小值,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;max&quot;&nbsp;&nbsp;:&nbsp;最大值,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;float&quot;&nbsp;:&nbsp;包括整型的浮点型,&nbsp;argv参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;idem&quot;&nbsp;:&nbsp;类型一致,&nbsp;默认false,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;min&quot;&nbsp;&nbsp;:&nbsp;最小值,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;max&quot;&nbsp;&nbsp;:&nbsp;最大值,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;text&quot;&nbsp;&nbsp;:&nbsp;包含数字类型文本,&nbsp;argv参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;min&quot;&nbsp;:&nbsp;最小长度,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;max&quot;&nbsp;:&nbsp;最大长度
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;bool&quot;&nbsp;&nbsp;:&nbsp;布尔类型,&nbsp;argv参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;format&quot;&nbsp;:&nbsp;转换布尔,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;默认=枚举方式[&quot;ok&quot;,&nbsp;&quot;true&quot;,&nbsp;&quot;success&quot;,&nbsp;&quot;on&quot;,&nbsp;&quot;yes&quot;,&nbsp;&quot;done&quot;,&nbsp;1]&nbsp;转true,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;false=强制验证布尔类型,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;true=弱类型为true的均转true
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;date&quot;&nbsp;&nbsp;:&nbsp;时间类型,&nbsp;argv参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;format&quot;&nbsp;:&nbsp;格式化样式,&nbsp;默认=&quot;Y-m-d&nbsp;H:i:s&quot;,&nbsp;false=不格式,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;min&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;最小时间,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;max&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;最大时间,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;enum&quot;&nbsp;&nbsp;:&nbsp;枚举类型,&nbsp;argv参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;list&quot;&nbsp;:&nbsp;枚举列表,&nbsp;[有效字符串,&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;min&quot;&nbsp;&nbsp;:&nbsp;最少选项,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;max&quot;&nbsp;&nbsp;:&nbsp;最多选项,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mode&quot;&nbsp;:&nbsp;校验类型,&nbsp;null(默认)=不校验,&nbsp;true=数组格式,&nbsp;false=标量格式
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mail&quot;&nbsp;&nbsp;&nbsp;:&nbsp;验证邮箱,&nbsp;argv无参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;call&quot;&nbsp;&nbsp;&nbsp;:&nbsp;回调验证,&nbsp;null=验证成功,&nbsp;其它=提示错误,&nbsp;argv参数符合回调结构,&nbsp;接收参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;check&quot;&nbsp;:&amp;引用的验证数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;default&quot;&nbsp;:&nbsp;默认值,&nbsp;null=必存在,&nbsp;其它=默认值
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;keys&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;按顺序验证<font color="red">键名</font>中各&quot;*&quot;的类型,&nbsp;如&quot;a.*.b.*.c.*&quot;分别对应0~2的配置&nbsp;[
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;null为不验证,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;type字符串验证类型(正则或内置),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&quot;type&quot;&nbsp;=&gt;&nbsp;同&quot;值的类型&quot;,&nbsp;&quot;min&quot;&nbsp;=&gt;&nbsp;数组最小个数,&nbsp;&quot;max&quot;&nbsp;=&gt;&nbsp;数组最大个数},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;],
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;argv&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;对应&quot;值的类型&quot;提供的参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
$data&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;user&#039;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;userName&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;captcha&#039;&nbsp;=&gt;&nbsp;&#039;asdf&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;data&#039;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;mail&#039;&nbsp;=&gt;&nbsp;&#039;demo@test.com&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;age&#039;&nbsp;&nbsp;=&gt;&nbsp;&#039;12&#039;
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;detail&#039;&nbsp;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;bbb&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;b44&#039;&nbsp;=&gt;&nbsp;&#039;221&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;ddd&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;a22&#039;&nbsp;=&gt;&nbsp;&#039;331&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;)
);
$error&nbsp;=&nbsp;of_base_com_data::rule($data,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;//文本类型切必须存在
&nbsp;&nbsp;&nbsp;&nbsp;&#039;user&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;text&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;//文本类型自动填充
&nbsp;&nbsp;&nbsp;&nbsp;&#039;nick&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;array(&#039;type&#039;&nbsp;=&gt;&nbsp;&#039;text&#039;,&nbsp;&#039;default&#039;&nbsp;=&gt;&nbsp;&#039;昵称&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;//文本类型限制长度
&nbsp;&nbsp;&nbsp;&nbsp;&#039;captcha&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;array(&#039;type&#039;&nbsp;=&gt;&nbsp;&#039;text&#039;,&nbsp;&#039;argv&#039;&nbsp;=&gt;&nbsp;array(&#039;min&#039;&nbsp;=&gt;&nbsp;3,&nbsp;&#039;max&#039;&nbsp;=&gt;&nbsp;3)),
&nbsp;&nbsp;&nbsp;&nbsp;//验证子类型
&nbsp;&nbsp;&nbsp;&nbsp;&#039;data.mail&#039;&nbsp;=&gt;&nbsp;&#039;mail&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;//分组验证子类型
&nbsp;&nbsp;&nbsp;&nbsp;&#039;data&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;type&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//强制验证数据类型
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;age&#039;&nbsp;=&gt;&nbsp;array(&#039;type&#039;&nbsp;=&gt;&nbsp;&#039;int&#039;,&nbsp;&#039;argv&#039;&nbsp;=&gt;&nbsp;array(&#039;idem&#039;&nbsp;=&gt;&nbsp;true)),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//填充默认数据
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;sex&#039;&nbsp;=&gt;&nbsp;array(&#039;type&#039;&nbsp;=&gt;&nbsp;&#039;text&#039;,&nbsp;&#039;default&#039;&nbsp;=&gt;&nbsp;&#039;男&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;detail.*.*&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;keys&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//验证第一个&quot;*&quot;的键名全为&quot;b&quot;或&quot;c&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array(&#039;type&#039;&nbsp;=&gt;&nbsp;&#039;@^[bc]+$@&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//验证第二个&quot;*&quot;的键名以&quot;a&quot;+数字结构
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array(&#039;type&#039;&nbsp;=&gt;&nbsp;&#039;@^a\d+$@&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;)
));

echo&nbsp;&#039;错误:&nbsp;&#039;;&nbsp;print_r($error);
<font color="red">/*
错误: Array
(
    [captcha] =&gt; Val illegal, should be text, length &gt;= 3 and &lt;= 3 : asdf
    [data.age] =&gt; Val illegal, should be int, strict type : 12
)
*/
</font>
echo&nbsp;&#039;结果:&nbsp;&#039;;&nbsp;print_r($data);
<font color="red">/*
结果: Array
(
    [user] =&gt; userName
    [captcha] =&gt; asdf
    [data] =&gt; Array
        (
            [mail] =&gt; demo@test.com
            [age] =&gt; 12
            [sex] =&gt; 男
        )

    [nick] =&gt; 昵称
)
*/
</font>
</pre>
    </div>
</div>