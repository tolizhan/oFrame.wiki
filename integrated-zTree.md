<div class="title">
    <h1>zTree 树</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        帮助手册
    </h2>
    <div class="block">
        zTree 是一个依靠 jQuery 实现的多功能 &quot;树插件&quot;,
        手册 <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/integrated/http:/www.treejs.cn/v3/main.php" target="_blank">在线版</a> <a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/zTree.zip">离线版</a>
    </div>
    <h2 class="bottomBorder">
        集成演示
    </h2>
    <div class="block">
        <pre><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/zTree.jpg" class="right">&lt;script&gt;
var&nbsp;setting&nbsp;=&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;data:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;simpleData:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;enable:&nbsp;true
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
};
var&nbsp;zNodes&nbsp;=[
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:1,&nbsp;pId:0,&nbsp;name:&quot;父节点1&nbsp;-&nbsp;展开&quot;,&nbsp;open:true},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:11,&nbsp;pId:1,&nbsp;name:&quot;父节点11&nbsp;-&nbsp;折叠&quot;},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:111,&nbsp;pId:11,&nbsp;name:&quot;叶子节点111&quot;},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:112,&nbsp;pId:11,&nbsp;name:&quot;叶子节点112&quot;},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:113,&nbsp;pId:11,&nbsp;name:&quot;叶子节点113&quot;},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:114,&nbsp;pId:11,&nbsp;name:&quot;叶子节点114&quot;},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:12,&nbsp;pId:1,&nbsp;name:&quot;父节点12&nbsp;-&nbsp;折叠&quot;},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:121,&nbsp;pId:12,&nbsp;name:&quot;叶子节点121&quot;},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:122,&nbsp;pId:12,&nbsp;name:&quot;叶子节点122&quot;},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:123,&nbsp;pId:12,&nbsp;name:&quot;叶子节点123&quot;},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:124,&nbsp;pId:12,&nbsp;name:&quot;叶子节点124&quot;},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:13,&nbsp;pId:1,&nbsp;name:&quot;父节点13&nbsp;-&nbsp;没有子节点&quot;,&nbsp;isParent:true},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:2,&nbsp;pId:0,&nbsp;name:&quot;父节点2&nbsp;-&nbsp;折叠&quot;},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:21,&nbsp;pId:2,&nbsp;name:&quot;父节点21&nbsp;-&nbsp;展开&quot;,&nbsp;open:true},
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;id:3,&nbsp;pId:0,&nbsp;name:&quot;父节点3&nbsp;-&nbsp;没有子节点&quot;,&nbsp;isParent:true}
];
window.L.open(&#039;zTree&#039;).init($(&quot;#treeDemo&quot;),&nbsp;setting,&nbsp;zNodes);
&lt;/script&gt;</pre>
    </div>
</div>