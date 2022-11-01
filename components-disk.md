<div class="title">
    <h1>磁盘封装</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">
        of_base_com_disk::file($filePath, $data = false, $protected = false)
        <span class="fontSize">从一个文件读取或写入数据</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">filePath<span>string</span></div>
            文件路径,或已经加锁的数据流
        </li>
        <li>
            <div class="arguement bottomBorder">data<span>string, array, boolean, null</span></div>
            <pre class="block">
数据流&nbsp;:&nbsp;null=返回文件链接源
写入时&nbsp;:&nbsp;字符串=写入数据,&nbsp;数组=会用serialize转化
读取时&nbsp;:&nbsp;false=读取数据,true=会用unserialize转化</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">protected<span>boolean, null</span></div>
            <pre class="block">
数据流&nbsp;:&nbsp;true=写入锁,false=读取锁,null=尾部写入锁
写入时&nbsp;:&nbsp;true=向写入的字符串前追加&quot;&lt;?php&nbsp;exit;&nbsp;?&gt;&nbsp;&quot;15个字符,false=不追加,null=尾部写入
读取时&nbsp;:&nbsp;true=文件已写入&quot;&lt;?php&nbsp;exit;&nbsp;?&gt;&nbsp;&quot;保护,&nbsp;false=文件没写入保护</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">返回值</div>
            <pre class="block">
数据流&nbsp;:&nbsp;成功=资源,&nbsp;失败=false
写入时&nbsp;:&nbsp;成功=true,&nbsp;失败=false
读取时&nbsp;:&nbsp;成功=数据,&nbsp;失败=null,&nbsp;反序列失败=异常</pre>
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
of_base_com_disk::file(ROOT_DIR&nbsp;.&nbsp;&#039;/test.txt&#039;,&nbsp;array(&#039;12&#039;));&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//向根目录的test.txt文件中写入一个数组
of_base_com_disk::file(ROOT_DIR&nbsp;.&nbsp;&#039;/test.txt&#039;,&nbsp;true);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//读取后返回写入的数组
$fp&nbsp;=&nbsp;of_base_com_disk::file(ROOT_DIR&nbsp;.&nbsp;&#039;/test.txt&#039;,&nbsp;null,&nbsp;null);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//读取独享锁连接
of_base_com_disk::file($fp,&nbsp;true);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//独享锁读取文本</pre>
    </div>
    <h2 id="lock" class="bottomBorder arguement">
        of_base_com_disk::lock($name, $lock = 2)
        <span class="fontSize">为并发流程创建独占通道, 工作中的锁会随工作结束而解锁</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">name<span>string</span></div>
            锁通道标识, 推荐使用一个&quot;::&quot;分组来提升性能
        </li>
        <li>
            <div class="arguement bottomBorder">lock<span>int</span></div>
            文件加锁方式 1=共享锁, 2=独享锁, 3=解除锁, 4=非堵塞(LOCK_NB)
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;成功返回true,&nbsp;失败返回false
&nbsp;*&nbsp;使用类似&nbsp;LOCK_EX&nbsp;|&nbsp;LOCK_NB&nbsp;方式尝试加锁
&nbsp;*/
of_base_com_disk::lock(&#039;group::demo&#039;,&nbsp;LOCK_EX);&nbsp;&nbsp;&nbsp;&nbsp;//打开demo标识独享锁
of_base_com_disk::lock(&#039;group::demo&#039;,&nbsp;LOCK_UN);&nbsp;&nbsp;&nbsp;&nbsp;//关闭demo标识独享锁</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_disk::each(&amp;$dir, &amp;$data, $type = null)
        <span class="fontSize">遍历目录结构</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">dir<span>string</span></div>
            指定遍历的目录
        </li>
        <li>
            <div class="arguement bottomBorder">data<span>array, boolean</span></div>
            <pre class="block">接收的目录列表,&nbsp;当type为true时:
&nbsp;&nbsp;&nbsp;&nbsp;在循环遍历时传入false,&nbsp;则不会继续遍历
&nbsp;&nbsp;&nbsp;&nbsp;将对应目录设置为false,&nbsp;则不会继续遍历该目录</pre>
        </li>
        <li>
            <div class="arguement bottomBorder">type<span>boolean</span></div>
            <pre class="block">
&nbsp;null&nbsp;=(默认)返回指定目录列表
&nbsp;false=一次返回深层数据
&nbsp;true&nbsp;=循环返回每个目录的数据(单目录大于一万条拆分多次)</pre>
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
$path&nbsp;=&nbsp;ROOT_DIR&nbsp;.&nbsp;&#039;/test&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//测试目录
while&nbsp;(of_base_com_disk::each($path,&nbsp;$data,&nbsp;true))&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//遍历结束返回false
&nbsp;&nbsp;&nbsp;&nbsp;print_r($data);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//{磁盘路&nbsp;:&nbsp;false=文件&nbsp;true=目录,&nbsp;...}
&nbsp;&nbsp;&nbsp;&nbsp;foreach($data&nbsp;as&nbsp;$dir&nbsp;=&gt;&nbsp;&amp;$isDir)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;($isDir)&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//是目录
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$baseName&nbsp;=&nbsp;basename($dir);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//获取文件夹名
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;($baseName[0]&nbsp;===&nbsp;&#039;a&#039;)&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//以&quot;a&quot;开头的文件夹
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$isDir&nbsp;=&nbsp;false;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">设置false不继续遍历</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;of_base_com_disk::each($path,&nbsp;$data,&nbsp;null);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">永远返回 $path 子目录, 不影响遍历</font>
}</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_disk::none($path)
        <span class="fontSize">判断文件夹是否为空</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">path<span>string</span></div>
            磁盘目录
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
of_base_com_disk::none(&#039;C:/windows/temp&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//true=不存在或空文件夹,&nbsp;false=非空文件夹</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_disk::temp($isFile = true)
        <span class="fontSize">获取临时路径</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">isFile<span>bool</span></div>
            是否生成临时文件,true(默认)=返回临时文件路径,false=返回临时文件夹路径
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
of_base_com_disk::temp(false);&nbsp;&nbsp;&nbsp;&nbsp;//大概返回&nbsp;C:/windows/temp
of_base_com_disk::temp(true);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//大概返回&nbsp;C:/windows/temp/随机数的文件名</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_disk::delete($path, $clear = false)
        <span class="fontSize">删除指定文件或文件夹</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">path<span>string</span></div>
            指定删除路径
        </li>
        <li>
            <div class="arguement bottomBorder">clear<span>bool</span></div>
            清除父层空文件夹, 默认=false
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
of_base_com_disk::delete(ROOT_DIR&nbsp;.&nbsp;&#039;/test/demo&#039;,&nbsp;true);&nbsp;&nbsp;&nbsp;&nbsp;//删除文件夹后检测如果/test为空,那么/test也删除,再依次检测上一层是否为空</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_disk::copy($source, $dest, &amp;$exclude = array())
        <span class="fontSize">复制指定文件或文件夹</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">source<span>string</span></div>
            指定源路径
        </li>
        <li>
            <div class="arguement bottomBorder">dest<span>string</span></div>
            指定目标路径
        </li>
        <li>
            <div class="arguement bottomBorder">exclude<span>array</span></div>
            排除路径
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
of_base_com_disk::delete(ROOT_DIR&nbsp;.&nbsp;&#039;/test&#039;,&nbsp;ROOT_DIR&nbsp;.&nbsp;&#039;/toTest&#039;,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;ROOT_DIR&nbsp;.&nbsp;&#039;/test/demo&#039;&nbsp;=&gt;&nbsp;true&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//demo文件夹不拷贝
));</pre>
    </div>
</div>