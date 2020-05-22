<div class="title">
    <h1>服务端实用的第三方插件</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">加载 PHPExcel</h2>
    <div class="block">
        L::open(&#039;excel&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/PHPExcel.zip">详细 v1.8.0 </a>
        <pre>
&lt;?php
L::open(&#039;excel&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//开启&nbsp;excel
$objPHPExcel&nbsp;=&nbsp;new&nbsp;PHPExcel();

$objPHPExcel-&gt;setActiveSheetIndex(0)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//第一行数据
&nbsp;&nbsp;&nbsp;&nbsp;-&gt;setCellValue(&#039;A1&#039;,&nbsp;&#039;中文标题&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;-&gt;setCellValue(&#039;B1&#039;,&nbsp;&#039;&eacute;&agrave;&egrave;&ugrave;&acirc;&ecirc;&icirc;&ocirc;&ucirc;&euml;&iuml;&uuml;&yuml;&auml;&ouml;&uuml;&ccedil;&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;-&gt;setCellValue(&#039;C1&#039;,&nbsp;&#039;Hello&#039;);

$objPHPExcel-&gt;setActiveSheetIndex(0)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//第二行数据
&nbsp;&nbsp;&nbsp;&nbsp;-&gt;setCellValue(&#039;A2&#039;,&nbsp;&#039;valldonzella&nbsp;48&nbsp;3&ordm;&nbsp;2&ordf;&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;-&gt;setCellValue(&#039;B2&#039;,&nbsp;&#039;world!&#039;)
&nbsp;&nbsp;&nbsp;&nbsp;-&gt;setCellValue(&#039;C2&#039;,&nbsp;&#039;Hello&#039;);

header(&#039;Content-Type:&nbsp;application/vnd.ms-excel&#039;);
header(&#039;Content-Disposition:&nbsp;attachment;filename=&quot;test.xls&quot;&#039;);

$objWriter&nbsp;=&nbsp;PHPExcel_IOFactory::createWriter($objPHPExcel,&nbsp;&#039;Excel5&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//xls&nbsp;标准
$objWriter-&gt;save(&#039;php://output&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//下载
?&gt;</pre>
    </div>
    <h2 class="bottomBorder">加载 PHPWord</h2>
    <div class="block">
        L::open(&#039;word&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/PHPWord.zip">详细 v0.8.1 </a>
        <pre>
&lt;?php
L::open(&#039;word&#039;);
$PHPWord&nbsp;=&nbsp;new&nbsp;PHPWord();

$section&nbsp;=&nbsp;$PHPWord-&gt;createSection();

$section-&gt;addTitle(&#039;Welcome&nbsp;to&nbsp;PHPWord&#039;,&nbsp;1);
$section-&gt;addText(&#039;Hello&nbsp;World!&#039;);

$section-&gt;addLink(&#039;http://www.google.com&#039;,&nbsp;null,&nbsp;&#039;NLink&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//创建连接
$section-&gt;addTextBreak();

header(&#039;Content-Type:&nbsp;application/vnd.ms-word&#039;);
header(&#039;Content-Disposition:&nbsp;attachment;filename=&quot;test.docx&quot;&#039;);

$objWriter&nbsp;=&nbsp;PHPWord_IOFactory::createWriter($PHPWord,&nbsp;&#039;Word2007&#039;);
$objWriter-&gt;save(&#039;php://output&#039;);
?&gt;</pre>
    </div>
    <h2 class="bottomBorder">加载 nuSoap(webService)</h2>
    <div class="block">
        L::open(&#039;soap&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/nuSoap.zip">详细 v0.9.5 </a>
        <pre>
&lt;?php
$client&nbsp;=&nbsp;new&nbsp;soapclient&nbsp;(&#039;http://localhost/nusoapService.php&#039;);
$client-&gt;soap_defencoding&nbsp;=&nbsp;&#039;UTF-8&#039;;
$client-&gt;decode_utf8&nbsp;=&nbsp;false;
$client-&gt;xml_encoding&nbsp;=&nbsp;&#039;UTF-8&#039;;

$paras&nbsp;=&nbsp;array&nbsp;(&#039;name&#039;&nbsp;=&gt;&nbsp;&#039;Bruce&nbsp;Lee&#039;&nbsp;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//参数转为数组形式传递&nbsp;&nbsp;
$result&nbsp;=&nbsp;$client-&gt;call&nbsp;(&nbsp;&#039;GetTestStr&#039;,&nbsp;$paras&nbsp;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//目标方法没有参数时，可省略后面的参数&nbsp;&nbsp;
if(&nbsp;!$err&nbsp;=&nbsp;$client-&gt;getError&nbsp;()&nbsp;)&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//检查错误，获取返回值&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&quot;&nbsp;返回结果：&nbsp;&quot;,&nbsp;$result;
}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&quot;&nbsp;调用出错：&nbsp;&quot;,&nbsp;$err;
}
?&gt;</pre>
    </div>
    <h2 class="bottomBorder">加载 phpMailer</h2>
    <div class="block">
        L::open(&#039;mail&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/PHPMailer.zip">详细 v5.2.13 </a>
        <pre>
&lt;?php
$mail&nbsp;=&nbsp;new&nbsp;PHPMailer;
//$mail-&gt;SMTPDebug&nbsp;=&nbsp;3;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//显示详细信息
$mail-&gt;isSMTP();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//设置&nbsp;SMTP&nbsp;模式
$mail-&gt;Host&nbsp;=&nbsp;&#039;smtp.qq.com&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//SMTP&nbsp;服务器
$mail-&gt;SMTPAuth&nbsp;=&nbsp;true;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//启用&nbsp;SMTP&nbsp;验证功能
$mail-&gt;Username&nbsp;=&nbsp;&#039;xxx@qq.com&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//SMTP&nbsp;用户名
$mail-&gt;Password&nbsp;=&nbsp;&#039;xxxxxxxxxx&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//SMTP&nbsp;密码
$mail-&gt;SMTPSecure&nbsp;=&nbsp;&#039;TLS&#039;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//安全协议,可以注释掉&nbsp;如TLS,SSL
$mail-&gt;Port&nbsp;=&nbsp;465;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//SMTP&nbsp;端口号

$mail-&gt;setFrom(&#039;xxx@qq.com&#039;,&nbsp;&#039;发送人&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//一个发件人
$mail-&gt;addAddress(&#039;yyy@qq.com&#039;,&nbsp;&#039;收件人&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//多个收件人

$mail-&gt;addAttachment(&#039;D:/text.txt&#039;,&nbsp;&#039;搜索.txt&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//多个附件
$mail-&gt;isHTML(true);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//是否为html格式

$mail-&gt;Subject&nbsp;=&nbsp;&#039;邮件标题&#039;;
$mail-&gt;Body&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;&#039;邮件体&lt;b&gt;加粗&lt;/b&gt;&#039;;
$mail-&gt;AltBody&nbsp;=&nbsp;&#039;纯文本的邮件描述&#039;;

if(!$mail-&gt;send())&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;发送失败:&nbsp;&#039;&nbsp;.&nbsp;$mail-&gt;ErrorInfo;
}&nbsp;else&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;发送成功&#039;;
}
?&gt;</pre>
    </div>
    <h2 class="bottomBorder">加载 TCPDF</h2>
    <div class="block">
        L::open(&#039;pdf&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/TCPDF.zip">详细 v6.2.13 </a>
        <pre>
&lt;?php
$pdf&nbsp;=&nbsp;new&nbsp;TCPDF(PDF_PAGE_ORIENTATION,&nbsp;PDF_UNIT,&nbsp;PDF_PAGE_FORMAT,&nbsp;true,&nbsp;&#039;UTF-8&#039;,&nbsp;false);

//&nbsp;添加一个页面
$pdf-&gt;SetHeaderData(PDF_HEADER_LOGO,&nbsp;PDF_HEADER_LOGO_WIDTH,&nbsp;PDF_HEADER_TITLE.&#039;&nbsp;001&#039;,&nbsp;PDF_HEADER_STRING,&nbsp;array(0,64,255),&nbsp;array(0,64,128));

//&nbsp;设置左边距,&nbsp;上边距,&nbsp;右边距
$pdf-&gt;SetMargins(PDF_MARGIN_LEFT,&nbsp;PDF_MARGIN_TOP,&nbsp;PDF_MARGIN_RIGHT);
//&nbsp;设置溢出自动添加页面,&nbsp;下边距
$pdf-&gt;SetAutoPageBreak(true,&nbsp;PDF_MARGIN_BOTTOM);
//&nbsp;设置左内边,&nbsp;上内边,&nbsp;右内边,&nbsp;下内边
$pdf-&gt;setCellPaddings(0,&nbsp;0,&nbsp;0,&nbsp;0);

//&nbsp;设置页眉高,&nbsp;页尾高
$pdf-&gt;SetHeaderMargin(PDF_MARGIN_HEADER);
$pdf-&gt;SetFooterMargin(PDF_MARGIN_FOOTER);

//&nbsp;去掉头尾横线
$pdf-&gt;setPrintHeader(false);
$pdf-&gt;setPrintFooter(false);

//&nbsp;设置px与实际长度比
$pdf-&gt;setImageScale(1.3);

//&nbsp;设置可显示中文的字体
$pdf-&gt;SetFont(&#039;stsongstdlight&#039;,&nbsp;&#039;&#039;,&nbsp;14,&nbsp;&#039;&#039;,&nbsp;true);
$pdf-&gt;AddPage();

$html&nbsp;=&nbsp;&lt;&lt;&lt;EOD
可包括图片和连接的HTML文本
EOD;

//&nbsp;设置当前页面内容
$pdf-&gt;writeHTMLCell(0,&nbsp;0,&nbsp;&#039;&#039;,&nbsp;&#039;&#039;,&nbsp;$html,&nbsp;0,&nbsp;1,&nbsp;0,&nbsp;true,&nbsp;&#039;&#039;,&nbsp;true);

//&nbsp;重置头模版
$pdf-&gt;resetHeaderTemplate();
//&nbsp;添加新页眉
$pdf-&gt;SetHeaderData(PDF_HEADER_LOGO,&nbsp;PDF_HEADER_LOGO_WIDTH,&nbsp;PDF_HEADER_TITLE.&#039;&nbsp;002&#039;);
//&nbsp;添加新页
$pdf-&gt;AddPage();

//&nbsp;输出&nbsp;PDF,&nbsp;&quot;I&quot;=IO&nbsp;流,&nbsp;&quot;S&quot;=返回字符串
$pdf-&gt;Output(&#039;example_001.pdf&#039;,&nbsp;&#039;I&#039;);
?&gt;</pre>
    </div>
    <h2 class="bottomBorder">加载 PHPRPC</h2>
    <div class="block">
        L::open(&#039;pdf&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/phprpc.zip">详细 v3.0.1 </a>
        <pre>
&lt;?php
<font color="red">//PHP 服务端</font>
L::open(&#039;phprpc&#039;);
function&nbsp;test($name)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;&#039;输出的内容&#039;;
&nbsp;&nbsp;&nbsp;&nbsp;return&nbsp;&#039;返回的内容&#039;&nbsp;.&nbsp;$name;
}&nbsp;&nbsp;
$server&nbsp;=&nbsp;new&nbsp;PHPRPC_Server();
$server-&gt;add(&#039;test&#039;);
$server-&gt;start();
?&gt;

&lt;?php
<font color="red">//PHP 客户端</font>
L::open(&#039;phprpc&#039;);
$client&nbsp;=&nbsp;new&nbsp;PHPRPC_Client(&#039;http://localhost/demo.php&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//服务端的网址
echo&nbsp;&#039;返回信息:&nbsp;&#039;,&nbsp;$client-&gt;test(123),&nbsp;&quot;&lt;br&gt;\n&quot;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//返回的内容123
echo&nbsp;&#039;输出信息:&nbsp;&#039;,&nbsp;$client-&gt;getOutput(),&nbsp;&quot;&lt;br&gt;\n&quot;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//输出的内容
echo&nbsp;&#039;错误信息:&nbsp;&#039;,&nbsp;$client-&gt;getWarning(),&nbsp;&quot;&lt;br&gt;\n&quot;;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//错误信息
?&gt;

<font color="red">//JAVA 客户端</font>
import&nbsp;org.phprpc.PHPRPC_Client;
import&nbsp;org.phprpc.util.AssocArray;
import&nbsp;org.phprpc.util.Cast;
import&nbsp;java.util.Set;
import&nbsp;java.util.Map.Entry;

public&nbsp;class&nbsp;demo&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;public&nbsp;static&nbsp;void&nbsp;main(String[]&nbsp;args)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PHPRPC_Client&nbsp;client&nbsp;=&nbsp;new&nbsp;PHPRPC_Client(&quot;http://localhost/demo.php&quot;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Object[]&nbsp;params&nbsp;=&nbsp;new&nbsp;Object[]{new&nbsp;Object[]{&quot;参数1&quot;},&nbsp;&quot;参数2&quot;};
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AssocArray&nbsp;array&nbsp;=&nbsp;(AssocArray)client.invoke(&quot;getSkuInfo&quot;,&nbsp;params);

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set&lt;Entry&lt;String,&nbsp;AssocArray&gt;&gt;&nbsp;sets&nbsp;=&nbsp;array.toHashMap().entrySet();
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for(Entry&lt;String,&nbsp;AssocArray&gt;&nbsp;item&nbsp;:&nbsp;sets)&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;System.out.print(&quot;键名:&nbsp;&quot;&nbsp;+&nbsp;item.getKey()&nbsp;+&nbsp;&quot;,&nbsp;&nbsp;&nbsp;&nbsp;&quot;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;System.out.print(&quot;文本:&nbsp;&quot;&nbsp;+&nbsp;Cast.toString(item.getValue().get(&quot;cname&quot;))&nbsp;+&nbsp;&quot;\n&quot;);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}</pre>
    </div>
</div>