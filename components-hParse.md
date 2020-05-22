<div class="title">
    <h1>hParse的使用</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        hParse的职责
    </h2>
    <ul class="block">
        <li>使php可以用jQuery方式来操作html字符串 <font color="red">特殊说明如下:</font>
            <ol>
                <li>未实现与样式相关的伪类及方法,<font color="red">如:hide和:show的伪类和方法</font></li>
                <li>样式操作时未实现继承关系,<font color="red">如:css(&#039;display&#039;)读取隐藏属性; :contains伪类不判断标签块类型,均按内联类型处理.</font></li>
                <li>jQuery中方法名在php中为关键词的,后面追加&#039;s&#039;,<font color="red">如:clones代替clone; emptys代替empty</font></li>
                <li>未实现jQuery的each等遍历方法,但扩展了一些方法使其返会数组,<font color="red">如:eq(),text()</font></li>
                <li>方法m代替jQuery的方法$</li>
            </ol></li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">创建一个hParse对象,new of_base_com_hParse($arg = &#039;&#039;)</h4>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">$arg<span>传入需要解析的字符串</span></div>
                    返回一个包含解析节点的父节点对象
                </li>
            </ul>
            <pre>
&lt;?php
$hParseObj&nbsp;=&nbsp;new&nbsp;of_base_com_hParse(&#039;&lt;div&nbsp;style=&quot;background-color:blue;&quot;&gt;&lt;/div&gt;&#039;);</pre>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;m($context, $rootObj = null)<span>多功能生成器jQuery的$代替方法</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$context<span>string, object</span></div>
                对象=克隆一个新的对象(使用clone关键词),第一位为&#039;&lt;&#039;的字符串=解析html,其他字符串=选择器
                <div class="arguement bottomBorder">$rootObj<span>string, object, boolean</span></div>
                context为文本时有效,查询的根目录,字符串=与context描述一致,true=强制文本解析,false=强制解析为不编码的文本节点器,null=从当前根本目录开始解析
            </div>
            <pre>
&lt;?php
$hParseObj-&gt;m(&#039;div&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//查询div标签
<font color="red">$hParseObj-&gt;m(&#039;[@^attr=value@i]&#039;);      //可以通过m或find等方法以&quot;@&quot;开通正则匹配&quot;属性名=属性值&quot;</font>
$hParseObj-&gt;m(&#039;&lt;div&gt;&#039;);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//解析一个字符串
<font color="red">$hParseObj-&gt;m(&#039;&lt;/&gt;创建纯文本借点&#039;);     //通过 &#039;&lt;/&gt;&#039;xxx 这种方式可以创建纯文本节点</font></pre>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;attr($attr, $value = null)<span>为指定元素设置一个或多个属性</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$attr<span>string, array</span></div>
                字符串=读取或设置属性名,数组=同时修改多个属性{属性名:属性值}<br>
                <font color="red">实现的特殊属性:<br>
                tagName : 读取标签名(只读)<br>
                outerHTML : 读取或设置自身节点的html内容<br>
                innerHTML : 读取或设置其子节点的html内容(对允许有子节点的标签有效)<br>
                textContent : 读取或设置其子节点text内容(对允许有子节点的标签有效)<br>
                &gt;tagState::end : 是否结束标签正确关闭, 1=正确, 0=缺失<br>
                &gt;tagLine::start : 节点在源文件的行数<br>
                &gt;attrLine::属性名 : 属性在源文件的行数<br>
                &gt;attrQuote::属性名 : 属性在源文件的引号(双引:&#039;&quot;&#039;,单引:&quot;&#039;&quot;,空字符:&quot;&quot;)<br>
                空字符串 : 为了满足php中的某些特殊需求,设置了这个特殊属性,传入这里的值都不会经过编码输出 <b>(文本节点修改文本内容,常规节点添加属性)</b></font>
                <div class="arguement bottomBorder">$value<span>string</span></div>
                attr为字符串时使用,对应属性值
            </div>
        </li>
        <pre>
&lt;?php
$hParseObj-&gt;m(&#039;div&#039;)-&gt;attr(&#039;kk&#039;,&nbsp;&#039;&lt;?php&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//kk的值为&amp;lt;?php
$hParseObj-&gt;m(&#039;div&#039;)-&gt;attr(&#039;&#039;,&nbsp;&#039;kk=&quot;&lt;?php&quot;&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//kk的值为&lt;?php</pre>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;contents($type = true)<span>获得每个匹配元素集合元素的子元素,包括文字和注释节点</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                true(默认)=获取直接子元素,false=获取子孙全部元素,null=获取子孙非文本类元素,字符串=获取子孙为指定标签名的元素
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;doc($type = &#039;obj&#039;, $mode = true)<span>输出文档节点</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$type<span>string</span></div>
                obj(默认)=返回根文档对象,str=返回字符串
                <div class="arguement bottomBorder">$mode<span>bool</span></div>
                type为str时有效, true=补全未闭合标签, false=按原解析方式(包括未匹配的结束标签)
            </div>
            <pre>
&lt;?php
$hParseObj-&gt;m(&#039;div&#039;)-&gt;doc(&#039;obj&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//返回$hParseObj对象
$hParseObj-&gt;m(&#039;div&#039;)-&gt;doc(&#039;str&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//返回$hParseObj转换的html字符</pre>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;eq($index = null)<span>获取匹配集合中指定的元素<font color="red">与jQuery不同,加了一个null参数</font></span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$index<span>int</span></div>
                数字=返回包含指定索引节点的对象,null(默认)=返回包含每个节点对象的数组
            </div>
            <pre>
&lt;?php
$hParseObj-&gt;m(&#039;div&#039;)-&gt;eq();&nbsp;&nbsp;&nbsp;&nbsp;//返回包含每个div对象的数组
$hParseObj-&gt;m(&#039;div&#039;)-&gt;eq(1);&nbsp;&nbsp;&nbsp;&nbsp;//返回第二个元素的对象</pre>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;get($nodeList = true)<span>返回对象内部属性<font color="red">与jQuery不同,这个方法仅为比对两个对象是否相同存在</font></span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$nodeList<span>boolean</span></div>
                true=返回节点列表, false=返回所有属性{&#039;callerObj&#039; : 上一次调用的对象, &#039;docNodeKey&#039; : 文档个根节点, &#039;nodeList&#039; : 包含的节点列表}
            </div>
            <pre>
&lt;?php
$hParseObj-&gt;m(&#039;div&#039;)-&gt;get();&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//返回包含节点的数组[节点键,节点键...]&nbsp;<a href="#nodeKey">配合节点键操作方法提升性能</a>
$hParseObj-&gt;m(&#039;div&#039;)-&gt;get(false);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//返回对象属性</pre>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;html($text = false, $mode = true)<span>读取或设置匹配节点的innerHTML值</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$text</div>
                false(默认)=获取第一个元素中innerHTML内容, true=获取第一个元素中outerHTML内容, 字符串=设置每一个匹配元素的innerHTML内容
                <div class="arguement bottomBorder">$mode</div>
                text为bool时有效, true=补全未闭合标签, false=按原解析方式(包括为匹配的结束标签)
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;text($str = null)<span>得到匹配元素集合中每个元素的文本内容结合,包括他们的后代<font color="red">与jQuery不同,加了一个null参数</font></span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$str<span>boolean</span></div>
                true=返回包含每个字符串节点对象的数组,false=返回包含字符串内容的数组,null(默认)=从匹配的元素中获取文本内容,字符串=设置每一个匹配元素的文本内容
            </div>
        </li>
    </ul>
    <div class="block">
        <h4 class="arguement" style="color:red;">以下详细说明及演示请参看jQuery文档</h4>
    </div>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;add($selector, $context = null)<span>添加元素到匹配的元素集合</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$className, $context</div>
                与m的方法参数相同
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;andSelf()<span>添加先前的堆栈元素集合到当前组合</span></h4>
            <div class="box">无参数
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;filter($selector)<span>筛选出与指定表达式匹配的元素集合</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                选择符,HParse对象
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;slice($start, $end)<span>减少匹配元素集合由索引范围到指定的一个子集</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$start</div>
                一个整数，指示0的位置上的元素开始被选中.如果为负,则表示从集合的末尾的偏移量
                <div class="arguement bottomBorder">$end</div>
                一个整数，指示0的位置上被选中的元素停止.如果为负,则表示从集合的末尾的偏移量.null=持续到集合的末尾
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;addClass($className)<span>为每个匹配的元素添加指定的类名</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$className<span>string</span></div>
                为每个匹配元素所要增加的一个或多个样式名,多个样式用空格分离
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;hasClass($className)<span>检查匹配的元素是否含有某个特定的类</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$className<span>string</span></div>
                检查的样式名,多个样式用空格分割
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;removeClass($className)<span>移除每个匹配元素的一个，多个或全部样式</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$className<span>string</span></div>
                移除的样式名,多个样式用空格分割
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;removeAttr($attr)<span>为匹配的元素集合中的每个元素中移除一个属性</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$attr<span>string</span></div>
                指定一个属性名
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;css($name, $value = null)<span>为匹配的元素集合中获取第一个元素的样式属性值 <font color="red">仅实现解析赋值,没实现继承关系</font></span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$name<span>string, array</span></div>
                字符串=一个css属性名,数组=同时修改多个属性{属性名:属性值}
                <div class="arguement bottomBorder">$value<span>string</span></div>
                一个CSS属性名的值, &quot;&quot;=删除属性
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;val($value = null)<span>读取或设置匹配的节点的值</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$value<span>string</span></div>
                null(默认)=获取匹配的元素集合中第一个元素的当前值,字符串=设置匹配的元素集合中每个元素的值
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;before($content, $rootObj = null)<span>根据参数设定在匹配元素的前面（外面）插入内容</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$content, $rootObj</div>
                与m的方法参数相同 
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;insertBefore($attr)<span>选择符,HTML字符串或者HParse对象</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$content, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;after($name, $value = null)<span>根据参数设定在每一个匹配的元素之后插入内容</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$content, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;insertAfter($value = null)<span>在目标后面插入每个匹配的元素</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$content, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;prepend($name, $value = null)<span>将参数内容插入到每个匹配元素的前面（元素内部）</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$content, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;prependTo($name, $value = null)<span>将所有元素插入到目标前面（元素内）</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$content, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;append($name, $value = null)<span>根据参数设定在每个匹配元素里面的末尾处插入内容</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$content, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;appendTo($name, $value = null)<span>与append方法相反</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$content, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;replaceWith($name, $value = null)<span>用提供的内容替换所有匹配的元素</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$content, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;replaceAll($name, $value = null)<span>用匹配元素替换所有目标元素</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$content, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;children($selector = &#039;&#039;)<span>获得每个匹配元素集合元素的子元素，选择性筛选的选择器</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个用于匹配元素的选择器字符串
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;find($selector, $rootObj = &#039;&#039;)<span>获得当前元素匹配集合中每个元素的后代，选择性筛选的选择器</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;clones()<span>深度复制匹配的元素</span></h4>
            <div class="box">
                无参数
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;emptys()<span>移除所有匹配节点的子节点</span></h4>
            <div class="box">
                无参数
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;end()<span>终止在当前链的最新过滤操作，并返回匹配的元素集合为它以前的状态</span></h4>
            <div class="box">
                无参数
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;remove($selector)<span>移除所有匹配节点</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择表达死用来过滤匹配的将被移除的元素
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;first()<span>获取元素集合中第一个元素</span></h4>
            <div class="box">
                无参数
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;last()<span>获取元素集合中最后一个元素</span></h4>
            <div class="box">
                无参数
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;has($selector)<span>选择含有选择器所匹配的至少一个元素的元素</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                选择符,HParse对象
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;not($selector)<span>删除匹配的元素集合中元素</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                选择符,HParse对象
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;is($selector)<span>检查当前匹配的元素集合是否匹配</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器或者对象
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;index($selector = null)<span>从匹配的元素中搜索给定元素的索引值</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                null(默认)=当前集合第一个节点在它同辈节点的位置<br>
                选择符    =当前集合第一节点在选择器中的位置<br>
                对象      =对象中的第一节点在当前集合中的位置
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;size()<span>返回当期对象匹配包含节点数量</span></h4>
            <div class="box">
                无参数
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;next($selector)<span>取得一个包含匹配的元素集合中每一个元素紧邻的后面同辈元素的元素集合</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;nextAll($selector)<span>取得一个包含匹配的元素集合中每一个元素全部的后面同辈元素的元素集合</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;nextUntil($selector)<span>取得一个包含匹配的元素集合中每一个元素后面直到匹配前的同辈元素的元素集合</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;parent($selector)<span>取得一个包含匹配的元素集合中每一个元素紧邻的父辈元素的元素集合</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;parents($selector)<span>取得一个包含匹配的元素集合中每一个元素全部的父辈元素的元素集合</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;parentsUntil($selector)<span>取得一个包含匹配的元素集合中每一个元素前面直到匹配前的父辈元素的元素集合</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;prev($selector)<span>取得一个包含匹配的元素集合中每一个元素紧邻的前面同辈元素的元素集合</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;prevAll($selector)<span>取得一个包含匹配的元素集合中每一个元素全部的前面同辈元素的元素集合</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;prevUntil($selector)<span>取得一个包含匹配的元素集合中每一个元素前面直到匹配前的同辈元素的元素集合</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;closest($selector)<span>从元素本身开始，逐级向上级元素匹配</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;siblings($selector)<span>获得匹配元素集合中每个元素的兄弟元素</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$selector</div>
                一个选择器
            </div>
        </li>
    </ul>
    <ul class="block">
        <li>
            <h4 class="arguement">$hParseObj-&gt;unwrap()<span>将匹配元素的父级元素删除，保留自身（和兄弟元素，如果存在）在原来的位置</span></h4>
            <div class="box">
                无参数
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;wrap($wrap, $rootObj = null)<span>在每个匹配的元素外层包上一个html元素</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$wrap, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;wrapAll($wrap, $rootObj = null)<span>在所有匹配元素外面包一层HTML结构</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$wrap, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
        <li>
            <h4 class="arguement">$hParseObj-&gt;wrapInner($wrap, $rootObj = null)<span>在匹配元素里的内容外包一层结构</span></h4>
            <div class="box">
                <div class="arguement bottomBorder">$wrap, $rootObj</div>
                与m的方法参数相同
            </div>
        </li>
    </ul>
    <div id="nodeKey" class="block">
        <h4 class="arguement" style="color:red;">面向节点键操作速度更快</h4>
    </div>
    <div class="block">
        <h4 class="arguement">hParse::selectors($nodeKeys, $selector, $isChild = true)<span>选择器</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">nodeKeys</div>
            指的选择器的根节点键,数组
            <div class="arguement bottomBorder">selector</div>
            筛选字符串,以jQuery为参照
            <div class="arguement bottomBorder">isChild</div>
            true(默认)=从子节点开始,false=从自身节点开始
        </div>
        <h4 class="arguement">hParse::nodeAttr($nodeKey, $attr = null, $value = null)<span>读取指定节点键属性</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">nodeKeys</div>
            指定遍历的节点键
            <div class="arguement bottomBorder">attr</div>
            属性名称,null=读取所有真实属性
            <div class="arguement bottomBorder">value</div>
            字符串=设置属性,null(默认)=读取属性,false=删除属性
        </div>
        <h4 class="arguement">hParse::nodeConn($nodeKey, $type, $needle = false, $textNode = false, $autoKey = true)<span>读取与指定节点相关系的节点</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">nodeKey</div>
            指定查询的节点键,数字
            <div class="arguement bottomBorder">type</div>
            查询类型,sibling=不包含自己全部兄弟节点,next=之后的兄弟节点,prev=之前的兄弟节点,parent=父节点,child=子节点
            <div class="arguement bottomBorder">needle</div>
            对结果集进行筛选,false(默认)=不筛选返回数组,数字=取出指定位置的节点键(支持负数)
            <div class="arguement bottomBorder">textNode</div>
            是否包含文本或碎片节点,false(默认)=不包含,true=包含
            <div class="arguement bottomBorder">autoKey</div>
            自增键,needle为false时有效,true(默认)=连续的键值,false=以节点键为键
        </div>
        <h4 class="arguement">hParse::nodeSplice($nNodeKey, $pNodeKey = null, $insType = false)<span>移除或插入指定节点</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">nodeKeys</div>
            指定移除或插入的节点键,数字
            <div class="arguement bottomBorder">pNodeKey</div>
            null=移除节点,数字=插入到的目标节点键(碎片插入仅文本子节点时,除碎片子节点后挑一级文本节点插入)
            <div class="arguement bottomBorder">insType</div>
            插入时有效,true=插入头部,false(默认)=插入尾部,数字=插入指定节点键前,null=替换插入(移除目标子节点后插入)
        </div>
        <pre>
//创建测试节点:&nbsp;&lt;div&gt;&lt;span&gt;&lt;/span&gt;&lt;/div&gt;
$hParseObj&nbsp;=&nbsp;new&nbsp;of_base_com_hParse(&#039;&lt;div&gt;&lt;span&gt;&lt;/span&gt;&lt;/div&gt;&#039;);
//获取节点键(节点数组)
$nodeKeys&nbsp;=&nbsp;$hParseObj-&gt;get();
//搜索span节点
$nodeKeys&nbsp;=&nbsp;of_base_com_hParse::selectors($nodeKeys,&nbsp;&#039;span&#039;);
//修改节点属性(单节点操作)
of_base_com_hParse::nodeAttr($nodeKeys[0],&nbsp;&#039;innerHTML&#039;,&nbsp;&#039;test&#039;);
//输出整个文档:&nbsp;&lt;div&gt;&lt;span&gt;test&lt;/span&gt;&lt;/div&gt;
echo&nbsp;$hParseObj-&gt;doc(&#039;str&#039;);</pre>
    </div>
</div>