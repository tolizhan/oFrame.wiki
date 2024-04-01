<div class="title">
    <h1>多语言包</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        什么是多语言
    </h2>
    <div class="block">
        作为嵌入式形态存在的多语言包分为前端及服务端两种模式,前端使用L.getText,服务端要使用L::getText <font color="red">框架配置preloaded加入&quot;of_base_language_packs&quot;启动</font>
    </div>
    <h2 class="bottomBorder">
        语言包的配置
    </h2>
    <div class="block">
        框架配置_of.language为本站的语言包选项
        <ol>
            <li>path : 语言包所在路径</li>
            <li>match : 局部翻译匹配规则, 注意需兼容js, 第一个不为空的子组作为翻译文本, <font color="red">匹配失败时, 开发模式报错, 其它模式备忘</font></li>
            <li>default : 默认加载的语言,base=基础包</li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        多语言实现流程
    </h2>
    <div class="block">
        <ol>
            <li>在debug模式或默认语言为base时, 使用L::getText或L.getText生成默认语言包到base文件夹</li>
            <li>将default设置成语言包文件夹名,或改变COOKIE[of_base_language][name]值来<font color="red">切换不同语言</font></li>
            <li>
                局部翻译默认规则是
                <font color="red">没有特殊字符的英文数字 | 没有英文数字 | 以半角&quot;: &quot;分隔之前 | 以半角&quot;.!?&quot;结尾的句子</font>,
                参数mode控制此特性,
                <font color="red">of::work(int, str)的str尤其注意</font></li>
            <li>
                访问 <font color="red">框架目录/index.php?c=of_base_language_tool</font> 制作不同语言包
                <br>
                <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/language_trans.gif">
            </li>
        </ol>
    </div>
    <h2 id="phpGetText" class="arguement bottomBorder">
        php多语言的使用
    </h2>
    <div class="block">
        <span class="arguement">L::getText(string $str[, array $params])</span>
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">$str<span>string</span></div>
                指定需要翻译的文本
            </li>
            <li>
                <div class="arguement bottomBorder">$params<span>array</span></div>
                相关复选参数,该项都是选加
                <ul class="block">
                    <li>
                        <div class="arguement bottomBorder">key<span>string</span></div>
                        <div class="block">翻译区分标识符, 默认=&quot;&quot;[因情况而定,如果可显示区的长度一样,便可以不加]</div>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">file<span>string</span></div>
                        <div class="block">指定调用磁盘路径, 绝对路径</div>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">trace<span>int</span></div>
                        <div class="block">调用跟踪文件定位(默认0=调用此方法文件, 1=0的父方法, ...)</div>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">mode<span>int</span></div>
                        <div class="block">翻译模式, 0=全部翻译, 1=按_of.language.match规则局部翻译</div>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">type<span>string</span></div>
                        <div class="block">读取页面的类型,php=js读取,js=js读取<font color="red">不推荐</font></div>
                    </li>
                </ul>
            </li>
        </ul>
        <pre>&lt;?php&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//下面两种方法都可以调用语言包
echo&nbsp;L::getText(&#039;加载默认语言中的该字符串&#039;);&nbsp;&nbsp;&nbsp;&nbsp;//<font color="red">推荐</font>
echo&nbsp;L::getText(&#039;加载默认语言中的该字符串&#039;,&nbsp;array(&#039;key&#039;&nbsp;=&gt;&nbsp;&#039;这一个关键字&#039;));
echo&nbsp;L::getText(&#039;被翻译的部分:&nbsp;不翻译部分&#039;,&nbsp;array(&#039;mode&#039;&nbsp;=&gt;&nbsp;1));&nbsp;&nbsp;&nbsp;&nbsp;//默认第一个&quot;:&nbsp;&quot;后的内容不被翻译</pre>
    </div>
    <h2 id="jsGetText" class="arguement bottomBorder">
        Javascript多语言的使用
    </h2>
    <div class="block">
        <span class="arguement">window.L.getText(string str[,object params])</span>
        <ul class="box">
            <li>
                <div class="arguement bottomBorder">str<span>string</span></div>
                指定需要翻译的文本
            </li>
            <li>
                <div class="arguement bottomBorder">params<span>object</span></div>
                相关复选参数,该项都是选加,但推荐都加上
                <ul class="block">
                    <li>
                        <div class="arguement bottomBorder">key<span>string</span></div>
                        <div class="block">
                            一个文件中出现一次以上该文本时应传入此参数[因情况而定,如果可显示区的长度一样,便可以不加]
                        </div>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">mode<span>int</span></div>
                        <div class="block">翻译模式, 0=全部翻译, 1=按_of.language.match规则局部翻译</div>
                    </li>
                </ul>
            </li>
        </ul>
        <pre>&lt;script&gt;
document.write(L.getText(&#039;加载JS端语言包翻译&#039;)+&#039;&lt;br/&gt;&#039;);
document.write(L.getText(&#039;加载JS端语言包翻译:&nbsp;const&#039;,&nbsp;{&#039;mode&#039;&nbsp;:&nbsp;1});
document.write(L.getText(&#039;IE下开发加载JS端语言包翻译&#039;,&nbsp;{&#039;key&#039;&nbsp;:&nbsp;&#039;关键字&#039;}));
&lt;/script&gt;</pre>
    </div>
</div>