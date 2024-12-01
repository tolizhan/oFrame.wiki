<div class="title">
    <h1>框架会话</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">使用会话</h2>
    <div class="block">
        <ol>
            <li><font color="red">使用 $_SESSION 超全局变量正常操作会话数据</font></li>
            <li>框架配置preloaded加入&quot;of_base_session_base&quot;启动</li>
            <li>通过 _of.session 调整会话方式, 目前提供 files, mysql 和 kv 三种</li>
            <li>通过 _of.session.autoStart 可通过正则方式自动启动SESSION, <font color="red">屏蔽API等不必要的启动</font></li>
            <li>可以在 of_dir . &#039;/accy/session&#039; 中编写新的会话方式</li>
            <li><font color="red">建议使用<a href="gettingStarted-Lphp">L::session()</a>开始或关闭session, 兼容性更高</font></li>
            <li><font color="red">对接文件要继承 of_base_session_base 并实现以下方法</font></li>
        </ol>
    </div>
    <div class="block">
        <h4 class="arguement">protected static function _open();<span>开启session</span></h4>
        <h4 class="arguement">protected static function _close();<span>关闭连接源</span></h4>
        <h4 class="arguement">protected static function _read(&amp;$sessionId, &amp;$data);<span>读取session,返回字符串</span></h4>
        <h4 class="arguement">protected static function _write(&amp;$sessionId, &amp;$data, $maxLifeTime);<span>写入session, $maxLifeTime 最大生命周期</span></h4>
        <h4 class="arguement">protected static function _destroy(&amp;$sessionId);<span>清除session</span></h4>
        <h4 class="arguement">protected static function _gc($maxlifetime);<span>清理过期session</span></h4>
    </div>
    <div class="block">
        <pre>
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;mysql方式存储session&nbsp;时,要创建如下表结构&nbsp;
&nbsp;*&nbsp;注明&nbsp;:&nbsp;CREATE&nbsp;TABLE&nbsp;&#096;_of_base_session&#096;&nbsp;(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#096;hash&#096;&nbsp;char(50)&nbsp;NOT&nbsp;NULL&nbsp;DEFAULT&nbsp;&#039;&#039;&nbsp;COMMENT&nbsp;&#039;SESSIONID&#039;,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#096;data&#096;&nbsp;mediumtext&nbsp;NOT&nbsp;NULL&nbsp;COMMENT&nbsp;&#039;存储数据&#039;,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#096;time&#096;&nbsp;timestamp&nbsp;NOT&nbsp;NULL&nbsp;DEFAULT&nbsp;&#039;1971-01-01&nbsp;00:00:00&#039;&nbsp;COMMENT&nbsp;&#039;时间戳&#039;,
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY&nbsp;KEY&nbsp;(&#096;hash&#096;),
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY&nbsp;&#096;根据时间查询过期会话&#096;&nbsp;(&#096;time&#096;)&nbsp;USING&nbsp;BTREE
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)&nbsp;ENGINE=InnoDB&nbsp;DEFAULT&nbsp;CHARSET=utf8mb4&nbsp;COMMENT=&#039;框架SESSION存储列表&#039;;
&nbsp;*/</pre>
    </div>
</div>