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
    &quot;type&quot;    : 交互类型,(&#039;GET&#039;)可以是 OPTIONS,GET,HEAD,POST,PUT,DELETE,TRACE
    &quot;data&quot;    : 报文主体数据(&#039;&#039;)
    &quot;header&quot;  : 自定义头信息(&#039;&#039;), 可数组[不换行头, ...]
    &quot;cookie&quot;  : cookie数据(&#039;&#039;),
    &quot;get&quot;     : get数据(&#039;&#039;), 
    &quot;post&quot;    : <font color="red">post数据,相当于type=POST, data=当期值(&#039;&#039;)</font>,
    &quot;file&quot;    : 上传文件,默认设置type=POST, 结构为 [{
        &quot;name&quot; : 附件字段名
        &quot;path&quot; : 文件磁盘路径, 设置 data 不用设置此值
        &quot;data&quot; : 文件二进制数据, 设置 path 时不用设置此值
        &quot;mime&quot; : 附件类型(&#039;application/octet-stream&#039;)
        &quot;head&quot; : 自定义头信息(&#039;&#039;), 可数组[不换行头, ...]
        &quot;file&quot; : 附件文件名, 默认使用 path 文件名或生成&#039;xx.bin&#039;
    }, ...]
    &quot;timeout&quot; : 超时时间(10s), 数字=连接超时, 数组=[连接超时(10), 响应超时(default_socket_timeout)],
    &quot;context&quot; : 配置上下文, 默认={
        &quot;ssl&quot; : 关闭 ssl 证书验证 {
            &quot;verify_peer_name&quot; : false
        }
    }
}</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">mode<span>boolean, string, array</span></div>
            false(默认) = 同步提交,<br>
            true        = 无结果异步提交,<br>
            回调结构    = 符合 of::callFunc 结构(不能带递资源参数), 接收请求的响应结果
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
/**
 * 回调或返回的结果结构
 * 失败时 : {state:false, errno:失败码, errstr:错误描述}
 * 成功时 : {state:true, header:响应头, response:响应数据}
 */

of_base_com_net::request(
    &#039;http://www.163.com/&#039;,                      //请求地址
    array(&#039;get&#039; =&gt; array(&#039;m&#039; =&gt; &#039;1&#039;)),          //get参数, 可以是数组也可以是字符串
    array(                                      //异步执行完将数据写入到磁盘上
        &#039;asCall&#039; =&gt; &#039;of_base_com_disk::file&#039;,
        &#039;params&#039; =&gt; array(ROOT_DIR . &#039;/demo.txt&#039;)
    )
);</pre>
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
$str = &quot;5\r\nabcde\r\n1\r\nf0&quot;;
echo of_base_com_net::dechunk($str);    //结果 abcdef, 失败返回 false</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_net::cookie($isArr = true)
        <span class="fontSize">辅助 request 设置读取请求站的cookie</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">config<span>array *为必填项</span></div>
            <pre class="block">{
    &quot;domain&quot; :*指定权限域名
    &quot;path&quot;   :*指定有效路径
    &quot;name&quot;   : empty=读取有效cookie, 字符串=设置cookie
    &quot;value&quot;  : null=删除name, 字符串=设置name
    &quot;expire&quot; : empty(默认)=不过期, value的过期时间格式
    &quot;encode&quot; : 是否对value进行 RFC 1738 编码,默认=true
}</pre>
        </li>
    </ul>
    <div class="block">
        <pre>
/**
 * <font color="red">默认 of_base_com_net::request 会操作此方法, 无需手动操作</font>
 */
of_base_com_net::cookie(array(       //设置 cookie
    &#039;domain&#039;  =&gt; &#039;www.baidu.com&#039;,
    &#039;path&#039;    =&gt; &#039;/&#039;,
    &#039;name&#039;    =&gt; &#039;name&#039;,
    &#039;value&#039;   =&gt; &#039;value&#039;
));
of_base_com_net::cookie(array(       //读取 cookie &quot;name=value&quot;
    &#039;domain&#039;  =&gt; &#039;www.baidu.com&#039;,
    &#039;path&#039;    =&gt; &#039;/&#039;
));</pre>
    </div>
</div>