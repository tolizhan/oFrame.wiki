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
        如何解决异步起不来或很快停止的问题
    </h2>
    <div class="block">
        一, 生产环境建议: 配置php环境变量关闭安全模式且启用popen方法, 注意版本号对应
        <pre>of_base_com_net::isCli();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//返回&nbsp;true&nbsp;则设置成功</pre>
        二, Apache开发环境建议: httpd.conf配置足够长的超时时间
        <pre>
FcgidIOTimeout&nbsp;864000
FcgidBusyTimeout&nbsp;864000</pre>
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
        <pre>linux&nbsp;查看异步进程&nbsp;printf&nbsp;&#039;%b\n\n&#039;&nbsp;$(ps&nbsp;aux&nbsp;--sort&nbsp;-rss&nbsp;|&nbsp;grep&nbsp;\\.php&nbsp;|&nbsp;sed&nbsp;&#039;s/&nbsp;/%20/g;s/%/\\x/g&#039;)</pre>
    </div>
    <h2 class="bottomBorder">
        如何发现潜在问题
    </h2>
    <div class="block">
        <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/FAQ/issue_perf.png" width="100%">
        <ol>
            <li>打开 <a href="FAQ-management">计划任务控制台</a>, 检查如上页面信息</li>
            <li>&quot;_ofSelf&quot;K-V服务负载过高: 如果控制台页面加载速度慢(如concurrent&lt;10000时, 加载时间&gt;1s为慢), 那么可检查CPU或慢日志</li>
            <li>&quot;_ofSelf&quot;K-V服务异常改写: 若prevSort比nodeSort数字小且不为-1, 可能是_ofSelf的K-V被第三系统改写的问题</li>
            <li>系统异常重启: 若nodeTime与部署时间差距较大, 可能是当前主机的系统异常重启</li>
            <li>分布环境异常: 若sortTime与nodeTime差距较大, 可能是其它节点或&quot;_ofSelf&quot;服务异常</li>
        </ol>
    </div>
    <h2 id="scaling" class="bottomBorder">
        如何提升系统性能
    </h2>
    <div class="block">
        <ol>
            <li>配置多个系统副本, OF_DATA目录共享, <a href="gettingStarted-config#ofConfig">配置 &quot;_of.nodeName&quot; 区分不同副本</a></li>
            <li>将所有 <a href="components-kv">kv 配置成非files模式</a>, 如redis分布式模式, 注意 default 和 _ofSelf 有默认配置, <font color="red">注意: &quot;_ofSelf&quot;为框架是使用, 不同系统不能共用存储</font></li>
            <li>切换数据锁, 如<a href="components-data#lock">配置 _of.com.data.lock 挂载多个磁盘</a></li>
            <li>使用分布式数据库, 如<a href="gettingStarted-deploy#db">TIDB</a></li>
            <li>消息队列使用非MySQL方式, 如<a href="components-mq">redis方式</a></li>
            <li>减少不必要 SESSION 生成, 如serv层的API, 可以<a href="helpManual-session">通过 _of.session.autoStart 配置</a></li>
            <li>SESSION切到非files模式, 如kv<a href="components-data#lock">(依赖数据锁)</a>或db(不依赖磁盘), 也可用cookie绑定将files分布式独立存储</li>
            <li>动态计划任务切换到db模式, <a href="components-timer">配置_of.com.timer.task</a></li>
        </ol>
        <pre class="box">
40000
lock&nbsp;single&nbsp;local:&nbsp;0.4s
lock&nbsp;single&nbsp;minio-goofys:&nbsp;20.91s
lock&nbsp;single&nbsp;cephfs:&nbsp;17.74s
lock&nbsp;single&nbsp;nfs-memory:&nbsp;25.87s
lock&nbsp;single&nbsp;nfs-disk:&nbsp;22.35s
lock&nbsp;single&nbsp;redis-RDB+AOF:&nbsp;16.44s
lock&nbsp;single&nbsp;redis-none:&nbsp;16.29s

40000
lock&nbsp;rand&nbsp;local:&nbsp;5.09s
lock&nbsp;rand&nbsp;minio-goofys:&nbsp;345.47s
lock&nbsp;rand&nbsp;cephfs:&nbsp;37.57s
lock&nbsp;rand&nbsp;nfs-memory:&nbsp;167.46s
lock&nbsp;rand&nbsp;nfs-disk:&nbsp;27.59s
lock&nbsp;rand&nbsp;redis-RDB+AOF:&nbsp;40.48s
lock&nbsp;rand&nbsp;redis-none:&nbsp;8.15s

10000
write&nbsp;single&nbsp;local:&nbsp;0.79s
write&nbsp;single&nbsp;minio-goofys:&nbsp;93.62s
write&nbsp;single&nbsp;cephfs:&nbsp;46.25s
write&nbsp;single&nbsp;nfs-memory:&nbsp;27.63s
write&nbsp;single&nbsp;nfs-disk:&nbsp;8.85s

100000
read&nbsp;single&nbsp;local:&nbsp;0.87s
read&nbsp;single&nbsp;minio-goofys:&nbsp;38.35s
read&nbsp;single&nbsp;cephfs:&nbsp;1.16s
read&nbsp;single&nbsp;nfs-memory:&nbsp;3.27s
read&nbsp;single&nbsp;nfs-disk:&nbsp;2.89s

40000
delete&nbsp;batch&nbsp;local:&nbsp;0.43s
delete&nbsp;batch&nbsp;minio-goofys:&nbsp;60.02s
delete&nbsp;batch&nbsp;cephfs:&nbsp;25.51s
delete&nbsp;batch&nbsp;nfs-memory:&nbsp;14.73s
delete&nbsp;batch&nbsp;nfs-disk:&nbsp;13.4s</pre>
    </div>
</div>