<div class="title">
    <h1>如何定制不同的架构模式</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        系统的架构模式由系统的需求决定
    </h2>
    <div class="block">
        <h4 class="arguement">通过入口文件设置调度方式</h4>
        <ol>
            <li>由于研发的系统大小不一, 方向不同, 选择一个合适的架构模式是有必要的</li>
            <li>利用服务器路径重写功能, 如 .htaccess 来定制访问方式, 也可以什么都不做</li>
            <li>按架构模式修改入口文件中 of::dispatch 的 类名 参数调用到指定入口类</li>
            <li>入口类同样按架构模式调用其它层类</li>
        </ol>
        <h4 class="arguement">通过修改寻类方式深入定制</h4>
        <ol>
            <li>大部分情况, 我们并不需要通过这种方式来改变框架默认的寻类方式, 当然都有例外</li>
            <li>通过 <a href="../helpManual/controller.md#event">of::event</a>(&#039;of::loadClass&#039;, {}) 接收加载的新类</li>
            <li>通过 <a href="../helpManual/controller.md#link">of::link</a> 注册到 L 类中一些方法</li>
            <li>
                也可通过
                <a href="../helpManual/controller.md#event">of::event</a>(&#039;of::dispatch&#039;, {}) 与 
                <a href="../gettingStarted/config.md#preloaded">设置框架配置预加载</a> 配合封装架构模式
            </li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        框架默认模式
    </h2>
    <div class="block">
        <h4 class="arguement">创建入口 /index.php</h4>
        <pre>
&lt;?php
//加载核心
require dirname(__FILE__) . &#039;/include/of/of.php&#039;;

//调度代码, <font color="red">这里的&quot;c&quot;参数假设是 &quot;demo_test&quot;, &quot;a&quot;参数为 &quot;index&quot;</font>
if (isset($_GET[&#039;c&#039;])) {
    //类名, 动作, 安全校验 <font color="red">只要加载类返回 true 就可以通过网络访问</font>
    $result = of::dispatch($_GET[&#039;c&#039;], isset($_GET[&#039;a&#039;]) ? $_GET[&#039;a&#039;] : &#039;index&#039;, true);
    //返回数组转成json
    if (is_array($result)) echo of_base_com_data::json($result);
}
</pre>
        <h4 class="arguement">创建调用文件 /demo/test.php</h4>
        <pre>
&lt;?php
//控制层类名以 ctrl_ 开头
class demo_test extends L {
    /**
     * 描述 : 通过<font color="red">index.php?c=demo_test</font>访问
     */
    function index() {
        调用成功
    }
}
//<font color="red">返回与安全校验相同值时才能调用</font>
return true;</pre>
    </div>
    <h2 class="bottomBorder">
        设计一个MVC模式
    </h2>
    <div class="block">
        <h4 class="arguement">创建入口 /index.php</h4>
        <pre>
&lt;?php
//<font color="red">建立 M层: model, V层: view, C层: ctrl 对应文件夹</font>
require dirname(__FILE__) . &#039;/include/of/of.php&#039;;

//调度代码, <font color="red">这里的&quot;c&quot;参数假设是 &quot;demo_test&quot;, &quot;a&quot;参数为 &quot;index&quot;</font>
if (isset($_GET[&#039;c&#039;])) {
    //直接调用 ctrl_demo_test 实例中的 index 方法, <font color="red">直接访问 ctrl_ 层, 所以不需要安全校验 null</font>
    $result = <a href="../helpManual/controller.md">of::dispatch</a>(<font color="red">&#039;ctrl_&#039;</font> . $_GET[&#039;c&#039;], isset($_GET[&#039;a&#039;]) ? $_GET[&#039;a&#039;] : &#039;index&#039;,  null);
    //返回数组转成json
    if (is_array($result)) echo json_encode($result);
}
</pre>
        <h4 class="arguement">创建控制层 /ctrl/demo/test.php</h4>
        <pre>
&lt;?php
//控制层类名以 ctrl_ 开头
class ctrl_demo_test extends L {
    /**
     * 描述 : 通过<font color="red">index.php?c=demo_test</font>访问
     */
    function index() {
        //调用model方法
        model_demo_test::index();
    }
}</pre>
    </div>
    <h2 class="bottomBorder">
        设计一个HMVC模式
    </h2>
    <div class="block">
        <h4 class="arguement">创建入口 /index.php</h4>
        <pre>
&lt;?php
//<font color="red">建立一个 group 文件后在其内建立 M层: model, V层: view, C层: ctrl 对应文件夹</font>
require dirname(__FILE__) . &#039;/include/of/of.php&#039;;

//调度代码, 这里的&quot;c&quot;参数假设是 &quot;group_demo_test&quot;, &quot;a&quot;参数为 &quot;index&quot;, <font color="red">group 假定分组</font>
if (isset($_GET[&#039;c&#039;])) {
    //提取组信息
    $temp = explode(&#039;_&#039;, $_GET[&#039;c&#039;], 2);
    //直接调用 group_ctrl_demo_test 实例中的 index 方法, 直接访问 ctrl 层, 所以不需要安全校验 null
    $result = of::dispatch(
        $temp[0] . &#039;\\ctrl\\&#039; . strtr($temp[1], &#039;_&#039;, &#039;\\&#039;),
        isset($_GET[&#039;a&#039;]) ? $_GET[&#039;a&#039;] : &#039;index&#039;,
        null
    );
    //返回数组转成json
    if (is_array($result)) echo json_encode($result);
}
</pre>
        <h4 class="arguement">创建控制层 /group/ctrl/demo/test.php</h4>
        <pre>
&lt;?php
namespace group\ctrl\demo;
use group\model;

//<font color="red">注意在命名空间下使用框架要加&quot;\&quot;</font>
class test extends \L {
    /**
     * 描述 : 通过index.php?c=group_demo_test访问
     */
    function index() {
        //调用model方法
        model\demo\test::index();
    }
}</pre>
    </div>
    <h2 class="bottomBorder">
        设计一个route模式
    </h2>
    <div class="block">
        <h4 class="arguement">创建路由封装文件 /core/route.php</h4>
        <pre>
&lt;?php
//<font color="red">路由核心, 这里做一个深入演示, 有很多方法解决类似问题</font>
class core_route {
    //当前路由
    private static $route = &#039;&#039;;

    /**
     * 描述 : 初始化
     */
    public static function init() {
        //注入快捷方法到L类, 用来切换路由
        of::link(&#039;route&#039;, &#039;$route = null&#039;, &#039;core_route::route($route);&#039;);
        //重写寻类规则
        of::event(&#039;of::loadClass&#039;, array(
            &#039;classPre&#039; =&gt; &#039;&#039;,
            &#039;asCall&#039;   =&gt; &#039;core_route::loadClass&#039;
        ));
    }

    /**
     * 描述 : 切换或读取路由
     * 参数 :
     *     &amp;route : 指定路由键
     * 返回 :
     *      返回当前路由键
     */
    public static function route(&amp;$route) {
        $temp = self::$route;

        if ($route !== null) {
            //保存路由键
            self::$route = $route;
            //<font color="red">设置视图层</font>
            $_COOKIE[&#039;of_view&#039;][&#039;viewPath&#039;] = &#039;/&#039; . $route . &#039;/view&#039;;
        }

        return $temp;
    }

    /**
     * 描述 : 路由寻类
     * 参数 :
     *      params : 系统参数 {
     *          &#039;className&#039; : 待加载类名
     *      }
     */
    public static function loadClass($params) {
        //路由以开启
        if (self::$route) {
            $temp = self::$route . &#039;_&#039; . $params[&#039;className&#039;];
            $temp = str_replace(array(&#039;_&#039;, &#039;\\&#039;), &#039;/&#039;, $temp);
            $temp = ROOT_DIR . &#039;/&#039; . $temp . &#039;.php&#039;;

            if (is_file($temp)) return include $temp;
        }
        //路由无效
        return false;
    }
}

core_route::init();
</pre>
        <h4 class="arguement">框架配置文件设置预加载类</h4>
        <pre>
&lt;?php
//修改框架配置文件中的 preloaded 项
return array(
    //预先装载类
    &#039;preloaded&#039;   =&gt; array(
        //加载路由
        &#039;core_route&#039;
    )
);
</pre>
        <h4 class="arguement">创建入口 /index.php</h4>
        <pre>
&lt;?php
//<font color="red">建立一个 route 文件后在其内建立 M层: model, V层: view, C层: ctrl 对应文件夹</font>
require dirname(__FILE__) . &#039;/include/of/of.php&#039;;

//调度代码, 这里的&quot;c&quot;参数假设是 &quot;route_demo_test&quot;, &quot;a&quot;参数为 &quot;index&quot;, <font color="red">route 假定路由文件夹</font>
if (isset($_GET[&#039;c&#039;])) {
    //提取组信息
    $temp = explode(&#039;_&#039;, $_GET[&#039;c&#039;], 2);
    //设置路由
    L::route($temp[0]);
    //直接调用 route_ctrl_demo_test 实例中的 index 方法, 直接访问 ctrl_ 层, 所以不需要安全校验 null
    $result = of::dispatch(&#039;ctrl_&#039; . $temp[1], isset($_GET[&#039;a&#039;]) ? $_GET[&#039;a&#039;] : &#039;index&#039;, null);
    //返回数组转成json
    if (is_array($result)) echo json_encode($result);
}
</pre>
        <h4 class="arguement">创建控制层 /route/ctrl/demo/test.php</h4>
        <pre>
&lt;?php
//控制层类名以 ctrl_ 开头
class ctrl_demo_test extends L {
    /**
     * 描述 : 通过index.php?c=group_demo_test访问
     */
    function index() {
        //调用视图层
        $this-&gt;display();
    }
}
</pre>
    </div>
</div>