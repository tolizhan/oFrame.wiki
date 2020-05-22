<ul title="OF 框架">
    <li>
        <span>入门指引</span>
        <ul>
            <li><a href="gettingStarted/preface.html"><span>序言</span><span>轻量级核心开发框架</span></a></li>
            <li><a href="gettingStarted/deploy.html"><span>部署说明</span><span>框架部署及简单介绍</span></a></li>
            <li><a href="gettingStarted/introduction.html"><span>入门演示</span><span>正式部署后的演示实例</span></a></li>
            <li><a href="gettingStarted/config.html"><span>配置文件</span><span>配置参数的写法和定义规则</span></a></li>
            <li><a href="gettingStarted/Lphp.html"><span>php L类</span><span>是框架辅助类</span></a></li>
            <li><a href="gettingStarted/L.js.html"><span>js L对象</span><span>是js端封装包</span></a></li>
            <li><a href="gettingStarted/pageTable.html"><span>分页列表</span><span>服务端常用方法之一</span></a></li>
            <li><a href="gettingStarted/language.html"><span>多语言包</span><span>通过对接加载不同语言</span></a></li>
            <li><a href="gettingStarted/demo.html"><span>综合演示</span><span>了解程序开发流程</span></a></li>
        </ul>
    </li>
    <li>
        <span>疑难解答</span>
        <ul>
            <li><a href="FAQ/issue.html"><span>部署时会遇到的那些常见问题</span><span>简单却容易忽视</span></a></li>
            <li><a href="FAQ/management.html"><span>框架内置有哪些管理界面</span><span>生产模式进入界面需用 __OF_DEBUG__</span></a></li>
            <li><a href="FAQ/architect.html"><span>如何定制不同的架构模式</span><span>通过配置入口文件中调度方法的参数即可</span></a></li>
            <li><a href="FAQ/namespace.html"><span>如何面向命名空间开发</span><span>of_xx 类可以按照命名空间方式调用</span></a></li>
            <li><a href="FAQ/ofDebug.html"><span>如何设置不同的部署模式</span><span>通过_of.debug设置 开发,测试,生产 模式</span></a></li>
            <li><a href="FAQ/control.html"><span>为什么控制层类文件要返回true</span><span>这是防止非法访问的方法之一</span></a></li>
            <li><a href="helpManual/xssFilter.html"><span>为什么传到视图层的变量会被编码</span><span>这是因为 XSS 安全防范的原因</span></a></li>
            <li><a href="FAQ/sqlBuilder.html"><span>为什么框架没有SQL构造器</span><span>因常规方案牺牲了性能又未很好解决问题</span></a></li>
            <li><a href="helpManual/sso.html"><span>如何快速开发用户及权限管理功能</span><span>单点登录(SSO)模块因此而存在</span></a></li>
            <li><a href="FAQ/baseExtends.html"><span>怎么在系统的基础上扩展底层功能</span><span>三点: 扩展开发, 预先加载, 底层钩子</span></a></li>
            <li><a href="FAQ/composer.html"><span>怎么使用 Composer 依赖管理工具</span><span>框架已集成, 默认关闭状态</span></a></li>
        </ul>
    </li>
    <li>
        <span>组件使用</span>
        <ul>
            <li><a href="components/common.html"><span>常用方法</span><span>一些经常使用的功能</span></a></li>
            <li><a href="components/hParse.html"><span>HTML解析</span><span>使php可以用jQuery方式来操作html字符串</span></a></li>
            <li><a href="components/csv.html"><span>CSV 操作</span><span>对csv生成及解析的封装</span></a></li>
            <li><a href="components/kv.html"><span>Key-Value</span><span>K-V 数据存储</span></a></li>
            <li><a href="components/mq.html"><span>消息队列</span><span>消息队列封装</span></a></li>
            <li><a href="components/timer.html"><span>计划任务</span><span>定时异步执行函数</span></a></li>
            <li><a href="components/disk.html"><span>磁盘封装</span><span>关于磁盘操作的方法</span></a></li>
            <li><a href="components/net.html"><span>网络封装</span><span>关于网络通信的方法</span></a></li>
            <li><a href="components/str.html"><span>文本封装</span><span>关于字符串的操作方法</span></a></li>
            <li><a href="components/data.html"><span>数据封装</span><span>关于数据结构的操作方法</span></a></li>
        </ul>
    </li>
    <li>
        <span>集成插件</span>
        <ul>
            <li><a href="integrated/structure.html"><span>了解插件</span><span>集成了一些实用的第三方工具</span></a></li>
            <li><a href="integrated/phpAddin.html"><span>PHP插件</span><span>PHP调用的第三方工具</span></a></li>
            <li><a href="integrated/bsui.html"><span>UI 集成</span><span>兼容 IE6+ 的 bootstrap v3</span></a></li>
            <li><a href="integrated/echarts.html"><span>图表插件</span><span>echarts</span></a></li>
            <li><a href="integrated/wDate.html"><span>日期插件</span><span>wDate</span></a></li>
            <li><a href="integrated/zTree.html"><span>树形插件</span><span>zTree</span></a></li>
            <li><a href="integrated/oUpload.html"><span>上传插件</span><span>oUpload</span></a></li>
            <li><a href="integrated/oFill.html"><span>数据填充</span><span>oFill</span></a></li>
            <li><a href="integrated/ofPlayer.html"><span>播放器</span><span>ofplayer</span></a></li>
            <li><a href="integrated/oEditor.html"><span>富文本</span><span>oEdit</span></a></li>
            <li><a href="integrated/tip.html"><span>操作提示</span><span>tip</span></a></li>
            <li><a href="integrated/oDialogDiv.html"><span>弹出层</span><span>oDialogDiv</span></a></li>
            <li><a href="integrated/oFileManager.html"><span>磁盘管理</span><span>oFileManager</span></a></li>
        </ul>
    </li>
    <li>
        <span>扩展开发</span>
        <ul>
            <li><a href="extension/structure.html"><span>了解扩展</span><span>了解扩展功能,定义及注意事项</span></a></li>
            <li><a href="extension/deploy.html"><span>语法规范</span><span>开发扩展的完整流程</span></a></li>
            <li><a href="extension/function.html"><span>内置方法</span><span>仅类对象可调的内置方法</span></a></li>
        </ul>
    </li>
    <li>
        <span>开发手册</span>
        <ul>
            <li><a href="helpManual/xssFilter.html"><span>XSS 防御</span><span>关于 XSS 安全说明</span></a></li>
            <li><a href="helpManual/sso.html"><span>单点登录</span><span>集用户和权限管理的用户中心</span></a></li>
            <li><a href="helpManual/tool.html"><span>工具封装</span><span>提供测试探针等方法</span></a></li>
            <li><a href="helpManual/htmlTpl.html"><span>模板引擎</span><span>以html规范开发的编译引擎</span></a></li>
            <li><a href="helpManual/error.html"><span>错误日志</span><span>记录php,js,sql详细的错误信息</span></a></li>
            <li><a href="helpManual/session.html"><span>框架会话</span><span>重写系统的session</span></a></li>
            <li><a href="helpManual/mysqlUpdate.html"><span>数据库升级</span><span>提供mysql数据和结构的备份恢复</span></a></li>
            <li><a href="helpManual/controller.html"><span>控制层核心</span><span>框架核心之一</span></a></li>
            <li><a href="helpManual/views.html"><span>视图层核心</span><span>框架核心之一</span></a></li>
            <li><a href="helpManual/dbLink.html"><span>数据库连接</span><span>提供数据库访问接口</span></a></li>
        </ul>
    </li>
</ul>