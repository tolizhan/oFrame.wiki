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
    <h2 class="bottomBorder">
        服务器如何禁止浏览器的内存(from memory cache)与磁盘(rom disk cache)缓存
    </h2>
    <div class="block">
        设置响应头 Cache-Control 为 no-cache 便可, 如: apache 配置方法
        <pre>
#开启&nbsp;mod_headers&nbsp;模块
LoadModule&nbsp;headers_module&nbsp;modules/mod_headers.so

#禁止css与js文件浏览器缓存
&lt;FilesMatch&nbsp;&quot;\.(css|js)$&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;header&nbsp;set&nbsp;Cache-Control&nbsp;&quot;max-age=0,&nbsp;no-cache&quot;
&lt;/FilesMatch&gt;</pre>
    </div>
    <h2 class="bottomBorder">
        异步代码出现卡死该如何排查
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
        <pre>linux&nbsp;通过&nbsp;ps&nbsp;-ef&nbsp;|&nbsp;grep&nbsp;index.php&nbsp;查看异步进程</pre>
    </div>
</div>