<div class="title">
    <h1>部署及语法规则</h1>
</div>
<div class="content">
    <h2 class="bottomBorder"> 配置文件 </h2>
    <div class="block"> 放在扩展根目录的 config.php 文件
        <pre>
&lt;?php
return&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;properties&#039;&nbsp;=&gt;&nbsp;array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//扩展相关属性
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;name&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;扩展名称&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//显示给用户的扩展名
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;version&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;1.0&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//当前版本号
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;description&#039;&nbsp;=&gt;&nbsp;&#039;描述&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//简单说明扩展的功能
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;changeLog&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//按时间升序说明每版本的更新内容
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;1.0&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&#039;更新说明&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;database&#039;&nbsp;=&gt;&nbsp;array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//指定备份数据库
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;default&#039;&nbsp;=&gt;&nbsp;array()&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//配置文件连接池&nbsp;=&gt;&nbsp;未来扩展参数
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;options&#039;&nbsp;=&gt;&nbsp;&#039;main_demo::test&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//选项界面,当点击扩展管理界面中的选项按钮时会调用main_demo对象的test方法
&nbsp;&nbsp;&nbsp;&nbsp;&#039;update&#039;&nbsp;=&gt;&nbsp;array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/*接受一个数组参数&nbsp;{&nbsp;<font color="red">可参看 of_base_extension_manager::setupExtension</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;callMsgFun&#039;&nbsp;:&nbsp;输出消息(call_user_func支持的格式)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;nowVersion&#039;&nbsp;:&nbsp;升级时为旧版本号,新安装为null,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;newVersion&#039;&nbsp;:&nbsp;更新后版本,卸载为null,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;position&#039;&nbsp;&nbsp;&nbsp;:&nbsp;触发位置(before或after),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;state&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;安装状态,可修改false或字符串打印信息&nbsp;以停止安装(before)或改变结果(after)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}*/
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;before&#039;&nbsp;=&gt;&nbsp;&#039;main_demo::updateBeforeOrAfter&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//更新前调用
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;after&#039;&nbsp;&nbsp;=&gt;&nbsp;&#039;main_demo::updateBeforeOrAfter&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//更新后调用,&nbsp;卸载无此回调
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;matches&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;main_demo::test&#039;&nbsp;=&gt;&nbsp;array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//当访问以下路径时会调用main_demo对象的test方法
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;demo_ofControllers::viewTest&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">匹配路径参考为调度的&quot;类名::方法&quot;</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;of_ex::func&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">of_ex在_of.extension.exclusive可配置, func为可变参数, 访问地址要附加参数&amp;e=扩展键</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//访问方式&nbsp;&quot;框架路径/index.php?c=of_ex&amp;a=func&amp;e=extKey&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;@demo_ofControllers.*@i&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">以@开始的字符串,按正则处理</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;)
);</pre>
    </div>
    <h2 class="bottomBorder"> 类文件 </h2>
    <div class="block"> 类文件语法如下,存储在/main/demo.php文件中,<font color="red">在编译时会自动添加头与尾</font>,编译后生成的相对类名为&#039;main_demo&#039;
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;如果存在main方法,将在类文件对象初始化时调用
&nbsp;*/
function&nbsp;main(&amp;$params)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//这是一个对象,所以要用$this调用方法
}

/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;配置文件中&nbsp;&#039;main_demo::test&#039;&nbsp;的入口文件
&nbsp;*&nbsp;参数&nbsp;:&nbsp;
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;params&nbsp;:&nbsp;可修改调度信息&nbsp;{
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;class&quot;&nbsp;&nbsp;:&nbsp;&amp;调度类名,&nbsp;
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;action&quot;&nbsp;:&nbsp;&amp;调度方法,&nbsp;
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;check&quot;&nbsp;&nbsp;:&nbsp;&amp;校验参数
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;*/
function&nbsp;test(&amp;$params)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//打印绑定参数
&nbsp;&nbsp;&nbsp;&nbsp;print_r($params);
&nbsp;&nbsp;&nbsp;&nbsp;//打印常量演示&nbsp;<a href="extension-function">更多方法</a>
&nbsp;&nbsp;&nbsp;&nbsp;print_r($this-&gt;_getConst());
}</pre>
    </div>
    <h2 class="bottomBorder">
        <a href="extension-function#hook">使用钩子</a>
    </h2>
    <div class="block">
        <span class="arguement">公有钩子</span>
        <div class="box">产品和扩展可以使用,可由产品和扩展触发</div>
        <span class="arguement">私有钩子</span>
        <div class="box">扩展内部使用的钩子,由扩展触发</div>
        <span class="arguement">内置钩子</span>
        <div class="box">核心内部钩子,有核心触发,<font color="red">避免扩展触发</font></div>
    </div>
    <h2 class="arguement bottomBorder">
        发布扩展
        <span class="fontSize"><font color="red">访问 框架目录/index.php?c=of_base_extension_tool 来实现以下操作</font></span>
    </h2>
    <div class="block">
        <span class="arguement">扩展打包<span>扩展界面管理需要整合的接口 of_base_extension_manager::dataManager</span></span>
        <div class="box">
            当需要发布扩展时,进入&#039;扩展界面管理&#039;中找到&#039;扩展打包&#039;,这时底层会将数据库中所属扩展的表及相关数据备份,同时会封装扩展拥有的多语言包,作为扩展的安装升级数据<br>
            之后打开扩展文件夹,里面的内容就可以作为一个版本发布了
        </div>
        <span class="arguement">封装多语言<span>扩展界面管理需要整合的接口 of_base_extension_manager::updateLanguage</span></span>
        <div class="box">当通过语言包工具编写完语言包后,进入&#039;扩展界面管理&#039;中找到&#039;封装语言包&#039;,这时底层会更新扩展内部的语言包</div>
        <span class="arguement">扩展发布</span>
        <div class="box">可以直接将打包的扩展文件夹拷走,或访问 OF_URL/?c=of_base_extension_tool 对要发布的扩展进行加密<font color="red">加密的扩展在该扩展文件夹中/_info/encrypt文件夹内</font></div>
    </div>
    <h2 class="bottomBorder">
        使用扩展
    </h2>
    <div class="block">
        <span class="arguement">扩展安装<span>扩展界面管理需要整合的接口 of_base_extension_manager::setupExtension</span></span>
        <div class="box">
            将需要安装的扩展拷贝到程序的扩展目录中(程序根目录config.inc.php文件中_extension指定的位置<font>要有读写权限</font>),将扩展文件夹改成任意仅包含数字和字母的名称<br>
            之后,进入&#039;扩展界面管理&#039;中找到&#039;安装扩展&#039;,等待提示安装完成后,便可使用了
        </div>
        <span class="arguement">扩展暂停与运行<span>扩展界面管理需要整合的接口 of_base_extension_manager::changeState</span></span>
        <div class="box">进入&#039;扩展界面管理&#039;中找到&#039;切换状态&#039;</div>
        <span class="arguement">扩展备份与恢复<span>扩展界面管理需要整合的接口 of_base_extension_manager::dataManager</span></span>
        <div class="box">进入&#039;扩展界面管理&#039;中找到&#039;备份与恢复&#039;,按提示操作</div>
        <span class="arguement">扩展卸载<span>扩展界面管理需要整合的接口 of_base_extension_manager::removeExtension</span></span>
        <div class="box">进入&#039;扩展界面管理&#039;中找到&#039;卸载&#039;,按提示操作</div>
    </div>
</div>