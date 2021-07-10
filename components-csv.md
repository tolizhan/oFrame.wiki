<div class="title">
    <h1>CSV 操作</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">
        生成 CSV
        <span class="fontSize">是of_base_com_csv类的静态操作</span>
    </h2>
    <div class="block">
        <span class="arguement"> download($filename = &#039;download&#039;, $charset = &#039;UTF-16LE&#039;) <span>以指定的文件名下载csv</span> </span>
        <div class="box">
            <div class="arguement bottomBorder">filename<span>string</span></div>
            <div class="block">
                下载的文件名
            </div>
            <div class="arguement bottomBorder">charset<span>string, null</span></div>
            <div class="block">
                转化的字符集, 默认 &quot;UTF-16LE&quot;
            </div>
        </div>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;可以用下面&nbsp;addRow&nbsp;例子为所有已操作好的数组一次性下载
&nbsp;*&nbsp;<font color="red">也可以像这个例子一样不占用内存,直接下载</font>
&nbsp;*/
of_base_com_csv::download(&#039;文件名&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//如果第一行未提供文件名,&nbsp;那么使用默认文件名&quot;download.csv&quot;
of_base_com_csv::download(array(&#039;1&#039;,&nbsp;&#039;3&#039;,&nbsp;2));&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//第一行数据&nbsp;模拟循环
of_base_com_csv::download(array(&#039;1&#039;,&nbsp;&#039;2&#039;,&nbsp;3));&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//第二行数据&nbsp;<font color="red">非字符串的数字可以使用office的统计功能</font>
?&gt;</pre>
        <span class="arguement"> &amp;toString($path = null, $charset = &#039;UTF-16LE&#039;) <span>整理csv数组成字符串</span> </span>
        <div class="box">
            <div class="arguement bottomBorder">path<span>string</span></div>
            <div class="block">
                null=仅返回csv字符串, 字符串=覆盖写入磁盘路径, 数据流=追加写入到数据流
            </div>
            <div class="arguement bottomBorder">charset<span>string, null</span></div>
            <div class="block">
                转化的字符集, 默认 &quot;UTF-16LE&quot;
            </div>
        </div>
        <pre>
&lt;?php
//打开文件流
$fp&nbsp;=&nbsp;of_base_com_disk::file(ROOT_DIR&nbsp;.&nbsp;&#039;/demo.csv&#039;,&nbsp;null,&nbsp;true);

//模拟循环从数据库中查询
for&nbsp;($i&nbsp;=&nbsp;0;&nbsp;$i&nbsp;&lt;=&nbsp;2;&nbsp;$i&nbsp;+=&nbsp;2)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;//模拟从数据库中查出的二维数组
&nbsp;&nbsp;&nbsp;&nbsp;of_base_com_csv::$fileArr&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array($i&nbsp;+&nbsp;1,&nbsp;2,&nbsp;3),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array($i&nbsp;+&nbsp;2,&nbsp;2,&nbsp;3)
&nbsp;&nbsp;&nbsp;&nbsp;);
&nbsp;&nbsp;&nbsp;&nbsp;//追加写入到数据流
&nbsp;&nbsp;&nbsp;&nbsp;of_base_com_csv::toString($fp);
}

//关闭文件流
fclose($fp);</pre>
        <span class="arguement"> addRow($val, $row = null, $col = false) <span>操作csv内部数组 $fileArr</span> </span>
        <div class="box">
            <div class="arguement bottomBorder">val<span>array, bool</span></div>
            <div class="block">
                数组=插入数据, false=删除数据
            </div>
            <div class="arguement bottomBorder">row<span>int, null, bool</span></div>
            <div class="block">
                指定行位置, 默认null, 数字=正负位置, null=结尾位置, false=插入操作, true=替换操作
            </div>
            <div class="arguement bottomBorder">col<span>int, null, bool</span></div>
            <div class="block">
                指定列位置, 默认false, 数字=正负位置, null=结尾位置, false=插入操作, true=替换操作
            </div>
        </div>
        <pre>
&lt;?php
of_base_com_csv::addRow(array(1,&nbsp;2));&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//尾行插入
of_base_com_csv::addRow(array(3,&nbsp;4,&nbsp;&quot;sd\nsa&quot;),&nbsp;false,&nbsp;null);&nbsp;&nbsp;&nbsp;&nbsp;//尾列插入
/**
&nbsp;*&nbsp;以上代码等同于
&nbsp;*&nbsp;<font color="red">of_base_com_csv::$fileArr</font>&nbsp;=&nbsp;array(
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array(1,&nbsp;&nbsp;2,&nbsp;&nbsp;3),
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array(&quot;&quot;,&nbsp;&quot;&quot;,&nbsp;4),
&nbsp;*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array(&quot;&quot;,&nbsp;&quot;&quot;,&nbsp;&quot;sd\nsa&quot;)
&nbsp;*&nbsp;);
&nbsp;*/
of_base_com_csv::download(&#039;文件名&#039;);</pre>
    </div>
    <h2 class="bottomBorder arguement">
        解析 CSV
        <span class="fontSize">是of_base_com_csv类的静态操作</span>
    </h2>
    <div class="block">
        <span class="arguement">&amp;parse(&amp;$path, $func = null)<span>解析csv</span> </span>
        <div class="box">
            <div class="arguement bottomBorder">path<span>string</span></div>
            <div class="block">
                指定CSV路径
            </div>
            <div class="arguement bottomBorder">func<span>string, null, false</span></div>
            <pre class="block">
str=自定文件编码,&nbsp;如:&nbsp;&quot;UTF-8&quot;,&nbsp;&quot;UTF-16LE&quot;
null=自动识别&nbsp;UTF-8&nbsp;UTF-16LE&nbsp;和&nbsp;配置_of.charset&nbsp;字符集
false=主动结束循环解析,&nbsp;是否IO占用的资源</pre>
        </div>
        <pre>
&lt;?php
$path&nbsp;=&nbsp;ROOT_DIR&nbsp;.&nbsp;&#039;/test.csv&#039;;
while&nbsp;($data&nbsp;=&nbsp;&amp;of_base_com_csv::parse($path))&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;print_r($data);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//打印一行数据
&nbsp;&nbsp;&nbsp;&nbsp;break&nbsp;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//模拟非正常结束
}

of_base_com_csv::parse($path,&nbsp;false);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//主动结束(非正常结束时调用)
unlink($path);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//结束后可以调用删除
?&gt;</pre>
    </div>
</div>