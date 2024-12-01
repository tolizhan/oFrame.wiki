<div class="title">
    <h1>错误日志</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">使用日志</h2>
    <div class="block">
        <ol>
            <li>框架配置preloaded加入&quot;of_base_error_writeLog&quot;启动</li>
            <li>开发模式时, 产生错误会有明显的提示</li>
            <li>生产模式时, 加$_REQUEST[&#039;__of_DEBUG__&#039;]参数强制显示错误,如 /index.php?c=xx&amp;<font color="red">__OF_DEBUG__</font></li>
            <li>访问 <font color="red">框架目录(如:/include/of)/index.php?c=of_base_error_tool</font> 来查阅以往错误的详细信息</li>
            <li>修改框架配置 _of.error.xxx = false 禁用对应日志的记录</li>
            <li><font color="red">在SQL死锁时, 会尝试使用 PROCESS 权限, 读取死锁日志</font></li>
            <li>调用 of::event(&#039;of::error&#039;, true, 异常对象或错误数组) 来自定异常或错误</li>
        </ol>
        <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/error.png">
    </div>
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
&nbsp;*&nbsp;默认框架会记录产生的错误及异常
&nbsp;*/
trigger_error(&quot;A&nbsp;custom&nbsp;error&nbsp;has&nbsp;been&nbsp;triggered&quot;);
throw&nbsp;new&nbsp;Exception(&quot;Value&nbsp;must&nbsp;be&nbsp;1&nbsp;or&nbsp;below&quot;);

/**
&nbsp;*&nbsp;主动记录异常日志并不会影响后代码执行
&nbsp;*/
try&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;throw&nbsp;new&nbsp;Exception(&quot;Demo&nbsp;exception&quot;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//抛出异常
}&nbsp;catch&nbsp;(Exception&nbsp;$e)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;of::event(&#039;of::error&#039;,&nbsp;true,&nbsp;$e);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//记录错误
}

/**
&nbsp;*&nbsp;自定义错误结构&nbsp;:&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&quot;memo&quot;&nbsp;:&nbsp;<font color="red">作备忘录, 默认 false=正常抛出错误, true=不算错误仅存日志, str=指定备忘类型</font>
&nbsp;*&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;:&nbsp;<font color="red">错误类型, 字符串类型, 不与&quot;memo&quot;同用</font>
&nbsp;*&nbsp;&nbsp;&nbsp;&quot;code&quot;&nbsp;:&nbsp;错误代码,&nbsp;默认&nbsp;E_USER_NOTICE
&nbsp;*&nbsp;&nbsp;&nbsp;&quot;info&quot;&nbsp;:&nbsp;错误描述,&nbsp;默认&nbsp;&quot;Unknown&nbsp;error&quot;
&nbsp;*&nbsp;&nbsp;&nbsp;&quot;file&quot;&nbsp;:&nbsp;文件路径,&nbsp;默认&nbsp;代码触发文件
&nbsp;*&nbsp;&nbsp;&nbsp;&quot;line&quot;&nbsp;:&nbsp;错误行数,&nbsp;默认&nbsp;代码触发行数
&nbsp;*&nbsp;}
&nbsp;*/
of::event(&#039;of::error&#039;,&nbsp;true,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;memo&#039;&nbsp;=&gt;&nbsp;&#039;__DEBUG__&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;code&#039;&nbsp;=&gt;&nbsp;E_USER_WARNING,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;info&#039;&nbsp;=&gt;&nbsp;&#039;Debug&nbsp;error&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;file&#039;&nbsp;=&gt;&nbsp;__FILE__,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;line&#039;&nbsp;=&gt;&nbsp;__LINE__
));
</pre>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">内置方法</h2>
    <ul class="block">
        <li>
            <h4 class="arguement">of::work(&#039;error&#039;, $read = true);<span>获取最后一次基本错误信息</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">read<span>bool</span></div>
                true=读取错误信息, false=清除错误信息
            </div>
            <pre>&lt;?php
/**
&nbsp;*&nbsp;of_base_error_writeLog未启动也可以使用&nbsp;<a href="helpManual-controller#work">详见of::work</a>
&nbsp;*&nbsp;}
&nbsp;*/
of::work(&#039;error&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//读取错误,&nbsp;<font color="red">无错误为 null</font>,&nbsp;有错误返回&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;code&quot;&nbsp;:&nbsp;编码,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;info&quot;&nbsp;:&nbsp;错误,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;file&quot;&nbsp;:&nbsp;路径,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;line&quot;&nbsp;:&nbsp;行数,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;}
of::work(&#039;error&#039;,&nbsp;false);&nbsp;&nbsp;&nbsp;//清除错误</pre>
        </li>
        <li>
            <h4 class="arguement">of_base_error_writeLog::lastError($clean = false)<span>获取最后一次详细错误信息</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">clean<span>bool</span></div>
                true=清除错误信息, false=读取错误信息
            </div>
            <pre>&lt;?php
of_base_error_writeLog::lastError(false);&nbsp;&nbsp;&nbsp;&nbsp;//读取错误,&nbsp;<font color="red">无错误为 null</font>,&nbsp;结构为&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&#039;logType&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;错误类型,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;environment&#039;&nbsp;&nbsp;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;code&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;错误码,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;info&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;错误信息,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;file&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;错误文件,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;line&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;错误行数,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;backtrace&#039;&nbsp;:&nbsp;错误回溯&nbsp;{}
&nbsp;&nbsp;&nbsp;&nbsp;}
}
of_base_error_writeLog::lastError(true);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//清除错误</pre>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">错误回调</h2>
    <ul class="block">
        <li>
            <h4 class="arguement">of_base_error_writeLog::error<span>发生错误时触发</span></h4>
            <pre>&lt;?php
/**
&nbsp;*&nbsp;&nbsp;回调函数接收的参数($params)&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;:&amp;错误来源,&nbsp;其中一个(js,&nbsp;php,&nbsp;sql)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&amp;错误信息&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;errorType&#039;&nbsp;&nbsp;&nbsp;:&nbsp;错误类型(sqlError,&nbsp;exception,&nbsp;error)
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;environment&#039;&nbsp;:&nbsp;错误体,包括环境,错误细节,回溯&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;type&#039;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;php=错误级别,&nbsp;sql=错误码及说明
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;info&#039;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;php=错误描述,&nbsp;sql=错误sql
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;file&#039;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;定位-&gt;路径
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;line&#039;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;定位-&gt;行数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;envVar&#039;&nbsp;&nbsp;:&nbsp;环境变量&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;_GET&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;对应超全局变量
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;_POST&#039;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;对应超全局变量
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;_COOKIE&#039;&nbsp;&nbsp;:&nbsp;对应超全局变量
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;_SESSION&#039;&nbsp;:&nbsp;对应超全局变量
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;_SERVER&#039;&nbsp;&nbsp;:&nbsp;对应超全局变量
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;_REQUEST&#039;&nbsp;:&nbsp;对应超全局变量
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;iStream&#039;&nbsp;&nbsp;:&nbsp;原始请求输入流
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;backtrace&#039;&nbsp;:&nbsp;回溯信息,js没有&nbsp;{}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;time&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;生成时间戳
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*&nbsp;&nbsp;}
&nbsp;*/
function&nbsp;errorCallback($params)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;print_r($params);
&nbsp;&nbsp;&nbsp;&nbsp;//返回true时,&nbsp;框架不记录日志
&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;true;
}
of::event(&#039;of_base_error_writeLog::error&#039;,&nbsp;&#039;errorCallback&#039;);</pre>
        </li>
    </ul>
</div>