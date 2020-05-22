<div class="title">
    <h1>如何设置不同的部署模式</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        框架支持 开发 测试 生产 三种部署模式
    </h2>
    <div class="block">
        <h4 class="arguement">三种模式的区别</h4>
        <ol>
            <li>开发模式: 以性能为代价来降低调试成本, 如: 输出错误信息, 实时编译模版等</li>
            <li>测试模式: 在不影响正常运行的前提下尽量降低调试成本, 如: 不会输出错误信息影响ajax, 依然会实时编译模版</li>
            <li>生产模式: 一切以正常运行及性能为大前提, 如: 不输出错误日志, 也不会实时编译模版</li>
        </ol>
        <h4 class="arguement">设置部署模式</h4>
        <ol>
            <li>通过框架配置 _of.debug 设置部署模式, true=开发模式; null=测试模式; false,字符串,不存在=生产模式</li>
            <li>通过$_REQUEST 和 $_SERVER[&#039;HTTP_REFERER&#039;] 中的 __OF_DEBUG__ 参数可以强制切换到开发模式</li>
            <li>只有 __OF_DEBUG__ == _of.debug 时, 才可以切换, 如: _of.debug 为 &quot;abc&quot; 时, _GEF[__OF_DEBUG__]须也为 &quot;abc&quot;</li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        关于切换开发模式的演示
    </h2>
    <div class="block">
        <h4 class="arguement">创建入口 /test.php</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;<font color="red">设置框架配置 _of.debug = false 时, 访问 /test.php?__OF_DEBUG__ 可切换 开发模式</font>
&nbsp;*&nbsp;<font color="red">设置框架配置 _of.debug = &#039;bcd&#039; 时, 访问 /test.php?__OF_DEBUG__=bcd 可切换 开发模式</font>
&nbsp;*&nbsp;<font color="red">通过设置 _GET, _POST, _COOKIE 的 __OF_DEBUG__ 值同样有效</font>
&nbsp;*/
//加载框架唯一入口
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

echo&nbsp;OF_DEBUG&nbsp;===&nbsp;true&nbsp;?&nbsp;&#039;开发模式&#039;&nbsp;:&nbsp;&#039;生产模式&#039;;
?&gt;
&lt;script&nbsp;src=&quot;script.php&quot;&gt;&lt;/script&gt;
</pre>
        <h4 class="arguement">创建入口 /test.php</h4>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;<font color="red">当访问 /test.php?__OF_DEBUG__ 时, 该文件通过 $_SERVER[&#039;HTTP_REFERER&#039;] 值同样可以切换到开发模式</font>
&nbsp;*/
//加载框架唯一入口
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

echo&nbsp;&#039;alert(&quot;&#039;,&nbsp;OF_DEBUG&nbsp;===&nbsp;true&nbsp;?&nbsp;&#039;开发模式&#039;&nbsp;:&nbsp;&#039;生产模式&#039;,&nbsp;&#039;&quot;);&#039;;
</pre>
    </div>
</div>