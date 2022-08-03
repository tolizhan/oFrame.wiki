<div class="title">
    <h1>模板引擎</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">存在意义</h2>
    <div class="block">
        目前大多数模版引擎都使用类似替换关键词的方式实现, 比较有名的如 smarty<br>
        这种方式不仅需要使用者学习第三种语法方式, 更重要的是编写的模版结构已是面目全非, 非常不便后期的维护<br>
        而这个模版引擎, 以浏览器可解析的规范作为语法, 以设置编辑器PHP标识符为&quot;&lt;!--&lt;? ?&gt;--&gt;&quot;来高亮语法, 达到高效可维护的目的<br>
        <ol>
            <li>该引擎是以html规范来开发视图层的方案</li>
            <img class="right" src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/htmlTpl_highlight.gif">
            <li>编辑器可语法高亮显示, 方便开发与维护</li>
            <li>永远不删除 html 标签, 仅用 __del 属性标记</li>
            <li>静态预览可以做原型使用, <font color="red">动态编译不破坏html结构</font></li>
            <li>模板默认会加载语言包等额外信息,节省开发时间</li>
            <li>使用 <a href="#htmlLoad">htmlLoad</a> 实现静态页面 include 的功能</li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">开启引擎</h2>
    <div class="block">
        <ol>
            <li>框架配置preloaded加入&quot;of_base_htmlTpl_engine&quot;启动</li>
            <li>模板的路径是 of_view::path() . &#039;/html&#039;, <font color="red">通过of_view::display(&#039;/html/xx.html&#039;) 或 include L::getHtmlTpl(&#039;/html/yy.html&#039;)引用模板</font></li>
            <li>针对的模板是本地浏览无误的静态页 <a href="gettingStarted-demo#error">综合演示中有使用示例</a></li>
            <li>通过框架配置htmlTpl修改语法标识符, 建议保持默认</li>
            <li>通过 框架路径/?c=of_base_htmlTpl_tool 一键清除模版缓存, 生产模式下很有用</li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">引擎解释</h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">标签键<span>_of.htmlTpl.tagKey</span></div>
            紧跟html注释标签后的字符串,用来区分脚本注释与普通注释,如:&lt;!--<font color="red">&lt;?</font> 这里写一些php脚本 <font color="red">?&gt;</font>--&gt;
            <pre>
<font color="red">#模版代码</font>
&lt;!--&nbsp;html标签注释&nbsp;--&gt;
&lt;!--&lt;?
echo&nbsp;&#039;执行php代码,&nbsp;与结束符同行的字符串会被删除&#039;;
?&gt;--&gt;abc
def

<font color="red">#解析效果</font>
&lt;!--&nbsp;html标签注释&nbsp;--&gt;
执行php代码,&nbsp;与结束符同行的字符串会被删除
def</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">属性前缀<span>_of.htmlTpl.attrPre</span></div>
            写在普通属性前面,用来区分脚本属性和普通属性,编译结束后会代替属性的值,如 <font color="red">_</font>value=&quot;php脚本&quot;
            <pre>
<font color="red">#模版代码</font>
&lt;!--&lt;?
//定义变量
$str&nbsp;=&nbsp;&#039;bcd&#039;;
?&gt;--&gt;
&lt;input&nbsp;value=&quot;自动补全&nbsp;echo&quot;&nbsp;_value=&quot;$str&quot;&gt;
&lt;input&nbsp;value=&quot;复杂的语法方式&quot;&nbsp;_value=&quot;echo&nbsp;$str;&quot;&gt;
&lt;input&nbsp;value=&quot;引号切换使用技巧&quot;&nbsp;_value=&#039;&quot;a{$str}e&quot;&#039;&gt;
&lt;input&nbsp;_=&#039;&quot;abcde=\&quot;无属性的将会直至输出:&nbsp;{$str}\&quot;&quot;&#039;&gt;

<font color="red">#解析效果</font>
&lt;input&nbsp;value=&quot;bcd&quot;&gt;
&lt;input&nbsp;value=&quot;bcd&quot;&gt;
&lt;input&nbsp;value=&#039;abcde&#039;&gt;
&lt;input&nbsp;abcde=&#039;无属性的将会直至输出:&nbsp;bcd&#039;&gt;</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">功能前缀<span>_of.htmlTpl.funcPre</span></div>
            用来影响解析行为的属性关键词,如:&lt;input __del &gt;这个标签标记删除(__del)
            <pre>
<font color="red">#模版代码</font>
&lt;!--&lt;?
//定义变量
$str&nbsp;=&nbsp;&#039;bcd&#039;;
?&gt;--&gt;
&lt;div&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;span&nbsp;abc=&quot;替换标签内容&quot;&nbsp;__html=&quot;$str&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;span&gt;1&lt;/span&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;span&gt;2&lt;/span&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/span&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;span&nbsp;abc=&quot;无值删除自身及子标签&quot;&nbsp;__del&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;span&gt;1&lt;/span&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;span&gt;2&lt;/span&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/span&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;ul&nbsp;abc=&quot;有值删除属性&quot;&nbsp;def=&quot;多属性用空格&quot;&nbsp;__del=&quot;abc&nbsp;def&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;li&gt;1&lt;/li&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;li&gt;2&lt;/li&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/ul&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;ul&nbsp;abc=&quot;操作&nbsp;<font color="red">$_vis</font>&nbsp;真假动态显(true)隐(false)标签&quot;&nbsp;__del=&quot;$_vis=&#039;&#039;&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;li&gt;1&lt;/li&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;li&gt;2&lt;/li&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/ul&gt;
&lt;/div&gt;

<font color="red">#解析效果</font>
&lt;div&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;span&nbsp;abc=&quot;替换标签内容&quot;&gt;bcd&lt;/span&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;ul&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;li&gt;1&lt;/li&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;li&gt;2&lt;/li&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/ul&gt;
&lt;/div&gt;</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">脚本位置</div>
            (1)写在带有标签键的注释中,如:&lt;--&lt;? 这里写一些php代码 ?&gt;--&gt; <font color="red">与&quot;--&gt;&quot;在同一行的文本会被删掉</font><br>
            (2)或写在脚本属性中,如:&lt;input _value=&quot;echo &#039;输出文本&#039;;&quot; &gt;)
        </li>
        <li>
            <div class="arguement bottomBorder">脚本写法</div>
            (1)符合URL路径结构的写法 : xx/以当前文件所在位置开始寻径, /xx以网站根目录开始寻径, http://正常解析<br>
            (2)以&#039;;&#039;或&#039;}&#039;结尾的脚本当逻辑程序运行, 如: _value=&quot;&#039;abc&#039;&quot; 等效 _value=&quot;<font color="red">echo</font> &#039;abc&#039;<font color="red">;</font>&quot;<br>
            (3)其它模式当运算表达式处理
        </li>
        <li>
            <div class="arguement bottomBorder">头部特性</div>
            (1)写在头部的注释脚本会优先运行<br>
            (2)涉及路径和标题的脚本写法只能使用(1)或(3)的模式<br>
            (3)title动态内容可以&lt;title __html=&quot;time()&quot;&gt;原标题&lt;/title&gt;<br>
            (4)包含路径的脚本会放在body最下面执行,其它的样式和脚本会放在body最上面执行理
        </li>
        <li>
            <div class="arguement bottomBorder">编译时触发事件</div>
            <font color="red">of::event(&#039;of_base_htmlTpl_engine::compile&#039;, 符合回调结构);</font><br>
            回调函数接受参数为, 配合 getHtmlTpl 来动态加载共有头等文件 {<br>
            &nbsp;&nbsp;&nbsp;&nbsp;&quot;tplObj&quot;  : &amp;模板的hParse对象<br>
            &nbsp;&nbsp;&nbsp;&nbsp;&quot;tplDir&quot;  : 模版的磁盘路径<br>
            }
        </li>
    </ul>
    <h2 class="bottomBorder arguement">语法演示</h2>
    <div class="block">
        <pre>
<table>
<tbody><tr>
    <th>演示描述</th>
    <th>源代码</th>
    <th>演示效果</th>
</tr>
<tr>
    <td>属性演示</td>
    <td>&lt;input _style=&quot;&#039;color: red;&#039;&quot; _=&quot;&#039;value=_属性演示&#039;&quot; value=&quot;原属性&quot; &gt;</td>
    <td><input style="color: red;" value="_属性演示" type="text"></td>
</tr>
<tr>
    <td>__del 演示</td>
    <td>&lt;input __del=&quot;value&quot; value=&quot;删除以&#039; &#039;为分割符的属性,为空删除当前节点&quot; &gt;</td>
    <td><input type="text"></td>
</tr>
<tr>
    <td>__html 演示</td> 
    <td>&lt;div __html=&quot;&#039;&lt;font color=\&#039;red\&#039;&gt;这里写php&lt;/font&gt;&#039;&quot; &gt;&lt;span&gt;原html&lt;/span&gt;&lt;/div&gt;</td>
    <td><div><font color="red">这里写php</font></div></td>
</tr>
<tr>
    <td>普通注释</td>
    <td>&lt;!--  
    echo &#039;这是普通注释&#039;;
--&gt;</td>
    <td><!--
    echo '这是普通注释';
--></td>
</tr>
<tr>
    <td>注释脚本</td>
    <td>&lt;!--&lt;?
    echo &#039;运行php脚本&#039;;
?&gt;--&gt;这一行会被删除<font color="red">在script中不会删除这一行</font>
上一行会被删除</td>
    <td>运行php脚本上一行会被删除</td>
</tr>
<tr>
    <td>js 脚本</td>
    <td>&lt;script type=&quot;tpl&quot;&gt;<font color="red">可以将 type 设置成 tpl,这样在浏览时便不会执行</font>
document.write(&quot;&lt;!--&lt;? echo &#039;输出字符串&#039;; ?&gt;--&gt; : 123&quot;);
&lt;/script&gt;</td>
    <td>输出字符串 : 123</td>
</tr>
<tr>
    <td>等效写法</td>
    <td>
&lt;img src=&quot;http://www.baidu.com/img/baidu_jgylogo3.gif?v=02045799.gif&quot; /&gt;
&lt;img _src=&quot;http://www.baidu.com/img/baidu_jgylogo3.gif?v=02045799.gif&quot; /&gt;
&lt;img _src=&quot;echo &#039;http://www.baidu.com/img/baidu_jgylogo3.gif?v=02045799.gif&#039;;&quot; /&gt;
&lt;img _src=&quot;&#039;http://www.baidu.com/&#039; . &#039;img/baidu_jgylogo3.gif?v=02045799.gif&#039;&quot; /&gt;
    </td>
    <td>
        <img class="right" src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/htmlTpl_baiduLogo.gif">
        <img class="right" src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/htmlTpl_baiduLogo.gif">
        <img class="right" src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/htmlTpl_baiduLogo.gif">
        <img class="right" src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/htmlTpl_baiduLogo.gif">
    </td>
</tr>
<tr>
    <td>动态标题</td>
    <td>&lt;title __html=&quot;time()&quot;&gt;原标题&lt;/title&gt;</td>
    <td>每次刷新页面会读取时间戳</td>
</tr>
<tr>
    <td>路径解析</td>
    <td>&lt;input _value=&quot;xx/mm.js&quot; &gt;</td>
    <td><input value="/OF/edgar/demo/view/html/xx/mm.js" type="text"></td>
</tr>
<tr>
    <td>for循环演示</td>
    <td>&lt;!--&lt;?
for($i = 1; $i &lt; 6; ++$i) {
?&gt;--&gt;
&lt;input type=&quot;text&quot; value=&quot;1&quot; _value=&quot;$i&quot;&gt;
<font color="red">&lt;!--&lt;?
/* 可以用&quot;/* ... */&quot;方式实现批量删除标签<font color="blue">不推荐</font>
?&gt;--&gt;</font>
&lt;input type=&quot;text&quot; value=&quot;2&quot;&gt;
&lt;input type=&quot;text&quot; value=&quot;3&quot;&gt;
&lt;input type=&quot;text&quot; value=&quot;4&quot;&gt;
&lt;input type=&quot;text&quot; value=&quot;5&quot;&gt;
&lt;!--&lt;?
<font color="red">*/</font>
}
?&gt;--&gt;</td>
    <td>
<input value="1" type="text">
<input value="2" type="text">
<input value="3" type="text">
<input value="4" type="text">
<input value="5" type="text">
</td>
</tr>
</tbody></table></pre>
    </div>
    <h2 id="htmlLoad" class="bottomBorder arguement">htmlLoad</h2>
    <div class="block">
        有个问题困扰着前端工程师很多年, 那便是 html 无法像其它语言那样使用 &quot;include&quot; 功能<br>
        现在通过这个 htmlLoad 可以解决这个问题 <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/htmlLoad.zip">下载源码</a><br>
        <pre>
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;使&nbsp;js&nbsp;可以实现&nbsp;include&nbsp;功能
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;示例&nbsp;&lt;script&nbsp;src=&quot;tool.js&quot;&nbsp;include=&quot;head.html&quot;&gt;&lt;/script&gt;
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;src&nbsp;定位到该脚本,&nbsp;include&nbsp;是相对该脚本路径的.html文件
&nbsp;*&nbsp;注明&nbsp;:
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;建议本脚本仅做UI开发使用
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;为了方便后端语言整合,&nbsp;不要使用在js中
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">chrome 浏览器本地调试时, 需带上 --allow-file-access-from-files 启动参数</font>
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">firefox 浏览器本地调试时, 访问&quot;about:config&quot; 将 security.fileuri.strict_origin_policy 改为 false</font>
&nbsp;*/
&lt;!doctype&nbsp;html&gt;
&lt;html&gt;
&lt;head&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;meta&nbsp;charset=&quot;UTF-8&quot;&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;title&gt;js&nbsp;include&nbsp;演示&lt;/title&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;script&nbsp;src=&quot;code/load.js&quot;&nbsp;include=&quot;../head.html&quot;&gt;<font color="red">此处include为相对code的路径</font>&lt;/script&gt;
&lt;/head&gt;
&lt;body&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;script&gt;alert(&#039;主体展示&#039;)&lt;/script&gt;
&nbsp;&nbsp;&nbsp;&nbsp;主体内容
&nbsp;&nbsp;&nbsp;&nbsp;&lt;script&gt;L.open(&#039;tip&#039;)(&#039;<font color="red">静态页面调用框架集成插件演示成功</font>&#039;,&nbsp;false);&lt;/script&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;script&nbsp;src=&quot;code/load.js&quot;&nbsp;include=&quot;../foot.html&quot;&gt;&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
    如果需要静态页面中调用 of 中封装好的js插件时, 只需要在一个共用文件中加如下代码即可
    <pre>
&lt;script&nbsp;__del&gt;
/**
&nbsp;*&nbsp;描述&nbsp;:&nbsp;本地可调用&nbsp;of&nbsp;框架中的js扩展
&nbsp;*&nbsp;注明&nbsp;:&nbsp;<font color="red">需要放在 htmlLoad 的加载文件中, 如上例中的&quot;head.html&quot;中</font>
&nbsp;*/
+function&nbsp;()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//当前文件,&nbsp;htmlLoad&nbsp;自动填充不要修改
&nbsp;&nbsp;&nbsp;&nbsp;var&nbsp;src&nbsp;=&nbsp;&quot;&quot;;

&nbsp;&nbsp;&nbsp;&nbsp;//配置系统根目录
&nbsp;&nbsp;&nbsp;&nbsp;window.ROOT_URL&nbsp;=&nbsp;src&nbsp;+&nbsp;&quot;../..&quot;;
&nbsp;&nbsp;&nbsp;&nbsp;//配置框架根目录
&nbsp;&nbsp;&nbsp;&nbsp;window.OF_URL&nbsp;&nbsp;&nbsp;=&nbsp;ROOT_URL&nbsp;+&nbsp;&quot;/include/of&quot;;
&nbsp;&nbsp;&nbsp;&nbsp;//配置视图根目录
&nbsp;&nbsp;&nbsp;&nbsp;window.VIEW_URL&nbsp;=&nbsp;ROOT_URL&nbsp;+&nbsp;&quot;/view&quot;;

&nbsp;&nbsp;&nbsp;&nbsp;//加载jquery
&nbsp;&nbsp;&nbsp;&nbsp;document.write(&#039;&lt;script&nbsp;src&#039;&nbsp;+&nbsp;&#039;=&quot;&#039;&nbsp;+&nbsp;OF_URL&nbsp;+&nbsp;&#039;/att/link/jquery.js&quot;&gt;&lt;/&#039;&nbsp;+&nbsp;&#039;script&gt;&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;//加载L.js&nbsp;addin属性以项目为根目录可指定js集成插件位置
&nbsp;&nbsp;&nbsp;&nbsp;document.write(&#039;&lt;script&nbsp;src&#039;&nbsp;+&nbsp;&#039;=&quot;&#039;&nbsp;+&nbsp;OF_URL&nbsp;+&nbsp;&#039;/att/link/L.js&quot;&nbsp;addin=&quot;&quot;&gt;&lt;/&#039;&nbsp;+&nbsp;&#039;script&gt;&#039;);
}();
&lt;/script&gt;</pre>
    </div>
</div>