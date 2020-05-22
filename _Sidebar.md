<ul title="OF 框架">
    <li>
        <div>入门指引</div>
        <ul>
            <li><a href="gettingStarted-preface"><div>序言</div><div>轻量级核心开发框架</div></a></li>
            <li><a href="gettingStarted-deploy"><div>部署说明</div><div>框架部署及简单介绍</div></a></li>
            <li><a href="gettingStarted-introduction"><div>入门演示</div><div>正式部署后的演示实例</div></a></li>
            <li><a href="gettingStarted-config"><div>配置文件</div><div>配置参数的写法和定义规则</div></a></li>
            <li><a href="gettingStarted-Lphp"><div>php L类</div><div>是框架辅助类</div></a></li>
            <li><a href="gettingStarted-L.js"><div>js L对象</div><div>是js端封装包</div></a></li>
            <li><a href="gettingStarted-pageTable"><div>分页列表</div><div>服务端常用方法之一</div></a></li>
            <li><a href="gettingStarted-language"><div>多语言包</div><div>通过对接加载不同语言</div></a></li>
            <li><a href="gettingStarted-demo"><div>综合演示</div><div>了解程序开发流程</div></a></li>
        </ul>
    </li>
    <li>
        <div>疑难解答</div>
        <ul>
            <li><a href="FAQ-issue"><div>部署时会遇到的那些常见问题</div><div>简单却容易忽视</div></a></li>
            <li><a href="FAQ-management"><div>框架内置有哪些管理界面</div><div>生产模式进入界面需用 __OF_DEBUG__</div></a></li>
            <li><a href="FAQ-architect"><div>如何定制不同的架构模式</div><div>通过配置入口文件中调度方法的参数即可</div></a></li>
            <li><a href="FAQ-namespace"><div>如何面向命名空间开发</div><div>of_xx 类可以按照命名空间方式调用</div></a></li>
            <li><a href="FAQ-ofDebug"><div>如何设置不同的部署模式</div><div>通过_of.debug设置 开发,测试,生产 模式</div></a></li>
            <li><a href="FAQ-control"><div>为什么控制层类文件要返回true</div><div>这是防止非法访问的方法之一</div></a></li>
            <li><a href="helpManual-xssFilter"><div>为什么传到视图层的变量会被编码</div><div>这是因为 XSS 安全防范的原因</div></a></li>
            <li><a href="FAQ-sqlBuilder"><div>为什么框架没有SQL构造器</div><div>因常规方案牺牲了性能又未很好解决问题</div></a></li>
            <li><a href="helpManual-sso"><div>如何快速开发用户及权限管理功能</div><div>单点登录(SSO)模块因此而存在</div></a></li>
            <li><a href="FAQ-baseExtends"><div>怎么在系统的基础上扩展底层功能</div><div>三点: 扩展开发, 预先加载, 底层钩子</div></a></li>
            <li><a href="FAQ-composer"><div>怎么使用 Composer 依赖管理工具</div><div>框架已集成, 默认关闭状态</div></a></li>
        </ul>
    </li>
    <li>
        <div>组件使用</div>
        <ul>
            <li><a href="components-common"><div>常用方法</div><div>一些经常使用的功能</div></a></li>
            <li><a href="components-hParse"><div>HTML解析</div><div>使php可以用jQuery方式来操作html字符串</div></a></li>
            <li><a href="components-csv"><div>CSV 操作</div><div>对csv生成及解析的封装</div></a></li>
            <li><a href="components-kv"><div>Key-Value</div><div>K-V 数据存储</div></a></li>
            <li><a href="components-mq"><div>消息队列</div><div>消息队列封装</div></a></li>
            <li><a href="components-timer"><div>计划任务</div><div>定时异步执行函数</div></a></li>
            <li><a href="components-disk"><div>磁盘封装</div><div>关于磁盘操作的方法</div></a></li>
            <li><a href="components-net"><div>网络封装</div><div>关于网络通信的方法</div></a></li>
            <li><a href="components-str"><div>文本封装</div><div>关于字符串的操作方法</div></a></li>
            <li><a href="components-data"><div>数据封装</div><div>关于数据结构的操作方法</div></a></li>
        </ul>
    </li>
    <li>
        <div>集成插件</div>
        <ul>
            <li><a href="integrated-structure"><div>了解插件</div><div>集成了一些实用的第三方工具</div></a></li>
            <li><a href="integrated-phpAddin"><div>PHP插件</div><div>PHP调用的第三方工具</div></a></li>
            <li><a href="integrated-bsui"><div>UI 集成</div><div>兼容 IE6+ 的 bootstrap v3</div></a></li>
            <li><a href="integrated-echarts"><div>图表插件</div><div>echarts</div></a></li>
            <li><a href="integrated-wDate"><div>日期插件</div><div>wDate</div></a></li>
            <li><a href="integrated-zTree"><div>树形插件</div><div>zTree</div></a></li>
            <li><a href="integrated-oUpload"><div>上传插件</div><div>oUpload</div></a></li>
            <li><a href="integrated-oFill"><div>数据填充</div><div>oFill</div></a></li>
            <li><a href="integrated-ofPlayer"><div>播放器</div><div>ofplayer</div></a></li>
            <li><a href="integrated-oEditor"><div>富文本</div><div>oEdit</div></a></li>
            <li><a href="integrated-tip"><div>操作提示</div><div>tip</div></a></li>
            <li><a href="integrated-oDialogDiv"><div>弹出层</div><div>oDialogDiv</div></a></li>
            <li><a href="integrated-oFileManager"><div>磁盘管理</div><div>oFileManager</div></a></li>
        </ul>
    </li>
    <li>
        <div>扩展开发</div>
        <ul>
            <li><a href="extension-structure"><div>了解扩展</div><div>了解扩展功能,定义及注意事项</div></a></li>
            <li><a href="extension-deploy"><div>语法规范</div><div>开发扩展的完整流程</div></a></li>
            <li><a href="extension-function"><div>内置方法</div><div>仅类对象可调的内置方法</div></a></li>
        </ul>
    </li>
    <li>
        <div>开发手册</div>
        <ul>
            <li><a href="helpManual-xssFilter"><div>XSS 防御</div><div>关于 XSS 安全说明</div></a></li>
            <li><a href="helpManual-sso"><div>单点登录</div><div>集用户和权限管理的用户中心</div></a></li>
            <li><a href="helpManual-tool"><div>工具封装</div><div>提供测试探针等方法</div></a></li>
            <li><a href="helpManual-htmlTpl"><div>模板引擎</div><div>以html规范开发的编译引擎</div></a></li>
            <li><a href="helpManual-error"><div>错误日志</div><div>记录php,js,sql详细的错误信息</div></a></li>
            <li><a href="helpManual-session"><div>框架会话</div><div>重写系统的session</div></a></li>
            <li><a href="helpManual-mysqlUpdate"><div>数据库升级</div><div>提供mysql数据和结构的备份恢复</div></a></li>
            <li><a href="helpManual-controller"><div>控制层核心</div><div>框架核心之一</div></a></li>
            <li><a href="helpManual-views"><div>视图层核心</div><div>框架核心之一</div></a></li>
            <li><a href="helpManual-dbLink"><div>数据库连接</div><div>提供数据库访问接口</div></a></li>
        </ul>
    </li>
</ul>