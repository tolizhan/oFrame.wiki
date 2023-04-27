<div class="title">
    <h1>部署时遇到的常见问题</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        data文件夹无法写入(框架配置_of.dataDir指向的文件夹)
    </h2>
    <div class="block">
        可以尝试 &quot;chmod -R 777 data&quot;, &quot;chown -R 用户 data&quot;, &quot;chgrp -R 用户组 data&quot; 来解决问题
    </div>
    <h2 class="bottomBorder">
        如何看到mysql死锁日志
    </h2>
    <div class="block">
        mysql 帐号分配 ROCESS 权限后, 框架会抓取死锁日志
    </div>
    <h2 class="bottomBorder">
        为什么通过 curl 或 of_base_com_net::request 访问网络慢
    </h2>
    <div class="block">
        在网络正常的情况可能是IP6的问题, 在 /etc/resolv.conf 加上 options single-request-reopen 参数
    </div>
    <h2 id="IO" class="bottomBorder">
        如何降低框架对网络磁盘的依赖
    </h2>
    <div class="block">
        <div>一, 将所有 <a href="components-kv">kv 配置成非files模式</a>, 如redis模式, 注意 default 和 _ofSelf 有默认配置</div>
        <div>二, 减少不必要 SESSION 生成, 如serv层的API, 可以<a href="helpManual-session">通过 _of.session.autoStart 配置</a></div>
        <div>三, SESSION切到非files模式, 如kv<a href="components-disk#lock">(轻度依赖磁盘)</a>或db(不依赖磁盘), 最好用cookie绑定将files分布式独立存储</div>
        <div>四, 动态计划任何切换到db模式, <a href="components-timer">_of.com.timer.task</a></div>
    </div>
    <h2 class="bottomBorder">
        如何禁止浏览器的内存(from memory cache)与磁盘(rom disk cache)缓存
    </h2>
    <div class="block">
        apache 配置方法
        <pre>
#开启&nbsp;mod_headers&nbsp;模块
LoadModule&nbsp;headers_module&nbsp;modules/mod_headers.so

#禁止css与js文件浏览器缓存
&lt;FilesMatch&nbsp;&quot;\.(css|js)(.*)$&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;header&nbsp;set&nbsp;Cache-Control&nbsp;&quot;max-age=0,&nbsp;no-cache&quot;
&lt;/FilesMatch&gt;</pre>
        Nginx 配置方法
        <pre>
server&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;#其它配置
&nbsp;&nbsp;&nbsp;&nbsp;...

&nbsp;&nbsp;&nbsp;&nbsp;#禁止css与js文件浏览器缓存
&nbsp;&nbsp;&nbsp;&nbsp;location&nbsp;~*&nbsp;\.(css|js)(.*)$&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#其它配置
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;root&nbsp;...

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;add_header&nbsp;Cache-Control&nbsp;&quot;max-age=0,&nbsp;no-cache&quot;;
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
    </div>
    <h2 class="bottomBorder">
        如何排查异步代码卡死问题
    </h2>
    <div class="block">
        一, 设置&quot;脚本超时&quot;排查代码死循环, 超时后错误日志中会提示代码位置
        <pre>set_time_limit(60);</pre>
        二, 为网络请求函数设置&quot;响应超时&quot;排查网络异常, &quot;脚本超时&quot;对&quot;响应超时&quot;无效
        <pre>
//不包含CURL的响应超时
ini_set(&#039;default_socket_timeout&#039;,&nbsp;60);

//CURL&nbsp;响应超时(60s)
curl_setopt($ch,&nbsp;CURLOPT_TIMEOUT,&nbsp;60);

//file_get_contents&nbsp;响应超时(60s)
file_get_contents(URL,&nbsp;false,&nbsp;stream_context_create(array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;http&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;timeout&#039;&nbsp;=&gt;&nbsp;60
&nbsp;&nbsp;&nbsp;&nbsp;)
)));

//推荐&nbsp;<a href="components-net">of_base_com_net::request</a>&nbsp;默认default_socket_timeout超时设置
of_base_com_net::request(URL);</pre>
        三, 上述无效时, 添加&quot;调试代码&quot;, 记录每个节点位置, 再分析排查
        <pre>linux&nbsp;查看异步进程&nbsp;printf&nbsp;&#039;%b\n\n&#039;&nbsp;$(ps&nbsp;-ef&nbsp;|&nbsp;grep&nbsp;index.php&nbsp;|&nbsp;sed&nbsp;&#039;s/&nbsp;/%20/g;s/%/\\x/g&#039;)</pre>
    </div>
</div>