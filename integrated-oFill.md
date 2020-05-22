<div class="title">
    <h1>数据填充工具</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        参数说明
    </h2>
    <div class="block">
        <span class="arguement">
            L.open(&#039;oFill&#039;)(node, data, argv)
            <span>将 data 按规则填充到 node 子节点中</span>
        </span>
        <div class="box">
            <div class="arguement bottomBorder">node<span>element, array</span></div>
            填充的节点, 可以是数组节点
            <div class="arguement bottomBorder">data<span>object</span></div>
            匹配数据
            <div class="arguement bottomBorder">argv<span>element, array</span></div>
            配置参数 <pre class="block">{
    &quot;bind&quot; : 指定依照的属性值, 数组, 默认=[&quot;-data&quot;, &quot;name&quot;]
    &quot;mark&quot; : 锚点注释, 字符串, 默认=&quot;-data&quot;, 如: &lt;!---data=bind--&gt;
    &quot;call&quot; : 绑定回调, 默认无 {
        &quot;fill&quot; : 填充数据时回调 {
            绑定值 : 回调函数, 返回false停止默认匹配, this=结构 {
                &quot;type&quot;  : 触发类型
                &quot;bind&quot;  : 当前匹配键
                &quot;data&quot;  : 传入的匹配数据
                &quot;argv&quot;  : 匹配参数
                &quot;value&quot; : 当前匹配值(回调中可修改)
                &quot;node&quot;  : 匹配的节点
            }
        },
        &quot;each&quot; : 遍历数据时回调 {
            绑定值 : 回调函数, 返回false停止默认匹配, this=结构 {
                &quot;type&quot;  : 触发类型
                &quot;bind&quot;  : 当前匹配键
                &quot;data&quot;  : 传入的匹配数据
                &quot;argv&quot;  : 匹配参数
                &quot;value&quot; : 当前匹配值(回调中可修改)
                &quot;node&quot;  : 匹配的节点, 可修改(单标签或注释时将依次将模版加入上方)
                &quot;tmpl&quot;  : 遍历模版, 可修改(模版包在一个标签中)
            }
        }
    }
}</pre>
    </div>
    <h2 class="bottomBorder">
        集成演示
    </h2>
    <div class="block">
        <pre>
<font color="red">&lt;!-- <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/oFill.jpg" class="right">
 - 默认匹配规则 : 
 -     选框 : 相同值设置选中状态
 -     图片 : 设置src
 -     表单 : 设置value值
 -     其它 : 设置text值
 - 自动循环 : 当绑定值为数组, 0元素为对象时, 遍历数据并克隆子元素, 如: {
 -     绑定 : [
 -         {xxx: yyy, ...},
 -         ...
 -     ]
 - }
--&gt;</font>
&lt;div id=&quot;li&quot;&gt;
    &lt;span -data=&quot;aa&quot;&gt;&lt;/span&gt;
    &lt;div name=&quot;bb&quot;&gt;&lt;/div&gt;
    &lt;div name=&quot;cc&quot;&gt;
        &lt;span name=&quot;dd&quot;&gt;&lt;/span&gt;
    &lt;/div&gt;
    &lt;input type=&quot;radio&quot; name=&quot;ee&quot; value=&quot;1&quot;&gt;
    &lt;input type=&quot;radio&quot; name=&quot;ee&quot; value=&quot;2&quot;&gt;
    &lt;select multiple=&quot;multiple&quot; name=&quot;ff&quot;&gt;
        &lt;option&gt;Multiple&lt;/option&gt;
        &lt;option value=&quot;aa&quot;&gt;Multiple2&lt;/option&gt;
        &lt;option selected=&quot;selected&quot;&gt;Multiple3&lt;/option&gt;
    &lt;/select&gt;
    &lt;ul name=&quot;ul&quot;&gt;
        &lt;li name=&quot;li&quot;&gt;
            &lt;ul -data=&quot;each&quot;&gt;
                &lt;li name=&quot;item&quot;&gt;
                    &lt;img name=&quot;img&quot; width=&quot;50px&quot;&gt;
                &lt;/li&gt;
            &lt;/ul&gt;
        &lt;/li&gt;
    &lt;/ul&gt;
    &lt;select name=&quot;zz&quot;&gt;
        &lt;option&gt;默认&lt;/option&gt;
        &lt;option name=&quot;aazz&quot;&gt;aa&lt;/option&gt;
    &lt;/select&gt;
    &lt;textarea name=&quot;gg&quot; id=&quot;&quot; cols=&quot;30&quot; rows=&quot;2&quot;&gt;&lt;/textarea&gt;
    &lt;br&gt;
    &lt;!---data=hh --&gt;
&lt;/div&gt;
&lt;script&gt;
var activities = {
    &quot;aa&quot; : &quot;-data填充aa&quot;,                   //&quot;-data&quot; 绑定 &quot;aa&quot;
    &quot;bb&quot; : &quot;name填充bb&quot;,                    //&quot;name&quot; 绑定 &quot;bb&quot;
    &quot;cc&quot; : {                                //&lt;font color=&quot;red&quot;&gt;&quot;cc&quot; 中的 &quot;bb&quot; 也会被父同名 填充, 但优先级低&lt;/font&gt;
        &quot;dd&quot; : &quot;深度填充dd&quot;                 //深度绑定 dd
    },
    &quot;ee&quot; : 2,                               //选择单选框或复选框, 不判断类型
    &quot;ff&quot; : [&quot;Multiple&quot;, &quot;aa&quot;],              //选择多选列表
    &quot;gg&quot; : &quot;文本域填充&quot;,                    //文本域填充
    &quot;hh&quot; : &quot;锚点注释填充&quot;,
    &quot;ul&quot; : [                                //遍历绑定, 会触发 each 事件
        {
            &quot;li&quot;  : &quot;覆盖填充&quot;              //克隆ul子节点, 向[name=li]的text赋值
        },
        {
            &quot;img&quot; : &quot;a.jpg&quot;                 //克隆ul子节点, 向[name=img]的src赋值
        },
        {
            &quot;each&quot; : [                      //克隆ul子节点后, 继续克隆[-data=&quot;each&quot;]的子节点
                {&quot;item&quot; : 1},               //克隆 each 子节点, 向[name=&quot;item&quot;]的text赋值
                {&quot;item&quot; : 2},               //克隆 each 子节点, 向[name=&quot;item&quot;]的text赋值
            ]
        }
    ],
    &#039;yy&#039; : [                                //不存在数据处理
        {&quot;aazz&quot; : &#039;创建div1&#039;},
        {&quot;aazz&quot; : &#039;创建div2&#039;}
    ],
    &#039;zz&#039; : [                                //保留默认值回调
        {&quot;aazz&quot; : 1},
        {&quot;aazz&quot; : 2}
    ]
};

L.open(&#039;oFill&#039;)(document.getElementById(&quot;li&quot;), activities, {
    &quot;call&quot; : {
        &quot;fill&quot; : {
            &quot;item&quot; : function () {          //[name=&quot;item&quot;]填充时触发回调
                this.value += 1;            //修改填充值
            }
        },
        &quot;each&quot; : {
            &quot;ul&quot; : function () {            //[name=ul]遍历开始时触发, 添加&quot;默认&quot;标签
                $(this.node).append(&#039;&lt;li&gt;添加默认值&lt;/li&gt;&#039;);
            },
            &quot;yy&quot; : function () {            //创建模板
                this.node = $(&#039;&lt;!-- test --&gt;&#039;).appendTo(document.body).get(0);
                this.tmpl = $(&#039;&lt;div&gt;&lt;div name=&quot;aazz&quot;&gt;&lt;/div&gt;&lt;/div&gt;&#039;).get(0);
            },
            &quot;zz&quot; : function () {            //修改模板
                $(&#039;:eq(0)&#039;, this.tmpl).appendTo(this.node);
            }
        }
    }
});
&lt;/script&gt;</pre>
    </div>
</div>
</div>