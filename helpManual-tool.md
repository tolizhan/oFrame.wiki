<div class="title">
    <h1>工具封装</h1>
</div>
<div class="content">
    <h2 id="check" class="bottomBorder arguement">
        of_base_tool_test::check($class, $action)
        <span class="fontSize">单元测试时,校验接口数据结构</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">class<span>string</span></div>
            类名
        </li>
        <li>
            <div class="arguement bottomBorder">action<span>string</span></div>
            方法名
        </li>
    </ul>
    <div class="block">
        <pre>
/**
&nbsp;*&nbsp;标准验证结构&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;code&quot;&nbsp;:&nbsp;正整型,&nbsp;200&nbsp;成功,&nbsp;400&nbsp;请求参数类型校验失败,&nbsp;
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3xx&nbsp;半失败半成功,&nbsp;且有效
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4xx&nbsp;因请求参数导致的错误
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5xx&nbsp;因内部错误导致的问题
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;可扩展的数据数据
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;info&quot;&nbsp;:&nbsp;字符串的响应信息
&nbsp;*&nbsp;}
&nbsp;*/
//模拟GET,&nbsp;POST,&nbsp;COOKIE&nbsp;等数据
$_GET&nbsp;=&nbsp;array(&#039;size&#039;&nbsp;=&gt;&nbsp;&#039;1&#039;);
$error&nbsp;=&nbsp;of_base_tool_test::check(&#039;flow_ctrl_main&#039;,&nbsp;&#039;getMsgs&#039;);

if&nbsp;($error)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;print_r($error);
}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;无数据返回&#039;;
}
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_tool_test::profiling(&amp;$arg1 = null, $arg2 = null)
        <span class="fontSize">计算两点之间运行时间</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">$arg1<span>array</span></div>
            指定过去的的某一时间点与当前比较,默认上次运行该方法时间点
        </li>
        <li>
            <div class="arguement bottomBorder">$arg2<span>array,boolean</span></div>
            多功能参数,false=不做比较,将当前时间点引用到arg1变量(arg1不会作为上次时间点使用), true=做比较,将当前时间点引用到arg1变量(arg1不会作为上次时间点使用), 某一时间点=代替当前时间点,默认当前时间点
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
profiling();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//a,无输出
profiling();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//b,输出b-a时间区间
profiling($t_o,&nbsp;false);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//c,无输出,将当期时间点引用给$t
profiling($t_n,&nbsp;true);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//d,输出d-c时间区间,将当期时间点引用给
profiling($t_o,&nbsp;$t_n);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//输出d-c时间区间
</pre>
    </div>
</div>