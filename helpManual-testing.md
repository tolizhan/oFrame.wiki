<div class="title">
    <h1>回归测试</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        框架配置 _of.test.cPath 不为空, 且非生产模式下激活
    </h2>
    <div class="block">
        <ol>
            <li>执行用例后会回滚数据库, 测试脚本负责创建测试环境及断言判断</li>
            <li>在cPath指定的文件夹下配置测试用例文件, 支持多级文件夹</li>
            <li>访问 框架路径/?c=of_base_test_tool 进入控制台</li>
            <li>在控制台中的&quot;case&quot;的选项卡中管理用例自动, 单次或暂停运行</li>
            <li>在控制台中的&quot;logs&quot;的选项卡中查看执行日志, 使用定位进行单列测试</li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        配置测试用例
    </h2>
    <div class="block">
        <h4 class="arguement">框架配置 _of.test.cPath 指定文件夹</h4>
        <div class="box">
            <div class="arguement bottomBorder">配置结构说明, 可建立多层文件夹结构</div>
            <pre class="block">{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;title&quot;&nbsp;:&nbsp;用例故事名称
&nbsp;&nbsp;&nbsp;&nbsp;&quot;cases&quot;&nbsp;:&nbsp;测试案例列表&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;描述文本&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;php&quot;&nbsp;:&nbsp;框架回调结构
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;返回true或{&quot;code&quot;&nbsp;:&nbsp;&lt;&nbsp;400}算成功,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;使用of::work(code,&nbsp;info,&nbsp;data)&nbsp;抛出错误
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;}
}
</pre>
            <div class="arguement bottomBorder">配置结构演示</div>
            <pre>
#demo.php
&lt;?php
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;title&#039;&nbsp;=&gt;&nbsp;&#039;测试用例案例&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;cases&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;演示测试脚本&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//返回true或{&quot;code&quot;&nbsp;:&nbsp;&lt;&nbsp;400}算成功,&nbsp;使用of::work(code,&nbsp;info,&nbsp;data)&nbsp;抛出错误
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;php&#039;&nbsp;=&gt;&nbsp;&#039;test_cases_demo::test&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;)
);

#test_cases_demo
&lt;?php
class&nbsp;test_cases_demo&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;static&nbsp;function&nbsp;test()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//生产一个随机数演示
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$num&nbsp;=&nbsp;rand(1,&nbsp;10);

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//断言未通过&nbsp;&amp;&amp;&nbsp;抛出错误
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$num&nbsp;&gt;&nbsp;5&nbsp;&amp;&amp;&nbsp;of::work(400,&nbsp;&#039;随机断言未通过&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//返回断言通过
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;true;
&nbsp;&nbsp;&nbsp;&nbsp;}
}
</pre>
        </div>
    </div>
    <h2 class="bottomBorder">
        设置执行测试
    </h2>
    <div class="block">
        <h4 class="arguement">在控制台中的&quot;case&quot;的选项卡中管理用例</h4>
        <div class="box">
            <div class="arguement bottomBorder">通过红框设置凌晨自动运行, 蓝框控制启动或暂停, 后&quot;启动&quot;先执行</div>
            <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/testing_case.png">
        </div>
        <h4 class="arguement">在控制台中的&quot;logs&quot;的选项卡中查看日志</h4>
        <div class="box">
            <div class="arguement bottomBorder">如错误日志的查看方式, 可用单双击及ESC切换</div>
            <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/testing_logs.png">
        </div>
        <h4 class="arguement">调用 of_base_test_case::debug 方法进行单列测试</h4>
        <div class="box">
            <div class="arguement bottomBorder">拷贝上图定位文本框的信息在开发环境调试</div>
            <pre>
#test.php
&lt;?php
//加载框架
require&nbsp;dirname(__FILE__)&nbsp;.&nbsp;&#039;/include/of/of.php&#039;;

//调用会打印相关信息
of_base_test_case::debug(&#039;/demo/test/story/demo.php::演示测试脚本&#039;);
</pre>
        </div>
    </div>
</div>