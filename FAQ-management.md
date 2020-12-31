<div class="title">
    <h1>框架内置有哪些管理界面</h1>
</div>
<div class="content">
    <div class="block">
        <h4 class="arguement">目前框架内部有七个管理界面</h4>
        <ol start="0">
            <li>
                综合管理: 
                会激活各模块(如计划任务),并显示控制台(保持__OF_DEBUG__状态)
                框架路径/index.php<font color="red">?__OF_DEBUG__=框架配置_of.debug的字符串</font>
            </li>
            <li>
                <a href="components-timer" target="_blank">计划任务</a>: 
                用于激活及查看框架计划任务
                框架路径/?c=of_base_com_timer
            </li>
            <li>
                <a href="components-mq" target="_blank">消息队列</a>: 
                用于激活及查看框架消息队列
                框架路径/?c=of_base_com_mq
            </li>
            <li>
                <a href="helpManual-error" target="_blank">错误日志</a>: 
                用于查看系统过往运行中产生的错误
                框架路径/?c=of_base_error_tool
            </li>
            <li>
                <a href="helpManual-htmlTpl" target="_blank">清除模版</a>: 
                用于清除模版编译缓存文件
                框架路径/?c=of_base_htmlTpl_tool
            </li>
            <li>
                <a href="extension-structure" target="_blank">扩展管理</a>: 
                用于打包,安装,卸载,维护扩展应用
                框架路径/?c=of_base_extension_tool
            </li>
            <li>
                <a href="gettingStarted-language" target="_blank">多语言包</a>: 
                用于创建,整理,翻译,备份语言包
                框架路径/?c=of_base_language_tool
            </li>
            <li>
                <a href="helpManual-sso" target="_blank">单点登录</a>: 
                用于管理用户及系统之间的权限关系
                框架路径/?c=of_base_sso_main
            </li>
        </ol>
        <h4 class="arguement">生产模式下访问的方式</h4>
        <ol>
            <li>直接访问管理界面会提示: &quot;Access denied: production mode.&quot;</li>
            <li>需要通过 $_REQUEST 和 $_SERVER[&#039;HTTP_REFERER&#039;] 中的 __OF_DEBUG__ 参数来切换到开发模式</li>
            <li>只有当框架配置 _of.debug == __OF_DEBUG__ 时, 才能访问, 如: <font color="red">_of.debug 为 &quot;abc&quot; 时, _REQUEST[__OF_DEBUG__]须也为 &quot;abc&quot;</font></li>
        </ol>
    </div>
</div>