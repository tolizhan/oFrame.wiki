<div class="title">
    <h1>配置文件</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        规则说明
    </h2>
    <div class="block">
        <ol>
            <li>由<font color="red">框架配置</font>(config.php)作为<font color="red">全局配置</font>(config.php中config指的路径)下&quot;_of&quot;属性形成完整配置</li>
            <li>修改全局配置的&quot;_of&quot;属性会覆盖框架配置</li>
            <li>静态路径形式都从网站根目录开始 <a href="gettingStarted-preface#note">规范注意第1条</a></li>
            <li>动态路径第一次使用时回调生成 <a href="gettingStarted-preface#note">规范注意第5条</a></li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        读取配置
    </h2>
    <ul class="block">
        <li>
            <h4 class="arguement">of::config($name = null, $default = null, $action = 0)</h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$name<span>配置名</span></div>
                    以&quot;.&quot;为分隔符,如:_of.debug读取debug状态
                </li>
                <li>
                    <div class="arguement bottomBorder">$default<span>默认值</span></div>
                    未找到配置信息时返回值
                </li>
                <li>
                    <div class="arguement bottomBorder">$action<span>功能操作, 可叠加, 如设置 1 | 4 则代表同时进行 1 和 4 的操作</span></div>
                    <pre class="block">
0=无任何操作
1=读取到的数据格式化成磁盘路径
2=读取到的数据格式化成网络路径
4=本次使用实时配置读取数据</pre>
                </li>
            </ul><pre>
echo of::config(&#039;_of.data&#039;, null, 1);    //打印磁盘可写路径

/**
 * 如果 _of.data = &#039;/data&#039;               //那么<font color="red">静态</font>结果是 ROOT_DIR . &#039;/data&#039;
 * 如果 _of.data = array(                //那么<font color="red">动态</font>结果是 ROOT_DIR . &#039;/test&#039;
 *         &#039;asCall&#039; =&gt; create_function(&#039;$params, $arg&#039;, &#039;return $arg ? $params[&quot;prefix&quot;] . &quot;/test&quot; : &quot;&quot;;&#039;),
 *         &#039;params&#039; =&gt; array(&#039;_&#039; =&gt; null, true)
 *     )
 */
</pre>
        </li>
    </ul>
    <h2 id="preloaded" class="bottomBorder">
        预先加载
    </h2>
    <div class="block">
        在一些情况下, 我们需要在系统正式运行前加载必要功能, 如错误日志, 访问监控等, 这时我们可以在框架配置下的 <font color="red">&quot;preloaded&quot;</font> 中设置对应的伪类(仅加载类对应的路径不会实例化), 例如: 下面使用 <a href="FAQ-composer">&quot;composer&quot;(依赖管理工具)</a> 的设置方法
        <pre>
&lt;?php
<font color="red">//修改框架配置文件中的 preloaded 项</font>
return array(
    //预先装载类
    &#039;preloaded&#039;   =&gt; array(
        //在这里引用以下划线分割的 composer 路径下的 autoload.php 文件
        &#039;include_composer_vendor_autoload&#039;
    )
);</pre>
    </div>
    <h2 class="bottomBorder">
        全局配置
    </h2>
    <div class="block">
        全局配置文件的路径有框架配置中的config指定, 在全局配置里自定义各种配置和修改框架配置
        <pre>
&lt;?php
<font color="red">//修改框架配置文件中的 config 指定的路径文件</font>
//可以通过 <font color="red">$of</font> 遍历直接修改框架配置
unset($of[&#039;error&#039;]);
//可以通过被继承的方式修改框架
return array(
    //修改框架配置
    &#039;_of&#039;   =&gt; array(
        //设置系统为测试环境
        &#039;debug&#039; =&gt; null
    ),
    //自定义配置项
    &#039;item&#039; =&gt; &#039;abc&#039;
);</pre>
    </div>
    <h2 class="bottomBorder">
        动态配置
    </h2>
    <div class="block">
        在一些系统中, 部分配置文件可能很大又不常用, 这时我们可以将<font color="red">&quot;config&quot;</font>变成数组, 将其中一些参数配置成动态路径, 当需要时自动加载
        <pre>
&lt;?php
<font color="red">//修改框架配置文件中的 config 项</font>
return array(
    //配置文件路径, 数组=动态配置{动态键 : 配置路径}, 字符串=等同{&quot;0&quot; : 全局配置}
    &#039;config&#039;   =&gt; array(
        //全局配置文件路径
        &#039;/demo/config.php&#039;,
        //动态配置文件, 当调用 <font color="red">of::config(&#039;test.demo.xxx&#039;);</font> 时会动态加载
        &#039;test.demo&#039; =&gt; &#039;/demo/test.php&#039;
    )
);</pre>
    </div>
    <h2 class="bottomBorder">
        框架配置
    </h2>
    <div class="block">
        <pre>
&lt;?php
return array(
    //用__FILE__表示的站点根目录,修改substr的第二参数即可
    &#039;rootDir&#039;     =&gt; strtr(substr(__FILE__, 0, -22), &#039;\\&#039;, &#039;/&#039;),
    //域名到产品根目录地址,根路径为空字符串,null=尝试自动计算
    &#039;rootUrl&#039;     =&gt; null,
    //配置文件路径, 数组=动态配置{动态键 : 配置路径}, 字符串=等同{&quot;0&quot; : 全局配置}
    &#039;config&#039;      =&gt; &#039;/demo/config/config.php&#039;,
    //系统时区, 设置php支持的时区(如: Europe/London 支持夏令时), 读取格式为 &plusmn;00:00
    &#039;timezone&#039;    =&gt; &#039;PRC&#039;,
    //统一调试模式, true=开发环境, null=测试环境, false=生产环境, 字符串=切换调试环境密码
    &#039;debug&#039;       =&gt; true,
    //可写目录,上传,缓存等路径都将写入该文件夹
    &#039;dataDir&#039;     =&gt; &#039;/data&#039;,
    //用户群体的系统字符集
    &#039;charset&#039;     =&gt; &#039;GB18030&#039;,
    //视图层文件夹结构 {&#039;/img&#039; : 图片, &#039;/js&#039; : 脚本, &#039;/css&#039; : 样式, &#039;/tpl&#039; : 模板}
    &#039;view&#039;        =&gt; array(
        //视图模板文件扩展名
        &#039;tplExt&#039;  =&gt; &#039;.tpl.php&#039;,
        //默认视图模板模板路径
        &#039;tplPath&#039; =&gt; &#039;/view&#039;,
        //全局标题
        &#039;title&#039;   =&gt; &#039; OF 框架 http://phpof.net/&#039;,
    ),
    //数据库连接池
    &#039;db&#039;          =&gt; array(
        #单数据库混合写法
        //*
        //数据库连接方式(mysqlPdo, mysqli, mysql)
        &#039;adapter&#039;        =&gt; &#039;mysqli&#039;,
        //数据库连接参数
        &#039;params&#039;         =&gt; array(
            &#039;host&#039;       =&gt; &#039;127.0.0.1&#039;,
            &#039;port&#039;       =&gt; 3306,
            &#039;user&#039;       =&gt; &#039;root&#039;,
            &#039;password&#039;   =&gt; &#039;admin&#039;,
            &#039;database&#039;   =&gt; &#039;test&#039;,
            //mysql &gt; 5.5.3 可配置utf8mb4存储emoji表情
            &#039;charset&#039;    =&gt; &#039;utf8&#039;,
            //数据库时区, 默认true=框架时区, false=数据库时区, &quot;&plusmn;00:00&quot;=指定时区
            &#039;timezone&#039;   =&gt; true,
            //设置隔离级别, &quot;&quot;=跟随系统, &quot;READ UNCOMMITTED&quot;, &quot;READ COMMITTED&quot;, &quot;READ COMMITTED&quot;, &quot;SERIALIZABLE&quot;
            &#039;isolation&#039;  =&gt; &#039;READ COMMITTED&#039;,
            //是否长连接
            &#039;persistent&#039; =&gt; false
        )
        // */

        #多数据库混合写法
        /*
        array(数据库连接信息),
        array(数据库连接信息),
        // */

        #双数据库读写分离写法
        /*
        &#039;write&#039; =&gt; array(数据库连接信息),
        &#039;read&#039;  =&gt; array(数据库连接信息),
        // */

        #多数据库读写分离写法
        /*
        &#039;write&#039; =&gt; array(
            array(数据库连接信息),
            array(数据库连接信息),
        ),
        &#039;read&#039; =&gt; array(
            array(数据库连接信息),
            array(数据库连接信息),
        ),
        // */

        #多数据库读写分离写法
        /*
        //&#039;default&#039;为默认连接源
        &#039;default&#039;      =&gt; 以上单连接池写法,
        &#039;非默认连接池&#039; =&gt; 以上单连接池写法,
        // */
    ),
    //预先装载类
    &#039;preloaded&#039;   =&gt; array(
        //快捷集成
        &#039;of_base_link_setup&#039;,
        //错误日志
        &#039;of_base_error_writeLog&#039;,
        //session块
        &#039;of_base_session_base&#039;,
        //语言包支持
        //&#039;of_base_language_packs&#039;,
        //xss 防御
        &#039;of_base_xssFilter_main&#039;,
        //扩展支持,依赖快捷集成
        //&#039;of_base_extension_match&#039;,
        //html模板引擎,实现UI,开发人员分离
        &#039;of_base_htmlTpl_engine&#039;,
        //加载兼容IE6+ bootstrap v3
        //&#039;of_addin_bsui_setup&#039;,
        //非生产环境检查最新版本
        &#039;of_base_version_check&#039;,
        //加载 composer
        //&#039;include_composer_vendor_autoload&#039;
    ),
<font color="red">/* 以下配置均为配置默认值, 可以删除 */</font>
    //快捷集成
    &#039;link&#039;        =&gt; array(
        //集成插件
        &#039;addin&#039; =&gt; array(
            //php扩展配置文件路径, 默认 OF_DIR . &#039;/addin/config.php&#039;
            //&#039;pConfig&#039; =&gt; &#039;/include/of/addin/config.php&#039;,
            //js 扩展配置文件路径, 默认 OF_URL . &#039;/addin/config.js&#039;
            //&#039;jConfig&#039; =&gt; &#039;/include/of/addin/config.js&#039;,
        )
    ),
    //错误日志
    &#039;error&#039;       =&gt; array(
        //日志有效时间(天),0=不清理
        &#039;gcTime&#039; =&gt; 30,
        //相同错误最多记录次数, 大于0时起用
        &#039;repeat&#039; =&gt; 999,
        //sql日志路径,false=关闭
        &#039;sqlLog&#039; =&gt; &#039;/data/error/sqlLog&#039;,
        //php日志路径,false=关闭
        &#039;phpLog&#039; =&gt; &#039;/data/error/phpLog&#039;,
        //js日志路径,false=关闭
        &#039;jsLog&#039;  =&gt; &#039;/data/error/jsLog&#039;
    ),
    //会话封装
    &#039;session&#039;     =&gt; array(
        //存储方式, files=文件存储, kv=_of.com.kv方式, mysql=数据库方式
        &#039;adapter&#039;     =&gt; &#039;files&#039;,
        //禁止 js 读取 session_id
        &#039;httpOnly&#039;    =&gt; true,
        //正则匹配&quot;调度类名::方法名&quot;判断是否自动开启
        &#039;autoStart&#039;   =&gt; &#039;@^(?!of_base_com_net:|of_base_sso_api:|of_base_language_packs:)@&#039;,
        //最大生存时间(分钟)
        &#039;maxLifeTime&#039; =&gt; 60,
        //各调度参数
        &#039;params&#039;      =&gt; array(
            #files 模式, 文件存储方式
            //*
            //存储的文件路径
            &#039;path&#039;    =&gt; &#039;/data/_of/of_accy_session_files&#039;
            // */

            #mysql 模式, mysql存储表信息(推荐Innodb,MEM
            /*
            //数据库连接池
            &#039;dbPool&#039; =&gt; &#039;default&#039;,
            // */

            #k-v 模式
            /*
            //k-v 连接池
            &#039;kvPool&#039; =&gt; &#039;default&#039;,
            // */
        )
    ),
    //多语言包
    &#039;language&#039;    =&gt; array(
        //语言包路径
        &#039;path&#039;    =&gt; &#039;/data/language/Edgar&#039;,
        //默认语言
        &#039;default&#039; =&gt; &#039;base&#039;
    ),
    //扩展管理
    &#039;extension&#039;   =&gt; array(
        //扩展程序存储路径
        &#039;path&#039;      =&gt; &#039;/include/extensions&#039;,
        //扩展执行存储路径
        &#039;save&#039;      =&gt; &#039;/data/_of/of_base_extension/save&#039;,
        //设置独享页的类名
        &#039;exclusive&#039; =&gt; &#039;of_ex&#039;
    ),
    //html模板解析引擎
    &#039;htmlTpl&#039;     =&gt; array(
        //编译模版存储路径
        &#039;path&#039;    =&gt; &#039;/data/_of/of_base_htmlTpl_engine&#039;,
        //注释脚本标识 <!--标识[0] php代码 标识[1]-->, [2]脚本匹配正则如&#039;(?:\&lt;\?|_)(.*?)(?:\?\&gt;|)&#039;
        &#039;tagKey&#039;  =&gt; array(&#039;&lt;?&#039;, &#039;<span>?&gt;</span>&#039;),
        //属性的前缀 _value 相当于 value
        &#039;attrPre&#039; =&gt; &#039;_&#039;,
        //功能的前缀 __del 代表删除 当前标签
        &#039;funcPre&#039; =&gt; &#039;__&#039;
    ),
    //单点登录
    &#039;sso&#039;         =&gt; array(
        //单点登录所使用的数据库
        &#039;dbPool&#039;  =&gt; &#039;default&#039;,
        //用户密码有效期(天), 0=不限制, 期满必须修改
        &#039;expiry&#039;  =&gt; 90,
        //开放注册,单点登录系统使用
        &#039;openReg&#039; =&gt; true,
        //对接网址,工具包使用,默认本机接口
        &#039;url&#039;     =&gt; null,
        //对接帐号,工具包使用
        &#039;name&#039;    =&gt; &#039;sso&#039;,
        //对接密码,工具包使用
        &#039;key&#039;     =&gt; &#039;123456&#039;
    ),
    //系统组件
    &#039;com&#039;         =&gt; array(
        //组件分页设置
        &#039;com::paging&#039; =&gt; array(
            //默认展示数量
            &#039;size&#039;  =&gt; 10,
            //检查是否有权限调用分页, @开头的字符串=正则验证, 否则=遵循回调规则(返回true=通过)
            &#039;check&#039; =&gt; &#039;@paging$@i&#039;
        ),
        //网络请求
        &#039;net&#039; =&gt; array(
            //异步请求方案, &quot;&quot;=当前网址, url=带端口的网址
            &#039;async&#039;  =&gt; &#039;&#039;,
            //k-v 池, 异步请求时用于安全校验
            &#039;kvPool&#039; =&gt; &#039;default&#039;
        ),
        //计划任务
        &#039;timer&#039; =&gt; array(
            //存储的文件路径
            &#039;path&#039; =&gt; &#039;/data/_of/of_base_com_timer&#039;,
            //动态任务
            &#039;task&#039; =&gt; array(
                //存储方式, files=文件模式, mysql=数据库模式
                &#039;adapter&#039; =&gt; &#039;files&#039;,
                &#039;params&#039;  =&gt; array(
                    #mysql 模式, mysql存储表信息(推荐Innodb)
                    /*
                    //数据库连接池
                    &#039;dbPool&#039; =&gt; &#039;default&#039;,
                    // */
                )
            ),
            //静态任务
            &#039;cron&#039; =&gt; array(
                //静态计划任务文件
                &#039;path&#039;   =&gt; &#039;&#039;,
                //k-v 池, 分布式时防重复执行
                &#039;kvPool&#039; =&gt; &#039;default&#039;
            )
        ),
        //key-value 数据存储 可分连接池
        &#039;kv&#039; =&gt; array(
            //适配文件 of_accy_com_kv_xxx
            &#039;adapter&#039; =&gt; &#039;files&#039;,
            //对应的配置
            &#039;params&#039;  =&gt; array(
                #files 模式
                //*
                //files 存储路径
                &#039;path&#039; =&gt; &#039;/data/_of/of_accy_com_kv_files&#039;
                // */

                #memcache 对应的配置, 可以使用二维数组连接集群
                /*
                //地址
                &#039;host&#039; =&gt; &#039;127.0.0.1&#039;,
                &#039;port&#039; =&gt; 11211,
                // */

                #redis 对应的配置, 二维数组连接主从, 0键为主, 其它为从
                /*
                //地址
                &#039;host&#039; =&gt; &#039;192.168.1.104&#039;,
                //端口
                &#039;port&#039; =&gt; 6379,
                //授权
                &#039;auth&#039; =&gt; &#039;&#039;,
                //数据库
                &#039;db&#039;   =&gt; 0
                // */
            )
        ),
        //消息队列
        &#039;mq&#039; =&gt; array(
            /*
            消息队列池名 : {
                &quot;adapter&quot; : 适配器(mysql),
                &quot;params&quot;  : 调度参数 {
                    #mysql 模式
                    &quot;dbPool&quot; : _of.db 的连接池
                    &quot;vHost&quot;  : 虚拟主机, 不同主机下的同名队列互不冲突, 默认=&quot;&quot;
                },
                &quot;bindDb&quot;  : 事务数据库连接池名, 跟其提交或回滚,
                &quot;queues&quot;  : 队列配置文件数组或路径, 消息会同时发给这些队列, 结构如下 {
                    队列名 : {
                        &quot;mode&quot;   : 队列模式, null=生产及消费,false=仅生产,true=仅消费,
                        &quot;check&quot;  : 自动重载消息队列触发函数,
                            true=(默认)校验&quot;消费回调&quot;加载的文件变动,
                            false=仅校验队列配置文件变动,
                            字符串=以&quot;@&quot;开头的正则忽略路径(软链接使用真实路径), 如: &quot;@/ctrl/@i&quot;
                        &quot;memory&quot; : 单个并发未释放内存积累过高后自动重置, 单位M, 默认50, 0=不限制
                        &quot;keys&quot;   : 消费消息时回调结构 {
                            消息键 : 不存在的键将被抛弃 {
                                &quot;cNum&quot; : 并发数量,
                                &quot;call&quot; : 回调结构
                            }, ...
                        }
                    }, ...
                }
            }, ... // */
        )
    ),
    //系统插件
    &#039;addin&#039;       =&gt; array(
        &#039;oUpload&#039; =&gt; array(
            //禁止上传的扩展文件, 白名单写法 &quot;@^(?!(exe|php|html|htm|js|css)$)@&quot;
            &#039;filtExt&#039; =&gt; &#039;@^(?:exe|php|html|htm|js|css|)$@&#039;,
            //允许上传的文件夹(仅可匹配文件夹), 正则结果[1]可以指定根目录
            &#039;folder&#039;  =&gt; &#039;@^(/data)/upload/@&#039;
        )
    )
);</pre>
    </div>
</div>