<div class="title">
    <h1>统一分页列表</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        分页特点
    </h2>
    <div class="block">
        <ol>
            <li><b>注册回调函数 : </b>每当分页请求数据前后和初始化都会触发对应回调,以达到实时处理的要求,如:停止请求,对请求的结果进行处理</li>
            <li><b>前后端数据共享 : </b>为达到最大的共享度,加入前后端自定义数据交换传递功能<font color="red">因前端有操作此功能的权限,不要将敏感数据作为共享数据传递,防止信息泄露或提权注入</font></li>
            <li><b>灵活模板解析 : </b>根据不同的效果,可以自定义分页结构</li>
    </ol></div>
    <h2 class="bottomBorder arguement">
        配置参数
        <span class="fontSize">of_base_com_com::paging($config, $params = null)</span>
    </h2>
    <ul class="block">
        <li>
            <span class="arguement"> config <span>调用或生成分页</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">字符串<span>调用已有的分页 <font color="red">结构&quot;类名::方法名&quot;</font></span></div>
                <div class="arguement bottomBorder">对象<span>分页配置文件</span></div>
                <pre class="block"><font color="red">如果不存在 &quot;_attr&quot; 属性, 则当前数组按 &quot;_attr&quot; 数组处理</font>&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;页头文本&nbsp;:&nbsp;默认=同&nbsp;&quot;_attr.body.html&quot;&nbsp;属性&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;子页头&nbsp;&nbsp;:&nbsp;同&nbsp;页头文本&nbsp;结构
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;_attr&quot;&nbsp;:&nbsp;列属性,&nbsp;默认=null&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;attr&quot;&nbsp;:&nbsp;页头属性,&nbsp;默认=&quot;&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;body&quot;&nbsp;:&nbsp;列体信息,&nbsp;默认=&quot;&quot;,&nbsp;字符串=同&nbsp;&quot;html&quot;&nbsp;属性,&nbsp;对象={
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;attr&quot;&nbsp;:&nbsp;列体属性,&nbsp;默认=&quot;&quot;,&nbsp;<font color="red">使用{`命名空间:字段名`}显示字段内容,&quot;_&quot;开头的字段名不会被转成html编码, `{`转义`}</font>,&nbsp;如&nbsp;:&nbsp;&#039;id=&quot;id_{&#096;id&#096;}&quot;&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;html&quot;&nbsp;:&nbsp;列体内容,&nbsp;默认=&quot;&quot;,&nbsp;<font color="red">使用{`命名空间:字段名`}显示字段内容,&quot;_&quot;开头的字段名不会被转成html编码, `{`转义`}</font>,&nbsp;如&nbsp;:&nbsp;&#039;{&#096;value&#096;}&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;html&quot;&nbsp;:&nbsp;页头内容,&nbsp;默认=&quot;&quot;,&nbsp;字符串=同&nbsp;&quot;0&quot;&nbsp;属性,&nbsp;数组=[页头前html,&nbsp;页头后html]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;sort&quot;&nbsp;:&nbsp;排序字段,&nbsp;默认=不排序,&nbsp;可以用&quot;,&quot;分割排序多个
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;row&quot;&nbsp;&nbsp;:&nbsp;纵向跨度,&nbsp;默认=自动计算,&nbsp;table的rowspan功能
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&quot;_attr&quot;&nbsp;:&nbsp;全局属性&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;call&quot;&nbsp;&nbsp;&nbsp;:&nbsp;回调一次&nbsp;&quot;data&quot;&nbsp;当页数据,&nbsp;符合<a href="helpManual-controller#callFunc">统一回调结构</a>,&nbsp;默认=不回调,&nbsp;<font color="red">接收参数({
            &quot;data&quot; : &amp;当页二维数据,
            &quot;attr&quot; : &amp;当前分页属性 {
                &quot;method&quot; : 分页位置,
                &quot;items&quot;  : 总数据量,
                &quot;size&quot;   : 每页条数,
                &quot;page&quot;   : 当前页数,
                &quot;sort&quot;   : 排序字段,
                &quot;params&quot; : 共享参数数组
            }
        })</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;data&quot;&nbsp;&nbsp;&nbsp;:&nbsp;获取数据,&nbsp;默认=[],&nbsp;字符串=sql语句{&#096;LIMIT&#096;}可以自定义limt的位置,&nbsp;数组=单页二维数据(<a href="#pagingArrData">参考 数据交互结构</a>)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;dbPool&quot;&nbsp;:&nbsp;数据库连接池,&nbsp;默认=default
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;items&quot;&nbsp;&nbsp;:&nbsp;数据长度,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;数字&nbsp;=&nbsp;总数据长度,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sql&nbsp;&nbsp;=&nbsp;以&#096;c&#096;字段做为长度,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;&nbsp;&nbsp;=&nbsp;不计算页数,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;默认&nbsp;=&nbsp;data是数组时为-1,&nbsp;sql时查询总长
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;params&quot;&nbsp;:&nbsp;终端与服务的共享数据,&nbsp;默认={},&nbsp;<font color="red">此处为防注入数据(即:&quot;&#039;&quot; =&gt; &quot;\&#039;&quot;), 操作时请注意这一点</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;size&quot;&nbsp;&nbsp;&nbsp;:&nbsp;每页数据量,&nbsp;默认=_of.com.com.paging.size&nbsp;||&nbsp;10

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">以下存在页头时生效</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;action&quot;&nbsp;:&nbsp;翻页动作html,&nbsp;默认=系统内部生成,&nbsp;<font color="red">具体参考高级分页-&gt;模版元素</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;attr&quot;&nbsp;&nbsp;&nbsp;:&nbsp;分页属性,&nbsp;默认=&quot;&quot;,&nbsp;字符串=同&nbsp;&quot;table&quot;&nbsp;属性,&nbsp;数组={
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;table&quot;&nbsp;:&nbsp;整个分页属性
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;btr&quot;&nbsp;&nbsp;&nbsp;:&nbsp;分页体&nbsp;tr&nbsp;属性
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;empty&quot;&nbsp;&nbsp;:&nbsp;空数据展示界面,&nbsp;默认=&quot;&quot;,&nbsp;字符串=同&nbsp;&quot;html&quot;&nbsp;属性,&nbsp;数组={
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;attr&quot;&nbsp;:&nbsp;界面属性,&nbsp;默认=&quot;&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;html&quot;&nbsp;:&nbsp;界面内容,&nbsp;默认=&quot;&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;event&quot;&nbsp;&nbsp;:&nbsp;初始化和翻页前后调用的一段js代码,&nbsp;默认=不调用,&nbsp;<font color="red">this=当期分页, type=回调类型(init, before, after)</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;fbar&quot;&nbsp;&nbsp;&nbsp;:&nbsp;自定义导航区html,&nbsp;默认=&quot;&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;method&quot;&nbsp;:&nbsp;通信时位置(__METHOD__),&nbsp;<font color="red">必填</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;page&quot;&nbsp;&nbsp;&nbsp;:&nbsp;初始页数,&nbsp;默认1
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;save&quot;&nbsp;&nbsp;&nbsp;:&nbsp;保存浏览状态,&nbsp;默认=不保存,&nbsp;字符串=区分不同环境的关键词(如&nbsp;:&nbsp;用户ID=区分不同用户)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;space&quot;&nbsp;&nbsp;:&nbsp;命名空间,&nbsp;默认=&quot;&quot;,&nbsp;可以实现分页嵌套分页功能
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> params <span> config 为字符串时启用</span> </span>
            <div class="box">
                <pre class="block">{
&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;:&nbsp;传递给分页的参数,&nbsp;默认=缺省值
&nbsp;&nbsp;&nbsp;&nbsp;&#039;config&#039;&nbsp;:&nbsp;替换&nbsp;原始配置&nbsp;非顶级&nbsp;&quot;_attr&quot;&nbsp;属性,&nbsp;默认=原始配置
}</pre>
            </div>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        前端操作
        <span class="fontSize">每个已初始化的分页会被绑定一个 paging(type, mode = null) 的函数</span>
    </h2>
    <ul class="block">
        <li>
            <span class="arguement"> 分页对象.data <span>分页原始数据</span> </span>
            <div class="box">服务器响应的分页原始数据,未响应前为 undefined</div>
        </li>
        <li>
            <span class="arguement"> 分页对象.单条数据(name=&quot;pagingItem&quot;).data <span>单条原始数据</span> </span>
            <div class="box">服务器响应的分页对应每条原始数据</div>
        </li>
        <li>
            <span class="arguement"> L.paging() <span>初始化全部分页</span> </span>
            <div class="box">默认会自动调用, 只在动态生成分页时需手动调用</div>
        </li>
        <li>
            <span class="arguement"> 分页对象.paging(type, mode = null) <span> 分页功能操作</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">type<span>功能区分</span></div>
                <pre class="block">
数字&nbsp;:&nbsp;跳转到指定页面,&nbsp;1=第一页,&nbsp;-1=最后一页
+/-n&nbsp;:&nbsp;以当期页向后/前移动页数,&nbsp;&#039;+1&#039;=下一页,&nbsp;&#039;-1&#039;=上一页
排序&nbsp;:&nbsp;排序指定字段,&nbsp;&#039;字段名&nbsp;ASC/DESC&#039;,&nbsp;如:&nbsp;&#039;a&nbsp;ASC,&nbsp;b&nbsp;DESC&#039;=正序a,倒序b
条数&nbsp;:&nbsp;指定每页展示数量.&nbsp;&#039;数字&#039;,&nbsp;如:&nbsp;&#039;4&#039;=每页显示4条
null&nbsp;:&nbsp;返回分页参数{&quot;method&quot;:分页方法,&quot;items&quot;:总条目数,&quot;size&quot;:每页条数,&quot;page&quot;:当前页数,&quot;sort&quot;:排序状态{字段名:ASC&nbsp;/&nbsp;DESC,&nbsp;...}}
无值&nbsp;:&nbsp;返回共享参数
对象&nbsp;:&nbsp;修改共享参数始配置
</pre>
                <div class="arguement bottomBorder">mode</div>
                <pre class="block">
<font color="red">当type为对象或mode为true时会重新计算分页数, 同时type为对象mode还有如下作用</font>
true&nbsp;&nbsp;=&nbsp;完全代替参数并刷新
false&nbsp;=&nbsp;完全代替参数不刷新
null&nbsp;&nbsp;=&nbsp;单层替换参数并刷新(默认)
</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> L.data(&#039;paging.after[]&#039; | &#039;paging.before[]&#039; | &#039;paging.init[]&#039;, 回调方法(type = 回调类型)) <span> 注册回调 </span> </span>
            <div class="box">
                <pre>
L.data(&#039;paging.before[]&#039;,&nbsp;function(type)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;alert(this);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//指向回调分页
&nbsp;&nbsp;&nbsp;&nbsp;alert(type);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//&#039;before&#039;更新分页前,&nbsp;还有(&#039;init&#039;&nbsp;=&nbsp;初始化完成,&nbsp;&#039;after&#039;&nbsp;=&nbsp;更新分页后)
&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;false;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//阻止之后的回调及分页请求
});
</pre>
            </div>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        分页安全
        <span class="fontSize">为了保证系统安全,增加分页授权概念,通过判断用户或简单验证是否允许访问分页</span>
    </h2>
    <div class="block">
        <span class="arguement"> 配置 _of.com.com.paging.check 设置 </span>
        <div class="box">
            <div class="arguement bottomBorder">字符串<span>以@开头的字符串作为正则验证是否通过</span></div>
            <div class="arguement bottomBorder">系统回调<span>符合系统回调规范,接收参数为&quot;类名::方法名&quot;格式</span></div>
        </div>
        <pre>
//若使用框架的单点登录,&nbsp;如此配置可实现仅登录才能访问分页
_of.com.com.paging.check&nbsp;=&nbsp;array(&#039;asCall&#039;&nbsp;=&gt;&nbsp;&#039;of_base_sso_tool::user&#039;,&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;array(null,&nbsp;&#039;&#039;));
</pre>
    </div>
    <h2 class="bottomBorder">
        分页演示
    </h2>
    <div class="block">
        控制层 /ctrl/test.php
        <pre>
/**
&nbsp;*&nbsp;控制层,&nbsp;在入门演示的基础上增加两方法
&nbsp;*/
class&nbsp;class&nbsp;ctrl_test&nbsp;extends&nbsp;L&nbsp;{<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/pageTable_layout.jpg" style="float:right; width:600px;">
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;html模板开发
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;作者&nbsp;:&nbsp;Edgar.lee
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;viewPaging()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//生成默认分页模板
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;view-&gt;_pagingHtml&nbsp;=&nbsp;$this-&gt;paging();
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//加载分页视图层
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;display(&#039;/paging.html&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;<font color="red">该方法更合适放在模型层, 这里重点演示</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">通过 echo $this-&gt;paging() 输出分页</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">$params 接收初始化与js共享参数</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">默认方法名须以paging结尾, 受配置_of.com.com.paging.check影响</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;paging(<font color="red">$params</font>&nbsp;=&nbsp;array())&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$sql&nbsp;=&nbsp;&#039;SELECT
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id,&nbsp;type
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FROM
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;t_questions_info&#039;;<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/pageTable_demo.png" style="float:right; width:600px;">

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$config&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;id&#039;&nbsp;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;_attr&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;body&#039;&nbsp;=&gt;&nbsp;&#039;排序的id&nbsp;:&nbsp;{&#096;id&#096;}&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;sort&#039;&nbsp;=&gt;&nbsp;&#039;id&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;name&#039;&nbsp;&nbsp;=&gt;&nbsp;&#039;&lt;font&nbsp;color=red&gt;&#096;{&#096;type&#096;}显示的数据&lt;/font&gt;&nbsp;:&nbsp;{&#096;type&#096;}&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;_attr&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;data&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&amp;$sql,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;&amp;$params,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;method&#039;&nbsp;=&gt;&nbsp;__METHOD__
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;of_base_com_com::paging($config);
&nbsp;&nbsp;&nbsp;&nbsp;}
}
return&nbsp;true;</pre>
        视图层 /ctrl/paging.html
        <pre>&lt;!doctype&nbsp;html&gt;
&lt;html&gt;
&lt;head&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;meta&nbsp;charset=&quot;UTF-8&quot;&gt;
&lt;/head&gt;
&lt;body&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;!--&lt;?
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;$this-&gt;_pagingHtml;
&nbsp;&nbsp;&nbsp;&nbsp;?&gt;--&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
    访问 /?c=ctrl_test&amp;a=viewPaging
    </div>
    <h2 class="bottomBorder">
        高级分页
    </h2>
    <div class="block">
        <pre>
/**
&nbsp;*&nbsp;<font color="red">自定义 html 模版时使用, 以 name 作为元素的区分</font>
&nbsp;*&nbsp;<font color="red">自定义 html 时需引用 OF_URL . &quot;/att/com/com/paging/main.js&quot;</font>
&nbsp;*&nbsp;<font color="red">pagingBlock 添加 style=&quot;visibility: hidden;&quot; 样式会获得更好的初始加载效果</font>
&nbsp;*/
模版元素&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;分页结构&nbsp;:&nbsp;name=&quot;pagingBlock&quot;&nbsp;method=&quot;请求方法&quot;&nbsp;<font color="red">style=&quot;visibility: hidden;&quot;</font>&nbsp;items=&quot;总条数,空为自动查询&quot;&nbsp;size=&quot;每页显示数&quot;&nbsp;page=&quot;当前页数&quot;&nbsp;params=&quot;json共享数据&quot;&nbsp;event=&quot;事件回调脚本&quot;&nbsp;save=&quot;保存状态&quot;
&nbsp;&nbsp;&nbsp;&nbsp;单条数据&nbsp;:&nbsp;name=&quot;pagingItem&quot;&nbsp;使用{&#096;字段名&#096;}替换数据,&quot;&#096;&quot;做为转义字符
&nbsp;&nbsp;&nbsp;&nbsp;空无展示&nbsp;:&nbsp;name=&quot;pagingEmpty&quot;
&nbsp;&nbsp;&nbsp;&nbsp;请求提示&nbsp;:&nbsp;name=&quot;pagingWait&quot;
&nbsp;&nbsp;&nbsp;&nbsp;排序按钮&nbsp;:&nbsp;name=&quot;pagingSort&quot;&nbsp;sort=&quot;以&#039;,&#039;分隔的字段名&quot;
&nbsp;&nbsp;&nbsp;&nbsp;首页按钮&nbsp;:&nbsp;name=&quot;pagingFirst&quot;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;上一按钮&nbsp;:&nbsp;name=&quot;pagingPrev&quot;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;下一按钮&nbsp;:&nbsp;name=&quot;pagingNext&quot;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;尾页按钮&nbsp;:&nbsp;name=&quot;pagingLast&quot;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;数据总数&nbsp;:&nbsp;name=&quot;pagingCount&quot;&nbsp;须拥有innerHTML属性
&nbsp;&nbsp;&nbsp;&nbsp;当期位置&nbsp;:&nbsp;name=&quot;pagingPage&quot;&nbsp;须拥有innerHTML属性
&nbsp;&nbsp;&nbsp;&nbsp;跳转位置&nbsp;:&nbsp;name=&quot;pagingJump&quot;&nbsp;如果拥有nth=&quot;第{&#096;p+1&#096;}页&quot;属性,则点击跳转(其中p=当前页,m=最大页,无效的分页会被隐藏),否则可以使用input[type=text]回车跳转
&nbsp;&nbsp;&nbsp;&nbsp;数据条数&nbsp;:&nbsp;name=&quot;pagingSize&quot;&nbsp;input[type=text]
&nbsp;&nbsp;&nbsp;&nbsp;额外工具&nbsp;:&nbsp;name=&quot;pagingFbar&quot;&nbsp;默认分页使用
}

命名空间&nbsp;:
&nbsp;&nbsp;&nbsp;&nbsp;当我们需要分页中嵌套另一个或多个分页时,可以使用命名空间来区分不同分页数据
&nbsp;&nbsp;&nbsp;&nbsp;将&nbsp;pagingBlock&nbsp;块加前缀&quot;命名:&quot;,&nbsp;如:&nbsp;<font color="red">name=&quot;demo:pagingBlock&quot; 这样便启用了命名空间</font>
&nbsp;&nbsp;&nbsp;&nbsp;接着这个分页下的其它name值前缀为&quot;demo:&quot;的均归作为这个分页的元素
&nbsp;&nbsp;&nbsp;&nbsp;然后将{&#096;字段名&#096;}改为{&#096;命名:字段名&#096;},&nbsp;如:&nbsp;{&#096;demo:test&#096;}&nbsp;就会接收这个分页数据
&nbsp;&nbsp;&nbsp;&nbsp;没有修改或为其它命名的将作为其对应父类分页的元素或接收对应父类分页的数据

模版示例&nbsp;:
&lt;div&nbsp;name=&#039;pagingBlock&#039;&nbsp;method=&#039;demo_index::paging&#039;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;span&nbsp;name=&#039;pagingItem&#039;&nbsp;id={&#096;id&#096;}&gt;交替显示一{&#096;value&#096;}&lt;/span&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;span&nbsp;name=&#039;pagingItem&#039;&nbsp;id={&#096;id&#096;}&gt;交替显示二{&#096;value&#096;}&lt;/span&gt;
&lt;/div&gt;

<hr>
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;<font id="pagingArrData" color="red">全局 _attr.data 为数组时使用</font>
&nbsp;*/
请求数据交互结构($_POST)&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&#039;method&#039;&nbsp;:&nbsp;请求方法&nbsp;类名::方法名
&nbsp;&nbsp;&nbsp;&nbsp;&#039;items&#039;&nbsp;&nbsp;:&nbsp;总数据条目数,&nbsp;&#039;&#039;=重新查询
&nbsp;&nbsp;&nbsp;&nbsp;&#039;size&#039;&nbsp;&nbsp;&nbsp;:&nbsp;每页显示数
&nbsp;&nbsp;&nbsp;&nbsp;&#039;page&#039;&nbsp;&nbsp;&nbsp;:&nbsp;当前页数
&nbsp;&nbsp;&nbsp;&nbsp;&#039;sort&#039;&nbsp;&nbsp;&nbsp;:&nbsp;排序字段
&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;:&nbsp;共享参数
&nbsp;&nbsp;&nbsp;&nbsp;&#039;data&#039;&nbsp;&nbsp;&nbsp;:&nbsp;响应的二维数据
}</pre>
    </div>
    <h2 class="bottomBorder">
        高级演示
    </h2>
    <div class="block">
        控制层 /ctrl/test.php
        <pre>
/**
&nbsp;*&nbsp;控制层,&nbsp;在入门演示的基础上增加两方法
&nbsp;*/
class&nbsp;class&nbsp;ctrl_test&nbsp;extends&nbsp;L&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;html模板开发
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;作者&nbsp;:&nbsp;Edgar.lee
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;viewPaging()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//初始化模板环境,&nbsp;也可以同分页模板一同封装到一起,&nbsp;实际仅加载了OF_URL&nbsp;.&nbsp;&quot;/att/com/com/paging/main.js&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;paging();
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//加载分页视图层
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;display(&#039;/paging.html&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述&nbsp;:&nbsp;<font color="red">因为是自定义模板, 所以$config中不用写除_attr之外的键</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">paging方法可以为静态方法</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;paging(<font color="red">$params</font>&nbsp;=&nbsp;array())&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$sql&nbsp;=&nbsp;&#039;SELECT
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id,&nbsp;type
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FROM
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;t_questions_info&#039;;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$config&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;_attr&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;data&#039;&nbsp;&nbsp;&nbsp;=&gt;&nbsp;&amp;$sql,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;=&gt;&nbsp;&amp;$params,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;method&#039;&nbsp;=&gt;&nbsp;__METHOD__
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;of_base_com_com::paging($config);
&nbsp;&nbsp;&nbsp;&nbsp;}
}
return&nbsp;true;</pre>
        视图层 /ctrl/paging.html
        <pre>&lt;!doctype&nbsp;html&gt;
&lt;html&gt;
&lt;head&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;meta&nbsp;charset=&quot;UTF-8&quot;&gt;
&lt;/head&gt;
&lt;body&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;!--自定义的模板,&nbsp;注意method属性的回调方法--&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;div&nbsp;name=&#039;pagingBlock&#039;&nbsp;method=&#039;ctrl_test::paging&#039;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;span&nbsp;name=&#039;pagingItem&#039;&nbsp;id={&#096;id&#096;}&gt;交替显示一{&#096;type&#096;}&lt;/span&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;span&nbsp;name=&#039;pagingItem&#039;&nbsp;id={&#096;id&#096;}&gt;交替显示二{&#096;type&#096;}&lt;/span&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
    访问 /?c=ctrl_test&amp;a=viewPaging
    </div>
</div>