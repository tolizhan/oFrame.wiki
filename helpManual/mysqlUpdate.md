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
config : 配置参数 {
    &#039;adjustSqlParam&#039; : 作为callAdjustSql的第三个参数,默认null
    &#039;callAdjustSql&#039;  : 每从文件中提取一条sql,便调用此函数,默认null
    &#039;callDb&#039;         : 执行sql语句,执行成功返回二维数据(ASSOC方式查询:SELECT, SHOW)或true,失败返回false,is_callable格式, 符合回调格式 或 连接配置文件 {
        &#039;server&#039;   : mysql_connect 的 server 参数
        &#039;username&#039; : mysql_connect 的 username 参数
        &#039;password&#039; : mysql_connect 的 password 参数
        &#039;database&#039; : 默认数据库,of_base_tool_mysqlSync:init时选填,与config[&#039;database&#039;]互补
        &#039;charset&#039;  : 默认字符集,of_base_tool_mysqlSync:init时选填,与config[&#039;charset&#039;]互补
    }
    &#039;callMsg&#039;        : 当发生一些消息时会调用这个函数,默认null
    &#039;charset&#039;        : 指定字符集和对照,默认[&#039;utf8&#039;, &#039;utf8_general_ci&#039;]
    &#039;database&#039;       : 指定数据库,默认尝试从数据库获取
    &#039;dbVersion&#039;      : 数据库版本&#039;大版本号两位中版本号两位小版本号&#039;,会从数据库获取
    &#039;prefix&#039;         : 更新程序使用表的前缀,默认&#039;__&#039;
    &#039;sqlSplit&#039;       : sql语句分隔符,默认&#039;;&#039;
    &#039;sqlMark&#039;        : sql标记,将关键位置加上特殊注释,方便callAdjustSql调用时定位, true=加标记,默认false {
        &quot;/*`N:T&#039;*\/&quot; : 标志前面是表名,T 可以是[&#039;T&#039;(TABLE), &#039;V&#039;(VIEW), &#039;P&#039;(PROCEDURE), &#039;F&#039;(FUNCTION)]之一
    }
    &#039;checkRole&#039;      : 检查角色所有权限, 数字(默认)=检查, false=不检查
    &#039;matches&#039;        : 备份不同匹配数据类型的更新项,默认全匹配 {
        &#039;table&#039;      : 表   null(默认)=全匹配,false=禁止备份,数组=按规则过滤{
            &#039;include&#039; : 一个包含的正则数组, 
            &#039;exclude&#039; : 一个排除的正则数组(优先级别高)
        },
        &#039;view&#039;       : 视图 同上,默认=false
        &#039;procedure&#039;  : 过程 同上,默认=false
        &#039;function&#039;   : 函数 同上,默认=false
    }
}</pre>
            <pre>
&lt;?php
//初始化配置
$temp = of_base_tool_mysqlSync::init(array(
    //SQL 执行方法
    &#039;callDb&#039;    =&gt; &#039;L::sql&#039;,
    //不校验权限
    &#039;checkRole&#039; =&gt; false,
    //全库匹配
    &#039;matches&#039;   =&gt; array(
        //匹配表
        &#039;table&#039;     =&gt; null,
        //匹配视图
        &#039;view&#039;      =&gt; null,
        //匹配过程
        &#039;procedure&#039; =&gt; null,
        //匹配函数
        &#039;function&#039;  =&gt; null,
    )
));

//初始化成功
if ($temp) {
    //备份为表语句
    of_base_tool_mysqlSync::backupTable(ROOT_DIR . &#039;/table.sql&#039;);
    //删除就结构, 恢复表语句
    of_base_tool_mysqlSync::revertTable(ROOT_DIR . &#039;/table.sql&#039;);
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
if( of_base_tool_mysqlSync::fetchFileSql(ROOT_DIR . &#039;/structure.sql&#039;) === true )
{
    while( ($temp = of_base_tool_mysqlSync::fetchFileSql()) !== null ) {
        echo $temp, &quot;&lt;br&gt;\n&quot;;
    }
    echo &#039;输出结束&#039;;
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
of_base_tool_mysqlSync::backupData(ROOT_DIR . &#039;/demo.sql&#039;, array(&#039;type&#039; =&gt; &#039;INSERT&#039;));     //恢复时完全替换
of_base_tool_mysqlSync::backupData(ROOT_DIR . &#039;/demo.sql&#039;, array(&#039;type&#039; =&gt; &#039;REPLACE&#039;));    //恢复时替换对于的ID数据
of_base_tool_mysqlSync::backupData(ROOT_DIR . &#039;/demo.sql&#039;, array(&#039;type&#039; =&gt; array(          //修复模式,不在限制内的表按REPLACE处理
    &#039;tableName&#039; =&gt; array(&#039;p_cde&#039;, &#039;c_cde&#039;)                                                 //限制表名 =&gt; 包含的值不存在时插入数据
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
of_base_tool_mysqlSync::backupBase(ROOT_DIR . &#039;/structure.sql&#039;);</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> of_base_tool_mysqlSync::backupTable($file) <span>备份表语句,成功返回true,失败返回false</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">file<span>string</span></div>
                <div class="block">指定备份的文件全路径</div>
                <pre>
of_base_tool_mysqlSync::backupTable(ROOT_DIR . &#039;/table.sql&#039;);</pre>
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
of_base_tool_mysqlSync::revertData(ROOT_DIR . &#039;/demo.sql&#039;, array(    //导入演示数据
    &#039;disableTriggers&#039; =&gt; true,                                       //关闭触发器
    &#039;showProgress&#039;    =&gt; true                                        //显示进度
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
of_base_tool_mysqlSync::revertBase(ROOT_DIR . &#039;/structure.sql&#039;);</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> of_base_tool_mysqlSync::revertTable($file) <span>恢复表语句,成功返回true,失败返回false</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">file<span>string</span></div>
                <div class="block">指定解析的文件全路径</div>
                <pre>
//恢复SQL语句 <font color="red">该操作会删除对应表数据</font>
of_base_tool_mysqlSync::revertTable(ROOT_DIR . &#039;/table.sql&#039;);</pre>
            </div>
        </li>
    </ul>
</div>