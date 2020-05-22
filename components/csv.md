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
 * 可以用下面 addRow 例子为所有已操作好的数组一次性下载
 * <font color="red">也可以像这个例子一样不占用内存,直接下载</font>
 */
of_base_com_csv::download(&#039;文件名&#039;);                //如果第一行未提供文件名, 那么使用默认文件名&quot;download.csv&quot;
of_base_com_csv::download(array(&#039;1&#039;, &#039;3&#039;, 2));      //第一行数据 模拟循环
of_base_com_csv::download(array(&#039;1&#039;, &#039;2&#039;, 3));      //第二行数据 <font color="red">非字符串的数字可以使用office的统计功能</font>
?&gt;</pre>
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
of_base_com_csv::addRow(array(1, 2));                           //尾行插入
of_base_com_csv::addRow(array(3, 4, &quot;sd\nsa&quot;), false, null);    //尾列插入
/**
 * 以上代码等同于
 * <font color="red">of_base_com_csv::$fileArr</font> = array(
 *     array(1,  2,  3),
 *     array(&quot;&quot;, &quot;&quot;, 4),
 *     array(&quot;&quot;, &quot;&quot;, &quot;sd\nsa&quot;)
 * );
 */
of_base_com_csv::download(&#039;文件名&#039;);
?&gt;</pre>
        <span class="arguement"> &amp;toString($path = null, $charset = &#039;UTF-16LE&#039;) <span>整理csv数组成字符串</span> </span>
        <div class="box">
            <div class="arguement bottomBorder">path<span>string</span></div>
            <div class="block">
                字符串=保存到磁盘路径,默认=null
            </div>
            <div class="arguement bottomBorder">charset<span>string, null</span></div>
            <div class="block">
                转化的字符集, 默认 &quot;UTF-16LE&quot;
            </div>
        </div>
    </div>
    <h2 class="bottomBorder arguement">
        解析 CSV
        <span class="fontSize">是of_base_com_csv类的静态操作</span>
    </h2>
    <div class="block">
        <span class="arguement">&amp;parse(&amp;$path, $charset = null)<span>解析csv</span> </span>
        <div class="box">
            <div class="arguement bottomBorder">path<span>string</span></div>
            <div class="block">
                指定CSV路径
            </div>
            <div class="arguement bottomBorder">charset<span>string, null</span></div>
            <div class="block">
                指定解析编码, null=自动识别 UTF-8, UTF-16LE 和 配置_of.charset 字符集
            </div>
        </div>
        <pre>
&lt;?php
$path = ROOT_DIR . &#039;/test.csv&#039;;
while( $data = &amp;of_base_com_csv::parse($path) ) {
    print_r($data);                                      //打印一行数据
}
?&gt;</pre>
    </div>
</div>