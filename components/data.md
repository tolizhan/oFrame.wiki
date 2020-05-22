<div class="title">
    <h1>数据封装</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">
        of_base_com_data::json(&amp;$data, $isEn = true)
        <span class="fontSize">安全的json</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">data<span>string, array</span></div>
            编码或解码的数据
        </li>
        <li>
            <div class="arguement bottomBorder">isEn<span>bool</span></div>
            true=编码, false=解码
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
/**
 * 返回编码解码后的数据
 */
$data = &#039;&lt;script&gt;&#039;
json_encode($data);                 //&quot;&lt;script&gt;&quot;
of_base_com_data::json($data);      //&quot;\u003Cscript\u003E&quot;
</pre>
    </div>
    <h2 id="rule" class="bottomBorder arguement">
        of_base_com_data::rule(&amp;$data, $rule)
        <span class="fontSize">数据格式校验</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">data<span>array</span></div>
            待填充校验的数据
        </li>
        <li>
            <div class="arguement bottomBorder">rule<span>array</span></div>
            校验规则
            <pre class="block">
{
    节点键, &quot;.&quot;与&quot;*&quot;为关键词, &quot;`&quot;为转义字符的分割键名 : 参数结构如下, 字符串代表数组的type {
        &quot;type&quot;    : 值的类型 
            数组=验证子节点键{
                子节点键 : 同&quot;值的类型&quot;,
                ...
            },
            &quot;@&quot;开头字符串=正则验证,
            字符串=内置类型
                &quot;int&quot;   : 整形, argv参数 {
                    &quot;idem&quot; : 类型一致, 默认false,
                    &quot;min&quot;  : 最小值,
                    &quot;max&quot;  : 最大值,
                }
                &quot;float&quot; : 包括整型的浮点型, argv参数 {
                    &quot;idem&quot; : 类型一致, 默认false,
                    &quot;min&quot;  : 最小值,
                    &quot;max&quot;  : 最大值,
                }
                &quot;text&quot;  : 包含数字类型文本, argv参数 {
                    &quot;min&quot; : 最小长度,
                    &quot;max&quot; : 最大长度
                }
                &quot;bool&quot;  : 布尔类型, argv参数 {
                    &quot;format&quot; : 转换布尔, 
                        默认=枚举方式[&quot;ok&quot;, &quot;true&quot;, &quot;success&quot;, &quot;on&quot;, &quot;yes&quot;, &quot;done&quot;, 1] 转true, 
                        false=强制验证布尔类型,
                        true=弱类型为true的均转true
                }
                &quot;date&quot;  : 时间类型, argv参数 {
                    &quot;format&quot; : 格式化样式, 默认=&quot;Y-m-d H:i:s&quot;, false=不格式,
                    &quot;min&quot;    : 最小时间,
                    &quot;max&quot;    : 最大时间,
                }
                &quot;mail&quot;   : 验证邮箱, argv无参数
                &quot;call&quot;   : 回调验证, null=验证成功, 其它=提示错误, argv参数符合回调结构, 接收参数 {
                    &quot;check&quot; :&amp;引用的验证数据
                }
        &quot;default&quot; : 默认值, null=必存在, 其它=默认值
        &quot;keys&quot;    : 按顺序验证<font color="red">键名</font>中各&quot;*&quot;的类型 [
            null为不验证, 
            type字符串验证类型(正则或内置), 
            {&quot;type&quot; =&gt; 同&quot;值的类型&quot;, &quot;min&quot; =&gt; 数组最小个数, &quot;max&quot; =&gt; 数组最大个数},
            ...
        ],
        &quot;argv&quot;    : 对应&quot;值的类型&quot;提供的参数 {
            
        }
    }
}</pre>
        </li>
    </ul>
    <div class="block">
        <pre>
&lt;?php
$data = array(
    &#039;user&#039;    =&gt; &#039;userName&#039;,
    &#039;captcha&#039; =&gt; &#039;asdf&#039;,
    &#039;data&#039;    =&gt; array(
        &#039;mail&#039; =&gt; &#039;demo@test.com&#039;,
        &#039;age&#039;  =&gt; &#039;12&#039;
    )
);
$error = of_base_com_data::rule($data, array(
    //文本类型切必须存在
    &#039;user&#039;      =&gt; &#039;text&#039;,
    //文本类型自动填充
    &#039;nike&#039;      =&gt; array(&#039;type&#039; =&gt; &#039;text&#039;, &#039;default&#039; =&gt; &#039;昵称&#039;),
    //文本类型限制长度
    &#039;captcha&#039;   =&gt; array(&#039;type&#039; =&gt; &#039;text&#039;, &#039;argv&#039; =&gt; array(&#039;min&#039; =&gt; 3, &#039;max&#039; =&gt; 3)),
    //验证子类型
    &#039;data.mail&#039; =&gt; &#039;mail&#039;,
    //分组验证子类型
    &#039;data&#039;      =&gt; array(
        &#039;type&#039; =&gt; array(
            //强制验证数据类型
            &#039;age&#039; =&gt; array(&#039;type&#039; =&gt; &#039;int&#039;, &#039;argv&#039; =&gt; array(&#039;idem&#039; =&gt; true)),
            //填充默认数据
            &#039;sex&#039; =&gt; array(&#039;type&#039; =&gt; &#039;text&#039;, &#039;default&#039; =&gt; &#039;男&#039;),
        )
    ),
));

echo &#039;错误: &#039;; print_r($error);
<font color="red">/*
错误: Array
(
    [captcha] =&gt; Val illegal, should be text, length &gt;= 3 and &lt;= 3 : asdf
    [data.age] =&gt; Val illegal, should be int, strict type : 12
)
*/
</font>
echo &#039;结果: &#039;; print_r($data);
<font color="red">/*
结果: Array
(
    [user] =&gt; userName
    [captcha] =&gt; asdf
    [data] =&gt; Array
        (
            [mail] =&gt; demo@test.com
            [age] =&gt; 12
            [sex] =&gt; 男
        )

    [nike] =&gt; 昵称
)
*/
</font>
</pre>
    </div>
</div>