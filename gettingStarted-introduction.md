<div class="title">
    <h1>入门演示</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        演示准备
    </h2>
    <div class="block">
        <ol>
            <li>按<a href="gettingStarted-deploy">正式部署</a>完成操作后, 根目录仅有include, index.php 和 license.txt</li>
            <li>在index.php同级分别创建 model view ctrl 文件夹, 形成一个MVC架构模式</li>
            <li>当然也可以使用<a href="FAQ-architect">其它模式</a></li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">
        Hello World
        <span class="fontSize">一个面向过程的小脚本</span>
    </h2>
    <div class="block">
        <h4 class="arguement">创建入口文件 /test.php 文件</h4>
        <pre>
&lt;?php
/**
 * 描述 : 入口文件, 支持面向过程开发
 */
//框架唯一入口
require dirname(__FILE__) . &#039;/include/of/of.php&#039;;

//调用<a href="components-str">文本封装</a>生成唯一值
echo of_base_com_str::uniqid(), &quot;&lt;br&gt;\n&quot;;
//调用<a href="gettingStarted-Lphp">快捷方法</a>查询SQL语句
print_r(L::sql(&#039;SELECT 1&#039;));</pre>
        <h4 class="arguement">运行 /test.php 结果如下</h4>
        <pre class="nocode">
fe6583ee08684d9587bac3b5b564f883
Array ( [0] =&gt; Array ( [1] =&gt; 1 ) )</pre>
    </div>
    <h2 class="bottomBorder arguement">
        常规演示
        <span class="fontSize">中小系统推荐使用</span>
    </h2>
    <div class="block">
        <h4 class="arguement">创建模型层 /model/test.php</h4>
        <pre>
&lt;?php
/**
 * 模型层, 类的命名方式 <a href="gettingStarted-preface#note">规范注意第4条</a>
 */
class model_test {
    /**
     * 描述 : 返回传递前端的参数
     */
    public static function argv() {
        return &#039;后台参数传递到视图层&#039;;
    }
}</pre>
        <h4 class="arguement">创建控制层 /ctrl/test.php 文件</h4>
        <pre>
&lt;?php
/**
 * 控制层
 */
class ctrl_test extends <font color="red">L</font> {                                 //L内提供了快速访问的方法,如数据库,语言包,组件等静态方法 继承后使用更方便
    /**
     * 描述 : 在入口文件中我们定义了默认请求方法为index
     */
    public function index() {                               //通过<font color="red">index.php?c=ctrl_test</font>访问
        echo &#039;这个默认的加载方法&#039;;
    }

    /**
     * 描述 : 使用视图层
     */
    public function view() {                                //通过<font color="red">index.php?c=ctrl_test&amp;a=view</font>访问
        $this-&gt;view-&gt;argA = model_test::argv();             //向视图层传递数据,没继承L,可以操作 <a href="helpManual-views">of_view::inst()</a> 返回的对象
        $this-&gt;view-&gt;argB = of_base_com_str::uniqid();      //生成唯一值
        $this-&gt;view-&gt;argC = &#039;&lt;input&gt;&#039;;                      //<font color="red">属性不带下划线的<a href="helpManual-xssFilter">会被编码</a></font>
        $this-&gt;view-&gt;_argD = &#039;&lt;input&gt;&#039;;                     //<font color="red">属性带下划线的不会被编码</font>
        <font color="red">$this-&gt;display(&#039;/test.html&#039;);</font>                       //加载视图模板,映射的方法是 of_view::display(模板路径)
    }
}
<font color="red">return true;</font>                                                //安全校验,允许访问的文件返回值必须与控制层校验值相同</pre>
        <h4 class="arguement">创建视图层 /view/test.html</h4>
        <pre>
&lt;!doctype html&gt;
&lt;html&gt;
&lt;head&gt;
    &lt;meta charset=&quot;UTF-8&quot;&gt;
    &lt;title&gt;使用<a href="helpManual-htmlTpl">模板引擎</a>作为试图&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;input _value=&quot;$this-&gt;argA&quot; value=&quot;编译前&quot;&gt;
    &lt;input _value=&quot;$this-&gt;argB&quot; value=&quot;唯一值&quot;&gt;
    &lt;!--&lt;?
    echo $this-&gt;argC, $this-&gt;_argD;
    ?&gt;--&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
        <h4 class="arguement">运行 /?c=ctrl_test&amp;a=view 结果如下</h4>
        <pre><input value="后台参数传递到视图层" type="text"><input value="2e079e57bb7bfbbc74e2727069f3745d" type="text">&lt;input&gt;<input type="text"></pre>
    </div>
    <h2 class="bottomBorder arguement">
        命名空间
        <span class="fontSize">大型系统推荐使用</span>
    </h2>
    <div class="block">
        <h4 class="arguement">修改入口文件 /index.php</h4>
        <pre>
&lt;?php
/**
 * 描述 : 控制层共享文件, 控制层文件与类名相同, 以$_GET[&#039;a&#039;]作为方法名(默认index)
 */
//加载核心
require dirname(__FILE__) . &#039;/include/of/of.php&#039;;

//调度代码
if (isset($_GET[&#039;c&#039;])) {
    //类名, 动作, 安全校验
    $result = of::dispatch(
        strtr($_GET[&#039;c&#039;], &#039;_&#039;, &#039;\\&#039;),                               //<font color="red">改成使用命名方式调用</font>
        isset($_GET[&#039;a&#039;]) ? $_GET[&#039;a&#039;] : &#039;index&#039;,
        PHP_SAPI === &#039;cli&#039; ? null : true
    );
    //返回数组转成json
    if (is_array($result)) echo \of\base\com\data::json($result);   //<font color="red">依然可以是 of_base_com_data 方式调用</font>
}</pre>
        <h4 class="arguement">创建模型层 /model/test.php</h4>
        <pre>
&lt;?php
namespace model;
/**
 * 模型层
 */
class test {
    /**
     * 描述 : 返回传递前端的参数
     */
    public static function argv() {
        return &#039;后台参数传递到视图层&#039;;
    }
}</pre>
        <h4 class="arguement">创建控制层 /ctrl/test.php 文件</h4>
        <pre>
&lt;?php
namespace ctrl;
use of\base\com\str;

/**
 * 控制层
 */
class test extends <font color="red">\L</font> {                                    //L是根命名空间, 故需要用&quot;\&quot;
    /**
     * 描述 : 定义的默认请求方法为index
     */
    public function index() {
        echo &#039;这个默认的加载方法&#039;;
    }

    /**
     * 描述 : 使用视图层
     */
    public function view() {
        $this-&gt;view-&gt;argA = \model\test::argv();
        $this-&gt;view-&gt;argB = str::uniqid();
        $this-&gt;display(&#039;/test.html&#039;);
    }
}
return true;</pre>
        <h4 class="arguement">创建视图层 /view/test.html</h4>
        <pre>
&lt;!doctype html&gt;
&lt;html&gt;
&lt;head&gt;
    &lt;meta charset=&quot;UTF-8&quot;&gt;
    &lt;title&gt;使用<a href="helpManual-htmlTpl">模板引擎</a>作为试图&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;input _value=&quot;$this-&gt;argA&quot; value=&quot;编译前&quot;&gt;
    &lt;input _value=&quot;$this-&gt;argB&quot; value=&quot;唯一值&quot;&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
        <h4 class="arguement">运行 /?c=ctrl_test&amp;a=view 结果如下</h4>
        <pre><input value="后台参数传递到视图层" type="text"><input value="2e079e57bb7bfbbc74e2727069f3745d" type="text"></pre>
    </div>
</div>