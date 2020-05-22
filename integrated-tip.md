<div class="title">
    <h1>tip 提示操作</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        window.L.open(&#039;tip&#039;)([string text[, int|false timeout[, int nodeNum[, boolean mask]]])
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">text<span>string</span></div>
            传入显示的内容,当传参为true时显示默认加载,不传值时关闭提示窗口
        </li>
        <li>
            <div class="arguement bottomBorder">timeout<span>int, boolean</span></div>
            超时时间,当超时后自动关闭显示,默认3000(3秒钟),false=永不超时
        </li>
        <li>
            <div class="arguement bottomBorder">nodeNum<span>int</span></div>
            当存在弹出层时,指定弹出层来显示消息<br>
            正数或负数,默认最后弹出的层,false=在浏览器窗口显示
        </li>
        <li>
            <div class="arguement bottomBorder">mask<span>boolean</span></div>
            使用遮罩层阻止用户操作,默认false=没有遮罩层
        </li>
    </ul>
    <h2 class="bottomBorder">
        演示示例
    </h2>
    <div class="block">
        <pre><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/tip_demo.jpg" class="right">
&lt;script&gt;
window.L.open(&#039;tip&#039;)(&#039;请等待...&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//显示&#039;请等待...&#039;
window.L.open(&#039;tip&#039;)(true);&nbsp;&nbsp;&nbsp;&nbsp;//显示上次显示的
window.L.open(&#039;tip&#039;)();&nbsp;&nbsp;&nbsp;&nbsp;//关闭显示
window.L.open(&#039;tip&#039;)(&#039;锁定显示&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//显示&#039;锁定显示&#039;
window.L.open(&#039;tip&#039;).lock=true;&nbsp;&nbsp;&nbsp;&nbsp;//锁定,这时其他处理均无效
window.L.open(&#039;tip&#039;).lock=false;&nbsp;&nbsp;&nbsp;&nbsp;//解锁
window.L.open(&#039;tip&#039;)();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//关闭显示
window.L.open(&#039;tip&#039;)(&#039;定时显示&#039;,3000);&nbsp;&nbsp;&nbsp;&nbsp;//三秒后自动关闭
window.L.open(&#039;tip&#039;)(&#039;定时显示&#039;,false);&nbsp;&nbsp;&nbsp;&nbsp;//永久显示直到手动关闭
window.L.open(&#039;tip&#039;).lock=true;&nbsp;&nbsp;&nbsp;&nbsp;//锁定,三秒钟内禁止修改,但可以使用tip()来解锁
&lt;/script&gt;</pre>
    </div>
</div>