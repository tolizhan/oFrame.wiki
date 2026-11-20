<div class="title">
    <h1>网络封装</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">
        &amp;of_base_com_net::request($url = null, $data = array(), $mode = false)
        <span class="fontSize">数据请求</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">url<span>string</span></div>
            请求的完整路径(非完整路径将用当前站数据填充)
        </li>
        <li>
            <div class="arguement bottomBorder">data<span>array</span></div>
            提交数据,含有如下结构的数组,其数据可以是字符串或数组
            <pre class="block">
{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;交互类型,(&#039;GET&#039;)可以是&nbsp;OPTIONS,GET,HEAD,POST,PUT,DELETE,TRACE
&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;报文主体数据(&#039;&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;&quot;header&quot;&nbsp;&nbsp;:&nbsp;自定义头信息(&#039;&#039;),&nbsp;可数组[不换行头,&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;&quot;cookie&quot;&nbsp;&nbsp;:&nbsp;cookie数据(&#039;&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;&quot;get&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;get数据(&#039;&#039;),&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&quot;post&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;<font color="red">post数据,相当于type=POST, data=当期值(&#039;&#039;)</font>,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;file&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;上传文件,默认设置type=POST,&nbsp;结构为&nbsp;[{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;:&nbsp;附件字段名
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;path&quot;&nbsp;:&nbsp;文件磁盘路径,&nbsp;设置&nbsp;data&nbsp;不用设置此值
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;:&nbsp;文件二进制数据,&nbsp;设置&nbsp;path&nbsp;时不用设置此值
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;mime&quot;&nbsp;:&nbsp;附件类型,&nbsp;设置Content-Type(&#039;application/octet-stream&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;head&quot;&nbsp;:&nbsp;自定义头信息(&#039;&#039;),&nbsp;可数组[不换行头,&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;file&quot;&nbsp;:&nbsp;附件文件名,&nbsp;默认使用&nbsp;path&nbsp;文件名或生成&#039;xx.bin&#039;
&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;...]
&nbsp;&nbsp;&nbsp;&nbsp;&quot;timeout&quot;&nbsp;:&nbsp;超时时间(10s),&nbsp;数字=连接超时,&nbsp;数组=[连接超时(10),&nbsp;响应超时(default_socket_timeout)],
&nbsp;&nbsp;&nbsp;&nbsp;&quot;context&quot;&nbsp;:&nbsp;配置上下文,&nbsp;默认={
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;proxy&quot;&nbsp;:&nbsp;代理配置&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;addr&quot;&nbsp;:&nbsp;代理地址,&nbsp;tcp://xxx:port
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;user&quot;&nbsp;:&nbsp;用户密码,&nbsp;user:password
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;ssl&quot;&nbsp;:&nbsp;关闭&nbsp;ssl&nbsp;证书验证&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;verify_peer_name&quot;&nbsp;:&nbsp;false
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&quot;save&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;将响应体保存到磁盘,&nbsp;下文件更省内存,&nbsp;设置后方法返回的response为&quot;&quot;
}</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">mode<span>boolean, string, array</span></div>
            <pre class="block">
false(默认)&nbsp;=&nbsp;同步请求
true&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;无结果异步请求
回调结构&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;异步请求回调符合&nbsp;of::callFunc&nbsp;结构(不能带资源参数),&nbsp;接收响应结果
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">若url为&quot;&quot;, 则仅触发回调不发生网络请求</font></pre>
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;回调或返回的结果结构,&nbsp;<font color="red">html状态码小于400算成功</font>
&nbsp;*&nbsp;失败时&nbsp;:&nbsp;{state:false,&nbsp;errno:失败码,&nbsp;errstr:错误描述}
&nbsp;*&nbsp;成功时&nbsp;:&nbsp;{state:true,&nbsp;header:响应头,&nbsp;response:响应数据}
&nbsp;*/

of_base_com_net::request(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;http://www.163.com/&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//请求地址
&nbsp;&nbsp;&nbsp;&nbsp;array(&#039;get&#039;&nbsp;=&gt;&nbsp;array(&#039;m&#039;&nbsp;=&gt;&nbsp;&#039;1&#039;)),&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//get参数,&nbsp;可以是数组也可以是字符串
&nbsp;&nbsp;&nbsp;&nbsp;array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//异步执行完将数据写入到磁盘上
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;asCall&#039;&nbsp;=&gt;&nbsp;&#039;of_base_com_disk::file&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array(ROOT_DIR&nbsp;.&nbsp;&#039;/demo.txt&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;)
);
of_base_com_net::request(&#039;http://www.163.com/&#039;,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;get&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;key&#039;&nbsp;=&gt;&nbsp;&#039;val&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//设置$_GET[&#039;key&#039;]&nbsp;=&nbsp;&#039;val&#039;
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;post&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;key&#039;&nbsp;=&gt;&nbsp;&#039;val&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//设置$_POST[&#039;key&#039;]&nbsp;=&nbsp;&#039;val&#039;
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;file&#039;&nbsp;=&gt;&nbsp;array(array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">此处是二维数组</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;name&#039;&nbsp;=&gt;&nbsp;&#039;key&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//上传文件$_FILES[&#039;key&#039;]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;data&#039;&nbsp;=&gt;&nbsp;&#039;val&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//设置$_FILES[&#039;key&#039;][&#039;tmp_name&#039;]文件内容
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;mime&#039;&nbsp;=&gt;&nbsp;&#039;application/json&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//设置$_FILES[&#039;key&#039;][&#039;type&#039;]&nbsp;=&nbsp;&#039;application/json&#039;
&nbsp;&nbsp;&nbsp;&nbsp;))
));</pre>
    </div>
    <h2 class="bottomBorder arguement">
        &amp;of_base_com_net::dechunk(&amp;$str)
        <span class="fontSize">解码chunk数据</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">str<span>string</span></div>
            指定解码字符串
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
$str&nbsp;=&nbsp;&quot;5\r\nabcde\r\n1\r\nf0&quot;;
echo&nbsp;of_base_com_net::dechunk($str);&nbsp;&nbsp;&nbsp;&nbsp;//结果&nbsp;abcdef,&nbsp;失败返回&nbsp;false</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_net::cookie($config, &amp;$cookie)
        <span class="fontSize">设置读取请求站的cookie, 读取时返回cookie格式字符串, 否则返回null</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">config<span>array</span></div>
            <pre class="block">cookie配置&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;domain&quot;&nbsp;:*指定权限域名
&nbsp;&nbsp;&nbsp;&nbsp;&quot;path&quot;&nbsp;&nbsp;&nbsp;:*指定有效路径
&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;&nbsp;&nbsp;&nbsp;:&nbsp;empty=读取有效cookie,&nbsp;字符串=设置cookie
&nbsp;&nbsp;&nbsp;&nbsp;&quot;value&quot;&nbsp;&nbsp;:&nbsp;null=删除name,&nbsp;字符串=设置name
&nbsp;&nbsp;&nbsp;&nbsp;&quot;expire&quot;&nbsp;:&nbsp;empty(默认)=不过期,&nbsp;value的过期时间格式
&nbsp;&nbsp;&nbsp;&nbsp;&quot;encode&quot;&nbsp;:&nbsp;是否对value进行&nbsp;RFC&nbsp;1738&nbsp;编码,默认=true
}</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">cookie<span>array|null</span></div>
            <pre class="block">上下文cookie列表&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;反转的域名&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;有效路径&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cookie键&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;value&quot;&nbsp;&nbsp;:&nbsp;cookie值
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;expire&quot;&nbsp;:&nbsp;过期时间戳
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        of_base_com_net::isCli()
        <span class="fontSize">是否支持执行php命令</span>
    </h2>
    <div class="block">
        <pre class="block">返回&nbsp;true=支持,&nbsp;false=不支持</pre>
    </div>
    <h2 id="netEvent" class="bottomBorder arguement">网络请求事件</h2>
    <div class="block">
        <h4 class="arguement bottomBorder">of_base_com_net::before<span>请求开始前触发</span></h4>
        <pre class="block">接收触发参数&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;:&amp;请求参数&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;交互类型(大写字符串)可以是&nbsp;OPTIONS,GET,HEAD,POST,PUT,DELETE,TRACE
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;报文主体数据(字符串)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;get&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;get数据(字符串)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;cookie&quot;&nbsp;&nbsp;:&nbsp;cookie数据(字符串)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;header&quot;&nbsp;&nbsp;:&nbsp;自定义头信息(字符串)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;timeout&quot;&nbsp;:&nbsp;[连接超时,&nbsp;响应超时]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;url&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;访问路径(字符串)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;oUrl&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;原始访问路径(字符串)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;其它调用调用参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        <h4 class="arguement bottomBorder">of_base_com_net::after<span>请求结束后触发</span></h4>
        <pre class="block">接收触发参数&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;:&amp;请求参数,&nbsp;同&quot;of_base_com_net::before事件&quot;结构
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;result&quot;&nbsp;:&amp;请求结果,&nbsp;同&quot;of_base_com_net::request&quot;响应结构
}</pre>
        <pre>&lt;?php
//请求前修改地址
of::event(&#039;of_base_com_net::before&#039;,&nbsp;function&nbsp;($p)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//修改访问地址<font color="red">(模拟代理)</font>
&nbsp;&nbsp;&nbsp;&nbsp;$p[&#039;params&#039;][&#039;url&#039;]&nbsp;=&nbsp;&#039;https://www.baidu.com/search/error.html&#039;;
});
//请求后修改结果
of::event(&#039;of_base_com_net::after&#039;,&nbsp;function&nbsp;($p)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//重试访问地址<font color="red">(模拟重试)</font>
&nbsp;&nbsp;&nbsp;&nbsp;$p[&#039;result&#039;][&#039;state&#039;]&nbsp;||&nbsp;$p[&#039;result&#039;]&nbsp;=&nbsp;of_base_com_net::request($p[&#039;params&#039;][&#039;url&#039;],&nbsp;$p[&#039;params&#039;]);
});

//模拟访问代理与重试
print_r(of_base_com_net::request(&#039;http://php.net/&#039;,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;post&#039;&nbsp;=&gt;&nbsp;array(&#039;a&#039;&nbsp;=&gt;&nbsp;1)
)));</pre>
    </div>
</div>