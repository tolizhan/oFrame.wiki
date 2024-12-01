<div class="title">
    <h1>了解框架</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        orange-framework 是什么
    </h2>
    <ul class="block">
        <li>
            <a href="https://github.com/tolizhan/oFrame/" target="_blank">
                <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/preface_download.png" style="margin-bottom: -5px;">
                orange-framework
            </a>
            是模块化轻量级php框架, 简称 OF,
            <a target="_blank" href="https://github.com/tolizhan/oFrame/blob/master/changelog.txt">变更日志</a>
            <br>
            <ul class="block">
                <li>框架本身是套<a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/thought.pps">解决方案</a>, 兼容全浏览器及<a href="FAQ-namespace">php5.2~8.4.x</a></li>
                <li>它基于MVCS, 同时<a href="FAQ-architect">支持多种架构模式</a></li>
                <li>它拥有简洁的<a href="helpManual-controller#work">开发方式</a>, 简单的<a href="gettingStarted-htmlTpl">模板引擎</a></li>
                <li>它支持原生的<a href="components-timer">异步操作</a>, 分布式<a href="components-mq">消息队列</a></li>
                <li>它包含完整的<a href="gettingStarted-error">错误日志</a>, 丰富的<a href="FAQ-baseExtends">扩展接口</a></li>
                <li>它的理念是易部署, 易扩展, <a href="FAQ-issue#scaling">易伸缩</a></li>
            </ul>
        </li>
    </ul>
    <h2 id="structure" class="bottomBorder">
        目录结构
    </h2>
    <ul class="block">
        <li>
            <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/gettingStarted/preface_structure.png">
        </li>
    </ul>
    <h2 id="note" class="bottomBorder">
        规范注意
    </h2>
    <div class="block">
        <ol>
            <li>所有目录都是绝对路径写法,并且仅以&quot;/&quot;做分隔符,根目录为&quot;&quot;,如:/xx/xx/index.php</li>
            <li>开发状态下,将config.php中debug改为true利于开发, <font color="red">生产状态时一定要改为&quot;字符串&quot;密码,防止敏感信息泄漏,<a href="FAQ-management">带密码访问控制台</a></font></li>
            <li>命名(包括文件)要使用驼峰(camelCase)写法,只能包含数字和字母,<font color="red">特殊时使用&quot;_&quot;</font></li>
            <li>按文件路径定义的命名空间和类名调用时会自动加载, &quot;_&quot;做类名分隔符, 如: 类名 demo_test_user 或 \demo\test_user 的路径为 /demo/test/user.php</li>
            <li>
                三种统一的数据结构
                <a href="helpManual-controller#callFunc">框架回调结构</a>
                <a href="gettingStarted-error#customError">框架错误结构</a>
                <a href="helpManual-tool#check">接口响应结构</a>
            </li>
        </ol>
    </div>
    <h2 class="bottomBorder">
        全局常量
    </h2>
    <ul class="block">
        <li>
            <div class="arguement">
                ROOT_DIR
            </div>
            站点的磁盘根目录
        </li>
        <li>
            <div class="arguement">
                ROOT_URL
            </div>
            站点的网络根目录
        </li>
        <li>
            <div class="arguement">
                OF_DIR
            </div>
            框架的磁盘根目录
        </li>
        <li>
            <div class="arguement">
                OF_URL
            </div>
            框架的网络根目录
        </li>
        <li>
            <div class="arguement">
                OF_DATA
            </div>
            框架的可写文件夹
        </li>
        <li>
            <div class="arguement">
                OF_DEBUG
            </div>
            是否处于调试状态, true=开发模式, null=测试模式, false=生产模式
        </li>
        <li>
            <div class="arguement">
                OF_VERSION
            </div>
            框架版本号, 最高一位主版本号 + 若干位发布版本号
        </li>
    </ul>
    <h2 class="bottomBorder">
        作者与贡献者
    </h2>
    <ul class="block">
        <li>Edgar tolizhan@gmail.com</li>
    </ul>
    <h2 class="bottomBorder">
        许可协议
    </h2>
    <div class="block">
The MIT License (MIT)<br>
Copyright (c) 2015 - 2024, orange-framework (http://phpof.net/)<br><br>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the &quot;Software&quot;), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:<br><br>

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.<br><br>

THE SOFTWARE IS PROVIDED &quot;AS IS&quot;, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.<br><br>

以下为中文译文：<br>
MIT 开源许可协议<br><br>

版权所有 (c) 2015 - 2024, orange-framework (http://phpof.net/)<br><br>

特此向任何得到本软件副本或相关文档的人授权：被授权人有权使用、复制、修改、合并、出版、发布、散布、再授权和/或贩售软件及软件的副本，及授予被供应人同等权利，只需服从以下义务：<br><br>

在软件和软件的所有副本中都必须包含以上版权声明和本许可声明。<br><br>

该软件是&quot;按原样&quot;提供的，没有任何形式的明示或暗示，包括但不限于为特定目的和不侵权的适销性和适用性的保证担保。在任何情况下，作者或版权持有人，都无权要求任何索赔，或有关损害赔偿的其他责任。无论在本软件的使用上或其他买卖交易中，是否涉及合同，侵权或其他行为。
    </div>
</div>