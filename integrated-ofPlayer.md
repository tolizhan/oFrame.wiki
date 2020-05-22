<div class="title">
    <h1>ofPlayer 播放器</h1>
</div>
<div class="content">
    <div class="block">
        ofPlayer的核心操作都在一个名为ofPlayerClass的js类中,该文件路径为&#039;/oFileManager/include/player/ofPlayerClass.js&#039;,引用如下:<br>
        &lt;script src=&#039;<font color="red">ROOT_URL</font>/include/oFileManager/include/player/ofPlayerClass.js&#039;&gt;&lt;/script&gt;<br>
        之后便可以正常使用所有功能了
    </div>
    <h2 class="bottomBorder arguement">
        new ofPlayerClass({})
        <span class="fontSize">
            创建一个播放器器,参数的结构如下:
        </span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">id<span>string</span></div>
            <b>默认 : </b>时间戳<br>
            指定创建的播放器ID
        </li>
        <li>
            <div class="arguement bottomBorder">width<span>int, string</span></div>
            <b>默认 : </b>100%<br><br>
            遵循css规则的宽
        </li>
        <li>
            <div class="arguement bottomBorder">height<span>int, string</span></div>
            <b>默认 : </b>100%<br><br>
            遵循css规则的高
        </li>
        <li>
            <div class="arguement bottomBorder">wmode<span>string</span></div>
            <b>默认 : </b>opaque<br><br>
            播放器窗口模式
        </li>
        <li>
            <div class="arguement bottomBorder">url<span>string</span></div>
            播放器实体swf的网络位置,与ofPlayerClass.js文件同级
        </li>
        <li>
            <div class="arguement bottomBorder">vars<span>string</span></div>
            播放器相关参数,不同参数用&amp;字符分割,所有参数均用字符串表示
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">AutoPlay<span>string</span></div>
                    <b>默认 : </b>&#039;false&#039;
                    是否自动播放,&#039;true&#039;=自动播放
                </li>
                <li>
                    <div class="arguement bottomBorder">Rand<span>string</span></div>
                    <b>默认 : </b>&#039;false&#039;
                    是否随机播放,&#039;true&#039;=随机播放
                </li>
                <li>
                    <div class="arguement bottomBorder">Ctn<span>string</span></div>
                    <b>默认 : </b>&#039;true&#039;
                    是否连续播放,&#039;true&#039;=连续播放
                </li>
                <li>
                    <div class="arguement bottomBorder">cycle<span>string</span></div>
                    <b>默认 : </b>&#039;false&#039;
                    是否单曲循环(这种方式不会二次请求媒体路径,节省流量),&#039;true&#039;=不断循环播放同一媒体
                </li>
                <li>
                    <div class="arguement bottomBorder">file<span>string</span></div>
                    列表或媒体地址
                </li>
                <li>
                    <div class="arguement bottomBorder">DefaultVol<span>string</span></div>
                    <b>默认 : </b>&#039;50%&#039;
                    默认音量
                </li>
                <li>
                    <div class="arguement bottomBorder">SkinURL<span>string</span></div>
                    <b>默认 : </b>&#039;skin/default.zip&#039;
                    皮肤包路径
                </li>
                <li>
                    <div class="arguement bottomBorder">JSenable<span>string</span></div>
                    <b>默认 : </b>&#039;false&#039;
                    是否允许JavaScript控制
                </li>
            </ul>
        </li>
        <li>
            <div class="arguement bottomBorder">obj<span>string, object</span></div>
            将生产的播放器appendChild方式追加到指定元素中,可以是ID,也可以是对象
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        创建一个播放器
    </h2>
    <div class="block">
        <pre>&lt;div&nbsp;id=&quot;ofPlayerDiv&quot;&nbsp;style=&quot;width:300px;&nbsp;height:200px;&quot;&gt;&lt;/div&gt;
&lt;script&gt;
var&nbsp;ofPlayerObj=new&nbsp;ofPlayerClass({
&nbsp;&nbsp;&nbsp;&nbsp;url&nbsp;&nbsp;:&nbsp;&#039;player/ofplayer.swf&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;vars&nbsp;:&nbsp;&#039;Ctn=false&amp;SkinURL=skin/defaultSE.zip&amp;JSenable=true&amp;file=http://www.hot.ee/whmusic5/raw.mp3&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;obj&nbsp;&nbsp;:&nbsp;document.getElementById(&#039;ofPlayerDiv&#039;)
});
&lt;/script&gt;
<img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/ofPlayer_demoCreate.jpg"></pre>
    </div>
    <h2 class="bottomBorder arguement">
        常用方法
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">$(function fun)</div>
            <div class="block">
                注册一个ready函数,当播放器初始化话完成将会顺序执行这些函数,如果注册时播放器已经初始化话完成,则立刻执行,注册的函数不接受任何参数
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">insterIntervalFn(function fn[, array vars[, int count]])</div>
            <div class="block">
                插入循环函数,相当于圆环,每隔300毫秒循环调用插入的函数
                <ul class="box">
                    <li>
                        <div class="arguement bottomBorder">fn<span>function</span></div>
                        指定插入的函数
                    </li>
                    <li>
                        <div class="arguement bottomBorder">vars<span>array</span></div>
                        一个数组形式的回调参数,默认[],这些参数会被fn函数顺序接收,如:<br>
                        insterIntervalFn(function(a, b, c){}, [&#039;a接收的参数&#039;, &#039;b接收的参数&#039;, &#039;c接收的参数&#039;])
                    </li>
                    <li>
                        <div class="arguement bottomBorder">count<span>int</span></div>
                        需要执行的次数,-1为无限循环,默认1次
                    </li>
                </ul>
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">removeIntervalFn(function|int fn)</div>
            <div class="block">
                移除监听的指定函数或索引,如果是int型,则移除监听列表指定位置的函数
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">getIntervalFn(function|int fn)</div>
            <div class="block">
                返回一个数组,即查找到的全部监听函数对象,如果是int型,则返回, 监听列表指定位置的函数对象,每个对象的参数如下:
                <ul class="box">
                    <li>
                        <div class="arguement bottomBorder">fn<span>function</span></div>
                        执行方法
                    </li>
                    <li>
                        <div class="arguement bottomBorder">vars<span>array</span></div>
                        传递参数数组
                    </li>
                    <li>
                        <div class="arguement bottomBorder">count<span>int</span></div>
                        剩余执行次数
                    </li>
                    <li>
                        <div class="arguement bottomBorder">customize<span>object</span></div>
                        自定义变量一个空对象,可以通过此来存储些单独数据
                    </li>
                </ul>
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">setWidth(w, h)</div>
            <div class="block">
                设置播放器的宽和高,遵循css规则
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">removeOfPlayer()</div>
            <div class="block">
                移除播放器
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">jsOfPlayerFn(a,b,c,d)</div>
            <div class="block">
                与播放器交互,常用参数如下:
                <ul class="box">
                    <li>
                        <div class="arguement bottomBorder">jsOfPlayerFn(a, b, c, d)<span>修改播放器内部元素的大小</span></div>
                        <pre>(&#039;play&#039;)&nbsp;:&nbsp;播放
(&#039;pause&#039;)&nbsp;:&nbsp;暂停
(&#039;playpause&#039;)&nbsp;:&nbsp;播放/暂停
(&#039;stop&#039;)&nbsp;:&nbsp;停止
(&#039;prev&#039;)&nbsp;:&nbsp;上一曲
(&#039;next&#039;)&nbsp;:&nbsp;下一曲
(&#039;mute&#039;)&nbsp;:&nbsp;静音
(&#039;unmute&#039;)&nbsp;:&nbsp;取消静音
(&#039;onoffmute&#039;)&nbsp;:&nbsp;静音(开/关)
(&#039;random&#039;)&nbsp;:&nbsp;随机播放
(&#039;unrandom&#039;)&nbsp;:&nbsp;顺序播放
(&#039;onoffrandom&#039;)&nbsp;:&nbsp;随机&amp;顺序播放(开/关)
(&#039;reload&#039;,&#039;lists.php&#039;)&nbsp;:&nbsp;更换播放列表
(&#039;reload&#039;,&#039;http://www.hot.ee/whmusic5/raw.mp3&#039;)&nbsp;:&nbsp;播放单首地址
(&#039;adjust&#039;,&nbsp;&#039;progress&#039;,&#039;prop&#039;,&#039;&#039;)&nbsp;:&nbsp;禁用进度条
(&#039;adjust&#039;,&nbsp;&#039;progress&#039;,&#039;prop&#039;,&#039;seek&#039;)&nbsp;:&nbsp;启用进度条
</pre>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">jsOfPlayerFn(&#039;setsize&#039;, b, c, d)<span>修改播放器内部元素的大小</span></div>
                        b : 元素ID<br>
                        c : 指定元素宽<br>
                        d : 指定元素高<br>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">jsOfPlayerFn(&#039;swap&#039;, b, c, d)<span>交换皮肤一个元件中的两个子元件的Z轴关系</span></div>
                        b : 元素ID<br>
                        c : b的子ID<br>
                        d : b的子ID<br>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">jsOfPlayerFn(&#039;totop&#039;, b, c)<span>将子ID移动到ID的子元件的最上层</span></div>
                        b : 元素ID<br>
                        c : b的子ID<br>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">jsOfPlayerFn(&#039;tobottom&#039;, b, c)<span>将子ID移动到ID的子元件的最下层</span></div>
                        b : 元素ID<br>
                        c : b的子ID<br>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">jsOfPlayerFn(&#039;move&#039;, b, c, d)<span>将原ID下的ID移入到新ID的节点下</span></div>
                        b : 元素ID<br>
                        c : 原ID<br>
                        d : 新ID<br>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">jsOfPlayerFn(&#039;adjust&#039;, b, c, d)<span>改变ID的属性(具体属性参照AS3语法);如:x-&gt;左边距,y-&gt;上边距,w-&gt;宽,h-&gt;高,visible-&gt;显示等等</span></div>
                        b : 元素ID<br>
                        c : 属性<br>
                        d : 值<br>
                    </li>
                    <li>
                        <div class="arguement bottomBorder">jsOfPlayerFn(&#039;getatt&#039;, b, c)<span>获取ID的属性(具体属性参照AS3语法)</span></div>
                        b : 元素ID<br>
                        c : 属性<br>
                    </li>
                </ul>
            </div>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        综合示例
    </h2>
    <div class="block">
        <pre><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/ofPlayer_demoInterval.jpg" class="right">
&lt;input&nbsp;id=&quot;timeStr&quot;&nbsp;style=&quot;width:200px;&quot;&nbsp;/&gt;
//基于上个例子,实时读取播放进度
ofPlayerObj.insterIntervalFn(
&nbsp;&nbsp;&nbsp;&nbsp;function(a,&nbsp;index)//index为该方法索引
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;var&nbsp;fn=this.getIntervalFn(index);&nbsp;&nbsp;&nbsp;&nbsp;//该监听的索引信息
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fn.count;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//还剩下的执行次数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a;&nbsp;&nbsp;&nbsp;&nbsp;//一个参数
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this.$(&#039;timeStr&#039;).value&nbsp;=&nbsp;this.jsOfPlayerFn(&#039;getinfo&#039;,&#039;playback&#039;,&#039;TimeStr&#039;);
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;&#039;一个参数&#039;,
&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;&nbsp;&nbsp;&nbsp;//永久循环
)</pre>
    </div>
</div>