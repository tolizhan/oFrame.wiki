<div class="title">
    <h1>怎么使用 Composer 依赖管理工具</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        Composer的使用
    </h2>
    <div class="block">
        <h4 class="arguement">环境准备</h4>
        <ol>
            <li>准备一个 php &gt;= 5.3 运行环境</li>
            <li>将 php 命令设置到环境变量中</li>
        </ol>
        <h4 class="arguement">开启工具</h4>
        <ol>
            <li>进入&quot;项目目录/include/composer&quot;中</li>
            <li>编辑 /composer.json 集成所需扩展</li>
            <li>执行命令 composer update 进行安装</li>
            <li>打开 框架配置, 修改 preloaded 项</li>
            <li>加上 &quot;include_composer_vendor_autoload&quot; <a href="gettingStarted-config#preloaded">预加载项</a></li>
            <li>使用时无需单独加载 vendor/autoload.php</li>
        </ol>
        <h4 class="arguement">常规命令</h4>
        <ol>
            <li>composer list  列出所有可用的命令</li>
            <li>composer install  读取composer.json内容，解析依赖关系，安装依赖包到vendor目录下</li>
            <li>composer update package/name 更新最新的依赖关系到compsoer.lock文件，解析最新的依赖关系并且写入composer.lock文件</li>
            <li>composer search package/name 搜索包，packagename替换为你想查找的包名称</li>
            <li>composer require package/name 添加对packagename的依赖，packagename可修改为你想要的包名称</li>
            <li>composer show -all package/name 显示包的相关信息</li>
            <li>composer self-update 更新 composer.phar文件自身</li>
            <li>composer dump-autoload 优化自动加载</li>
            <li>composer dump-autoload --optimize 优化自动加载</li>
            <li>composer command --help 以上所有命令都可以添加 --help选项查看帮助信息</li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        Composer的演示
    </h2>
    <div class="block">
        <h4 class="arguement">编辑composer配置 /composer.json</h4>
        <pre>
{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;autoload&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;files&quot;:&nbsp;[]
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&quot;require&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;monolog/monolog&quot;:&nbsp;&quot;1.0.*&quot;
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&quot;repositories&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;packagist&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;:&nbsp;&quot;composer&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;url&quot;:&nbsp;&quot;https://packagist.phpcomposer.com&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        <h4 class="arguement">初始化 composer</h4>
        <pre>命令行执行:&nbsp;composer&nbsp;update</pre>
        <h4 class="arguement">修改框架配置 config.php</h4>
        <pre>
&lt;?php
//仅在&nbsp;preloaded&nbsp;项中添加&nbsp;include_composer_vendor_autoload&nbsp;便可
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;...,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;preloaded&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//加载&nbsp;composer
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;include_composer_vendor_autoload&#039;
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;...
)</pre>
        <h4 class="arguement">项目根目录创建 test.php</h4>
        <pre>
&lt;?php
//加载核心
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//输出类名
echo&nbsp;get_class(new&nbsp;Monolog\Logger(&#039;name&#039;));&nbsp;&nbsp;&nbsp;&nbsp;//Monolog\Logger</pre>
    </div>
    <h2 class="bottomBorder arguement">
        Composer的介绍
        <span class="fontSize"><a href="https://www.cnblogs.com/52fhy/p/5246013.html" target="_blank">原文地址</a></span>
    </h2>
    <div class="block">
        <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/FAQ/composer_use.png" style="width: 100%;">
    </div>
</div>