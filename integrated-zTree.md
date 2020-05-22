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
var setting = {
    data: {
        simpleData: {
            enable: true
        }
    }
};
var zNodes =[
    { id:1, pId:0, name:&quot;父节点1 - 展开&quot;, open:true},
    { id:11, pId:1, name:&quot;父节点11 - 折叠&quot;},
    { id:111, pId:11, name:&quot;叶子节点111&quot;},
    { id:112, pId:11, name:&quot;叶子节点112&quot;},
    { id:113, pId:11, name:&quot;叶子节点113&quot;},
    { id:114, pId:11, name:&quot;叶子节点114&quot;},
    { id:12, pId:1, name:&quot;父节点12 - 折叠&quot;},
    { id:121, pId:12, name:&quot;叶子节点121&quot;},
    { id:122, pId:12, name:&quot;叶子节点122&quot;},
    { id:123, pId:12, name:&quot;叶子节点123&quot;},
    { id:124, pId:12, name:&quot;叶子节点124&quot;},
    { id:13, pId:1, name:&quot;父节点13 - 没有子节点&quot;, isParent:true},
    { id:2, pId:0, name:&quot;父节点2 - 折叠&quot;},
    { id:21, pId:2, name:&quot;父节点21 - 展开&quot;, open:true},
    { id:3, pId:0, name:&quot;父节点3 - 没有子节点&quot;, isParent:true}
];
window.L.open(&#039;zTree&#039;).init($(&quot;#treeDemo&quot;), setting, zNodes);
&lt;/script&gt;</pre>
    </div>
</div>