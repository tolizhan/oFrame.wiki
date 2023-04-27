<div class="title">
    <h1>数据库升级</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">功能描述</h2>
    <div class="block">
        <ol>
            <li>提供mysql数据和结构的备份恢复及升级功能</li>
            <li>兼容 mysql 5.0+</li>
            <li><font color="red">无法处理&#039;表&#039;与&#039;字段&#039;的更名,会按删除旧名,添加新名处理</font></li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">内置方法</h2>
    <ul class="block">
        <li>
            <span class="arguement"> of_base_tool_mysqlSync::init($config) <span>初始化成功返回true,否则false</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">config<span>array</span></div>
                    <pre class="block">
config&nbsp;:&nbsp;配置参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&#039;adjustSqlParam&#039;&nbsp;:&nbsp;作为callAdjustSql的第三个参数,默认null
&nbsp;&nbsp;&nbsp;&nbsp;&#039;callAdjustSql&#039;&nbsp;&nbsp;:&nbsp;每从文件中提取一条sql,便调用此函数,默认null
&nbsp;&nbsp;&nbsp;&nbsp;&#039;callDb&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;执行sql语句,执行成功返回二维数据(ASSOC方式查询:SELECT,&nbsp;SHOW)或true,失败返回false,is_callable格式,&nbsp;符合回调格式&nbsp;或&nbsp;连接配置文件&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;server&#039;&nbsp;&nbsp;&nbsp;:&nbsp;mysql_connect&nbsp;的&nbsp;server&nbsp;参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;username&#039;&nbsp;:&nbsp;mysql_connect&nbsp;的&nbsp;username&nbsp;参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;password&#039;&nbsp;:&nbsp;mysql_connect&nbsp;的&nbsp;password&nbsp;参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;database&#039;&nbsp;:&nbsp;默认数据库,of_base_tool_mysqlSync:init时选填,与config[&#039;database&#039;]互补
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;charset&#039;&nbsp;&nbsp;:&nbsp;默认字符集,of_base_tool_mysqlSync:init时选填,与config[&#039;charset&#039;]互补
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&#039;callMsg&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;当发生一些消息时会调用这个函数,默认null
&nbsp;&nbsp;&nbsp;&nbsp;&#039;charset&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;指定字符集和对照,默认[&#039;utf8&#039;,&nbsp;&#039;utf8_general_ci&#039;]
&nbsp;&nbsp;&nbsp;&nbsp;&#039;database&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;指定数据库,默认尝试从数据库获取
&nbsp;&nbsp;&nbsp;&nbsp;&#039;dbVersion&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;数据库版本&#039;大版本号两位中版本号两位小版本号&#039;,会从数据库获取
&nbsp;&nbsp;&nbsp;&nbsp;&#039;prefix&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;更新程序使用表的前缀,默认&#039;__&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&#039;sqlSplit&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;sql语句分隔符,默认&#039;;&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&#039;sqlMark&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;sql标记,将关键位置加上特殊注释,方便callAdjustSql调用时定位,&nbsp;true=加标记,默认false&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;/*&#096;N:T&#039;*\/&quot;&nbsp;:&nbsp;标志前面是表名,T&nbsp;可以是[&#039;T&#039;(TABLE),&nbsp;&#039;V&#039;(VIEW),&nbsp;&#039;P&#039;(PROCEDURE),&nbsp;&#039;F&#039;(FUNCTION)]之一
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&#039;checkRole&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;检查角色所有权限,&nbsp;数字(默认)=检查,&nbsp;false=不检查
&nbsp;&nbsp;&nbsp;&nbsp;&#039;matches&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;备份不同匹配数据类型的更新项,默认全匹配&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;table&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;表&nbsp;&nbsp;&nbsp;null(默认)=全匹配,false=禁止备份,数组=按规则过滤{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;include&#039;&nbsp;:&nbsp;一个包含的正则数组,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;exclude&#039;&nbsp;:&nbsp;一个排除的正则数组(优先级别高)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;view&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;视图&nbsp;同上,默认=false
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;procedure&#039;&nbsp;&nbsp;:&nbsp;过程&nbsp;同上,默认=false
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;function&#039;&nbsp;&nbsp;&nbsp;:&nbsp;函数&nbsp;同上,默认=false
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
            <pre>
&lt;?php
//初始化配置
$temp&nbsp;=&nbsp;of_base_tool_mysqlSync::init(array(
&nbsp;&nbsp;&nbsp;&nbsp;//SQL&nbsp;执行方法
&nbsp;&nbsp;&nbsp;&nbsp;&#039;callDb&#039;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;L::sql&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;//不校验权限
&nbsp;&nbsp;&nbsp;&nbsp;&#039;checkRole&#039;&nbsp;=&gt;&nbsp;false,
&nbsp;&nbsp;&nbsp;&nbsp;//全库匹配
&nbsp;&nbsp;&nbsp;&nbsp;&#039;matches&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//匹配表
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;table&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;null,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//匹配视图
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;view&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;null,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//匹配过程
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;procedure&#039;&nbsp;=&gt;&nbsp;null,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//匹配函数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;function&#039;&nbsp;&nbsp;=&gt;&nbsp;null,
&nbsp;&nbsp;&nbsp;&nbsp;)
));

//初始化成功
if&nbsp;($temp)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//备份为表语句
&nbsp;&nbsp;&nbsp;&nbsp;of_base_tool_mysqlSync::backupTable(ROOT_DIR&nbsp;.&nbsp;&#039;/table.sql&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;//删除就结构,&nbsp;恢复表语句
&nbsp;&nbsp;&nbsp;&nbsp;of_base_tool_mysqlSync::revertTable(ROOT_DIR&nbsp;.&nbsp;&#039;/table.sql&#039;);
}</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> of_base_tool_mysqlSync::sql($sql) <span>执行sql语句, 成功返回二维数据(ASSOC方式查询:SELECT, SHOW, EXPLAIN, DESCRIBE)或true,失败返回false</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">sql<span>string</span></div>
                <div class="block">一条sql语句</div>
            </div>
        </li>
        <li>
            <span class="arguement"> of_base_tool_mysqlSync::fetchFileSql($file = null) <span>从文件中提取一条sql语句</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">sql<span>string, null</span></div>
                <div class="block">
                    字符串=打开一个新的文件流,成功返回true,失败false<br>
                    null =依次提取下一条sql语句,失败或结束返回null
                </div>
                <pre>
if(&nbsp;of_base_tool_mysqlSync::fetchFileSql(ROOT_DIR&nbsp;.&nbsp;&#039;/structure.sql&#039;)&nbsp;===&nbsp;true&nbsp;)
{
&nbsp;&nbsp;&nbsp;&nbsp;while(&nbsp;($temp&nbsp;=&nbsp;of_base_tool_mysqlSync::fetchFileSql())&nbsp;!==&nbsp;null&nbsp;)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;$temp,&nbsp;&quot;&lt;br&gt;\n&quot;;
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;输出结束&#039;;
}</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> of_base_tool_mysqlSync::backupData($file, $config = array()) <span>备份表数据到指定文件</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">file<span>string</span></div>
                <div class="block">指定备份全路径</div>
                <div class="arguement bottomBorder">config<span>array</span></div>
                <div class="block">备份配置{<br>
                &nbsp;&nbsp;&nbsp;&nbsp;type : 导出类型(&#039;INSERT&#039;, &#039;REPLACE&#039;:默认, 数组:修复模式{表名:[限制字段, ...], ..})之一,使用&#039;INSERT&#039;加入 DELETE FROM `xxx` 清空表<br>
                &nbsp;&nbsp;&nbsp;&nbsp;count : 扩展数量,默认200<br>
                }</div>
                <pre>
of_base_tool_mysqlSync::backupData(ROOT_DIR&nbsp;.&nbsp;&#039;/demo.sql&#039;,&nbsp;array(&#039;type&#039;&nbsp;=&gt;&nbsp;&#039;INSERT&#039;));&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//恢复时完全替换
of_base_tool_mysqlSync::backupData(ROOT_DIR&nbsp;.&nbsp;&#039;/demo.sql&#039;,&nbsp;array(&#039;type&#039;&nbsp;=&gt;&nbsp;&#039;REPLACE&#039;));&nbsp;&nbsp;&nbsp;&nbsp;//恢复时替换对于的ID数据
of_base_tool_mysqlSync::backupData(ROOT_DIR&nbsp;.&nbsp;&#039;/demo.sql&#039;,&nbsp;array(&#039;type&#039;&nbsp;=&gt;&nbsp;array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//修复模式,不在限制内的表按REPLACE处理
&nbsp;&nbsp;&nbsp;&nbsp;&#039;tableName&#039;&nbsp;=&gt;&nbsp;array(&#039;p_cde&#039;,&nbsp;&#039;c_cde&#039;)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//限制表名&nbsp;=&gt;&nbsp;包含的值不存在时插入数据
));</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> of_base_tool_mysqlSync::backupBase($file, $config = array()) <span>备份表结构到指定文件</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">file<span>string</span></div>
                <div class="block">指定备份全路径</div>
                <div class="arguement bottomBorder">config<span>array</span></div>
                <div class="block">备份配置{<br>
                &nbsp;&nbsp;&nbsp;&nbsp;count : 扩展数量,默认200<br>
                }</div>
                <pre>
of_base_tool_mysqlSync::backupBase(ROOT_DIR&nbsp;.&nbsp;&#039;/structure.sql&#039;);</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> of_base_tool_mysqlSync::backupTable($file) <span>备份表语句,成功返回true,失败返回false</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">file<span>string</span></div>
                <div class="block">指定备份的文件全路径</div>
                <pre>
of_base_tool_mysqlSync::backupTable(ROOT_DIR&nbsp;.&nbsp;&#039;/table.sql&#039;);</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> of_base_tool_mysqlSync::revertData($file, $config = array()) <span>更新备份数据,成功返回true,失败返回false</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">file<span>string</span></div>
                <div class="block">指定解析的文件全路径</div>
                <div class="arguement bottomBorder">config<span>array</span></div>
                <div class="block">导入配置{<br>
                &nbsp;&nbsp;&nbsp;&nbsp;disableTriggers : 禁用触发器,默认false不禁用<br>
                &nbsp;&nbsp;&nbsp;&nbsp;showProgress : 显示进度,默认true显示<br>
                }</div>
                <pre>
of_base_tool_mysqlSync::revertData(ROOT_DIR&nbsp;.&nbsp;&#039;/demo.sql&#039;,&nbsp;array(&nbsp;&nbsp;&nbsp;&nbsp;//导入演示数据
&nbsp;&nbsp;&nbsp;&nbsp;&#039;disableTriggers&#039;&nbsp;=&gt;&nbsp;true,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//关闭触发器
&nbsp;&nbsp;&nbsp;&nbsp;&#039;showProgress&#039;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;true&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//显示进度
));</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> of_base_tool_mysqlSync::revertBase($file, $config = array()) <span>更新备份结构,成功返回true,失败返回false</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">file<span>string</span></div>
                <div class="block">指定解析的文件全路径</div>
                <div class="arguement bottomBorder">config<span>array</span></div>
                <div class="block">更新配置{<br>
                &nbsp;&nbsp;&nbsp;&nbsp;setInc : false(默认)=不操作增量, true=设置增量(AUTO_INCREMENT)<br>
                }</div>
                <pre>
of_base_tool_mysqlSync::revertBase(ROOT_DIR&nbsp;.&nbsp;&#039;/structure.sql&#039;);</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> of_base_tool_mysqlSync::revertTable($file) <span>恢复表语句,成功返回true,失败返回false</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">file<span>string</span></div>
                <div class="block">指定解析的文件全路径</div>
                <pre>
//恢复SQL语句&nbsp;<font color="red">该操作会删除对应表数据</font>
of_base_tool_mysqlSync::revertTable(ROOT_DIR&nbsp;.&nbsp;&#039;/table.sql&#039;);</pre>
            </div>
        </li>
    </ul>
</div>