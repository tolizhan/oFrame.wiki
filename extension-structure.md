<div class="title">
    <h1>了解扩展</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        什么是扩展
    </h2>
    <ul class="block">
        <li>
            这里的扩展也是OF的模块之一,在匹配的调度类上执行指定代码的功能,力求做到<font color="red">不改变原始数据,而改变原始逻辑</font>
            <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/extension/structure_flow.png">
        </li>
    </ul>
    <h2 class="bottomBorder">
        名词解释
    </h2>
    <ul class="block">
        <li>扩展键 : 即扩展在当前系统的文件夹名,识别扩展及数据库归属均需要使用 <font color="red">扩展键仅能由字母与数字组合</font></li>
        <li>类文件 : 符合php类语法规则,但<font color="red">不包含类头(class xxx {)和类尾(} ?&gt;)</font>的代码,所存储的文件叫类文件 <font color="red">仅有类文件可以被扩展解析器调用执行</font></li>
        <li>扩展类 : 由类文件生成的对象叫扩展类</li>
        <li>完整类名 : 类文件会被解析成一个完整的类,其类名以<font color="red">程序</font>根目录开始,&#039;_&#039;为分隔符所组成的字符串,如 : data_extensions_main_demo</li>
        <li>相对类名 : 类文件会被解析成一个完整的类,其类名以<font color="red">扩展</font>根目录开始,&#039;_&#039;为分隔符所组成的字符串,如 : main_demo</li>
        <li>钩子 : 类似于js的事件功能,在固定位置动态运行指定代码的功能,分为公有,私有及内部<a href="extension-function#hook">钩子</a></li>
    </ul>
    <h2 class="bottomBorder">
        扩展目录结构
    </h2>
    <div class="block"> 每个扩展主要分三部分
        <ol>
            <li><font color="red">_info 数据文件夹</font> 由系统生成,里面包含安装数据,语言包及备份信息</li>
            <li><font color="red">config.php 配置文件</font> 包含脚本与路径映射数据和一些扩展信息</li>
            <li><font color="red">其它</font> 扩展的主体程序及资源</li>
        </ol>
    </div>
    <h2 id="simpleCode" class="bottomBorder">
        注意事项
    </h2>
    <div class="block">
        开发扩展时,几处特例要注意
        <ol>
            <li><font color="red">下划线&#039;_&#039;为关键词</font> 带有_的文件夹为系统文件夹,_为类所在文件夹的分隔符,_开头的方法为扩展内置方法</li>
            <li><font color="red">扩展的数据库表名都要使用前缀</font> 前缀结构为 &#039;e_扩展键_&#039; 加上 定义的表名 <font color="red">$this-&gt;_getConst(&#039;eDbPre&#039;); 获取扩展前缀</font></li>
        </ol>
        为了保证扩展的独立性,灵活性及有效性,开发时请遵循以下规则
        <ol>
            <li><font color="red">禁止修改主体数据库</font> 凡是需要修改的数据,都要以关联的方式添加到扩展数据库中,防止卸载扩展原程序无法正确运行</li>
            <li><font color="red">避免修改过程数据</font> 尽力寻求只读的方式对待请求,响应及过程中的数据,最大限度的防止扩展间冲突发生</li>
            <li><font color="red">合理的资源位置</font> 应将扩展上传的资源及相关数据存储在扩展文件夹内,以提高扩展的可移植性</li>
        </ol>
    </div>
</div>