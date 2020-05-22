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
    &#039;bold&#039;,    //加粗
    &#039;italic&#039;,    //倾斜
    &#039;underline&#039;,    //下划线
    &#039;left&#039;,    //左对齐
    &#039;center&#039;,    //居中对齐
    &#039;right&#039;,    //右对齐
    &#039;justify&#039;,    //两端对齐
    &#039;ol&#039;,    //编号列表
    &#039;ul&#039;,    //项目列表
    &#039;fontSize&#039;,    //字体大小
    &#039;fontFamily&#039;,    //字体
    &#039;fontFormat&#039;,    //字体格式
    &#039;image&#039;,    //插入图片
    &#039;link&#039;,    //连接和附件
    &#039;unlink&#039;,    //取消连接或附件
    &#039;forecolor&#039;,    //文本颜色
    &#039;bgcolor&#039;,    //背景色
    &#039;table&#039;,    //添加表格
    &#039;subscript&#039;,    //下标
    &#039;superscript&#039;,    //上标
    &#039;strikethrough&#039;,    //删除线
    &#039;removeformat&#039;,    //清除格式
    &#039;hr&#039;,    //水平线
    &#039;xhtml&#039;,    //源码编辑
    &#039;AnswerSelect&#039;,    //答案标签
    &#039;ImageArea&#039;,    //图片域
    &#039;media&#039;    //插入媒体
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
oFileManager:                                         //oFileManager配置文件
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
        <pre><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/oEditor_demo.jpg" class="right"><br>&lt;textarea id=&quot;myArea1&quot; style=&quot;width:200px; height:100px; display:none;&quot;&gt;&lt;/textarea&gt;
&lt;script&gt;
if(window.L.open(&#039;oEditor&#039;))
{
    var oEditorObj=new oEditor(
        {
            CustomConfig:
            {
                oFileManager:                                            //oFileManager配置文件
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
    </div>
</div>