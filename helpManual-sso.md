<div class="title">
    <h1>单点登录SSO</h1>
</div>
<div class="content">
    <h2 class="bottomBorder arguement">权限管理</h2>
    <div class="block">
        大部分系统都需要登录及权限管理功能 <a href="gettingStarted-demo#index">综合演示中有使用示例</a><br>
        该单点登录便是集成这两大功能并且实现统一登录登出状态的同步<br>
        这个模块可以独立部署, 也可通过扩展对接LDAP, 实现帐号全局管理<br>
        <img src="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/img/helpManual/sso.png" style="width: 100%;">
        <ol>
            <li>系统对接时有两种方式, 接口对接 和 跳转对接, 配置 _of.sso 修改对应参数</li>
            <li>该模块同时拥有用户管理及权限管理 <font color="red">访问路径 OF_URL/include/of/index.php?c=of_base_sso_main&amp;a=index 自动创建数据库</font> 帐号 admin 密码 123456</li>
            <li>包含对&quot;用户&quot;, &quot;域名&quot;, &quot;角色&quot;, &quot;权限&quot;的&quot;添加(xxxAdd)&quot;, &quot;修改(xxxMod)&quot;, &quot;删除(xxxDel)&quot;, &quot;冻结(xxxIce)&quot; 四个功能</li>
            <li>四个功能可以如上图在对应的角色中用json和RegEx来自定义权限范围,其中&quot;name&quot;为分页中的数据键,还包含如下信息</li>
        </ol>
        <pre class="block">
用户 : 用户ID(id) 帐号(name) 昵称(nike) 标签(lable)
域名 : 域名ID(id) 帐号(name) 简称(note)
角色 : 角色ID(id) 键值(name) 名称(lable)
权限 : 权限ID(id) 键值(name) 名称(lable)

权限演示 :
{
    &quot;packMod&quot; : {&quot;range&quot;:[{&quot;name&quot;:&quot;/^oa/&quot;, &quot;lable&quot;:&quot;/^oa/&quot;}]},    //只能编辑键值为&quot;oa&quot;开头 <font color="red">并且</font> 名称为&quot;oa&quot;开头 的角色
    &quot;funcMod&quot; : {&quot;range&quot;:[{&quot;name&quot;:&quot;/^oa/&quot;}, {&quot;name&quot;:&quot;/^oa/&quot;}]}    //只能编辑键值为&quot;oa&quot;开头 <font color="red">或者</font> 名称为&quot;oa&quot;开头 的角色
}
</pre>
    </div>
    <h2 class="bottomBorder arguement">接口对接</h2>
    <div class="block">
        <ol>
            <li>&quot;接口对接&quot; 方式要将<font color="red">权限管理中将域名帐号设为&quot;前后台对接&quot;</font></li>
            <li>&quot;接口对接&quot; 方式可以自定义登录界面, 但会泄漏密码给对接平台</li>
        </ol>
        <pre>
&lt;?php
if( $temp = of_base_sso_tool::check(true) ) {
    echo &#039;登录帐号: &#039;, $temp, &quot;&lt;br&gt;\n&quot;;
    echo &#039;拥有权限: &#039;, of_base_sso_tool::role(&#039;test&#039;) ? &#039;有权&#039; : &#039;无权&#039;, &quot;&lt;br&gt;\n&quot;;
    //echo &#039;后台退出: &#039;, of_base_sso_tool::logout();
} else {                                                                                                            //未登录
    echo &#039;后台登录: &#039;, of_base_sso_tool::login(array(&#039;user&#039; =&gt; &#039;admin&#039;, &#039;pwd&#039; =&gt; &#039;123456&#039;));                        //登录帐号
}
</pre>
    </div>
    <h2 class="bottomBorder arguement">跳转对接</h2>
    <div class="block">
        <ol>
            <li>&quot;跳转对接&quot; 方式安全快速,所有登录均在SSO系统中完成</li>
            <li>&quot;跳转对接&quot; 方式不需要额外权限,但所有修改功能会受限制</li>
        </ol>
        <pre>
&lt;?php
if( $temp = of_base_sso_tool::check(false) ) {
    echo &#039;登录帐号: &#039;, $temp, &quot;&lt;br&gt;\n&quot;;
    echo &#039;拥有权限: &#039;, of_base_sso_tool::role(&#039;test&#039;) ? &#039;有权&#039; : &#039;无权&#039;, &quot;&lt;br&gt;\n&quot;;
    //echo &#039;后台退出: &#039;, of_base_sso_tool::logout();
} else {                                                                                                            //未登录
    header(&#039;Location: &#039; . of_base_sso_tool::login());                                                               //跳转登录
}
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        内置方法
        <span class="fontSize"><a href="https://raw.githubusercontent.com/wiki/tolizhan/oFrame/resource/att/ssoSdk.zip" target="_blank">下载php单文件封装包</a></span>
    </h2>
    <div class="block">
        <h4 class="arguement">of_base_sso_tool::check($isApi = true, $space = &#039;default&#039;)<span>检查登录状态</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">isApi<span>bool</span></div>
            登录类型, false = 跳转登录, true = 接口登录
            <div class="arguement bottomBorder">space<span>string</span></div>
            验证登录的空间,不同登录空间之间的登录信息互不干扰
        </div>
        <pre>&lt;?php
of_base_sso_tool::check();      //已登录返回登录帐号 未登录返回false
</pre>
    </div>
    <div class="block">
        <h4 class="arguement">of_base_sso_tool::login($args = &#039;&#039;, $space = &#039;default&#039;)<span>登录用户</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">args<span>null string true array</span></div>
            null   = 验证当前用户是否登录<br>
            string = 生成跳转模式下跳转的连接<br>
            array  = 接口模式下的登录帐号 <font color="red">需要 &quot;接口对接&quot; 权限</font> {
                &quot;user&quot; : 用户名
                &quot;pwd&quot;  : 登录密码
            }
        </div>
        <div class="box">
            <div class="arguement bottomBorder">space<span>string</span></div>
            验证登录的空间,不同登录空间之间的登录信息互不干扰
        </div>
        <pre>&lt;?php
of_base_sso_tool::login();      //true=成功,false=失败,数组=出错{&quot;state&quot; : 状态码, &quot;msg&quot; : 错误信息}
</pre>
    </div>
    <div class="block">
        <h4 class="arguement">of_base_sso_tool::logout($space = &#039;default&#039;)<span>退出登录用户</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">space<span>string</span></div>
            验证登录的空间,不同登录空间之间的登录信息互不干扰
        </div>
        <pre>&lt;?php
of_base_sso_tool::logout();      //已登录 true 未登录 false
</pre>
    </div>
    <div class="block">
        <h4 class="arguement">&amp;of_base_sso_tool::user($key = null, $space = &#039;default&#039;)<span>获取当前登录用户信息</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">key<span>null string</span></div>
            null = 返回完整的用户信息<br>
            string = 指定返回的信息 &quot;user&quot;=SSO中的用户ID, &quot;name&quot;=用户名, &quot;role&quot;=角色权限包
        </div>
        <div class="box">
            <div class="arguement bottomBorder">space<span>string</span></div>
            验证登录的空间,不同登录空间之间的登录信息互不干扰
        </div>
        <pre>&lt;?php
/**
 * null=未登录, 数组=登录结构 {
 *     &quot;user&quot;   : SSO中的用户ID
 *     &quot;name&quot;   : 用户名
 *     &quot;nike&quot;   : 用户昵称
 *     &quot;notes&quot;  : 用户备注
 *     &quot;role&quot;   : 角色权限包, 如果登录了存在 {
 *         &quot;allow&quot; : 允许访问接口,当获取拥有权限时存在 {
 *             &quot;pack&quot; : {
 *                 角色名 : {
 *                     &quot;data&quot; : 角色自带的数据
 *                     &quot;func&quot; : {功能名1:功能名1, 功能名2:功能名2...}
 *                 }
 *             }
 *             &quot;func&quot; : {
 *                 功能名 : {
 *                     &quot;data&quot; : 功能自带的数据
 *                 }
 *             }
 *         },
 *         &quot;deny&quot;  : 拒绝访问接口,当获取没有权限时存在 {
 *             &quot;pack&quot; : {
 *                 角色名 : {
 *                     &quot;data&quot; : 角色自带的数据
 *                     &quot;func&quot; : {功能名1:功能名1, 功能名2:功能名2...}
 *                 }
 *             }
 *             &quot;func&quot; : {
 *                 功能名 : {
 *                     &quot;data&quot; : 功能自带的数据
 *                 }
 *             }
 *         }
 *     }
 * }
 */
of_base_sso_tool::user();      //已登录 返回详细数据 未登录 null
</pre>
    </div>
    <div class="block">
        <h4 class="arguement">of_base_sso_tool::role($role, $space = &#039;default&#039;)<span>验证权限</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">role<span>string</span></div>
            验证权限的键值 <font color="red">推进使用 类名::方法@定位 的方式</font>
        </div>
        <div class="box">
            <div class="arguement bottomBorder">space<span>string</span></div>
            验证登录的空间,不同登录空间之间的登录信息互不干扰
        </div>
        <pre>&lt;?php
of_base_sso_tool::role(&#039;testRole&#039;);      //有权true 无权false
</pre>
    </div>
    <div class="block">
        <h4 class="arguement">of_base_sso_tool::func($func, $data = array())<span>集成功能 <font color="red">需要 &quot;接口对接&quot; 权限</font></span></h4>
        <div class="box">
            <div class="arguement bottomBorder">func<span>string</span></div>
            功能名
        </div>
        <div class="box">
            <div class="arguement bottomBorder">data<span>array</span></div>
            对应功能的数据参数
        </div>
        <pre>&lt;?php
/**
 * 功能参数 : {
 *      &quot;getUser&quot; : 获取用户数据 {
 *          &quot;user&quot; : 要获取的用户
 *      }
 *      &quot;setUser&quot; : 修改用户数据时 {
 *          &quot;user&quot;     : 要修改的用户,可以按照 oAnswer oPwd space 三个任意条件修改数据
 *          &quot;space&quot;    : 按照当前用户修改数据
 *          &quot;oPwd&quot;     : 按照密码修改数据
 *          &quot;oAnswer&quot;  : 按照回答修改数据
 *          &quot;pwd&quot;      : 密码
 *          &quot;nike&quot;     : 昵称
 *          &quot;notes&quot;    : 用户备注
 *          &quot;state&quot;    : 可用状态,0=冻结,1=启用
 *          &quot;question&quot; : 问题
 *          &quot;answer&quot;   : 回答
 *      }
 * }
 * 返回结构 : {
 *      &quot;getUser&quot; : 获取用户数据 {
 *          &quot;state&quot;    : 200
 *          &quot;name&quot;     : 用户名
 *          &quot;nike&quot;     : 昵称
 *          &quot;notes&quot;    : 用户备注
 *          &quot;question&quot; : 问题
 *      }
 *      &quot;setUser&quot; : 修改用户数据时 {
 *          &quot;state&quot; : 200
 *          &quot;msg&quot;   : 操作成功
 *      }
 * }
 */
print_r(of_base_sso_tool::func(&#039;getUser&#039;,array(     //获取用户找回信息
    &#039;user&#039; =&gt; &#039;admin&#039;
)));
</pre>
    </div>
    <h2 class="bottomBorder arguement">
        底层接口
        <span class="fontSize">请求参数均为GET</span>
    </h2>
    <div class="block">
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_main&amp;a=index<span>跳转对接: 用户登录</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">referer</div>
            登录成功后回调地址
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
            <div class="arguement bottomBorder">role</div>
            获取权限(0=不获取权限, 1=拥有的权限, 2=没有的权限, 3=所有的权限)
            <div class="arguement bottomBorder">check</div>
            校验信息(如: 当前SESSION的md5, 有此值返回数据将带有md5字段, 获取 role 必须的选项)
            <div class="arguement bottomBorder">notify</div>
            回调路径(当 space 的帐号登录或退出时, 会调用此帐号通知回调)
            <div class="arguement bottomBorder">cookie</div>
            一般为 session_name=session_id 作为 notify 回调时附带的 cookie
        </div>
        <pre class="block">
返回 : POST 数据
md5  : 校验摘要(name有效并且check存在时生成: md5(data + check + 域名密码)
data : 响应 json 数据 {
    &quot;state&quot;  : 200,
    &quot;ticket&quot; : 下次使用的票据,
    &quot;msg&quot;    : 提示信息,
    &quot;user&quot;   : 用户ID, 如果登录了存在
    &quot;name&quot;   : 用户名, 如果登录了存在
    &quot;nike&quot;   : 用户昵称, 如果登录了存在
    &quot;notes&quot;  : 用户备注, 如果登录了存在
    &quot;role&quot;   : 角色包, 如果登录了存在 {
        &quot;deny&quot;   : 拒绝访问接口,当获取没有权限时存在 {
            &quot;pack&quot; : {
                &quot;角色名&quot; : {
                    &quot;data&quot; : 角色自带的数据
                    &quot;func&quot; : {功能名1：功能名1，功能名2;功能名2...}
                }
            }
            &quot;func&quot; : {
                &quot;功能名&quot; : {
                    &quot;data&quot; : 功能自带的数据
                }
            }
        },
        &quot;allow&quot; : 允许访问接口,当获取拥有权限时存在 {
            &quot;pack&quot; : {
                &quot;角色名&quot; : {
                    &quot;data&quot; : 角色自带的数据
                    &quot;func&quot; : {功能名1：功能名1，功能名2;功能名2...}
                }
            }
            &quot;func&quot; : {
                &quot;功能名&quot; : {
                    &quot;data&quot; : 功能自带的数据
                }
            }
        }
    }
}
</pre>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_main&amp;a=logout<span>跳转对接: 用户退出</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">referer</div>
            登录成果后回调地址
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
        </div>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_api&amp;a=ticket<span>接口对接: 获取ticket 必须由jsonp方式发起请求</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">callback</div>
            一般 &quot;callback&quot; jsonp 回调 函数
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
        </div>
        <pre class="block">
返回js代码
callback({
    &quot;state&quot;  : 200, 200为成功
    &quot;ticket&quot; : 下次使用的票据,
    &quot;msg&quot;    : 提示信息, state 非 200 时存在
});
</pre>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_api&amp;a=check<span>接口对接: 服务器校验ticket, 并且可以通过其进行登录</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
            <div class="arguement bottomBorder">role</div>
            获取权限(0=不获取权限, 1=拥有的权限, 2=没有的权限, 3=所有的权限)
            <div class="arguement bottomBorder">check</div>
            校验信息(如: 当前SESSION的md5, 有此值返回数据将带有md5字段, 获取 role 必须的选项)
            <div class="arguement bottomBorder">notify</div>
            回调路径(当 space 的帐号登录或退出时, 会调用此帐号通知回调)
            <div class="arguement bottomBorder">cookie</div>
            一般为 session_name=session_id 作为 notify 回调时附带的 cookie
            <div class="arguement bottomBorder">user</div>
            登录帐号(同 pwd 一起, 登录 space 空间, 不填=检验当前帐号)
            <div class="arguement bottomBorder">pwd</div>
            登录密码(同 user 一起, 登录 space 空间, 不填=检验当前帐号)
            <div class="arguement bottomBorder">md5</div>
            校验摘要( md5(join(get参数) + 域名密码 ) )
        </div>
        <pre class="block">
返回json数据 {
    &quot;state&quot;  : 200,
    &quot;ticket&quot; : 下次使用的票据,
    &quot;msg&quot;    : 提示信息,
    &quot;user&quot;   : 用户ID, 如果登录了存在
    &quot;name&quot;   : 用户名, 如果登录了存在
    &quot;nike&quot;   : 用户昵称, 如果登录了存在
    &quot;notes&quot;  : 用户备注, 如果登录了存在
    &quot;role&quot;   : 角色包, 如果登录了存在 {
        &quot;deny&quot;   : 拒绝访问接口,当获取没有权限时存在 {
            &quot;pack&quot; : {
                &quot;角色名&quot; : {
                    &quot;data&quot; : 角色自带的数据
                    &quot;func&quot; : {功能名1：功能名1，功能名2;功能名2...}
                }
            }
            &quot;func&quot; : {
                &quot;功能名&quot; : {
                    &quot;data&quot; : 功能自带的数据
                }
            }
        },
        &quot;allow&quot; : 允许访问接口,当获取拥有权限时存在 {
            &quot;pack&quot; : {
                &quot;角色名&quot; : {
                    &quot;data&quot; : 角色自带的数据
                    &quot;func&quot; : {功能名1：功能名1，功能名2;功能名2...}
                }
            }
            &quot;func&quot; : {
                &quot;功能名&quot; : {
                    &quot;data&quot; : 功能自带的数据
                }
            }
        }
    }
}
</pre>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_api&amp;a=logout<span>接口对接: 用户退出</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
            <div class="arguement bottomBorder">md5</div>
            校验摘要( md5(join(get参数) + 域名密码 ) )
        </div>
        <pre class="block">
通用的返回结构为 {
    &quot;state&quot;  : 200, 200为成功
    &quot;ticket&quot; : 下次使用的票据,
    &quot;msg&quot;    : 提示信息, state 非 200 时存在
}
</pre>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_api&amp;a=func&amp;type=getUser<span>接口对接: 获取用户找回信息</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
            <div class="arguement bottomBorder">user</div>
            找回的用户名
            <div class="arguement bottomBorder">md5</div>
            校验摘要( md5(join(get参数) + 域名密码 ) )
        </div>
        <h4 class="arguement">单点登录系统网址/?c=of_base_sso_api&amp;a=func&amp;type=setUser<span>接口对接: 修改用户数据</span></h4>
        <div class="box">
            <div class="arguement bottomBorder">space</div>
            一般 &quot;default&quot; 登录空间
            <div class="arguement bottomBorder">name</div>
            域名帐号
            <div class="arguement bottomBorder">user</div>
            要修改的用户,可以按照 oAnswer oPwd space 三个任意条件修改数据
            <div class="arguement bottomBorder">oPwd</div>
            按照密码修改数据
            <div class="arguement bottomBorder">oAnswer</div>
            按照回答修改数据
            <div class="arguement bottomBorder">pwd</div>
            密码
            <div class="arguement bottomBorder">nike</div>
            昵称
            <div class="arguement bottomBorder">state</div>
            可用状态,0=冻结,1=启用
            <div class="arguement bottomBorder">question</div>
            问题
            <div class="arguement bottomBorder">md5</div>
            校验摘要( md5(join(get参数) + 域名密码 ) )
        </div>
    </div>
</div>