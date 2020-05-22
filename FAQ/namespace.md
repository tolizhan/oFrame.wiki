<div class="title">
    <h1>如何面向命名空间开发</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        框架原生在不同PHP版本下支持不同的特性
    </h2>
    <div class="block">
        <h4 class="arguement">of_xx 类可以按照命名空间方式调用</h4>
        <ol>
            <li>假如现在有个框架类 of_base_com_str</li>
            <li>当在一个 php &lt; 5.3 的网络环境下, 只能通过 of_base_com_str 方式调用</li>
            <li>当在一个 php &gt;= 5.3 的网络环境下, 还可以通过 \of\base\com\str 方式调用</li>
            <li>当然也支持命名空间下的其它特性, 比如 use 的使用</li>
        </ol>
        <h4 class="arguement">命名空间模式的寻类规则</h4>
        <ol>
            <li>非命名空间模式下, 通过&quot;_&quot;对类名分割确定路径, 如: 类 demo_test 一定在 系统根目录\demo\test.php 中</li>
            <li>同样的命名空间模式下, 通过&quot;\&quot;对类名分割确定路径, 如: 类 demo\test 也一定在 系统根目录\demo\test.php 中</li>
            <li>自然 test.php 的写法也要是标准的, namespace demo; class test {}</li>
        </ol>
        <h4 class="arguement">框架支持命名空间方式的回调</h4>
        <ol>
            <li>
                框架内部统一回调方法
                <a href="../helpManual/controller.md#callFunc">of::callFunc</a>
                支持包括命名空间在内的不同格式的调用, 如 &quot;demo\test::action&quot; 或 [demo\test, action]
            </li>
            <li>那么对应的工具封装也是支持同样方式的, 如 分页列表中的 call 参数</li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        关于命名空间的使用演示
    </h2>
    <div class="block">
        <h4 class="arguement">创建入口 /index.php</h4>
        <pre>
&lt;?php
//加载框架唯一入口
require dirname(__FILE__) . &#039;/include/of/of.php&#039;;

//调度代码, <font color="red">这里的&quot;c&quot;参数假设是 &quot;demo_test&quot;, &quot;a&quot;参数为 &quot;index&quot;</font>
if (isset($_GET[&#039;c&#039;])) {
    //将 demo_test 转化成 demo\test 方式
    $_GET[&#039;c&#039;] = strtr($_GET[&#039;c&#039;], &#039;_&#039;, &#039;\\&#039;);
    //直接调用 demo\test 实例中的 index 方法
    $result = <a href="../helpManual/controller.md">of::dispatch</a>($_GET[&#039;c&#039;], isset($_GET[&#039;a&#039;]) ? $_GET[&#039;a&#039;] : &#039;index&#039;,  true);
    //返回数组转成json
    if (is_array($result)) echo json_encode($result);
}
</pre>
        <h4 class="arguement">创建控制层 /demo/test.php</h4>
        <pre>
&lt;?php
namespace demo;
use of\base\com;

//<font color="red">注意在命名空间下使用框架要加&quot;\&quot;</font>
class test extends <font color="red">\L</font> {
    /**
     * 描述 : 通过<font color="red">index.php?c=demo_test</font>访问
     */
    function index() {
        //调用 \of\base\com\str::rc4(1, 2) 加密方法
        var_dump(com\str::rc4(1, 2));
        //调用 (new \of\base\com\str)-&gt;rc4(1, 2) 加密方法
        var_dump($this-&gt;_str-&gt;rc4(1, 2));
    }
}
//安全校验
return true;</pre>
    </div>
</div>