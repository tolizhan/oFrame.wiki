<div class="title">
    <h1>oDialogDiv 弹出层</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        window.L.open(&#039;oDialogDiv&#039;)(string title[, string content[, width[, height[, type[, int topNum[, boolean effect]]]]]])
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">title<span>string</span></div>
            弹出层的标题
        </li>
        <li>
            <div class="arguement bottomBorder">content<span>string</span></div>
            弹出层的内容
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">url<span>string</span></div>
                    ajax请求一地址内容,如:<br>
                    url:get?http://xxx/mm.html?a=5&amp;b=6<font color="red">全get请求方式</font><br>
                    url:post?http://xxx/mm.html?a=5&amp;b=6<font color="red">全post请求方式</font><br>
                    url:post?http://xxx/mm.html?{&#039;psot&#039; :{&#039;a&#039; : 5}, &#039;get&#039; : {&#039;b&#039; : 6}}<font color="red">get,post分开,&#039;?&#039;后面的为有效的json对象</font>
                </li>
                <li>
                    <div class="arguement bottomBorder">text<span>string</span></div>
                    文本模式,直接写入html(<b>默认</b>),如:<br>
                    text:&lt;div style=&quot;width:500px; height:500px; border:1px solid #000&quot;&gt;&lt;/div&gt;
                </li>
                <li>
                    <div class="arguement bottomBorder">id<span>string</span></div>
                    输入将指定id的innerHTML内容,如:<br>
                    id:domId
                </li>
                <li>
                    <div class="arguement bottomBorder">iframe<span>string</span></div>
                    层内内容以框架显示,如:<br>
                    iframe:/OF/lizhan/include/oFileManager/index.php?a=1<font color="red">全get请求方式</font><br>
iframe:/OF/lizhan/include/oFileManager/index.php?{&#039;get&#039;:{&#039;fileExt&#039;:&#039;txt;doc&#039;,  &#039;browseDir&#039; : &#039;/.&#039;, &#039;selectExt&#039; : &#039;exe;txt&#039;}, &#039;post&#039; : {&#039;a&#039; : 1}}<font color="red">get,post分开,&#039;?&#039;后面的为有效的json对象</font></li>
            </ul>
        </li>
        <li>
            <div class="arguement bottomBorder">width</div>
            弹出层的宽,默认&#039;auto&#039;,也可以是像素,百分比或者{&#039;minWidth&#039; : 字符串的所有格式, &#039;maxWidth&#039; : 字符串的所有格式}
        </li>
        <li>
            <div class="arguement bottomBorder">height</div>
            弹出层的高,默认&#039;auto&#039;,也可以是像素,百分比或者{&#039;minHeight&#039; : 字符串的所有格式, &#039;maxHeight&#039; : 字符串的所有格式}</li>
        <li>
            <div class="arguement bottomBorder">type<span>array</span></div>
            弹出层的类型,是一个数组
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">索引0<span>int, array</span></div>
                    按钮类型<b>默认</b>1显示一个关闭(alert),2显示一个确认一个取消(confirm),0不显示需要手动关闭<br>
                    如果是数组,那么可以指定按钮文字,如[&#039;自定义按钮1&#039;, &#039;自定义按钮2&#039;],数组的长度为按钮的长度,如果按钮内容等于&#039;&#039;,则等于右上角的叉
                </li>
                <li>
                    <div class="arguement bottomBorder">索引1<span>int</span></div>
                    回调函数<br>
                    可以是方法也可是语句,如: function(){alert(&#039;回调方法&#039;)}或&#039;alert(&quot;回调语句&quot;)&#039;,这种类型在点击时会被触发<br>
                    还可以是对象{&#039;mouseDownFun&#039;:鼠标左键按下方法索引,&#039;mouseClickFun&#039;:鼠标左键点击索引,&#039;layoutFun&#039;:布局加载完成回调}<br>
                    不管何种参数都会接收以下参数:
                    <ul class="box">
                        <li>
                            <div class="arguement bottomBorder">buttonType<span>booble</span></div>
                            当点击关闭或确定时返回true,点取消返回false,<font color="red">如果是自定义按钮,按照定义顺序返回0...x的数字型的索引</font>
                        </li>
                        <li>
                            <div class="arguement bottomBorder">loadWindow<span>object</span></div>
                            oDialogDiv.js文件被加载页面的window对象,主要针对iframe设计;
                        </li>
                        <li>
                            <div id="callBackObj" class="arguement bottomBorder">callBackObj<span>object</span></div>
                            回调参数,<br>
                            {handle : 弹出层句柄,<br>
                            oDialogDivObj : 弹出层提示层对象, <br>
                            oDialogDivBgObj : 弹出层背景层对象, <br>
                            customize : &quot;索引2&quot;自定义回调参数<br>
                        ancestorWindow : 最父层window对象}</li>
                    </ul>
                </li>
                <li>
                    <div class="arguement bottomBorder">索引2</div>
                    自定义回调参数,可以是对象,引用,数组,方法等
                </li>
            </ul>
        </li>
        <li>
            <div class="arguement bottomBorder">topNum<span>int</span></div>
            距顶部距离,默认居中<br>
            也可以是对象{&#039;skinStyle&#039; : 皮肤class样式,默认&#039;oDialogDiv&#039;, &#039;topNum&#039; : 距顶部距离,默认居中, &#039;effect&#039; : 是否启用特效,默认true}     
        </li>
        <li>
            <div class="arguement bottomBorder">effect<span>boolean</span></div>
            是否显示特效     
        </li>
    </ul>
    <h2 class="bottomBorder">
        简单示例
    </h2>
    <div class="block">
    演示三种回调函数及手动关闭
        <pre>
&lt;scrint&gt;
L.open(&#039;oDialogDiv&#039;)(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;三种回调&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;text:&lt;input&nbsp;style=&quot;width:500px;&quot;&nbsp;/&gt;&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;auto&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;auto&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;[
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2,&nbsp;&nbsp;&nbsp;&nbsp;//显示两个按
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;//显示两个按
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;mouseDownFun&#039;&nbsp;:&nbsp;mouseDownFun,&nbsp;&nbsp;&nbsp;&nbsp;//鼠标按下触发事件
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;mouseClickFun&#039;&nbsp;:&nbsp;mouseClickFun,&nbsp;&nbsp;&nbsp;&nbsp;//鼠标点击触发事件
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;layoutFun&#039;&nbsp;:&nbsp;function(callBack,&nbsp;windowObj,&nbsp;callBackObj){&nbsp;&nbsp;&nbsp;&nbsp;//布局加载完成回调
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;alert(&#039;加载完成,接收到的自定义参数为&#039;&nbsp;+&nbsp;callBackObj.customize)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;这是自定义参数-&gt;可以是方法,是对象,是数组,是字符串&#039;
&nbsp;&nbsp;&nbsp;&nbsp;]
)
function&nbsp;mouseDownFun(callBack,windowObj,callBackObj)
{
&nbsp;&nbsp;&nbsp;&nbsp;callBackObj.oDialogDivObj.find(&#039;input&#039;).val(&#039;鼠标按下:&#039;+callBack+
&nbsp;&nbsp;&nbsp;&nbsp;&#039;&nbsp;&nbsp;当鼠标移入这个按钮时:callBackObj.preVisit==&#039;+callBackObj.preVisit+
&nbsp;&nbsp;&nbsp;&nbsp;&#039;&nbsp;&nbsp;否则==null&#039;);
}
function&nbsp;mouseClickFun(callBack,windowObj,callBackObj)
{
&nbsp;&nbsp;&nbsp;&nbsp;alert(&#039;你点击了:&#039;+callBack+
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;\n当前句柄:&#039;+callBackObj.handle+
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;\n浮动层对象:&#039;+callBackObj.oDialogDivObj+
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;\n浮动层背景:&#039;+callBackObj.oDialogDivBgObj+
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;\n浮动层背景:&#039;+callBackObj.customize);
&nbsp;&nbsp;&nbsp;&nbsp;alert(&#039;2秒钟自动关闭&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;setTimeout(function(){
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;oDialogDiv.dialogClose(callBackObj.handle);
&nbsp;&nbsp;&nbsp;&nbsp;},2000);
&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;false;&nbsp;&nbsp;&nbsp;&nbsp;//点击事件中return&nbsp;false将会终止弹出层自动关闭
}
&lt;/script&gt;
<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/oDialogDiv_demo3.jpg"><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/oDialogDiv_demo4.jpg" style="vertical-align:top;">
<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/oDialogDiv_demo1.jpg"><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/oDialogDiv_demo2.jpg" style="vertical-align:top;"></pre>
    </div>
    <h2 class="bottomBorder arguement">
        oDialogDiv 内置方法
        <span class="fontSize">
            存在一些内置方法,可以帮助我们更方便的控制弹出层
        </span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement">
                oDialogDiv.getAncestorWindow()
                <span class="fontSize">
                    获取祖先窗口对象
                </span>
            </div>
        </li>
        <li>
            <div class="arguement">
                oDialogDiv.getTreeNode(nodeNum)
                <span class="fontSize">
                    获取指定弹出层回调对象,<a href="#callBackObj">返回结构参考回调参数</a>
                </span>
            </div>
            <div class="box">
                <div class="arguement bottomBorder">
                    nodeNum
                    <span class="fontSize">
                        int
                    </span>
                </div>
                节点索引,正数或负数,null=返回所有层数组
            </div>
        </li>
        <li>
            <div class="arguement">
                oDialogDiv.zIndex(zIndex)
                <span class="fontSize">
                    调整oDialogDiv的zIndex值,全局方法
                </span>
            </div>
            <div class="box">
                <div class="arguement bottomBorder">
                    zIndex
                    <span class="fontSize">
                        int
                    </span>
                </div>
                指定zIndex的值
            </div>
        </li>
        <li>
            <div class="arguement">
                oDialogDiv.skinLayout([int|string|object layoutObj[, width[, height[, int topNum[, boolean effect[, function layoutFun]]]]]])
                <span class="fontSize">
                    浮动层布局统一调整函数
                </span>
            </div>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">
                        layoutObj
                        <span class="fontSize">
                            int
                        </span>
                    </div>
                    [(int弹出树的节点值|string传入的handle句柄|object弹出层对象)]布局对象
                </li><li>
                </li><li>
                    <div class="arguement bottomBorder">
                        width
                    </div>
                    参看 window.L.open 中 width 参数
                </li><li>
                </li><li>
                    <div class="arguement bottomBorder">
                        height
                    </div>
                    参看 window.L.open 中 height 参数
                </li><li>
                </li><li>
                    <div class="arguement bottomBorder">
                        topNum
                    </div>
                    参看 window.L.open 中 topNum 参数
                </li><li>
                </li><li>
                    <div class="arguement bottomBorder">
                        effect
                    </div>
                    参看 window.L.open 中 effect 参数
                </li><li>
                </li><li>
                    <div class="arguement bottomBorder">
                        onLayout
                    </div>
                    参看 window.L.open 中 type-&gt;索引1-&gt;callBackObj-&gt;layoutFun 参数
                </li><li>
            </li></ul>
        </li>
        <li>
            <div class="arguement">
                oDialogDiv.dialogClose(handle)
                <span class="fontSize">
                    关闭弹出层
                </span>
            </div>
            <div class="box">
                <div class="arguement bottomBorder">
                    handle
                    <span class="fontSize">
                        int
                    </span>
                </div>
                传入的handle句柄
            </div>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        内置方法示例
    </h2>
    <div class="block">
        演示手动关闭
        <pre>
handle&nbsp;=&nbsp;L.open(&#039;oDialogDiv&#039;)(&quot;返回一个的handle为句柄&quot;);
L.open(&#039;oDialogDiv&#039;).dialogClose(handle);&nbsp;&nbsp;&nbsp;&nbsp;//执行关闭操作</pre>
    </div>
</div>