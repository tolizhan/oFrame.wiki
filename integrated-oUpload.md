<div class="title">
    <h1>oUpload 统一上传接口</h1>
</div>
<div class="content">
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
                (&quot;&quot;)指定带路径扩增名的文件,默认自动生成相同扩展的文件名
            </li>
            <li>
                <div class="bottomBorder arguement">
                    folder
                    <span class="fontSize">string</span>
                </div>
                (&quot;/upload&quot;)上传的文件夹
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
                (&quot;/oUpload.php&quot;)接收上传文件的脚步路径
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
                (null)方法=单个上传成功后回调,对象=对应的事件回调,this=创建的返回对象
                <pre class="block">
<font color="red">/*其中&quot;0&quot;,&quot;1&quot;,&quot;2&quot;,&quot;3&quot;代表回调函数接收对应参数的位置*/</font>
&quot;init&quot;        : 初始化完成后 {
    &quot;0&quot; : &quot;init&quot;
},
&quot;select&quot;      : 当选择一个文件后 {
    &quot;0&quot; : &quot;select&quot;,
    &quot;1&quot; : &quot;RVVHLB&quot;,                         //文件的ID
    &quot;2&quot; : {
        &quot;size&quot;: 986,                        //文件字节
        &quot;type&quot;: &quot;.txT&quot;,                     //文件扩展
        &quot;name&quot;: &quot;新建文本文档.txt&quot;,         //文件名称
        &quot;modificationDate&quot;: {               //最后修改时间
            &quot;time&quot;: 1428613192753
        }
    }
},
&quot;selectOnce&quot;  : 当一次选择结束后 {
    &quot;0&quot;: &quot;selectOnce&quot;,
    &quot;1&quot;: {
        &quot;allBytesTotal&quot;: 1446,              //目前已选择文件总字节
        &quot;fileCount&quot;: 3,                     //目前已选择文件个数
        &quot;filesSelected&quot;: 3                  //本次选择有效文件个数
        &quot;filesReplaced&quot;: 0,                 //本次重复选择的文件
    }
},
&quot;queueFull&quot;   : 选择上传数超过最大限制 {
    &quot;0&quot;: &quot;queueFull&quot;,
    &quot;1&quot;: &quot;1&quot;                                //最大允许上传个数 param.queueSizeLimit
},
&quot;checkExist&quot;  : 校验文本是否存在 {
    &quot;0&quot;: &quot;checkExist&quot;,
    &quot;1&quot;: &quot;check.php&quot;,                       //校验地址 param.checkScript
    &quot;2&quot;: {                                  //校验文件名
        &quot;RWXXTI&quot;: &quot;新建文本文档.txt&quot;        //文件ID : 文件名
    },
    &quot;3&quot;: &#039;/test&#039;,                           //上传的文件夹
    &quot;4&quot;: false                              //调用是单独上传还是全部上传(单独上传?) ? true : false
},
&quot;open&quot;        : 单文件开始上传时 {
    &quot;0&quot;: &quot;open&quot;,
    &quot;1&quot;: &quot;DDQYCG&quot;,
    &quot;2&quot;: {
        &quot;size&quot;: 986,                        //文件字节
        &quot;type&quot;: &quot;.txT&quot;,                     //文件扩展
        &quot;name&quot;: &quot;新建文本文档.txt&quot;,         //文件名称
        &quot;modificationDate&quot;: {               //最后修改时间
            &quot;time&quot;: 1428613192753
        }
    }
},
&quot;progress&quot;    : 单文件上传进度 {
    &quot;0&quot;: &quot;progress&quot;,
    &quot;1&quot;: &quot;DDQYCG&quot;,
    &quot;2&quot;: {
        &quot;size&quot;: 986,                        //文件字节
        &quot;type&quot;: &quot;.txT&quot;,                     //文件扩展
        &quot;name&quot;: &quot;新建文本文档.txt&quot;,         //文件名称
        &quot;modificationDate&quot;: {               //最后修改时间
            &quot;time&quot;: 1428613192753
        }
    },
    &quot;3&quot;: {
        &quot;allBytesLoaded&quot;: 389,              //全部文本字节
        &quot;bytesLoaded&quot;: 389,                 //已上传字节
        &quot;percentage&quot;: 100,                  //当前百分比
        &quot;speed&quot;: 2.772867244525547          //平均速度 kb/s
    }
},
&quot;complete&quot;    : 单文件上传完成 {
    &quot;0&quot;: &quot;complete&quot;,
    &quot;1&quot;: &quot;DDQYCG&quot;,
    &quot;2&quot;: {
        &quot;size&quot;: 986,                        //文件字节
        &quot;type&quot;: &quot;.txT&quot;,                     //文件扩展
        &quot;name&quot;: &quot;新建文本文档.txt&quot;,         //文件名称
        &quot;modificationDate&quot;: {               //最后修改时间
            &quot;time&quot;: 1428613192753
        }
    },
    &quot;3&quot;: &quot;/27/144219143014573902.txt&quot;,      //服务器响应数据,pagepath前缀
    &quot;4&quot;: {
        &quot;fileCount&quot;: 0,                     //剩余未上传个数
        &quot;speed&quot;: 2.772867244525547          //平均速度 kb/s
    }
},
&quot;allComplete&quot; : 全部上传完成 {
    &quot;0&quot;: &quot;allComplete&quot;,
    &quot;1&quot;: {
        &quot;allBytesLoaded&quot;: 389,              //成功上传字节
        &quot;errors&quot;: 0,                        //出现错误次数
        &quot;filesUploaded&quot;: 1,                 //成功上传个数
        &quot;speed&quot;: 1.3864336222627736         //平均速度 kb/s
    }
},
&quot;cancel&quot;      : 删除指定上传 {
    &quot;0&quot;: &quot;cancel&quot;,
    &quot;1&quot;: &quot;KEKMLH&quot;,
    &quot;2&quot;: {
        &quot;size&quot;: 986,                        //文件字节
        &quot;type&quot;: &quot;.txT&quot;,                     //文件扩展
        &quot;name&quot;: &quot;新建文本文档.txt&quot;,         //文件名称
        &quot;modificationDate&quot;: {               //最后修改时间
            &quot;time&quot;: 1428613192753
        }
    },
    &quot;3&quot;: {
        &quot;allBytesTotal&quot;: 0,                 //剩余文件字节
        &quot;fileCount&quot;: 0                      //剩余文件个数
    }
},
&quot;clearQueue&quot;  : 清除上传队列 {
    &quot;0&quot; : &quot;clearQueue&quot;
},
&quot;error&quot;       : 出现相关错误 {
    &quot;0&quot;: &quot;error&quot;,
    &quot;1&quot;: &quot;QUDVUT&quot;,
    &quot;2&quot;: {
        &quot;size&quot;: 986,                        //文件字节
        &quot;type&quot;: &quot;.txT&quot;,                     //文件扩展
        &quot;name&quot;: &quot;新建文本文档.txt&quot;,         //文件名称
        &quot;modificationDate&quot;: {               //最后修改时间
            &quot;time&quot;: 1428613192753
        }
    },
    &quot;3&quot;: {
        &quot;type&quot;: &quot;HTTP&quot;,                     //错误类型, HTTP=服务器错误, IO=文件读取错误, SIZE=文件超出范围, TYPE=非法扩展名, Security=跨域等安全错误
        &quot;info&quot;: 404                         //相关信息, 服务器状态吗,    错误信息,        限制文件字节       限制扩展名       错误信息
    }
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
 -      &quot;upload&quot;  : 上传文件方法(文件ID(默认取消全部), 检查回调(false=默认尝试,true=上传))
 -      &quot;setting&quot; : 设置读取方法(读写值, 对应值(不写便是读取))
 -  }
--&gt;</font><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/oUpload_demo.jpg" class="right">
&lt;input type=&quot;button&quot; value=&quot;打开oUpload&quot; id=&quot;oUpload&quot;&gt;
&lt;script&gt;
var file = L.open(&#039;oUpload&#039;, {
    &#039;node&#039;  : document.getElementById(&#039;oUpload&#039;),
    &#039;auto&#039;  : false,
    &#039;multi&#039; : true,
    &#039;call&#039;  : function () {
        document.title = this.setting(&#039;queueSize&#039;);     <font color="red">//剩余上传数量</font>
        this.node.value = arguments[3];                 //文件路径
    }
});

&lt;/script&gt;</pre>
    </div>
</div>