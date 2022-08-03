<div class="title">
    <h1>文本封装</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">
        of_base_com_str::mcrypt($key, $txt, $type, $mode = array())
        <span class="fontSize">mcrypt 加密与解密</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">$key<span>string</span></div>
                加密解密文本密码
            </li>
            <li>
                <div class="arguement bottomBorder">$txt<span>string</span></div>
                需要加解密的文本
            </li>
            <li>
                <div class="arguement bottomBorder">$type<span>int, boolean</span></div>
                加密解密标识,1=加密, 0=解密, true=base64加密, false=base64解密
            </li>
            <li>
                <div class="arguement bottomBorder">$mode<span>array</span></div>
                <pre class="block">
加密模式(http://php.net/manual/zh/mcrypt.ciphers.php)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&quot;type&quot;&nbsp;:&nbsp;算法(algorithm),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MCRYPT_RIJNDAEL_128&nbsp;:&nbsp;&nbsp;(默认)AES
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MCRYPT_3DES&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;&nbsp;DES
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
&nbsp;&nbsp;&nbsp;&nbsp;&quot;mode&quot;&nbsp;:&nbsp;模式,&nbsp;默认&nbsp;MCRYPT_MODE_ECB,&nbsp;还可大写(MCRYPT_MODE_modename&nbsp;:&nbsp;&quot;ecb&quot;，&quot;cbc&quot;，&quot;cfb&quot;，&quot;ofb&quot;，&quot;nofb&quot;&nbsp;和&nbsp;&quot;stream&quot;)
&nbsp;&nbsp;&nbsp;&nbsp;&quot;rand&quot;&nbsp;:&amp;随机数,&nbsp;默认&nbsp;mcrypt_create_iv(算法位,&nbsp;MCRYPT_RAND)
}</pre>
            </li>
        </ul>
        <pre>
&lt;?php
//<font color="red">AES_ECB 算法</font>
mcrypt(&#039;密码&#039;,&nbsp;&#039;测试&#039;,&nbsp;true);
随机加密字符,如:cqwPeOAp0LtFEE9kH205IGAbOraQiaEXfvJZNnzcQyI=
rc4(&#039;密码&#039;,&nbsp;mcrypt(&#039;密码&#039;,&nbsp;&#039;测试&#039;,&nbsp;true),&nbsp;false);
测试

//<font color="red">AES_CBC 算法</font>
$temp&nbsp;=&nbsp;of_base_com_str::mcrypt(&#039;密码&#039;,&nbsp;&#039;测试&#039;,&nbsp;true,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;mode&#039;&nbsp;=&gt;&nbsp;MCRYPT_MODE_CBC,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;rand&#039;&nbsp;=&gt;&nbsp;&amp;$vector&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//会生成CBC的项量
));

$temp&nbsp;=&nbsp;of_base_com_str::mcrypt(&#039;密码&#039;,&nbsp;$temp,&nbsp;false,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;mode&#039;&nbsp;=&gt;&nbsp;MCRYPT_MODE_CBC,
&nbsp;&nbsp;&nbsp;&nbsp;&#039;rand&#039;&nbsp;=&gt;&nbsp;$vector&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//将CBC项量赋值解密
));
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_str::rc4($pwd, $txt, $base64 = null, $level = 256)
        <span class="fontSize">RC4 加密与解密</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">$pwd<span>string</span></div>
                加密解密文本密码
            </li>
            <li>
                <div class="arguement bottomBorder">$txt<span>string</span></div>
                需要加解密的文本
            </li>
            <li>
                <div class="arguement bottomBorder">$base64<span>null, boolean</span></div>
                加密解密标识,null=无编码加密解密, true=base64加密, false=base64解密
            </li>
            <li>
                <div class="arguement bottomBorder">$level<span>int</span></div>
                加密级别 1=简单线性加密, &gt;1 = RC4加密数字越大越安全越慢, 默认=256
            </li>
        </ul>
        <pre>
&lt;?php
rc4(&#039;密码&#039;,&nbsp;&#039;测试&#039;,&nbsp;true);
随机加密字符,如:Yegw4WXcMOth/DvC
rc4(&#039;密码&#039;,&nbsp;rc4(&#039;密码&#039;,&nbsp;&#039;测试&#039;,&nbsp;true),&nbsp;false);
测试
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_str::realpath($path)
        <span class="fontSize">获取真实路径,去掉多余的&#039;/./&#039;, &#039;/../&#039;, &#039;//&#039;</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">path<span>string</span></div>
                指定源路径
            </li>
        </ul>
        <pre>
&lt;?php
of_base_com_str::realpath(&#039;/xx/.././cs.php&#039;)&nbsp;===&nbsp;&#039;/xx/cs.php&#039;;&nbsp;&nbsp;&nbsp;&nbsp;//返回规范化的绝对路径名</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_str::strArrPos(&amp;$str, $matches, $offset = 0)
        <span class="fontSize">从字符串中提取指定数组中最先出现的位置</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">str<span>string</span></div>
                被搜索的字符串
            </li>
            <li>
                <div class="arguement bottomBorder">matches<span>array</span></div>
                匹配数组,优先级从高到底 {<br>
                &nbsp;&nbsp;&nbsp;&nbsp;匹配字符串(不区分大小写) : 是否受&#039;\&#039;影响,true=是,false=否<br>
                }
            </li>
            <li>
                <div class="arguement bottomBorder">offset<span>int</span></div>
                偏移量
            </li>
        </ul>
        <pre>
&lt;?php
/**
&nbsp;*&nbsp;没找到返回false,否则{&#039;match&#039;&nbsp;:&nbsp;最先出现的字符串,&nbsp;&#039;position&#039;&nbsp;:&nbsp;出现的位置}
&nbsp;*&nbsp;$data&nbsp;的结果为&nbsp;{&#039;match&#039;&nbsp;=&gt;&nbsp;&#039;c&#039;,&nbsp;&#039;position&#039;&nbsp;=&gt;&nbsp;4}
&nbsp;*/
$str&nbsp;=&nbsp;&#039;a\s\cms&#039;;
$data&nbsp;=&nbsp;of_base_com_str::strArrPos($str,&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;c&#039;&nbsp;&nbsp;=&gt;&nbsp;false,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//c的优先级比cm高
&nbsp;&nbsp;&nbsp;&nbsp;&#039;cm&#039;&nbsp;=&gt;&nbsp;false,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//与c的查询位置相同
&nbsp;&nbsp;&nbsp;&nbsp;&#039;s&#039;&nbsp;&nbsp;=&gt;&nbsp;true&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//最后一个s是有效的
));</pre>
    </div>
    <h2 class="bottomBorder arguement">
        of_base_com_str::strsub($str, $start, $length = null)
        <span class="fontSize">字符串按位截取,一个utf8为3位,同时保证截取后的字符串完整</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">str<span>string</span></div>
                指定截取的UTF8编码字符串
            </li>
            <li>
                <div class="arguement bottomBorder">start<span>int, array</span></div>
                数字=起始长度, 数组=额外参数{&quot;start&quot; : 起始长度, &quot;length&quot; : 截取长度, &quot;overflow&quot; : 额外溢出字符串}
            </li>
            <li>
                <div class="arguement bottomBorder">length<span>int</span></div>
                截取长度. null(默认)=截取到最后
            </li>
        </ul>
        <pre>
&lt;?php
class&nbsp;demo_ofControllers&nbsp;extends&nbsp;L
{
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;function&nbsp;getEscape()&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;$this-&gt;_str-&gt;strsub(&#039;我a是m&#039;,&nbsp;2)&nbsp;===&nbsp;&#039;是m&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
    </div>
    <h2 id="uniqid" class="bottomBorder arguement">
        of_base_com_str::uniqid($prefix = &#039;&#039;, $isShow = true, $minLen = 3)
        <span class="fontSize">获取更具唯一性的ID</span>
    </h2>
    <div class="block">
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">prefix<span>string</span></div>
                编码前缀, 不同前缀并发互不影响, &#039;&#039;=全局32位小写唯一编码, 其它=系统级可排序唯一短编码
            </li>
            <li>
                <div class="arguement bottomBorder">isShow<span>int, bool, string</span></div>
                <pre class="block">
功能操作
数字&nbsp;&nbsp;&nbsp;=&nbsp;代替minLen参数,
布尔&nbsp;&nbsp;&nbsp;=&nbsp;显示前缀,&nbsp;true=显示,&nbsp;false=隐藏
字符串&nbsp;=&nbsp;时间结构,&nbsp;用&quot;\&quot;转义,&nbsp;默认&quot;ymdHis&quot;,&nbsp;如:&nbsp;&quot;\y\m\dymd-&quot;</pre>
            </li>
            <li>
                <div class="arguement bottomBorder">minLen<span>int</span></div>
                自增值最小长度, prefix不为空时有效, 默认3
            </li>
        </ul>
        <pre>
&lt;?php
echo&nbsp;of_base_com_str::uniqid();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//32位小写编码:&nbsp;14e83f89ea6a4ac6de78576cc79c1734
echo&nbsp;of_base_com_str::uniqid(&#039;abc&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//18位大写编码:&nbsp;大写prefix&nbsp;+&nbsp;两位年月日时分秒12位&nbsp;+&nbsp;3位计数:&nbsp;ABC180130232907001
echo&nbsp;of_base_com_str::uniqid(&#039;abc&#039;,&nbsp;5);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//20位大写编码:&nbsp;大写prefix&nbsp;+&nbsp;两位年月日时分秒12位&nbsp;+&nbsp;5位计数:&nbsp;ABC18013023174600002
echo&nbsp;of_base_com_str::uniqid(&#039;abc&#039;,&nbsp;true,&nbsp;3);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//15位大写编码:&nbsp;大写prefix&nbsp;+&nbsp;两位年月日时分秒12位&nbsp;+&nbsp;3位计数:&nbsp;ABC180130231746002
echo&nbsp;of_base_com_str::uniqid(&#039;abc&#039;,&nbsp;false,&nbsp;5);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//17位大写编码:&nbsp;两位年月日时分秒12位&nbsp;+&nbsp;5位计数:&nbsp;18013023174600004
echo&nbsp;of_base_com_str::uniqid(&#039;abc&#039;,&nbsp;&#039;\y\m\dymd&#039;)&nbsp;&nbsp;&nbsp;&nbsp;//12位格式编码:&nbsp;ymd开头&nbsp;+&nbsp;两位年月日&nbsp;+&nbsp;3位计数:&nbsp;ymd190618001</pre>
    </div>
</div>