<ul title="OF 框架">
    <li>
        <span>入门指引</span>
        <ul>
            <li><a href="gettingStarted-preface"><span>了解框架</span><br><span>轻量级核心开发框架</span></a></li>
            <li><a href="gettingStarted-deploy"><span>部署说明</span><br><span>框架部署及简单介绍</span></a></li>
            <li><a href="gettingStarted-config"><span>配置文件</span><br><span>配置参数的写法和定义规则</span></a></li>
            <li><a href="gettingStarted-introduction"><span>入门演示</span><br><span>正式部署后的演示实例</span></a></li>
            <li><a href="gettingStarted-error"><span>错误日志</span><br><span>记录php,js,sql详细的错误信息</span></a></li>
            <li><a href="gettingStarted-Lphp"><span>php L类</span><br><span>是框架辅助类</span></a></li>
            <li><a href="gettingStarted-L.js"><span>js L对象</span><br><span>是js端封装包</span></a></li>
            <li><a href="gettingStarted-htmlTpl"><span>模板引擎</span><br><span>以html规范开发的编译引擎</span></a></li>
            <li><a href="gettingStarted-pageTable"><span>分页列表</span><br><span>服务端常用方法之一</span></a></li>
            <li><a href="gettingStarted-language"><span>多语言包</span><br><span>通过对接加载不同语言</span></a></li>
            <li><a href="gettingStarted-demo"><span>综合演示</span><br><span>了解程序开发流程</span></a></li>
        </ul>
    </li>
    <li>
        <span>疑难解答</span>
        <ul>
            <li><a href="FAQ-issue"><span>部署时会遇到的那些常见问题</span><br><span>简单却容易忽视</span></a></li>
            <li><a href="FAQ-management"><span>框架内置有哪些管理界面</span><br><span>生产模式进入界面需用 __OF_DEBUG__</span></a></li>
            <li><a href="FAQ-architect"><span>如何定制不同的架构模式</span><br><span>通过配置入口文件中调度方法的参数即可</span></a></li>
            <li><a href="FAQ-namespace"><span>如何面向命名空间开发</span><br><span>of_xx 类可以按照命名空间方式调用</span></a></li>
            <li><a href="FAQ-ofDebug"><span>如何设置不同的部署模式</span><br><span>通过_of.debug设置 开发,测试,生产 模式</span></a></li>
            <li><a href="FAQ-control"><span>为什么控制层类文件要返回true</span><br><span>这是防止非法访问的方法之一</span></a></li>
            <li><a href="helpManual-xssFilter"><span>为什么传到视图层的变量会被编码</span><br><span>这是因为 XSS 安全防范的原因</span></a></li>
            <li><a href="FAQ-sqlBuilder"><span>为什么框架没有SQL构造器</span><br><span>因常规方案牺牲了性能又未很好解决问题</span></a></li>
            <li><a href="helpManual-sso"><span>如何快速开发用户及权限管理功能</span><br><span>单点登录(SSO)模块因此而存在</span></a></li>
            <li><a href="FAQ-baseExtends"><span>怎么在系统的基础上扩展底层功能</span><br><span>三点: 扩展开发, 预先加载, 底层钩子</span></a></li>
            <li><a href="FAQ-composer"><span>怎么使用 Composer 依赖管理工具</span><br><span>框架已集成, 默认关闭状态</span></a></li>
        </ul>
    </li>
    <li>
        <span>组件使用</span>
        <ul>
            <li><a href="components-common"><span>常用方法</span><br><span>一些经常使用的功能</span></a></li>
            <li><a href="components-hParse"><span>HTML解析</span><br><span>使php可以用jQuery方式来操作html字符串</span></a></li>
            <li><a href="components-csv"><span>CSV 操作</span><br><span>对csv生成及解析的封装</span></a></li>
            <li><a href="components-kv"><span>Key-Value</span><br><span>K-V 数据存储</span></a></li>
            <li><a href="components-mq"><span>消息队列</span><br><span>消息队列封装</span></a></li>
            <li><a href="components-timer"><span>计划任务</span><br><span>定时异步执行函数</span></a></li>
            <li><a href="components-disk"><span>磁盘封装</span><br><span>关于磁盘操作的方法</span></a></li>
            <li><a href="components-net"><span>网络封装</span><br><span>关于网络通信的方法</span></a></li>
            <li><a href="components-str"><span>文本封装</span><br><span>关于字符串的操作方法</span></a></li>
            <li><a href="components-data"><span>数据封装</span><br><span>关于数据结构的操作方法</span></a></li>
        </ul>
    </li>
    <li>
        <span>集成插件</span>
        <ul>
            <li><a href="integrated-structure"><span>了解插件</span><br><span>集成了一些实用的第三方工具</span></a></li>
            <li><a href="integrated-phpAddin"><span>PHP插件</span><br><span>PHP调用的第三方工具</span></a></li>
            <li><a href="integrated-echarts"><span>图表插件</span><br><span>echarts</span></a></li>
            <li><a href="integrated-wDate"><span>日期插件</span><br><span>wDate</span></a></li>
            <li><a href="integrated-zTree"><span>树形插件</span><br><span>zTree</span></a></li>
            <li><a href="integrated-oUpload"><span>上传插件</span><br><span>oUpload</span></a></li>
            <li><a href="integrated-oFill"><span>数据填充</span><br><span>oFill</span></a></li>
            <li><a href="integrated-ofPlayer"><span>播放器</span><br><span>ofplayer</span></a></li>
            <li><a href="integrated-oEditor"><span>富文本</span><br><span>oEdit</span></a></li>
            <li><a href="integrated-tip"><span>操作提示</span><br><span>tip</span></a></li>
            <li><a href="integrated-oDialogDiv"><span>弹出层</span><br><span>oDialogDiv</span></a></li>
            <li><a href="integrated-oFileManager"><span>磁盘管理</span><br><span>oFileManager</span></a></li>
        </ul>
    </li>
    <li>
        <span>扩展开发</span>
        <ul>
            <li><a href="extension-structure"><span>了解扩展</span><br><span>了解扩展功能,定义及注意事项</span></a></li>
            <li><a href="extension-deploy"><span>语法规范</span><br><span>开发扩展的完整流程</span></a></li>
            <li><a href="extension-function"><span>内置方法</span><br><span>仅类对象可调的内置方法</span></a></li>
        </ul>
    </li>
    <li>
        <span>开发手册</span>
        <ul>
            <li><a href="helpManual-firewall"><span>访问限制</span><br><span>限制IP访问指定页面</span></a></li>
            <li><a href="helpManual-xssFilter"><span>XSS 防御</span><br><span>关于 XSS 安全说明</span></a></li>
            <li><a href="helpManual-tool"><span>工具封装</span><br><span>提供测试探针等方法</span></a></li>
            <li><a href="helpManual-sso"><span>单点登录</span><br><span>集用户和权限管理的用户中心</span></a></li>
            <li><a href="helpManual-swoole"><span>Swoole</span><br><span>协程化系统</span></a></li>
            <li><a href="helpManual-session"><span>框架会话</span><br><span>重写系统的session</span></a></li>
            <li><a href="helpManual-controller"><span>控制层核心</span><br><span>框架核心之一</span></a></li>
            <li><a href="helpManual-views"><span>视图层核心</span><br><span>框架核心之一</span></a></li>
            <li><a href="helpManual-dbLink"><span>数据库连接</span><br><span>提供数据库访问接口</span></a></li>
            <li><a href="helpManual-mysqlUpdate"><span>数据库升级</span><br><span>提供mysql数据和结构的备份恢复</span></a></li>
            <li><a href="helpManual-testing"><span>回归测试</span><br><span>简版测试管理, 可结合第三方工具</span></a></li>
        </ul>
    </li>
</ul>