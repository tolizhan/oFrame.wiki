<div class="title">
    <h1>oFileManager 文件管理器</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">
        安全配置
        <span class="fontSize">在/oFileManager/include.php是所有配置存储的位置</span>
    </h2>
    <ul class="block">
        <li>
            <span class="arguement">ROOT_DIR<span>oFileManager的磁盘路径,如:&#039;E:/oFileManager&#039;</span></span>
        </li>
        <li>
            <span class="arguement">ROOT_URL<span>oFileManager的网址路径,如:&#039;/oFileManager&#039;</span></span>
        </li>
        <li>
            <span class="arguement">$browseDir<span>最大浏览根目录,此变量规定用户操作文件的范围,如:&#039;/img&#039;</span></span>
        </li>
        <li>
            <span class="arguement">$fileExtArr<span>允许操作的全部格式(小写),如:array(&#039;rtf&#039;,&#039;txt&#039;,&#039;csv&#039;)</span></span>
        </li>
        <li>
            <span class="arguement">$safeBrowse<span>安全浏览(true=不允许域名外地址访问,不允许URL直接访问,不允许访问$browseDir目录)</span></span>
        </li>
        <li>
            <span class="arguement">$rowseFailureHandling<span>当请求oFileManager浏览不存在,或非安全线内的文件夹时的处理,0=终止操作,1=重定向到根文件夹($browseDir文件夹)</span></span>
        </li>
        <li>
            <span class="arguement">$filterPathArr<span>路径过滤规则</span></span>
            <ul class="box">
                <li>
                    <div class="arguement bottomBorder">include<span>array</span></div>
                    指定$browseDir下可浏览的路径<br>
                    <pre>
array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;/test&#039;&nbsp;&nbsp;&nbsp;&nbsp;//允许浏览$browseDir&nbsp;.&nbsp;&#039;/test&#039;路径
)</pre>
                </li>
                <li>
                    <div class="arguement bottomBorder">excluded<span>array</span></div>
                    排除$browseDir下可浏览的路径<br>
                    <pre>
array(
&nbsp;&nbsp;&nbsp;&nbsp;&#039;/test/excluded&#039;&nbsp;&nbsp;&nbsp;&nbsp;//不允许浏览$browseDir&nbsp;.&nbsp;&#039;/test/excluded&#039;路径
)</pre>
                </li>
            </ul>
        </li>
        <li>
            <span class="arguement">$_SESSION[&#039;_oFileManager&#039;][&#039;permissions&#039;]<span>给用户分配默认权限,分1(浏览及选择), 2(包括1,新建及上传),3(包括2,所有)</span></span>
        </li>
        <li>
            <span class="arguement">$_SESSION[&#039;_oFileManager&#039;][&#039;fileExtArr&#039;]<span>给用户分配默认上传格式<font color="red">$fileExtArr数组的交集</font></span></span>
        </li>
    </ul>
    <h2 class="bottomBorder arguement">
        如何使用
        <span class="fontSize">/oFileManager/index.php是主文件,可以接收如下get参数</span>
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">permissions<span>int</span></div>
            <div class="block">
                本次有效的权限,但要小于$_SESSION[&#039;_oFileManager&#039;][&#039;permissions&#039;]否则按$_SESSION[&#039;_oFileManager&#039;][&#039;permissions&#039;]计算
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">browseDir<span>string</span></div>
            <div class="block">
                本次有效的浏览路径,要在安全浏览范围内,否则将按$rowseFailureHandling规则处理
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">fileExt<span>string</span></div>
            <div class="block">
                本次有效的上传格式,以&#039;;&#039;分割,如:&#039;mp3;flv&#039;<br>
                在$fileExtArr交集内的为有效值
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">selectExt<span>string</span></div>
            <div class="block">
                本次允许选择的格式,以&#039;;&#039;分割,如:&#039;mp3;flv&#039;
            </div>
        </li>
    </ul>
    <h2 id="LoFM" class="bottomBorder">
        window.L.open(&#039;oFM&#039;)(function selectFileCallBackFun[, callBackParameters[, boolean selectClose[, array systemParameters[, int width[, int height[, oFileManagerMainDir]]]]]])
    </h2>
    <ul class="block">
        <li>
            <div class="arguement bottomBorder">selectFileCallBackFun<span>int</span></div>
            <div class="block">
                当用户选择指定文件时,回调函数,该函数收参数如下参数
                <ul class="box">
                    <li>
                        <div class="arguement bottomBorder">oFileManagerSystemParameters<span>object</span></div>
                        {url:[用户选定文件的url],handle:[管理器的句柄,如果是浮动方式,则句柄是浮动层的唯一序列值,如果是showModalDialog形式,则为showModalDialog页面对象]}
                    </li>
                    <li>
                        <div class="arguement bottomBorder">callBackParameters</div>
                        用户自定义传递的参数,即callBackParameters变量
                    </li>
                </ul>
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">callBackParameters</div>
            <div class="block">
                回调参数,作为第二个参数传的给selectFileCallBackFun<br>
            {<br>
            closeCallBackFun : 关闭窗口时的回调函数,接受callBackParameters参数<br>
            }
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">selectClose<span>boolean</span></div>
            <div class="block">
                选择后自动关闭文件浏览器页面,默认true(关闭)
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">systemParameters<span>object</span></div>
            <div class="block">
                {<br>
                    permissions:[用户权限分1(只有浏览功能),2(还包括上传文件和建立文件夹功能),3(还包括重命名,删除,移动文件[夹]),权限设置只能低于当前用户设置的最高权限],<br>
                    browseDir:[指定当前管理器的根目录(/../..形式)该目录设置只能在当前用户最大浏览目录的子目录],<br>
                    fileExt:[允许上传的扩展名(rtf;txt;csv;doc;docx形式),扩展名只能是系统规定扩展的子集],<br>
                    selectExt:[允许选择的扩展名(rtf;txt;csv;doc;docx形式)<br>
                }
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">width<span>int</span></div>
            <div class="block">
                页面的宽,单位像素,默认800
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">height<span>int</span></div>
            <div class="block">
                页面的高,单位像素,默认600
            </div>
        </li>
        <li>
            <div class="arguement bottomBorder">oFileManagerMainDir<span>boolean</span></div>
            <div class="block">
                oFileManager管理主界面的路径,全局有效,相对虚拟网络路径的绝对浏览路径
            </div>
        </li>
    </ul>
    <h2 class="bottomBorder">
        综合示例
    </h2>
    <ul class="block">
        <li>
            http://localhost/oFileManager/index.php?fileExt=txt;doc&amp;browseDir=/.&amp;selectExt=exe;txt
            <div class="block"><img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/integrated/oFileManager_demo.jpg"></div>
        </li>
        <li>
            window.L.open(&#039;oFM&#039;)等同设置
            <pre>
&lt;script&gt;
window.L.open(&#039;oFM&#039;)(
&nbsp;&nbsp;&nbsp;&nbsp;function(systemObj,callBackObj)
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;alert(systemObj.url);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//alert(systemObj.handle);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//alert(callBackObj.lizhan);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;oFileManager.close();&nbsp;&nbsp;&nbsp;&nbsp;//手动关闭
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;{&#039;lizhan&#039;:5},
&nbsp;&nbsp;&nbsp;&nbsp;false,&nbsp;&nbsp;&nbsp;&nbsp;//取消自动关闭
&nbsp;&nbsp;&nbsp;&nbsp;{fileExt:&#039;txt;doc&#039;,browseDir:&#039;/.&#039;,selectExt:&#039;exe;txt&#039;}
);
&lt;/script&gt;</pre>
        </li>
    </ul>
</div>