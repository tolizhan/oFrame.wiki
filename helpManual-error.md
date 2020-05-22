<div class="title">
    <h1>错误日志</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">使用日志</h2>
    <div class="block">
        <ol>
            <li>框架配置preloaded加入&quot;of_base_error_writeLog&quot;启动</li>
            <li>debug模式时,产生错误会有明显的提示</li>
            <li>非debug模式,加$_REQUEST[&#039;__of_DEBUG__&#039;]参数强制显示错误,如 /index.php?c=xx&amp;<font color="red">__OF_DEBUG__</font></li>
            <li>访问 <font color="red">框架目录/index.php?c=of_base_error_tool</font> 来查阅以往错误的详细信息</li>
            <li>修改框架配置 _of.error.xxx = false 禁用对于日志的记录</li>
            <li><font color="red">在SQL死锁时, 会尝试使用 PROCESS 权限, 读取死锁日志</font></li>
            <li>调用 of::event(&#039;of::error&#039;, true, 异常对象或错误数组) 来自定异常或错误</li>
        </ol>
        <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/error.png">
    </div>
    <h2 class="bottomBorder arguement">内置方法</h2>
    <ul class="block">
        <li>
            <h4 class="arguement">of_base_error_writeLog::lastError($clean = false)<span>获取最后一次错误</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">clean<span>bool</span></div>
                true=清除错误信息, false=读取错误信息
            </div>
            <pre>&lt;?php
of_base_error_writeLog::lastError(true);     //清除错误
...                                          //执行一些代码
of_base_error_writeLog::lastError(false);    //读取错误, <font color="red">无错误为 null</font>, 结构为 {
    &#039;logType&#039;            : 错误类型,
    &#039;environment&#039;        : {
        &#039;code&#039;           : 错误码,
        &#039;info&#039;           : 错误信息,
        &#039;file&#039;           : 错误文件,
        &#039;line&#039;           : 错误行数,
        &#039;debugBacktrace&#039; : 错误回溯
    }
}</pre>
        </li>
    </ul>
    <h2 id="customError" class="bottomBorder arguement">自定错误</h2>
    <ul class="block">
        <li>
            <h4 class="arguement">of::event(&#039;of::error&#039;, true, 异常对象或错误数组)<span>自定义错误或异常</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">clean<span>bool</span></div>
                true=清除错误信息, false=读取错误信息
            </div>
            <pre>&lt;?php
/**
 * 记录异常日志并不会影响后代码执行
 */
try {
    throw new Exception(&quot;Demo exception&quot;);      //抛出异常
} catch (Exception $e) {
    of::event(&#039;of::error&#039;, true, $e);           //记录错误
}

/**
 * 自定义错误结构 : {
 *   &quot;code&quot; : 错误代码, 默认 E_USER_NOTICE
 *   &quot;info&quot; : 错误描述, 默认 &quot;Unknown error&quot;
 *   &quot;file&quot; : 文件路径, 默认 代码触发文件
 *   &quot;line&quot; : 错误行数, 默认 代码触发行数
 * }
 */
of::event(&#039;of::error&#039;, true, array(
    &#039;code&#039; =&gt; E_USER_WARNING,
    &#039;info&#039; =&gt; &#039;Demo error&#039;,
    &#039;file&#039; =&gt; &#039;/var/www/errorFile.php&#039;,
    &#039;line&#039; =&gt; 12
));
</pre>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">错误回调</h2>
    <ul class="block">
        <li>
            <h4 class="arguement">of_base_error_writeLog::error<span>发生错误时触发</span></h4>
            <pre>&lt;?php
/**
 *  回调函数接收的参数($params) {
 *      &quot;type&quot; : 错误来源, 其中一个(js, php, sql)
 *      &quot;data&quot; : 错误信息 {
 *          &#039;errorType&#039;   : 错误类型(sqlError, exception, error)
 *          &#039;environment&#039; : 错误体,包括环境,错误细节,回溯 {
 *              &#039;type&#039;    : php=错误级别, sql=错误码及说明
 *              &#039;info&#039;    : php=错误描述, sql=错误sql
 *              &#039;file&#039;    : 定位-&gt;路径
 *              &#039;line&#039;    : 定位-&gt;行数
 *              &#039;envVar&#039;  : 环境变量 {
 *                  &#039;_GET&#039;     : 对应超全局变量
 *                  &#039;_POST&#039;    : 对应超全局变量
 *                  &#039;_COOKIE&#039;  : 对应超全局变量
 *                  &#039;_SESSION&#039; : 对应超全局变量
 *                  &#039;_SERVER&#039;  : 对应超全局变量
 *                  &#039;_REQUEST&#039; : 对应超全局变量
 *                  &#039;iStream&#039;  : 原始请求输入流
 *              }
 *              &#039;backtrace&#039; : 回溯信息,js没有 {}
 *          }
 *          &#039;time&#039;        : 生成时间戳
 *      }
 *  }
 */
function errorCallback($params) {
    print_r($params);
}
of::event(&#039;of_base_error_writeLog::error&#039;, &#039;errorCallback&#039;);</pre>
        </li>
    </ul>
</div>