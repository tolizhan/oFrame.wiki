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
                <a href="gettingStarted-error" target="_blank">错误日志</a>: 
                用于查看系统过往运行中产生的错误
                框架路径/?c=of_base_error_tool
            </li>
            <li>
                <a href="gettingStarted-htmlTpl" target="_blank">清除模版</a>: 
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
            <li>
                <a href="helpManual-testing" target="_blank">回归测试</a>: 
                用于测试用例的管理与日志查看
                框架路径/?c=of_base_test_tool
            </li>
        </ol>
        <h4 class="arguement">生产模式下访问的方式</h4>
        <ol>
            <li>直接访问管理界面会提示: &quot;Access denied: production mode.&quot;</li>
            <li>需要使 $_REQUEST 和 $_SERVER[&#039;HTTP_REFERER&#039;] 中的 &quot;__OF_DEBUG__参数&quot; == &quot;框架配置_of.debug&quot; 时, 切换到开发模式并访问</li>
            <li><font color="red">例如: _of.debug 为 &quot;abc&quot; 时, 那么 $_GET[&#039;__OF_DEBUG__&#039;] == &#039;abc&#039;时, 可以访问</font></li>
        </ol>
    </div>
</div>