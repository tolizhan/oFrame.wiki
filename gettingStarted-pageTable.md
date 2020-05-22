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
                <pre class="block"><font color="red">如果不存在 &quot;_attr&quot; 属性, 则当前数组按 &quot;_attr&quot; 数组处理</font> {
    页头文本 : 默认=同 &quot;_attr.body.html&quot; 属性 {
        子页头  : 同 页头文本 结构
        &quot;_attr&quot; : 列属性, 默认=null {
            &quot;attr&quot; : 页头属性, 默认=&quot;&quot;
            &quot;body&quot; : 列体信息, 默认=&quot;&quot;, 字符串=同 &quot;html&quot; 属性, 对象={
                &quot;attr&quot; : 列体属性, 默认=&quot;&quot;, <font color="red">使用{`命名空间:字段名`}显示字段内容,&quot;_&quot;开头的字段名不会被转成html编码, `{`转义`}</font>, 如 : &#039;id=&quot;id_{`id`}&quot;&#039;
                &quot;html&quot; : 列体内容, 默认=&quot;&quot;, <font color="red">使用{`命名空间:字段名`}显示字段内容,&quot;_&quot;开头的字段名不会被转成html编码, `{`转义`}</font>, 如 : &#039;{`value`}&#039;
            }
            &quot;html&quot; : 页头内容, 默认=&quot;&quot;, 字符串=同 &quot;0&quot; 属性, 数组=[页头前html, 页头后html]
            &quot;sort&quot; : 排序字段, 默认=不排序, 可以用&quot;,&quot;分割排序多个
            &quot;row&quot;  : 纵向跨度, 默认=自动计算, table的rowspan功能
        }
    }
    &quot;_atrr&quot; : 全局属性 {
        &quot;call&quot;   : 回调一次 &quot;data&quot; 当页数据, 符合<a href="helpManual-controller#callFunc">统一回调结构</a>, 默认=不回调, <font color="red">接收参数({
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
        &quot;data&quot;   : 获取数据, 默认=[], 字符串=sql语句{`LIMIT`}可以自定义limt的位置, 数组=单页二维数据(<a href="#pagingArrData">参考 数据交互结构</a>)
        &quot;dbPool&quot; : 数据库连接池, 默认=default
        &quot;items&quot;  : 数据长度, 
            数字 = 总数据长度, 
            sql  = 以`c`字段做为长度, 
            -1   = 不计算页数, 
            默认 = data是数组时为-1, sql时查询总长
        &quot;params&quot; : 终端与服务的共享数据, 默认={}, <font color="red">此处为防注入数据(即:&quot;&#039;&quot; =&gt; &quot;\&#039;&quot;), 操作时请注意这一点</font>
        &quot;size&quot;   : 每页数据量, 默认=_of.com.com::paging.size || 10

             <font color="red">以下存在页头时生效</font>
        &quot;action&quot; : 翻页动作html, 默认=系统内部生成, <font color="red">具体参考高级分页-&gt;模版元素</font>
        &quot;attr&quot;   : 分页属性, 默认=&quot;&quot;, 字符串=同 &quot;table&quot; 属性, 数组={
            &quot;table&quot; : 整个分页属性
            &quot;btr&quot;   : 分页体 tr 属性
        }
        &quot;empty&quot;  : 空数据展示界面, 默认=&quot;&quot;, 字符串=同 &quot;html&quot; 属性, 数组={
            &quot;attr&quot; : 界面属性, 默认=&quot;&quot;
            &quot;html&quot; : 界面内容, 默认=&quot;&quot;
        }
        &quot;event&quot;  : 初始化和翻页前后调用的一段js代码, 默认=不调用, <font color="red">this=当期分页, type=回调类型(init, before, after)</font>
        &quot;fbar&quot;   : 自定义导航区html, 默认=&quot;&quot;
        &quot;method&quot; : 通信时位置(__METHOD__), <font color="red">必填</font>
        &quot;page&quot;   : 初始页数, 默认1
        &quot;save&quot;   : 保存浏览状态, 默认=不保存, 字符串=区分不同环境的关键词(如 : 用户ID=区分不同用户)
        &quot;space&quot;  : 命名空间, 默认=&quot;&quot;, 可以实现分页嵌套分页功能
    }
}</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> params <span> config 为字符串时启用</span> </span>
            <div class="box">
                <pre class="block">{
    &#039;params&#039; : 传递给分页的参数, 默认=缺省值
    &#039;config&#039; : 替换 原始配置 非顶级 &quot;_attr&quot; 属性, 默认=原始配置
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
            <span class="arguement"> L.paging() <span>初始化全部分页</span> </span>
            <div class="box">默认会自动调用, 只在动态生成分页时需手动调用</div>
        </li>
        <li>
            <span class="arguement"> 分页对象.paging(type, mode = null) <span> 分页功能操作</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">type<span>功能区分</span></div>
                <pre class="block">
数字 : 跳转到指定页面, 1=第一页, -1=最后一页
+/-n : 以当期页向后/前移动页数, &#039;+1&#039;=下一页, &#039;-1&#039;=上一页
排序 : 排序指定字段, &#039;字段名 ASC/DESC&#039;, 如: &#039;a ASC, b DESC&#039;=正序a,倒序b
条数 : 指定每页展示数量. &#039;数字&#039;, 如: &#039;4&#039;=每页显示4条
null : 返回分页参数{&quot;method&quot;:分页方法,&quot;items&quot;:总条目数,&quot;size&quot;:每页条数,&quot;page&quot;:当前页数,&quot;sort&quot;:排序状态{字段名:ASC / DESC, ...}}
无值 : 返回共享参数
对象 : 修改共享参数始配置
</pre>
                <div class="arguement bottomBorder">mode</div>
                <pre class="block">
<font color="red">当type为对象或mode为true时会重新计算分页数, 同时type为对象mode还有如下作用</font>
true  = 完全代替参数并刷新
false = 完全代替参数不刷新
null  = 单层替换参数并刷新(默认)
</pre>
            </div>
        </li>
        <li>
            <span class="arguement"> L.data(&#039;paging.after[]&#039; | &#039;paging.before[]&#039; | &#039;paging.init[]&#039;, 回调方法(type = 回调类型)) <span> 注册回调 </span> </span>
            <div class="box">
                <pre>
L.data(&#039;paging.before[]&#039;, function(type) {
    alert(this);                              //指向回调分页
    alert(type);                              //&#039;before&#039;更新分页前, 还有(&#039;init&#039; = 初始化完成, &#039;after&#039; = 更新分页后)
    return false;                             //阻止之后的回调及分页请求
});
</pre>
        </div></li>
    </ul>
    <h2 class="bottomBorder arguement">
        分页安全
        <span class="fontSize">为了保证系统安全,增加分页授权概念,通过判断用户或简单验证是否允许访问分页</span>
    </h2>
    <div class="block">
        <span class="arguement"> 配置 _of.com.com::paging.check 设置 </span>
        <div class="box">
            <div class="arguement bottomBorder">字符串<span>以@开头的字符串作为正则验证是否通过</span></div>
            <div class="arguement bottomBorder">系统回调<span>符合系统回调规范,接收参数为&quot;类名::方法名&quot;格式</span></div>
        </div>
    </div>
    <h2 class="bottomBorder">
        分页演示
    </h2>
    <div class="block">
        <pre>
class demo_ofControllers {<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/pageTable_layout.jpg" style="float:right; width:600px;">
    /**
     * 描述 : <font color="red">通过 echo $this-&gt;paging() 输出分页</font>
     *        <font color="red">$params 接收初始化与js共享参数</font>
     */
    public function paging(<font color="red">$params</font> = array()) {
        $sql = &#039;SELECT
            id, type
        FROM
            t_questions_info&#039;;<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/pageTable_demo.png" style="float:right; width:600px;">

        $config = array(
            &#039;id&#039;    =&gt; array(
                &#039;_attr&#039; =&gt; array(
                    &#039;body&#039; =&gt; &#039;排序的id : {`id`}&#039;,
                    &#039;sort&#039; =&gt; &#039;id&#039;
                )
            ),
            &#039;name&#039;  =&gt; &#039;&lt;font color=red&gt;`{`type`}显示的数据&lt;/font&gt; : {`type`}&#039;,
            &#039;_attr&#039; =&gt; array(
                &#039;data&#039;   =&gt; &amp;$sql,
                &#039;params&#039; =&gt; &amp;$params,
                &#039;method&#039; =&gt; __METHOD__
            )
        );
        return of_base_com_com::paging($config);
    }
}</pre>
    </div>
    <h2 class="bottomBorder">
        高级分页
    </h2>
    <div class="block">
        <pre>
/**
 * <font color="red">自定义 html 模版时使用, 以 name 作为元素的区分</font>
 * <font color="red">自定义 html 时需引用 OF_URL . &quot;/att/com/com/paging/main.js&quot;</font>
 * <font color="red">pagingBlock 添加 style=&quot;visibility: hidden;&quot; 样式会获得更好的初始加载效果</font>
 */
模版元素 : {
    分页结构 : name=&quot;pagingBlock&quot; method=&quot;请求方法&quot; <font color="red">style=&quot;visibility: hidden;&quot;</font> items=&quot;总条数,空为自动查询&quot; size=&quot;每页显示数&quot; page=&quot;当期页数&quot; params=&quot;json共享数据&quot; event=&quot;事件回调脚本&quot; save=&quot;保存状态&quot;
    单条数据 : name=&quot;pagingItem&quot; 使用{`字段名`}替换数据,&quot;`&quot;做为转义字符
    空无展示 : name=&quot;pagingEmpty&quot;
    请求提示 : name=&quot;pagingWait&quot;
    排序按钮 : name=&quot;pagingSort&quot; sort=&quot;以&#039;,&#039;分隔的字段名&quot;
    首页按钮 : name=&quot;pagingFirst&quot; 
    上一按钮 : name=&quot;pagingPrev&quot; 
    下一按钮 : name=&quot;pagingNext&quot; 
    尾页按钮 : name=&quot;pagingLast&quot; 
    数据总数 : name=&quot;pagingCount&quot; 须拥有innerHTML属性
    当期位置 : name=&quot;pagingPage&quot; 须拥有innerHTML属性
    跳转位置 : name=&quot;pagingJump&quot; 如果拥有nth=&quot;第{`p+1`}页&quot;属性,则点击跳转(其中p=当前页,m=最大页,无效的分页会被隐藏),否则可以使用input[type=text]回车跳转
    数据条数 : name=&quot;pagingSize&quot; input[type=text]
    额外工具 : name=&quot;pagingFbar&quot; 默认分页使用
}

命名空间 :
    当我们需要分页中嵌套另一个或多个分页时,可以使用命名空间来区分不同分页数据
    将 pagingBlock 块加前缀&quot;命名:&quot;, 如: <font color="red">name=&quot;demo:pagingBlock&quot; 这样便启用了命名空间</font>
    接着这个分页下的其它name值前缀为&quot;demo:&quot;的均归作为这个分页的元素
    然后将{`字段名`}改为{`命名:字段名`}, 如: {`demo:test`} 就会接收这个分页数据
    没有修改或为其它命名的将作为其对应父类分页的元素或接收对应父类分页的数据

模版示例 :
&lt;div name=&#039;pagingBlock&#039; method=&#039;demo_index::paging&#039;&gt;
    &lt;span name=&#039;pagingItem&#039; id={`id`}&gt;交替显示一{`value`}&lt;/span&gt;
    &lt;span name=&#039;pagingItem&#039; id={`id`}&gt;交替显示二{`value`}&lt;/span&gt;
&lt;/div&gt;

<hr>
/**
 * 描述 : <font id="pagingArrData" color="red">全局 _attr.data 为数组时使用</font>
 */
请求数据交互结构($_POST) : {
    &#039;method&#039; : 请求方法 类名::方法名
    &#039;items&#039;  : 总数据条目数, &#039;&#039;=重新查询
    &#039;size&#039;   : 每页显示数
    &#039;page&#039;   : 当期页数
    &#039;sort&#039;   : 排序字段
    &#039;params&#039; : 共享参数
    &#039;data&#039;   : 响应的二维数据
}</pre>
    </div>
</div>