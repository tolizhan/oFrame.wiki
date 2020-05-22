<div class="title">
    <h1>oEditor 富文本编辑器</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">
        window.L.open(&#039;oEditor&#039;)
        <span class="fontSize">富文本编辑器的使用方法为 new oEditor()</span>
    </h2>
    <div class="block">
        new oEditor({&#039;buttonList&#039; : [], &#039;maxHeight&#039; : int, &#039;CustomConfig&#039; : {AnswerSelect:{AnswerType : &#039;text&#039;, ExtensionFun : []}}})
        <ul class="box">
            <li>
                <div class="bottomBorder arguement">
                    buttonList
                    <span class="fontSize">array</span>
                </div>
                <b>默认 : </b>所有按钮<br>
                指定加载的功能按钮,其中包括
                <pre>
[
&nbsp;&nbsp;&nbsp;&nbsp;&#039;bold&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//加粗
&nbsp;&nbsp;&nbsp;&nbsp;&#039;italic&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//倾斜
&nbsp;&nbsp;&nbsp;&nbsp;&#039;underline&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//下划线
&nbsp;&nbsp;&nbsp;&nbsp;&#039;left&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//左对齐
&nbsp;&nbsp;&nbsp;&nbsp;&#039;center&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//居中对齐
&nbsp;&nbsp;&nbsp;&nbsp;&#039;right&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//右对齐
&nbsp;&nbsp;&nbsp;&nbsp;&#039;justify&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//两端对齐
&nbsp;&nbsp;&nbsp;&nbsp;&#039;ol&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//编号列表
&nbsp;&nbsp;&nbsp;&nbsp;&#039;ul&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//项目列表
&nbsp;&nbsp;&nbsp;&nbsp;&#039;fontSize&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//字体大小
&nbsp;&nbsp;&nbsp;&nbsp;&#039;fontFamily&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//字体
&nbsp;&nbsp;&nbsp;&nbsp;&#039;fontFormat&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//字体格式
&nbsp;&nbsp;&nbsp;&nbsp;&#039;image&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//插入图片
&nbsp;&nbsp;&nbsp;&nbsp;&#039;link&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//连接和附件
&nbsp;&nbsp;&nbsp;&nbsp;&#039;unlink&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//取消连接或附件
&nbsp;&nbsp;&nbsp;&nbsp;&#039;forecolor&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//文本颜色
&nbsp;&nbsp;&nbsp;&nbsp;&#039;bgcolor&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//背景色
&nbsp;&nbsp;&nbsp;&nbsp;&#039;table&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//添加表格
&nbsp;&nbsp;&nbsp;&nbsp;&#039;subscript&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//下标
&nbsp;&nbsp;&nbsp;&nbsp;&#039;superscript&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//上标
&nbsp;&nbsp;&nbsp;&nbsp;&#039;strikethrough&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//删除线
&nbsp;&nbsp;&nbsp;&nbsp;&#039;removeformat&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//清除格式
&nbsp;&nbsp;&nbsp;&nbsp;&#039;hr&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//水平线
&nbsp;&nbsp;&nbsp;&nbsp;&#039;xhtml&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//源码编辑
&nbsp;&nbsp;&nbsp;&nbsp;&#039;AnswerSelect&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//答案标签
&nbsp;&nbsp;&nbsp;&nbsp;&#039;ImageArea&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//图片域
&nbsp;&nbsp;&nbsp;&nbsp;&#039;media&#039;&nbsp;&nbsp;&nbsp;&nbsp;//插入媒体
]</pre>
            </li>
            <li>
                <div class="bottomBorder arguement">
                    maxHeight
                    <span class="fontSize">int</span>
                </div>
                <b>默认 : </b>无限高度,永无滚动条<br>
                当大于此高度,会出现滚动条
            </li>
            <li>
                <div class="bottomBorder arguement">
                    CustomConfig
                    <span class="fontSize">object</span>
                </div>
                一些定制的配置文件
                <ul class="box">
                    <li>
                        <div class="bottomBorder arguement">
                            AnswerSelect
                            <span class="fontSize">object</span>
                        </div>
                        针对答案框的配置<br>
                        {AnswerType : &#039;text&#039;, ExtensionFun : []}<br>
                        AnswerType:&quot;text&quot; 答案类型配置,当AnswerType==text时,导出的UBB标签为[text]..[\text],当AnswerType==select(默认)时,导出的UBB标签为[select]..[\select]<br>
                        ExtensionFun : [],每次插入一个答案就会回调该数组中的方法,并传入本类对象作为唯一参赛
                    </li>
                    <li>
                        <div class="bottomBorder arguement">
                            oFileManager
                            <span class="fontSize">object</span>
                        </div>
                        oFileManager配置文件<br>
                        <pre>
oFileManager:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//oFileManager配置文件
{
&nbsp;&nbsp;&nbsp;&nbsp;quickUploadDir:{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//各类型的文件快速上传路径
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;img&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;&#039;/pictures/..quickUpload&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//图片快速上传文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,media&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;&#039;/media/..quickUpload&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//媒体快速上传文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,attachment&nbsp;:&nbsp;&#039;/attachment/..quickUpload&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//媒体快速上传文件夹
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;,browseDir:{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//各类型文件预览文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;img&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;&#039;/pictures&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//图片预览文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,media&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;&#039;/media&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//媒体预览文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,attachment&nbsp;:&nbsp;&#039;/attachment&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//附件上传文件夹
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
                    </li>
                </ul>
            </li>
        </ul>
    </div>
    <h2 class="bottomBorder arguement">
        常用方法
    </h2>
    <div class="block">
        <div class="bottomBorder arguement">
            panelInstance(string id)
            <span class="fontSize">将oEditor绑定到指定的id上</span>
        </div>
        <ul class="box">
            <li>
                <div class="bottomBorder arguement">
                    id
                    <span class="fontSize">string</span>
                </div>
                文本域(textarea)的id,支持多项绑定,当指定的多个文本域使用同一oEditor配置时,<font color="red">推荐</font>,如:<br>
                oEditorObj.panelInstance(&#039;myArea1&#039;).panelInstance(&#039;myArea2&#039;)<font color="red">注意,此时数据是共享的,答案框将被分为两个子集</font>
            </li>
        </ul>
        <div class="bottomBorder arguement">
            removeInstance(string id)
            <span class="fontSize">移除oEditor的绑定</span>
        </div>
        <ul class="box">
            <li>
                <div class="bottomBorder arguement">
                    id
                    <span class="fontSize">string</span>
                </div>
                移除指定文本域的oEditor
            </li>
        </ul>
        <div class="bottomBorder arguement">
            setSize(object obj[,object|string id])
            <span class="fontSize">调整指定oEditor的大小</span>
        </div>
        <ul class="box">
            <li>
                <div class="bottomBorder arguement">
                    obj
                    <span class="fontSize">object</span>
                </div>
                指定的宽与高
                <ul class="box">
                    <li>
                        <div class="bottomBorder arguement">
                            width
                            <span class="fontSize">string</span>
                        </div>
                        指定的宽,&#039;100px&#039;或&#039;50%&#039;这种形式
                    </li>
                    <li>
                        <div class="bottomBorder arguement">
                            height
                            <span class="fontSize">string</span>
                        </div>
                        指定的高,&#039;100px&#039;或&#039;50%&#039;这种形式
                    </li>
                </ul>
            </li>
            <li>
                <div class="bottomBorder arguement">
                    id
                    <span class="fontSize">object, string</span>
                </div>
                <b>默认 : </b>该oEditor对象最后绑定的文本域<br>
                文本域对象或ID
            </li>
        </ul>
    </div>
    <h2 class="bottomBorder">
        演示示例
    </h2>
    <div class="block">
        <pre><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/oEditor_demo.jpg" class="right"><br>&lt;textarea&nbsp;id=&quot;myArea1&quot;&nbsp;style=&quot;width:200px;&nbsp;height:100px;&nbsp;display:none;&quot;&gt;&lt;/textarea&gt;
&lt;script&gt;
if(window.L.open(&#039;oEditor&#039;))
{
&nbsp;&nbsp;&nbsp;&nbsp;var&nbsp;oEditorObj=new&nbsp;oEditor(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CustomConfig:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;oFileManager:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//oFileManager配置文件
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;quickUploadDir:{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//各类型的文件快速上传路径
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;img&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;&#039;/pictures/..quickUpload&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//图片快速上传文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,media&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;&#039;/media/..quickUpload&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//媒体快速上传文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,attachment&nbsp;:&nbsp;&#039;/attachment/..quickUpload&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//媒体快速上传文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,browseDir:{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//各类型文件预览文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;img&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;&#039;/pictures&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//图片预览文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,media&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;&#039;/media&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//媒体预览文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,attachment&nbsp;:&nbsp;&#039;/attachment&#039;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//附件上传文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;).panelInstance(&#039;myArea1&#039;);
}
&lt;/script&gt;</pre>
    </div>
</div>