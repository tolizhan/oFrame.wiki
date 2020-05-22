<div class="title">
    <h1>服务端实用的第三方插件</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">加载 PHPExcel</h2>
    <div class="block">
        L::open(&#039;excel&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/PHPExcel.zip">详细 v1.8.0 </a>
        <pre>
&lt;?php
L::open(&#039;excel&#039;);                                                           //开启 excel
$objPHPExcel = new PHPExcel();

$objPHPExcel-&gt;setActiveSheetIndex(0)                                        //第一行数据
    -&gt;setCellValue(&#039;A1&#039;, &#039;中文标题&#039;)
    -&gt;setCellValue(&#039;B1&#039;, &#039;&eacute;&agrave;&egrave;&ugrave;&acirc;&ecirc;&icirc;&ocirc;&ucirc;&euml;&iuml;&uuml;&yuml;&auml;&ouml;&uuml;&ccedil;&#039;)
    -&gt;setCellValue(&#039;C1&#039;, &#039;Hello&#039;);

$objPHPExcel-&gt;setActiveSheetIndex(0)                                        //第二行数据
    -&gt;setCellValue(&#039;A2&#039;, &#039;valldonzella 48 3&ordm; 2&ordf;&#039;)
    -&gt;setCellValue(&#039;B2&#039;, &#039;world!&#039;)
    -&gt;setCellValue(&#039;C2&#039;, &#039;Hello&#039;);

header(&#039;Content-Type: application/vnd.ms-excel&#039;);
header(&#039;Content-Disposition: attachment;filename=&quot;test.xls&quot;&#039;);

$objWriter = PHPExcel_IOFactory::createWriter($objPHPExcel, &#039;Excel5&#039;);      //xls 标准
$objWriter-&gt;save(&#039;php://output&#039;);                                           //下载
?&gt;</pre>
    </div>
    <h2 class="bottomBorder">加载 PHPWord</h2>
    <div class="block">
        L::open(&#039;word&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/PHPWord.zip">详细 v0.8.1 </a>
        <pre>
&lt;?php
L::open(&#039;word&#039;);
$PHPWord = new PHPWord();

$section = $PHPWord-&gt;createSection();

$section-&gt;addTitle(&#039;Welcome to PHPWord&#039;, 1);
$section-&gt;addText(&#039;Hello World!&#039;);

$section-&gt;addLink(&#039;http://www.google.com&#039;, null, &#039;NLink&#039;);                  //创建连接
$section-&gt;addTextBreak();

header(&#039;Content-Type: application/vnd.ms-word&#039;);
header(&#039;Content-Disposition: attachment;filename=&quot;test.docx&quot;&#039;);

$objWriter = PHPWord_IOFactory::createWriter($PHPWord, &#039;Word2007&#039;);
$objWriter-&gt;save(&#039;php://output&#039;);
?&gt;</pre>
    </div>
    <h2 class="bottomBorder">加载 nuSoap(webService)</h2>
    <div class="block">
        L::open(&#039;soap&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/nuSoap.zip">详细 v0.9.5 </a>
        <pre>
&lt;?php
$client = new soapclient (&#039;http://localhost/nusoapService.php&#039;);
$client-&gt;soap_defencoding = &#039;UTF-8&#039;;
$client-&gt;decode_utf8 = false;
$client-&gt;xml_encoding = &#039;UTF-8&#039;;

$paras = array (&#039;name&#039; =&gt; &#039;Bruce Lee&#039; );                //参数转为数组形式传递  
$result = $client-&gt;call ( &#039;GetTestStr&#039;, $paras );       //目标方法没有参数时，可省略后面的参数  
if( !$err = $client-&gt;getError () ) {                    //检查错误，获取返回值  
    echo &quot; 返回结果： &quot;, $result;
} else {
    echo &quot; 调用出错： &quot;, $err;
}
?&gt;</pre>
    </div>
    <h2 class="bottomBorder">加载 phpMailer</h2>
    <div class="block">
        L::open(&#039;mail&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/PHPMailer.zip">详细 v5.2.13 </a>
        <pre>
&lt;?php
$mail = new PHPMailer;
//$mail-&gt;SMTPDebug = 3;                                  //显示详细信息
$mail-&gt;isSMTP();                                         //设置 SMTP 模式
$mail-&gt;Host = &#039;smtp.qq.com&#039;;                             //SMTP 服务器
$mail-&gt;SMTPAuth = true;                                  //启用 SMTP 验证功能
$mail-&gt;Username = &#039;xxx@qq.com&#039;;                          //SMTP 用户名
$mail-&gt;Password = &#039;xxxxxxxxxx&#039;;                          //SMTP 密码
$mail-&gt;SMTPSecure = &#039;TLS&#039;;                               //安全协议,可以注释掉 如TLS,SSL
$mail-&gt;Port = 465;                                       //SMTP 端口号

$mail-&gt;setFrom(&#039;xxx@qq.com&#039;, &#039;发送人&#039;);                   //一个发件人
$mail-&gt;addAddress(&#039;yyy@qq.com&#039;, &#039;收件人&#039;);                //多个收件人

$mail-&gt;addAttachment(&#039;D:/text.txt&#039;, &#039;搜索.txt&#039;);          //多个附件
$mail-&gt;isHTML(true);                                     //是否为html格式

$mail-&gt;Subject = &#039;邮件标题&#039;;
$mail-&gt;Body    = &#039;邮件体&lt;b&gt;加粗&lt;/b&gt;&#039;;
$mail-&gt;AltBody = &#039;纯文本的邮件描述&#039;;

if(!$mail-&gt;send()) {
    echo &#039;发送失败: &#039; . $mail-&gt;ErrorInfo;
} else {
    echo &#039;发送成功&#039;;
}
?&gt;</pre>
    </div>
    <h2 class="bottomBorder">加载 TCPDF</h2>
    <div class="block">
        L::open(&#039;pdf&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/TCPDF.zip">详细 v6.2.13 </a>
        <pre>
&lt;?php
$pdf = new TCPDF(PDF_PAGE_ORIENTATION, PDF_UNIT, PDF_PAGE_FORMAT, true, &#039;UTF-8&#039;, false);

// 添加一个页面
$pdf-&gt;SetHeaderData(PDF_HEADER_LOGO, PDF_HEADER_LOGO_WIDTH, PDF_HEADER_TITLE.&#039; 001&#039;, PDF_HEADER_STRING, array(0,64,255), array(0,64,128));

// 设置左边距, 上边距, 右边距
$pdf-&gt;SetMargins(PDF_MARGIN_LEFT, PDF_MARGIN_TOP, PDF_MARGIN_RIGHT);
// 设置溢出自动添加页面, 下边距
$pdf-&gt;SetAutoPageBreak(true, PDF_MARGIN_BOTTOM);
// 设置左内边, 上内边, 右内边, 下内边
$pdf-&gt;setCellPaddings(0, 0, 0, 0);

// 设置页眉高, 页尾高
$pdf-&gt;SetHeaderMargin(PDF_MARGIN_HEADER);
$pdf-&gt;SetFooterMargin(PDF_MARGIN_FOOTER);

// 去掉头尾横线
$pdf-&gt;setPrintHeader(false);
$pdf-&gt;setPrintFooter(false);

// 设置px与实际长度比
$pdf-&gt;setImageScale(1.3);

// 设置可显示中文的字体
$pdf-&gt;SetFont(&#039;stsongstdlight&#039;, &#039;&#039;, 14, &#039;&#039;, true);
$pdf-&gt;AddPage();

$html = &lt;&lt;&lt;EOD
可包括图片和连接的HTML文本
EOD;

// 设置当前页面内容
$pdf-&gt;writeHTMLCell(0, 0, &#039;&#039;, &#039;&#039;, $html, 0, 1, 0, true, &#039;&#039;, true);

// 重置头模版
$pdf-&gt;resetHeaderTemplate();
// 添加新页眉
$pdf-&gt;SetHeaderData(PDF_HEADER_LOGO, PDF_HEADER_LOGO_WIDTH, PDF_HEADER_TITLE.&#039; 002&#039;);
// 添加新页
$pdf-&gt;AddPage();

// 输出 PDF, &quot;I&quot;=IO 流, &quot;S&quot;=返回字符串
$pdf-&gt;Output(&#039;example_001.pdf&#039;, &#039;I&#039;);
?&gt;</pre>
    </div>
    <h2 class="bottomBorder">加载 PHPRPC</h2>
    <div class="block">
        L::open(&#039;pdf&#039;) <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/phprpc.zip">详细 v3.0.1 </a>
        <pre>
&lt;?php
<font color="red">//PHP 服务端</font>
L::open(&#039;phprpc&#039;);
function test($name) {
    echo &#039;输出的内容&#039;;
    return &#039;返回的内容&#039; . $name;
}  
$server = new PHPRPC_Server();
$server-&gt;add(&#039;test&#039;);
$server-&gt;start();
?&gt;

&lt;?php
<font color="red">//PHP 客户端</font>
L::open(&#039;phprpc&#039;);
$client = new PHPRPC_Client(&#039;http://localhost/demo.php&#039;);       //服务端的网址
echo &#039;返回信息: &#039;, $client-&gt;test(123), &quot;&lt;br&gt;\n&quot;;                //返回的内容123
echo &#039;输出信息: &#039;, $client-&gt;getOutput(), &quot;&lt;br&gt;\n&quot;;              //输出的内容
echo &#039;错误信息: &#039;, $client-&gt;getWarning(), &quot;&lt;br&gt;\n&quot;;             //错误信息
?&gt;

<font color="red">//JAVA 客户端</font>
import org.phprpc.PHPRPC_Client;
import org.phprpc.util.AssocArray;
import org.phprpc.util.Cast;
import java.util.Set;
import java.util.Map.Entry;

public class demo {
    public static void main(String[] args) {
        PHPRPC_Client client = new PHPRPC_Client(&quot;http://localhost/demo.php&quot;);
        Object[] params = new Object[]{new Object[]{&quot;参数1&quot;}, &quot;参数2&quot;};
        AssocArray array = (AssocArray)client.invoke(&quot;getSkuInfo&quot;, params);

        Set&lt;Entry&lt;String, AssocArray&gt;&gt; sets = array.toHashMap().entrySet();
        for(Entry&lt;String, AssocArray&gt; item : sets) {
            System.out.print(&quot;键名: &quot; + item.getKey() + &quot;,    &quot;);
            System.out.print(&quot;文本: &quot; + Cast.toString(item.getValue().get(&quot;cname&quot;)) + &quot;\n&quot;);
        }
    }
}</pre>
    </div>
</div>