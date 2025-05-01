<div class="title">
    <h1>oUpload 统一上传接口</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        安全配置
    </h2>
    <div class="block">
        <ol>
            <li>框架配置 _of.addin.filtExt 限制上传文件的扩展名, 默认禁止 exe,php,html,htm,js,css及无扩展名</li>
            <li>框架配置 _of.addin.folder 限制上传文件的路径名, 默认允许 /data/upload/</li>
        </ol>
    </div>
    <h2 class="bottomBorder arguement">
        window.L.open(&#039;oUpload&#039;, config)
    </h2>
    <div class="block">
        <div class="bottomBorder arguement">
            config
            <span class="fontSize">object</span>
        </div>
        配置文件
        <ul class="box">
            <li>
                <div class="bottomBorder arguement">
                    node
                    <span class="fontSize">object</span>
                </div>
                上传对象(原始js节点对象)
            </li>
            <li>
                <div class="bottomBorder arguement">
                    auto
                    <span class="fontSize">bool</span>
                </div>
                (true)是否自动上传, true=是, false=否
            </li>
            <li>
                <div class="bottomBorder arguement">
                    check
                    <span class="fontSize">string</span>
                </div>
                (&quot;&quot;)上传时检查文件是否存在服务器脚本,触发 checkExist 时使用
            </li>
            <li>
                <div class="bottomBorder arguement">
                    exts
                    <span class="fontSize">string</span>
                </div>
                (&quot;&quot;)扩展名 Extend, 多扩展用&quot;;&quot;分割, 如: &quot;jpg;txt&quot;
            </li>
            <li>
                <div class="bottomBorder arguement">
                    file
                    <span class="fontSize">string</span>
                </div>
                (&quot;&quot;)指定带路径扩增名的文件,默认自动生成相同扩展的文件名, 不能覆盖已存在文件
            </li>
            <li>
                <div class="bottomBorder arguement">
                    folder
                    <span class="fontSize">string</span>
                </div>
                (&quot;/upload&quot;)上传的文件夹, 相对OF_DATA文件夹的路径
            </li>
            <li>
                <div class="bottomBorder arguement">
                    limit
                    <span class="fontSize">int</span>
                </div>
                (3)并发上传数量
            </li>
            <li>
                <div class="bottomBorder arguement">
                    multi
                    <span class="fontSize">bool</span>
                </div>
                (false)是否允许选择多文件, true=是, false(默认)=否
            </li>
            <li>
                <div class="bottomBorder arguement">
                    path
                    <span class="fontSize">string</span>
                </div>
                (集成环境地址)script 参数前缀,上传插件的根目录,可以指定外网地址
            </li>
            <li>
                <div class="bottomBorder arguement">
                    queue
                    <span class="fontSize">int</span>
                </div>
                (99)最大队列数量
            </li>
            <li>
                <div class="bottomBorder arguement">
                    script
                    <span class="fontSize">string</span>
                </div>
                (集成环境地址 + &quot;/oUpload.php&quot;)接收上传文件的脚步路径, 可指定(ROOT_URL + &quot;/xx.php?xxx&quot; 或 http://xxx)
            </li>
            <li>
                <div class="bottomBorder arguement">
                    show
                    <span class="fontSize">bool</span>
                </div>
                (true)是否显示进度条.true(默认)=显示, false=隐藏, 字符串=显示进度条的同时可以加自定义属性(如:改变样式 class=&quot;abc&quot;)
            </li>
            <li>
                <div class="bottomBorder arguement">
                    size
                    <span class="fontSize">int</span>
                </div>
                (服务器的限制)最大单文件字节数
            </li>
            <li>
                <div class="bottomBorder arguement">
                    call
                    <span class="fontSize">function, object</span>
                </div>
                (null)方法=单个上传成功后回调(等同complete),对象=对应的事件回调,this=创建的返回对象
                <pre class="block">
<font color="red">/*其中&quot;0&quot;,&quot;1&quot;,&quot;2&quot;,&quot;3&quot;代表回调函数接收对应参数的位置*/</font>
&quot;init&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;初始化完成后&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;&nbsp;:&nbsp;&quot;init&quot;
},
&quot;select&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;当选择一个文件后&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;&nbsp;:&nbsp;&quot;select&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;1&quot;&nbsp;:&nbsp;&quot;RVVHLB&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件的ID
&nbsp;&nbsp;&nbsp;&nbsp;&quot;2&quot;&nbsp;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;size&quot;:&nbsp;986,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件字节
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;:&nbsp;&quot;.txT&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件扩展
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;:&nbsp;&quot;新建文本文档.txt&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件名称
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;modificationDate&quot;:&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最后修改时间
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;time&quot;:&nbsp;1428613192753
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
},
&quot;selectOnce&quot;&nbsp;&nbsp;:&nbsp;当一次选择结束后&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;:&nbsp;&quot;selectOnce&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;1&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;allBytesTotal&quot;:&nbsp;1446,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//目前已选择文件总字节
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;fileCount&quot;:&nbsp;3,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//目前已选择文件个数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;filesSelected&quot;:&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//本次选择有效文件个数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;filesReplaced&quot;:&nbsp;0,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//本次重复选择的文件
&nbsp;&nbsp;&nbsp;&nbsp;}
},
&quot;queueFull&quot;&nbsp;&nbsp;&nbsp;:&nbsp;选择上传数超过最大限制&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;:&nbsp;&quot;queueFull&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;1&quot;:&nbsp;&quot;1&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最大允许上传个数&nbsp;param.queueSizeLimit
},
&quot;checkExist&quot;&nbsp;&nbsp;:&nbsp;校验文本是否存在&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;:&nbsp;&quot;checkExist&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;1&quot;:&nbsp;&quot;check.php&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//校验地址&nbsp;param.checkScript
&nbsp;&nbsp;&nbsp;&nbsp;&quot;2&quot;:&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//校验文件名
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;RWXXTI&quot;:&nbsp;&quot;新建文本文档.txt&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件ID&nbsp;:&nbsp;文件名
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&quot;3&quot;:&nbsp;&#039;/test&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//上传的文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&quot;4&quot;:&nbsp;false&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//调用是单独上传还是全部上传(单独上传?)&nbsp;?&nbsp;true&nbsp;:&nbsp;false
},
&quot;open&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;单文件开始上传时&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;:&nbsp;&quot;open&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;1&quot;:&nbsp;&quot;DDQYCG&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;2&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;size&quot;:&nbsp;986,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件字节
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;:&nbsp;&quot;.txT&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件扩展
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;:&nbsp;&quot;新建文本文档.txt&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件名称
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;modificationDate&quot;:&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最后修改时间
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;time&quot;:&nbsp;1428613192753
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
},
&quot;progress&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;单文件上传进度&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;:&nbsp;&quot;progress&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;1&quot;:&nbsp;&quot;DDQYCG&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;2&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;size&quot;:&nbsp;986,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件字节
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;:&nbsp;&quot;.txT&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件扩展
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;:&nbsp;&quot;新建文本文档.txt&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件名称
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;modificationDate&quot;:&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最后修改时间
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;time&quot;:&nbsp;1428613192753
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&quot;3&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;allBytesLoaded&quot;:&nbsp;389,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//全部文本字节
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;bytesLoaded&quot;:&nbsp;389,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//已上传字节
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;percentage&quot;:&nbsp;100,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//当前百分比
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;speed&quot;:&nbsp;2.772867244525547&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//平均速度&nbsp;kb/s
&nbsp;&nbsp;&nbsp;&nbsp;}
},
&quot;complete&quot;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;单文件上传完成&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;:&nbsp;&quot;complete&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;1&quot;:&nbsp;&quot;DDQYCG&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;2&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;size&quot;:&nbsp;986,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件字节
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;:&nbsp;&quot;.txT&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件扩展
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;:&nbsp;&quot;新建文本文档.txt&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件名称
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;modificationDate&quot;:&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最后修改时间
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;time&quot;:&nbsp;1428613192753
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&quot;3&quot;:&nbsp;&quot;/27/144219143014573902.txt&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//服务器响应数据,&nbsp;默认script返回OF_DATA之后的存储路径
&nbsp;&nbsp;&nbsp;&nbsp;&quot;4&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;fileCount&quot;:&nbsp;0,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//剩余未上传个数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;speed&quot;:&nbsp;2.772867244525547&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//平均速度&nbsp;kb/s
&nbsp;&nbsp;&nbsp;&nbsp;}
},
&quot;allComplete&quot;&nbsp;:&nbsp;全部上传完成&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;:&nbsp;&quot;allComplete&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;1&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;allBytesLoaded&quot;:&nbsp;389,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//成功上传字节
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;errors&quot;:&nbsp;0,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//出现错误次数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;filesUploaded&quot;:&nbsp;1,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//成功上传个数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;speed&quot;:&nbsp;1.3864336222627736&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//平均速度&nbsp;kb/s
&nbsp;&nbsp;&nbsp;&nbsp;}
},
&quot;cancel&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;删除指定上传&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;:&nbsp;&quot;cancel&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;1&quot;:&nbsp;&quot;KEKMLH&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;2&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;size&quot;:&nbsp;986,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件字节
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;:&nbsp;&quot;.txT&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件扩展
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;:&nbsp;&quot;新建文本文档.txt&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件名称
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;modificationDate&quot;:&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最后修改时间
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;time&quot;:&nbsp;1428613192753
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&quot;3&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;allBytesTotal&quot;:&nbsp;0,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//剩余文件字节
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;fileCount&quot;:&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//剩余文件个数
&nbsp;&nbsp;&nbsp;&nbsp;}
},
&quot;clearQueue&quot;&nbsp;&nbsp;:&nbsp;清除上传队列&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;&nbsp;:&nbsp;&quot;clearQueue&quot;
},
&quot;error&quot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;出现相关错误&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;0&quot;:&nbsp;&quot;error&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;1&quot;:&nbsp;&quot;QUDVUT&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;&quot;2&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;size&quot;:&nbsp;986,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件字节
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;:&nbsp;&quot;.txT&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件扩展
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;name&quot;:&nbsp;&quot;新建文本文档.txt&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件名称
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;modificationDate&quot;:&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最后修改时间
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;time&quot;:&nbsp;1428613192753
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&quot;3&quot;:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;:&nbsp;&quot;HTTP&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//错误类型,&nbsp;HTTP=服务器错误,&nbsp;IO=文件读取错误,&nbsp;SIZE=文件超出范围,&nbsp;TYPE=非法扩展名,&nbsp;Security=跨域等安全错误
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;info&quot;:&nbsp;404&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//相关信息,&nbsp;服务器状态吗,&nbsp;&nbsp;&nbsp;&nbsp;错误信息,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;限制文件字节&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;限制扩展名&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;错误信息
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
            </li>
        </ul>
    </div>
    <h2 class="bottomBorder arguement">
        简单示例
    </h2>
    <div class="block">
        <pre>
<font color="red">&lt;!--
 - 函数的返回结构(file) : 可以通过js调用其中的方法 {
 -      &quot;uniqid&quot;  : 唯一区分值
 -      &quot;node&quot;    : 上传节点对象
 -      &quot;cancel&quot;  : 取消上传方法(文件ID(默认取消全部))
 -      &quot;upload&quot;  : 上传文件方法(文件ID(默认上传全部), 检查回调(false=默认尝试,true=上传))
 -      &quot;setting&quot; : 设置读取方法(读写值(支持&quot;配置信息, queueSize, 自定义值&quot;), 对应值(不写便是读取))
 -  }
--&gt;</font><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/oUpload_demo.jpg" class="right">
&lt;input&nbsp;type=&quot;button&quot;&nbsp;value=&quot;打开oUpload&quot;&nbsp;id=&quot;oUpload&quot;&gt;
&lt;script&gt;
var&nbsp;file&nbsp;=&nbsp;L.open(&#039;oUpload&#039;,&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&#039;node&#039;&nbsp;&nbsp;:&nbsp;document.getElementById(&#039;oUpload&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;show&#039;&nbsp;&nbsp;:&nbsp;true,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//显示进度条
&nbsp;&nbsp;&nbsp;&nbsp;&#039;auto&#039;&nbsp;&nbsp;:&nbsp;false,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//关闭自动上传
&nbsp;&nbsp;&nbsp;&nbsp;&#039;multi&#039;&nbsp;:&nbsp;true,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//多文件上传
&nbsp;&nbsp;&nbsp;&nbsp;&#039;call&#039;&nbsp;&nbsp;:&nbsp;function&nbsp;()&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//上传成功回调
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;document.title&nbsp;=&nbsp;this.setting(&#039;queueSize&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">//剩余上传数量</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this.node.value&nbsp;=&nbsp;arguments[3];&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//文件路径
&nbsp;&nbsp;&nbsp;&nbsp;}
});
&lt;/script&gt;</pre>
    </div>
    <h2 class="bottomBorder arguement">
        即时上传
    </h2>
    <div class="block">
        demo.html
        <pre>
<font color="red">&lt;!--
 - 不指定&quot;script&quot;就是永久上传到&quot;folder&quot;中
--&gt;</font>
&lt;input&nbsp;type=&quot;button&quot;&nbsp;value=&quot;打开oUpload&quot;&nbsp;id=&quot;oUpload&quot;&gt;
&lt;script&gt;
L.open(&#039;oUpload&#039;,&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&#039;node&#039;&nbsp;&nbsp;&nbsp;:&nbsp;document.getElementById(&#039;oUpload&#039;),
&nbsp;&nbsp;&nbsp;&nbsp;&#039;script&#039;&nbsp;:&nbsp;ROOT_URL&nbsp;+&nbsp;&#039;/demo.php&#039;,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//使用上传文件脚本
&nbsp;&nbsp;&nbsp;&nbsp;&#039;call&#039;&nbsp;&nbsp;&nbsp;:&nbsp;function&nbsp;()&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//上传成功回调
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;alert(arguments[3]);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//服务端响应内容
&nbsp;&nbsp;&nbsp;&nbsp;}
});
&lt;/script&gt;</pre>
        demo.php
        <pre>
&lt;?php
print_r($_FILES);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//服务端响应内容</pre>
    </div>
</div>