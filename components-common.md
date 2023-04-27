<div class="title">
    <h1>常用方法</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        of_base_com_com 类
    </h2>
    <div class="block">
        全部方法均是静方法
    </div>
    <ul class="block">
        <li>
            <h4 class="arguement">captcha([$captcha[, $key]])<span>生成验证码</span></h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$captcha<span>传入校验的验证码</span></div>
                    <b>默认 : </b>false<br>
                    如果是false则被认为是生成验证码,否则判断生成的验证码是否正确,返回boolean
                </li>
                <li>
                    <div class="arguement bottomBorder">$key<span>指定验证码的key</span></div>
                    <b>默认 : </b><br>
                    该封装支持多验证码,好比一个个盒子,将不同类型的验证码分类,$key就是钥匙
                </li>
            </ul>
        </li>
        <li>
            /views/demo/ofControllers/viewTest.tpl.php
            <pre>
&lt;img&nbsp;src=&quot;&lt;?php&nbsp;echo&nbsp;OF_URL;&nbsp;?&gt;/index.php?c=of_base_com_com&amp;a=captcha&amp;key=user&amp;bgColor=FFFFFF&amp;width=80&amp;height=40&quot;&nbsp;/&gt;
<font color="red">&lt;!-- img标签请求参数说明 <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/components/common_captcha.jpg" class="right">
_GET[a]       : 获取验证码固定为captcha
_GET[key]     : 指定验证的key,如 key=hh
_GET[noise]   : 干扰像素,默认 noise=0.0
_GET[width]   : 指定宽度,默认 width=60
_GET[height]  : 指定高度,默认 height=20
_GET[length]  : 字符个数,默认 length=4
_GET[bgColor] : 指定背景色,如 bgColor = FFFFFF 白色背景
--&gt;</font>
&lt;input&nbsp;id=&quot;captcha&quot;&nbsp;type=&quot;text&quot;&nbsp;/&gt;
&lt;input&nbsp;type=&quot;button&quot;&nbsp;value=&quot;验证&quot;&nbsp;onclick=&quot;captcha(this)&quot;&nbsp;/&gt;
&lt;script&gt;
function&nbsp;captcha(thisObj)
{
&nbsp;&nbsp;&nbsp;&nbsp;$.post(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;window.ROOT_URL&nbsp;+&nbsp;&#039;/demo/ofControllers.php?a=captcha&#039;,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&#039;captcha&#039;&nbsp;:&nbsp;$(&#039;#captcha&#039;).val()},&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;function(data)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$(thisObj).val(data&nbsp;?&nbsp;&#039;成功&#039;&nbsp;:&nbsp;&#039;失败&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;);
}
&lt;/script&gt;</pre>
            /demo/ofControllers.php
            <pre>
&lt;?php
class&nbsp;demo_ofControllers&nbsp;extends&nbsp;L
{
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述:控制层测试
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;viewTest()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;display();
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述:验证码校验
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;function&nbsp;captcha()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if($this-&gt;post(&#039;captcha&#039;))
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;$this-&gt;_com-&gt;captcha($this-&gt;post(&#039;captcha&#039;),&nbsp;&#039;user&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//user为img中的key
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">textToHtml(string,array &amp;$textList[,array $excludeArr = null[,boolean $encodeKey = false[,boolean $stripslashes = true]]])<span>批量将text文本转换成html格式</span></h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$textList<span>string,array</span></div>
                    指定转换的文本或数组
                </li>
                <li>
                    <div class="arguement bottomBorder">$excludeArr<span>array</span></div>
                    在textList为数组模式下指定排除项,默认null
                </li>
                <li>
                    <div class="arguement bottomBorder">$encodeKey<span>boolean</span></div>
                    是否编码数组Key,默认false
                </li>
                <li>
                    <div class="arguement bottomBorder">$stripslashes<span>boolean</span></div>
                    是否预先使用stripslashes去掉反斜杠,默认true<br><font color="red">OF 会将所有特殊字符加上反斜杠,以防止sql注入</font>
                </li>
            </ul>
            /demo/ofControllers.php
            <pre>
&lt;?php
class&nbsp;demo_ofControllers&nbsp;extends&nbsp;L
{
&nbsp;&nbsp;&nbsp;&nbsp;/**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*&nbsp;描述:常用包textToHtml方法测试
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*/
&nbsp;&nbsp;&nbsp;&nbsp;function&nbsp;textToHtml()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$textList&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;y&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;a&#039;&nbsp;=&gt;&nbsp;&#039;a&quot;&nbsp;1&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;b&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;c&#039;&nbsp;=&gt;&nbsp;&#039;c&quot;&nbsp;1&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;d&quot;&#039;&nbsp;=&gt;&nbsp;&#039;d&quot;&nbsp;1&#039;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$excludeArr&nbsp;=&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;b&#039;&nbsp;=&gt;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#039;c&#039;&nbsp;=&gt;&nbsp;false&nbsp;&nbsp;&nbsp;&nbsp;/*不为null或非空数组的值代表排除该项*/
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(true)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;textToHtml($textList[&#039;y&#039;],&nbsp;$excludeArr);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print_r($textList);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">/* 结果如下:Array
            (
                [y] =&gt; Array
                    (
                        [a] =&gt; a&amp;quot; 1
                        [b] =&gt; Array
                            (
                                [c] =&gt; c&quot; 1
                                [d&quot;] =&gt; d&amp;quot; 1
                            )
                    )
            )
            */</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;textToHtml($textList[&#039;y&#039;],&nbsp;$excludeArr,&nbsp;<font color="blue">true</font>);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print_r($textList);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="red">/* 结果如下:Array
            (
                [y] =&gt; Array
                    (
                        [a] =&gt; a&amp;quot; 1
                        [b] =&gt; Array
                            (
                                [c] =&gt; c&quot; 1
                                [<font color="blue">d&amp;quot;</font>] =&gt; d&amp;quot; 1
                            )
                    )
            )
            */</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">&amp;cache($key, $where = null, $value = null)<span>数据缓存读写,一切无效返回null,否则返回存储值</span></h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$key<span>string</span></div>
                    读写缓存池的标识,建议使用(类名:方法名:自定义值)来确保缓存唯一性
                </li>
                <li>
                    <div class="arguement bottomBorder">$where<span>array,string</span></div>
                    判断过期条件,数组字符串均可(所有比对使用&#039;等于&#039;方式),默认null,当写时(value !== null)存储where,当读时(value === null)与写时的where对比,如果相等,则返回存储的值,否则注销原值返回null
                </li>
                <li>
                    <div class="arguement bottomBorder">$value</div>
                    被缓存的数据
                </li>
            </ul>
            <pre>
&lt;?php
$temp&nbsp;=&nbsp;&amp;cache(&#039;demo_ofControllers::cache&#039;,&nbsp;array(&#039;key&#039;&nbsp;=&gt;&nbsp;true),&nbsp;&#039;bb&#039;);
//缓存字符串&#039;bb&#039;,此时$temp&nbsp;===&nbsp;&#039;bb&#039;
echo&nbsp;cache(&#039;demo_ofControllers::cache&#039;,&nbsp;array(&#039;key&#039;&nbsp;=&gt;&nbsp;false))&nbsp;===&nbsp;null;
//输出true
echo&nbsp;cache(&#039;demo_ofControllers::cache&#039;,&nbsp;array(&#039;key&#039;&nbsp;=&gt;&nbsp;1&nbsp;&lt;&nbsp;2),&nbsp;&#039;bb&#039;);
//输出&#039;bb&#039;
</pre>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">&amp;eachSql(&amp;$sql, &amp;$data, $key = &#039;default&#039;, $size = 1000)<span>分组查询SQL, 将返回值复制 false 会重置快照</span></h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">sql<span>string</span></div>
                    查询的sql语句
                </li>
                <li>
                    <div class="arguement bottomBorder">data<span>array</span></div>
                    接受查询的结果集
                </li>
                <li>
                    <div class="arguement bottomBorder">key<span>string</span></div>
                    多池连接键
                </li>
                <li>
                    <div class="arguement bottomBorder">size<span>int</span></div>
                    查询分页量
                </li>
            </ul>
            <pre>
&lt;?php
$sql&nbsp;=&nbsp;&#039;SELECT
&nbsp;&nbsp;&nbsp;&nbsp;&#096;id&#096;
FROM
&nbsp;&nbsp;&nbsp;&nbsp;&#096;user&#096;&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;
while(&nbsp;$status&nbsp;=&nbsp;&amp;eachSql($sql,&nbsp;$data)&nbsp;)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;print_r($data);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//[{&#039;id&#039;&nbsp;:&nbsp;user.id},&nbsp;...],&nbsp;每组&nbsp;50&nbsp;条
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//修改&nbsp;$status&nbsp;=&nbsp;false;&nbsp;会重置&nbsp;LIMIT&nbsp;值
}
?&gt;</pre>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">arraySort(array &amp;$data, $sort, $type = &#039;&#039;)<span>数组按深层属性值排序</span></h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">&amp;$data<span>array</span></div>
                    需排序的数组
                </li>
                <li>
                    <div class="arguement bottomBorder">$sort<span>array</span></div>
                    <pre class="block">
排序规则参数
type为空时,&nbsp;按照sort键在data定位的值排序&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;定位属性值&#039;.&#039;为分层&#039;&#096;&#039;为转义符&nbsp;:&nbsp;<font color="red">去SORT_的array_multisort排序常量</font>,&nbsp;默认&quot;ASC,REGULAR&quot;,
&nbsp;&nbsp;&nbsp;&nbsp;...
}
type不为时,&nbsp;按照data键对应sort键的值排序&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;data键名&nbsp;:&nbsp;被排序数据
}</pre>
                </li>
                <li>
                    <div class="arguement bottomBorder">$type<span>int</span></div>
                    <pre class="block">
&quot;&quot;(默认)=按照sort键在data定位的值排序
去SORT_的array_multisort排序常量组合=按照data键对应sort键的值排序</pre>
                </li>
            </ul>
            <pre>
&lt;?php
$data[]&nbsp;=&nbsp;array(&#039;volume&#039;&nbsp;=&gt;&nbsp;array(&#039;abc&#039;&nbsp;=&gt;&nbsp;4),&nbsp;&#039;volu.me1&#039;&nbsp;=&gt;&nbsp;67,&nbsp;&#039;edition&#039;&nbsp;=&gt;&nbsp;2&nbsp;);
$data[&#039;a&#039;]&nbsp;=&nbsp;array(&#039;volume&#039;&nbsp;=&gt;&nbsp;array(&#039;abc&#039;&nbsp;=&gt;&nbsp;2),&nbsp;&#039;volu.me1&#039;&nbsp;=&gt;&nbsp;85,&nbsp;&#039;edition&#039;&nbsp;=&gt;&nbsp;86);
$data[&#039;m&#039;]&nbsp;=&nbsp;array(&#039;volume&#039;&nbsp;=&gt;&nbsp;array(&#039;abc&#039;&nbsp;=&gt;&nbsp;2),&nbsp;&#039;volu.me1&#039;&nbsp;=&gt;&nbsp;67,&nbsp;&#039;edition&#039;&nbsp;=&gt;&nbsp;0&nbsp;);
//arraySort($data,&nbsp;array(&#039;0&#039;&nbsp;=&gt;&nbsp;1,&nbsp;&#039;a&#039;&nbsp;=&gt;&nbsp;7,&nbsp;&#039;m&#039;&nbsp;=&gt;&nbsp;5),&nbsp;&#039;asc,NUMERIC&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//第一种用法
arraySort($data,&nbsp;array(&quot;volume.abc&quot;&nbsp;=&gt;&nbsp;&#039;ASC,REGULAR&#039;,&nbsp;&#039;edition&#039;&nbsp;=&gt;&nbsp;&#039;ASC&#039;));&nbsp;&nbsp;&nbsp;&nbsp;//第二种用法
print_r($data);

<font color="red">输出: </font>Array
(
&nbsp;&nbsp;&nbsp;&nbsp;[m]&nbsp;=&gt;&nbsp;Array
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[volume]&nbsp;=&gt;&nbsp;Array
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[abc]&nbsp;=&gt;&nbsp;2
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[volu.me1]&nbsp;=&gt;&nbsp;67
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[edition]&nbsp;=&gt;&nbsp;0
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;[a]&nbsp;=&gt;&nbsp;Array
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[volume]&nbsp;=&gt;&nbsp;Array
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[abc]&nbsp;=&gt;&nbsp;2
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[volu.me1]&nbsp;=&gt;&nbsp;85
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[edition]&nbsp;=&gt;&nbsp;86
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;[0]&nbsp;=&gt;&nbsp;Array
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[volume]&nbsp;=&gt;&nbsp;Array
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[abc]&nbsp;=&gt;&nbsp;4
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[volu.me1]&nbsp;=&gt;&nbsp;67
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[edition]&nbsp;=&gt;&nbsp;2
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
)</pre>
        </li>
    </ul>
    <div class="block">
        <h4 class="arguement">paging($config, $params = null)<span>分页列表<a href="gettingStarted-pageTable">详细</a></span></h4>
    </div>
</div>