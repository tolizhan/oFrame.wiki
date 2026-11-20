<div class="title">
    <h1>了解框架</h1>
</div>
<div class="content">
    <h2 class="bottomBorder">
        orange-framework 是什么
    </h2>
    <ul class="block">
        <li>orange-framework 是模块化轻量级php框架, 简称 OF</li>
        <li>框架本身是套<a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/thought.pps">解决方案</a>, 兼容全浏览器及<a href="FAQ-namespace">php5.2~8.6.x</a></li>
        <li>它基于MVCS, 同时<a href="FAQ-architect">支持多种架构模式</a></li>
        <li>它拥有简洁的<a href="helpManual-controller#work">开发方式</a>, 简单的<a href="gettingStarted-htmlTpl">模板引擎</a></li>
        <li>它支持原生的<a href="components-timer">异步操作</a>, 分布式<a href="components-mq">消息队列</a></li>
        <li>它包含完整的<a href="gettingStarted-error">错误日志</a>, 丰富的<a href="FAQ-baseExtends">扩展接口</a></li>
        <li>它的理念是易部署, 易扩展, <a href="FAQ-issue#scaling">易伸缩</a></li>
        <li style="font-weight: bold;">
            开源地址 <a target="_blank" href="https://gitee.com/tolizhan/oFrame">
                <svg height="15" viewbox="0 0 90 90" version="1.1" width="15">
                    <circle fill="#C71D23" cx="44.8544363" cy="44.8544363" r="44.8544363"></circle>
                    <path d="M67.558546,39.8714292 L42.0857966,39.8714292 C40.8627004,39.8720094 39.8710953,40.8633548 39.8701949,42.0864508 L39.8687448,47.623783 C39.867826,48.8471055 40.8592652,49.8390642 42.0825879,49.8393845 C42.0827874,49.8393846 42.0829869,49.8393846 42.0831864,49.8387862 L57.5909484,49.838657 C58.8142711,49.8386283 59.8059783,50.830319 59.8059885,52.0536417 C59.8059885,52.0536479 59.8059885,52.053654 59.8059701,52.0536602 L59.8059701,52.6073539 L59.8059701,52.6073539 L59.8059701,53.161115 C59.8059701,56.8310831 56.8308731,59.80618 53.160905,59.80618 L32.1165505,59.80618 C30.8934034,59.806119 29.9018373,58.8145802 29.9017425,57.5914331 L29.9011625,36.5491188 C29.9008781,32.8791508 32.8758931,29.9039718 36.5458611,29.9038706 C36.5459222,29.9038706 36.5459833,29.9038706 36.5460443,29.9040538 L67.5523638,29.9040538 C68.77515,29.9026795 69.7666266,28.9118177 69.7687593,27.6890325 L69.7721938,22.1516997 C69.774326,20.928378 68.7832423,19.9360642 67.5599198,19.9353054 C67.5594619,19.9353051 67.5590039,19.935305 67.558546,19.9366784 L36.5479677,19.9366784 C27.3730474,19.9366784 19.935305,27.3744208 19.935305,36.549341 L19.935305,67.558546 C19.935305,68.7818687 20.927004,69.7735676 22.1503267,69.7735676 L54.8224984,69.7735676 C63.079746,69.7735676 69.7735676,63.079746 69.7735676,54.8224984 L69.7735676,42.0864509 C69.7735676,40.8631282 68.7818687,39.8714292 67.558546,39.8714292 Z" fill="#FFFFFF"></path>
                </svg>gitee
            </a>
            <a target="_blank" href="https://github.com/tolizhan/oFrame">
                <svg height="15" viewbox="0 0 24 24" version="1.1" width="15" class="octicon">
                    <path d="M12.5.75C6.146.75 1 5.896 1 12.25c0 5.089 3.292 9.387 7.863 10.91.575.101.79-.244.79-.546 0-.273-.014-1.178-.014-2.142-2.889.532-3.636-.704-3.866-1.35-.13-.331-.69-1.352-1.18-1.625-.402-.216-.977-.748-.014-.762.906-.014 1.553.834 1.769 1.179 1.035 1.74 2.688 1.25 3.349.948.1-.747.402-1.25.733-1.538-2.559-.287-5.232-1.279-5.232-5.678 0-1.25.445-2.285 1.178-3.09-.115-.288-.517-1.467.115-3.048 0 0 .963-.302 3.163 1.179.92-.259 1.897-.388 2.875-.388.977 0 1.955.13 2.875.388 2.2-1.495 3.162-1.179 3.162-1.179.633 1.581.23 2.76.115 3.048.733.805 1.179 1.825 1.179 3.09 0 4.413-2.688 5.39-5.247 5.678.417.36.776 1.05.776 2.128 0 1.538-.014 2.774-.014 3.162 0 .302.216.662.79.547C20.709 21.637 24 17.324 24 12.25 24 5.896 18.854.75 12.5.75Z"></path>
                </svg>github
            </a>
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
        <li>Don liziyu@gmail.com</li>
        <li>Ace qq934740389@gmail.com</li>
        <li>Arkewoo 8426406@qq.com</li>
        <li>Barlow Liu toxingwang@gmail.com</li>
        <li>Leez 709529151@qq.com</li>
        <li>Lishichen lishichen0530@gmail.com</li>
        <li>Zoro zhuyh1419@gmail.com</li>
        <li>Zzstudy 949727925@qq.com</li>
    </ul>
    <h2 class="bottomBorder">
        许可协议
    </h2>
    <div class="block">
The MIT License (MIT)<br>
Copyright (c) 2015-present, orange-framework (http://phpof.net/)<br><br>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the &quot;Software&quot;), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:<br><br>

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.<br><br>

THE SOFTWARE IS PROVIDED &quot;AS IS&quot;, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.<br><br>

以下为中文译文：<br>
MIT 开源许可协议<br><br>

版权所有 (c) 2015-现在, orange-framework (http://phpof.net/)<br><br>

特此向任何得到本软件副本或相关文档的人授权：被授权人有权使用、复制、修改、合并、出版、发布、散布、再授权和/或贩售软件及软件的副本，及授予被供应人同等权利，只需服从以下义务：<br><br>

在软件和软件的所有副本中都必须包含以上版权声明和本许可声明。<br><br>

该软件是&quot;按原样&quot;提供的，没有任何形式的明示或暗示，包括但不限于为特定目的和不侵权的适销性和适用性的保证担保。在任何情况下，作者或版权持有人，都无权要求任何索赔，或有关损害赔偿的其他责任。无论在本软件的使用上或其他买卖交易中，是否涉及合同，侵权或其他行为。
    </div>
</div>