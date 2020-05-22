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
#开启 mod_headers 模块
LoadModule headers_module modules/mod_headers.so

#禁止css与js文件浏览器缓存
&lt;FilesMatch &quot;\.(css|js)$&quot;&gt;
    header set Cache-Control &quot;max-age=0, no-cache&quot;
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
ini_set(&#039;default_socket_timeout&#039;, 60);

//CURL 响应超时(60s)
curl_setopt($ch, CURLOPT_TIMEOUT, 60);

//file_get_contents 响应超时(60s)
file_get_contents(URL, false, stream_context_create(array(
    &#039;http&#039; =&gt; array(
        &#039;timeout&#039; =&gt; 60
    )
)));

//推荐 <a href="../components/net.md">of_base_com_net::request</a> 默认default_socket_timeout超时设置
of_base_com_net::request(URL);</pre>
        三, 上述无效时, 添加&quot;调试代码&quot;, 记录每个节点位置, 再分析排查
        <pre>linux 通过 ps -ef |grep index.php 查看异步进程</pre>
    </div>
</div>