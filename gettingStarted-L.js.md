<div class="title">
    <h1>js L对象</h1>
</div>
<div class="content">
    <h2 class="bottomBorder"> window.L, window.ROOT_URL, window.OF_URL, window.VIEW_URL </h2>
    <div class="block">
        <ol>
            <li>window.L 是独立存在的jquery补充 <font color="red">通过of_view::head()加载</font></li>
            <li>window.ROOT_URL 网站根路径</li>
            <li>window.OF_URL 框架根路径</li>
            <li>window.VIEW_URL 当前的视图路径</li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement"> L.ajax(value, data = null, func = null) <span class="fontSize">Ajax请求, 请求对象</span> </h2>
    <ul class="block">
        <li>
            <span class="arguement"> value <span>请求参数,所有项均不是必填项</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">字符串<span>请求地址(data, func参数启用)</span></div>
                <div class="arguement bottomBorder">对象<span>请求参数</span></div>
                <pre class="block">{
    &quot;async&quot;   : true(默认) = 异步请求,false = 同步请求
    &quot;context&quot; : 指定方法回调的this对象,默认window
    &quot;data&quot;    : 字符串=post数据,{&#039;get&#039;:obj|str, &#039;post&#039;:obj|str}=综合数据
    &quot;error&quot;   : 错误时回调(请求对象)
    &quot;success&quot; : 成功时回调(请求的文本, 请求对象)
    &quot;url&quot;     : 请求地址,默认当前网址
}</pre>
            </div>
        </li>
        <li><span class="arguement"> data <span>方法=代替func, 其它=value.data</span> </span></li>
        <li><span class="arguement"> func <span>相当于value.success</span> </span></li>
    </ul>
    <div class="block">
        <pre>/**
 * <font color="red">返回结构</font> : {
 *     &quot;ajax&quot;   : ajax的对象
 *     &quot;config&quot; : 生成的配置文件(完整value对象参数)
 * }
 */
L.ajax({                                                               //方式一
    &quot;data&quot;    : {&#039;get&#039; : {&#039;c&#039; : 5}, &#039;post&#039; : {&#039;a&#039; : 6}},
    &quot;success&quot; : function(data) { alert(data); }
});
L.ajax(&#039;&#039;, {&#039;get&#039; : {&#039;c&#039; : 5}, &#039;post&#039; : {&#039;a&#039; : 6}}, function(data){    //方式二
    alert(data);
})</pre>
    </div>
    <h2 class="bottomBorder"> L.browser </h2>
    <div class="block"> 判断浏览器类型(IE, chrome, friefox)及版本
        <pre>&lt;script&gt;
alert(&#039;IE ? &#039; + L.browser.msie);
alert(&#039;chrome ? &#039; + L.browser.webkit);
alert(&#039;friefox ? &#039; + L.browser.mozilla);
alert(&#039;版本 : &#039; + L.browser.version);
&lt;/script&gt;</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.cookie(value, path = &#039;/&#039;, expi = null) <span class="fontSize">cookie相关操作</span> </h2>
    <ul class="block">
        <li>
            <span class="arguement"> value <span>操作cookie的值</span> </span>
            <div class="box">
                <div class="arguement bottomBorder">默认<span>返回完整cookie列表</span></div>
                <div class="arguement bottomBorder">对象<span>true=读取, false=删除, 其它=赋值</span></div>
                <div class="arguement bottomBorder">字符串<span>以&#039;; &#039;为分隔符,&#039;`&#039;使用时用&#039;``&#039;,&#039;`t&#039;=读取,&#039;`f&#039;=删除,其它赋值</span>
            </div>
        </div></li>
        <li><span class="arguement"> path <span>指定删除设置的使用路径, &#039;/&#039;(默认)=网站根路径, &#039;&#039;=当前页, 其它=指定页面</span> </span></li>
        <li><span class="arguement"> expi <span>指定设置的过期时间,数字=有效时间(毫秒),&#039;2012-12-21[ 15:14:35]&#039;=指定过期时间,日期对象=使用给定的时间,其它(默认)=关闭浏览器过期</span> </span></li>
    </ul>
    <div class="block">
        <pre>/**
 * <font color="red">返回结构</font> : 按照查询顺序的数据 
 *      单个查询 : 查询数据(成功为字符串,失败为undefined)
 *      多个查询 : [查询数据, ...]
 */
L.cookie();                                                        //返回完整cookie对象
L.cookie(&#039;c[get]=`t; c[set]=k``k; c[del]=`f&#039;);                     //查询`t, 删除`f
L.cookie({&#039;c&#039; : {&#039;get&#039; : true, &#039;set&#039; : &#039;k`k&#039;, &#039;del&#039; : false}});    //查询true, 删除false</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.count(value, asNum = false) <span class="fontSize">获取数组或对象的实际长度</span> </h2>
    <ul class="block">
        <li><span class="arguement"> value <span>指定计算长度的数据</span> </span></li>
        <li><span class="arguement"> asNum <span>仅数字格式的长度(非bool=数组对象互转),true|array=返回数字最大值 + 1,false(默认)|object=实际长度</span> </span></li>
    </ul>
    <div class="block">
        <pre>var m = {&quot;1&quot; : 1, &quot;3&quot; : &#039;3&#039;, &quot;c&quot; : &quot;c&quot;};
L.count(m);           // 3 (完整长度)
L.count(m, true)      // 4 (最大数字 + 1)
L.count(m, m = [])    // 4 (<font color="red">m对象转数组</font>)
L.count(m, m = {})    // 2 (<font color="red">m数组转对象</font>)</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.data(name, value, unique) <span class="fontSize">全局数据读取与设置</span> </h2>
    <ul class="block">
        <li><span class="arguement"> name <span>字符串=读取或设置数据(符合L.val规范), null=删除数据</span> </span></li>
        <li><span class="arguement"> value <span>设置时=指定设置数据, 删除时=指定删除位置(name的字符串)</span> </span></li>
        <li><span class="arguement"> unique <span>true=完全去重, null(默认)=方法去重, false=从不去重</span> </span></li>
    </ul>
    <div class="block">
        <pre>
var m = function(){};    //定义一个方法
L.data(&#039;c[m][]&#039;, m);     //添加方法
L.data(&#039;c[m][]&#039;, m);     //<font color="red">添加失败,方法去重</font></pre>
    </div>
    <h2 class="bottomBorder arguement"> L.each(arg0, arg1, ...argX = undefined) <span class="fontSize">遍历操作</span> </h2>
    <ul class="block">
        <li><span class="arguement"> arg0 <span>指定要遍历的数组,对象</span> </span></li>
        <li><span class="arguement"> arg1 <span>遍历方式,对象数组=单层合并,true=深层合并,false=单层补充,null=深层补充,方法=this为value的调用(arg0键, arg0, ...argX)</span> </span></li>
        <li><span class="arguement"> argX <span>若干元素</span> </span></li>
    </ul>
    <div class="block">
        <pre>/**
 * arg1为方法时,返回方法返回值并终止遍历
 * arg1遍历方式,返回合并完成的arg0对象
 */
L.each([1,2,3], function(){
    alert(this);                    // 弹出 1,2,3
});</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.entity(value, encode = true) <span class="fontSize">html实体编码互转</span> </h2>
    <ul class="block">
        <li><span class="arguement"> value <span>指定编码解码数据</span> </span></li>
        <li><span class="arguement"> encode <span>true(默认)=编码(&amp;lt;), false=解码(&lt;)</span> </span></li>
    </ul>
    <div class="block">
        <pre>L.entity(&#039;&lt;&#039;, true);        // &amp;lt;
L.entity(&#039;&amp;lt;&#039;, false);    // &lt;</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.event(obj = window, type, func = null, isAdd = true) <span class="fontSize">事件操作</span> </h2>
    <ul class="block">
        <li><span class="arguement"> 添加监听 <span>(元素, 类型, 方法)</span> </span></li>
        <li><span class="arguement"> 移除监听 <span>(元素, 类型, 方法, false)</span> </span></li>
        <li><span class="arguement"> 触发事件 <span>(元素, 类型, 模拟 = {})</span> </span></li>
        <li><span class="arguement"> 移除事件 <span>(元素, 类型, false)</span> </span></li>
        <li><span class="arguement"> 原始事件 <span>(指定窗体window默认当前窗体) 失败返回false</span> </span></li>
        <li><span class="arguement"> ready监听<span>(方法)</span> </span></li>
    </ul>
    <div class="block">
        <pre>/**
 * <font color="red">实参结构(evt)</font> : {
 *     &quot;target&quot;    : 事件元素
 *     &quot;type&quot;      : 事件类型
 *     &quot;event&quot;     : 原始事件
 *     &quot;isDefault&quot; : 可修改是(true)否(false)默认动作
 *     &quot;isBubble&quot;  : 可修改是(true)否(false)默认冒泡
 * }
 */
L.event(function(evt){
    alert(&#039;现在页面可交互&#039;)
});
L.event(document.body, &#039;click mouseover&#039;, function(evt){    //可以<font color="red">用空格分隔同时绑定多个事件</font>
    L.event();                                              //读取原始事件对象(<font color="red">任何浏览器target都存在</font>), 当不能得到 evt 参数时很有用
    return false;                                           //通过return false;同时<font color="red">阻止 默认动作 与 冒泡</font>
});
L.event(document.body, &#039;click&#039;, {&#039;isBubble&#039; : false});      //触发 点击, 模拟 禁止冒泡</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.json(value, encode = false) <span class="fontSize">json的编码与解码,失败返回undefined</span> </h2>
    <ul class="block">
        <li><span class="arguement"> value <span>对象=转成字符串, 字符串=转成对象</span> </span></li>
        <li><span class="arguement"> encode <span>true=强制编码成字符串</span> </span></li>
    </ul>
    <div class="block">
        <pre>L.json({&#039;a&#039; : 2});      // &#039;{&quot;a&quot; : 2}&#039;
L.json(&#039;{&quot;a&quot; : 2}&#039;);    // {&quot;a&quot; : 2}</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.open(name, param = undefined, win = window) <span class="fontSize">打开对应插件, 根据 OF_URL/addin/config.js 文件</span> </h2>
    <ul class="block">
        <li> 
            <span class="arguement"> name <span>插件名称</span> </span>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">wDate<span>加载日期控件</span></div>
                    <b>param</b>
                    <div class="box">
                        <div class="arguement bottomBorder">obj<span>object</span></div>
                        <div class="block"> <b>默认 : </b>undefined<br>
                            指定控件绑定的对象,如果是INPUT对象,将赋予Wdate样式 </div>
                        <div class="arguement bottomBorder">type<span>string</span></div>
                        <div class="block"> <b>默认 : </b>click<br>
                            指定绑定事件的类型,默认点击事件,<font color="red">obj属性不指定无效</font> </div>
                        <div class="arguement bottomBorder">params<span>object</span></div>
                        <div class="block"> <b>默认 : </b>undefined<br>
                            像该控件传递的参数,<a href="integrated-wDate">详细</a> </div>
                    </div>
                </li>
                <li>
                    <div class="arguement bottomBorder">zTree<span>加载树控件</span></div>
                    <b>param</b>
                    <div class="box">
                        <div class="arguement bottomBorder">expand<span>array</span></div>
                        <div class="block"> <b>默认 : </b>undefined<br>
                            可包含excheck(选择框)与exedit(编辑支持),<a href="integrated-zTree">详细</a></div>
                    </div>
                </li>
                <li>
                    <div class="arguement bottomBorder">oDialogDiv<span>加载弹出层</span></div>
                    oDialogDiv是oFileManager的一部分,<a href="integrated-oDialogDiv">详细</a>
                    <pre>
<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/L.js_oDialogDiv.jpg" class="right">&lt;script&gt;
window.L.openCom(&#039;oDialogDiv&#039;)(
    &quot;点击确认获取取消&quot;, 
    &#039;text:&lt;div style=&quot;width:200px; height:20px; border:1px solid #000&quot;&gt;&lt;/div&gt;&#039;, 
    &quot;auto&quot;, 
    &quot;auto&quot;, 
    [2, function(mm) {
        alert(mm?&#039;你点击了确认&#039;:&#039;你点击了取消&#039;)
    }]
);
&lt;/script&gt;</pre>
                </li>
                <li>
                    <div class="arguement bottomBorder">oFM<span>加载文件管理系统</span></div>
                    oFM全称oFileManager,一个文件管理系统,同时继承了oDialogDiv,ofPlayer,oEditor及Uploadify<a href="integrated-oFileManager#LoFM">详细</a>
                    <pre>
&lt;script&gt;
window.L.openCom(&#039;oFM&#039;)(
    function(systemObj,callBackObj)    //当用户选择指定文件时,回调函数
    {
        alert(systemObj.url);
    },
    {&#039;lizhan&#039;:5},    //回调参数,作为第二个参数传的给selectFileCallBackFun
    false,    //选择后自动关闭文件浏览器页面,默认true
    {fileExt:&#039;txt;doc&#039;,browseDir:&#039;/.&#039;,selectExt:&#039;exe;txt&#039;}    //系统参数,定义权限路径等等操作
);
&lt;/script&gt;</pre>
                </li>
                <li>
                    <div class="arguement bottomBorder">oEditor<span>加载富文本编辑器</span></div>
                    整合在oFileManager上,<a href="integrated-oEditor">详细</a>
                    <pre>&lt;textarea id=&quot;myArea1&quot; style=&quot;width:50%; height:300px; display:none;&quot;&gt;&lt;/textarea&gt;
&lt;script&gt;
if(window.L.openCom(&#039;oEditor&#039;))
{
    var oEditorObj=new oEditor(
        {
            fullPanel : true    //显示全部操作按钮
            ,maxHeight : 300    //最大滚动条出现高度
            ,CustomConfig:
                {
                    AnswerSelect:    //答案关系,包括类型,回调等等
                        {
                            AnswerType:&quot;textbox&quot;    //插入答案的类型
                        }
                    ,oFileManager:                                            //oFileManager配置文件
                        {
                            quickUploadDir:{                                  //各类型的文件快速上传路径
                                img         : &#039;/pictures/..quickUpload&#039;       //图片快速上传文件夹
                                ,media      : &#039;/media/..quickUpload&#039;          //媒体快速上传文件夹
                                ,attachment : &#039;/attachment/..quickUpload&#039;     //媒体快速上传文件夹
                            }
                            ,browseDir:{                                      //各类型文件预览文件夹
                                img         : &#039;/pictures&#039;                     //图片预览文件夹
                                ,media      : &#039;/media&#039;                        //媒体预览文件夹
                                ,attachment : &#039;/attachment&#039;                   //附件上传文件夹
                            }
                        }
                }
        }
    ).panelInstance(&#039;myArea1&#039;);
}
&lt;/script&gt;</pre>
                </li>
                <li>
                    <div class="arguement bottomBorder">oUpload<span>加载上传组件<a href="integrated-oUpload">详细</a></span></div>
                    <pre><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/L.js_upload.jpg" class="right">&lt;input type=&quot;button&quot; value=&quot;打开oUpload&quot; id=&quot;oUpload&quot;&gt;
&lt;script&gt;
L.open(&#039;oUpload&#039;, {
    &#039;node&#039;  : document.getElementById(&#039;oUpload&#039;),
    &#039;auto&#039;  : false,
    &#039;multi&#039; : true,
    &#039;call&#039;  : function () {
        document.title = this.setting(&#039;queueSize&#039;);                                                                 //剩余上传数量
        this.node.value = arguments[3];                                                                             //文件路径
    }
});
&lt;/script&gt;</pre>
                </li>
                <li>
                    <div class="arguement bottomBorder">eCharts<span>加载图表组件</span></div>
                    一个第三方图表工具,<a href="integrated-echarts">详细</a>
                    <pre><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/L.js_eCharts.png" class="right">var eCharts = window.L.openCom(&#039;eCharts&#039;, {    //返回图表对象
    &#039;obj&#039;       : document.getElementById(&#039;eChartsMain&#039;),
    &#039;setOption&#039; : {
        tooltip : {
            trigger: &#039;axis&#039;
        },
        legend: {
            data:[&#039;邮件营销&#039;,&#039;联盟广告&#039;,&#039;视频广告&#039;,&#039;直接访问&#039;,&#039;搜索引擎&#039;]
        },
        xAxis : [
            {
                type : &#039;category&#039;,
                boundaryGap : false,
                data : [&#039;周一&#039;,&#039;周二&#039;,&#039;周三&#039;,&#039;周四&#039;,&#039;周五&#039;,&#039;周六&#039;,&#039;周日&#039;]
            }
        ],
        yAxis : [
            {
                type : &#039;value&#039;,
                splitArea : {show : true}
            }
        ],
        series : [
            {
                name:&#039;邮件营销&#039;,
                type:&#039;line&#039;,
                stack: &#039;总量&#039;,
                data:[120, 132, 101, 134, 90, 230, 210]
            },
            {
                name:&#039;联盟广告&#039;,
                type:&#039;line&#039;,
                stack: &#039;总量&#039;,
                data:[220, 182, 191, 234, 290, 330, 310]
            },
            {
                name:&#039;视频广告&#039;,
                type:&#039;line&#039;,
                stack: &#039;总量&#039;,
                data:[150, 232, 201, 154, 190, 330, 410]
            },
            {
                name:&#039;直接访问&#039;,
                type:&#039;line&#039;,
                stack: &#039;总量&#039;,
                data:[320, 332, 301, 334, 390, 330, 320]
            },
            {
                name:&#039;搜索引擎&#039;,
                type:&#039;line&#039;,
                stack: &#039;总量&#039;,
                data:[820, 932, 901, 934, 1290, 1330, 1320]
            }
        ]
    }
});</pre>
                </li>
            </ul>
        </li>
        <li> <span class="arguement"> param <span>传递参数,对应说明参看name的<b>param参数说明</b></span> </span> </li>
        <li> <span class="arguement"> win <span>指定window, 默认当前</span> </span> </li>
    </ul>
    <h2 class="bottomBorder arguement"> L.param(value, separ = &#039;&amp;&#039;) <span class="fontSize">URL请求参数互转</span> </h2>
    <ul class="block">
        <li><span class="arguement"> value <span>字符串=转成对象,对象=转成字符串</span> </span></li>
        <li><span class="arguement"> separ <span>分隔符,默认&#039;&amp;&#039;</span> </span></li>
    </ul>
    <div class="block">
        <pre>L.param({&quot;a&quot; : [1]});    // &quot;a[0]=1&quot;
L.param(&quot;a[0]=1&quot;);       // {&quot;a&quot; : {&quot;0&quot; : 1}}</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.search(data, value, area = &#039;&#039;) <span class="fontSize">在对象中搜索指定值</span> </h2>
    <ul class="block">
        <li><span class="arguement"> data <span>指定被搜索的对象</span> </span></li>
        <li><span class="arguement"> value <span>指定要查找的数据</span> </span></li>
        <li><span class="arguement"> area <span>指定查询区域, 默认=&#039;&#039;</span> </span></li>
    </ul>
    <div class="block">
        <pre>/**
 * <font color="red">成功返回包含索引键的数组, 失败返回false</font>
 */
L.search(data, &#039;1&#039;);           //遍历判断是否 data[key] === &#039;1&#039;
L.search(data, &#039;1&#039;, &#039;m.c&#039;);    //遍历判断是否 data[key].m.c === &#039;1&#039;</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.type(value, type = null) <span class="fontSize">获取指定参数的原型,类似于typeof</span> </h2>
    <ul class="block">
        <li><span class="arguement"> value <span>指定获取原型的参数</span> </span></li>
        <li><span class="arguement"> type <span>true=是数组或对象, false=是否引用传值, null(默认)=返回原型字符串</span> </span></li>
    </ul>
    <div class="block">
        <pre>L.type([]);          // &quot;array&quot;
L.type([], true);    // true
L.type(&#039;&#039;, true);    // false</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.val(obj, pos, val = undefined) <span class="fontSize">可以使用&#039;m[-1].c&#039;方式读取或设置对象</span> </h2>
    <ul class="block">
        <li><span class="arguement"> obj <span>对象=操作的对象(默认=window),字符串=参数下移(代替pos)</span> </span></li>
        <li><span class="arguement"> pos <span>定位字符串,&#039;.&#039;代表对象操作,&#039;[负数或空]&#039;代表从尾部开始的位置 </span></span></li>
        <li><span class="arguement"> val <span>undefined(默认)=读取,其它=赋值</span> </span></li>
    </ul>
    <div class="block">
        <pre>/**
 * 注意说明 :
 *     <font color="red">&#039;[].`&#039;是关键词,使用时前面加&#039;`&#039;, 如:&#039;m.a`.c&#039;代表m[&#039;a.c&#039;]</font>
 *     <font color="red">&#039;[xxx]&#039;的值不存在时创建数组,&#039;.&#039;创建对象</font>
 *     <font color="red">&#039;[]&#039;和&#039;.&#039;对数组和对象均适用,如:window.m = {&#039;c&#039; : []}; L.var(&#039;m[c].d&#039;, 5); 此时 m.c.d 等于 5;</font>
 * 返回结构 :
 *     <font color="red">读取时,返回读取数据,失败返回undefined</font>
 *     <font color="red">赋值时,返回{&#039;obj&#039; : obj对象, &#039;val&#039; : val值}对象</font>
 */
var m = {};
L.val(m, &#039;c[].5&#039;, 10);         // m.c[0][5] === 10
L.val(m, &#039;c[-1].5&#039;) === 10;    // true
</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.window(node) <span class="fontSize">获得任意节点的window对象</span> </h2>
    <ul class="block">
        <li><span class="arguement"> node <span>指定节点</span> </span></li>
    </ul>
    <div class="block">
        <pre>/**
 * <font color="red">成功返回window对象,没找到返回undefined</font>
 */
L.window(document.body) === window;    // true
</pre>
    </div>
    <h2 class="bottomBorder arguement"> L.extension <span class="fontSize">依赖于此对象扩展所注册的变量,具体参看对象扩展</span> </h2>
    <h2 class="bottomBorder"> L.getText(string str, array params) </h2>
    <div class="block"> 前端多语言使用方法<a href="gettingStarted-language#jsGetText">详细</a> </div>
</div>