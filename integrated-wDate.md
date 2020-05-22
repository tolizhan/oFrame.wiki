<div class="title">
    <h1>wDate 日期</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        帮助手册
    </h2>
    <ul class="block">
        <li>
            是由my97开发的, 目前为止发现的功能最完善稳定的日期控件 使用手册:
            <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/integrated/http:/www.my97.net/demo/index.htm" target="_blank">在线版</a>
            <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/wDate.zip">离线版</a>
        </li>
        <li>虽然, wDate 需要商业许可, 但是您可以通过基于 OF 的系统来免费使用该控件</li>
        <li>为了表示对控件作者的感谢, 希望您在使用时加上 my97 网站的链接</li>
    </ul>
    <h2 class="bottomBorder">
        集成演示
    </h2>
    <div class="block">
        <pre>
<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/wDate.jpg" class="right">&lt;input&nbsp;id=&quot;wDateInput&quot;&nbsp;type=&quot;text&quot;&nbsp;/&gt;
&lt;div&nbsp;id=&#039;wDateDiv&#039;&gt;&lt;/div&gt;
&lt;script&gt;
//第一种控件操作方式
window.L.open(&#039;wDate&#039;,&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&#039;obj&#039;&nbsp;:&nbsp;document.getElementById(&#039;wDateInput&#039;),&nbsp;&nbsp;&nbsp;&nbsp;//需绑定的对象
&nbsp;&nbsp;&nbsp;&nbsp;&#039;eventType&#039;&nbsp;:&nbsp;&#039;focus&#039;,&nbsp;&nbsp;&nbsp;&nbsp;//绑定的触发事件,默认click
&nbsp;&nbsp;&nbsp;&nbsp;&#039;params&#039;&nbsp;:&nbsp;{&#039;readOnly&#039;&nbsp;:&nbsp;true}&nbsp;&nbsp;&nbsp;&nbsp;//传递WdatePicker的参数
});
//第二种控件操作方式
window.L.open(&#039;wDate&#039;)({
&nbsp;&nbsp;&nbsp;&nbsp;&#039;eCont&#039;&nbsp;&nbsp;&nbsp;&nbsp;:&nbsp;&#039;wDateDiv&#039;,&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&#039;onpicked&#039;&nbsp;:&nbsp;function(dp){
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;alert(&#039;你选择的日期是:&#039;+dp.cal.getDateStr())
&nbsp;&nbsp;&nbsp;&nbsp;}
});
&lt;/script&gt;
&lt;/script&gt;</pre>
    </div>
</div>