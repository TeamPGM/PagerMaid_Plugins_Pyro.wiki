# 简介

`PMCaptcha` 是 `PagerMaid` 的一个人机验证插件，
\
能有效防止广告机器人发送广告，
\
且配有高度自定义性和强大的功能。

# 特色

- 多种验证方式：可自行选择需要的验证方式以防止机器人进行绕过
- 高度自定义：可自定义过滤规则、黑白名单、验证通过信息
- 多种规则：已预先配置多种规则可供选择
- 防止轰炸：配有强大的防轰炸检测机制，以免您的私聊被人恶意轰炸

# 安装

> 此处假设您已预先安装 `PagerMaid-Pyro`

`,apt install pmcaptcha`

# 目录

- [指令列表](#指令列表)
- [验证方式列表](#验证方式)

# 指令列表

> 此为自动生成列表，版本 v2.12

<details>
<summary>pmcaptcha · 查询当前用户的验证状态</summary>

>

用法：<code>,pmcaptcha</code>
查询当前用户的验证状态


---
</details>
<details>
<summary>version · 查看 PMCaptcha 当前版本</summary>

>

用法：<code>,pmcaptcha version</code>
查看 PMCaptcha 当前版本


别名/快捷命令: <code>v</code>, <code>ver</code>

---
</details>
<details>
<summary>help [command] · 显示指令帮助信息，使用 <code>,{cmd_name} search [搜索内容]</code> 进行文档、指令(和别名)搜索</summary>

>

用法：<code>,pmcaptcha help [command]</code>
显示指令帮助信息，使用 <code>,pmcaptcha search [搜索内容]</code> 进行文档、指令(和别名)搜索


参数:

(<i>可选</i> ) <code>command</code> - 命令名称

别名/快捷命令: <code>h</code>

---
</details>
<details>
<summary>check [id] · 查询指定用户验证状态，如未指定为当前私聊用户 ID</summary>

>

用法：<code>,pmcaptcha check [id]</code>
查询指定用户验证状态，如未指定为当前私聊用户 ID


参数:

(<i>可选</i> ) <code>id</code> - 用户 ID

---
</details>
<details>
<summary>add [id] · 将 ID 加入已验证，如未指定为当前私聊用户 ID</summary>

>

用法：<code>,pmcaptcha add [id]</code>
将 ID 加入已验证，如未指定为当前私聊用户 ID


参数:

(<i>可选</i> ) <code>id</code> - 用户 ID

---
</details>
<details>
<summary>delete [id] · 移除 ID 验证记录，如未指定为当前私聊用户 ID</summary>

>

用法：<code>,pmcaptcha delete [id]</code>
移除 ID 验证记录，如未指定为当前私聊用户 ID


参数:

(<i>可选</i> ) <code>id</code> - 用户 ID

别名/快捷命令: <code>del</code>

---
</details>
<details>
<summary>unstuck [id] · 解除一个用户的验证状态，通常用于解除卡死的验证状态</summary>

>

用法：<code>,pmcaptcha unstuck [id]</code>
解除一个用户的验证状态，通常用于解除卡死的验证状态


参数:

(<i>可选</i> ) <code>id</code> - 用户 ID

---
</details>
<details>
<summary>welcome [message] · 查看或设置验证通过时发送的消息</summary>

>

用法：<code>,pmcaptcha welcome [message]</code>
查看或设置验证通过时发送的消息

使用 <code>,pmcaptcha welcome -c</code> 可恢复默认规则


参数:

(<i>可选</i> ) <code>message</code> - 消息内容

别名/快捷命令: <code>wel</code>

---
</details>
<details>
<summary>whitelist [array] · 查看或设置关键词白名单列表（英文逗号分隔）</summary>

>

用法：<code>,pmcaptcha whitelist [array]</code>
查看或设置关键词白名单列表（英文逗号分隔）

使用 <code>,pmcaptcha whitelist -c</code> 可清空列表


参数:

(<i>可选</i> ) <code>array</code> - 白名单列表 (英文逗号分隔)

别名/快捷命令: <code>wl</code>, <code>whl</code>

---
</details>
<details>
<summary>blacklist [array] · 查看或设置关键词黑名单列表 (英文逗号分隔)</summary>

>

用法：<code>,pmcaptcha blacklist [array]</code>
查看或设置关键词黑名单列表 (英文逗号分隔)

使用 <code>,pmcaptcha blacklist -c</code> 可清空列表


参数:

(<i>可选</i> ) <code>array</code> - 黑名单列表 (英文逗号分隔)

别名/快捷命令: <code>bl</code>

---
</details>
<details>
<summary>timeout [seconds] · 查看或设置超时时间，默认为 <code>30</code> 秒、图像模式为 <code>5</code> 分钟</summary>

>

用法：<code>,pmcaptcha timeout [seconds]</code>
查看或设置超时时间，默认为 <code>30</code> 秒、图像模式为 <code>5</code> 分钟

使用 <code>,pmcaptcha wait off</code> 可关闭验证时间限制



有关验证超时的默认选项：

- <code>math</code> | <code>30</code> 秒

- <code>img</code> | <code>5</code> 分钟

- <code>sticker</code> | <code>30</code> 秒



在图像模式中，此超时时间会于用户最后活跃而重置，

建议数值设置大一点让机器人有一个时间可以处理后端操作


参数:

(<i>可选</i> ) <code>seconds</code> - 超时时间，单位秒

别名/快捷命令: <code>wait</code>

---
</details>
<details>
<summary>disable_pm [toggle] · 启用 / 禁止陌生人私聊，默认为 <code>N</code> （允许私聊）</summary>

>

用法：<code>,pmcaptcha disable_pm [toggle]</code>
启用 / 禁止陌生人私聊，默认为 <code>N</code> （允许私聊）

此功能会放行联系人和白名单(<i>已通过验证</i>)用户

您可以使用 <code>,pmcaptcha add</code> 将用户加入白名单


参数:

(<i>可选</i> ) <code>toggle</code> - 开关 (y / n)

别名/快捷命令: <code>disablepm</code>, <code>disable</code>

---
</details>
<details>
<summary>stats [arg] · 查看验证统计</summary>

>

用法：<code>,pmcaptcha stats [arg]</code>
查看验证统计

使用 <code>,pmcaptcha stats -c</code> 重置数据


参数:

(<i>可选</i> ) <code>arg</code> - 参数 (reset)

---
</details>
<details>
<summary>action [action] · 选择验证失败的处理方式，默认为 <code>none</code></summary>

>

用法：<code>,pmcaptcha action [action]</code>
选择验证失败的处理方式，默认为 <code>none</code>

处理方式如下：

- <code>ban</code> | 封禁

- <code>delete</code> | 封禁并删除对话

- <code>none</code> | 不执行任何操作


参数:

(<i>可选</i> ) <code>action</code> - 处理方式

别名/快捷命令: <code>act</code>

---
</details>
<details>
<summary>report [toggle] · 选择验证失败后是否举报该用户，默认为 <code>N</code></summary>

>

用法：<code>,pmcaptcha report [toggle]</code>
选择验证失败后是否举报该用户，默认为 <code>N</code>


参数:

(<i>可选</i> ) <code>toggle</code> - 开关 (y / n)

---
</details>
<details>
<summary>premium [action] · 选择对 <b>Premium</b> 用户的操作，默认为 <code>none</code></summary>

>

用法：<code>,pmcaptcha premium [action]</code>
选择对 <b>Premium</b> 用户的操作，默认为 <code>none</code>

处理方式如下：

- <code>allow</code> | 白名单

- <code>ban</code> | 封禁

- <code>only</code> | 只允许

- <code>none</code> | 不执行任何操作


参数:

(<i>可选</i> ) <code>action</code> - 处理方式

别名/快捷命令: <code>vip</code>, <code>prem</code>

---
</details>
<details>
<summary>groups_in_common [count] · 设置是否对拥有一定数量的共同群的用户添加白名单</summary>

>

用法：<code>,pmcaptcha groups_in_common [count]</code>
设置是否对拥有一定数量的共同群的用户添加白名单

使用 <code>,pmcaptcha groups -1</code> 重置设置


参数:

(<i>可选</i> ) <code>count</code> - 共同群数量

别名/快捷命令: <code>group</code>, <code>groups</code>, <code>common</code>

---
</details>
<details>
<summary>chat_history [count] · 设置对拥有一定数量的聊天记录的用户添加白名单（触发验证的信息不计算在内）</summary>

>

用法：<code>,pmcaptcha chat_history [count]</code>
设置对拥有一定数量的聊天记录的用户添加白名单（触发验证的信息不计算在内）

使用 <code>,pmcaptcha his -1</code> 重置设置



<b>请注意，由于 Telegram 内部限制，信息获取有可能会不完整，请不要设置过大的数值</b>


参数:

(<i>可选</i> ) <code>count</code> - 聊天记录数量

别名/快捷命令: <code>his</code>, <code>history</code>

---
</details>
<details>
<summary>initiative [toggle] · 设置对主动进行对话的用户添加白名单，默认为 <code>N</code></summary>

>

用法：<code>,pmcaptcha initiative [toggle]</code>
设置对主动进行对话的用户添加白名单，默认为 <code>N</code>


参数:

(<i>可选</i> ) <code>toggle</code> - 开关 (y / n)

---
</details>
<details>
<summary>silent [toggle] · 减少信息发送，默认为 <code>N</code></summary>

>

用法：<code>,pmcaptcha silent [toggle]</code>
减少信息发送，默认为 <code>N</code>

开启后，封禁、验证成功提示（包括欢迎信息）信息将不会发送

（并不会影响到 <code>log</code> 发送）


参数:

(<i>可选</i> ) <code>toggle</code> - 开关 (y / n)

别名/快捷命令: <code>quiet</code>

---
</details>
<details>
<summary>flood [limit] · 设置一分钟内超过 <code>n</code> 人开启轰炸检测机制，默认为 <code>50</code> 人</summary>

>

用法：<code>,pmcaptcha flood [limit]</code>
设置一分钟内超过 <code>n</code> 人开启轰炸检测机制，默认为 <code>50</code> 人

此机制会在用户被轰炸时启用，持续 <code>5</code> 分钟，假如有用户继续进行私聊计时将会重置



当轰炸开始时，<code>PMCaptcha</code> 将会启动以下一系列机制

- 强制开启自动归档（无论是否 <code>Telegram Premium</code> 用户都会尝试开启）

- 不向用户发送 <code>CAPTCHA</code> 挑战

- 继上面的机制，记录未发送 <code>CAPTCHA</code> 的用户 ID

- （用户可选）创建临时频道，并把用户名转移到创建的频道上 【默认关闭】



轰炸结束后，如果用户名已转移到频道上，将恢复用户名，并删除频道

并对记录收集机器人发送轰炸的<code>用户数量</code>、<code>轰炸开始时间</code>、<code>轰炸结束时间</code>、<code>轰炸时长</code>（由于不存在隐私问题，此操作为强制性）



请参阅 <code>,pmcaptcha h flood_username</code> 了解更多有关创建临时频道的机制

请参阅 <code>,pmcaptcha h flood_act</code> 查看轰炸结束后的处理方式


参数:

(<i>可选</i> ) <code>limit</code> - 人数限制

别名/快捷命令: <code>boom</code>

---
</details>
<details>
<summary>flood_username [toggle] · 设置是否在轰炸时启用“转移用户名到临时频道”机制（如有用户名）</summary>

>

用法：<code>,pmcaptcha flood_username [toggle]</code>
设置是否在轰炸时启用“转移用户名到临时频道”机制（如有用户名）

将此机制分开出来的原因是此功能有可能会被抢注用户名<i>(虽然经测试临时取消用户名并不会出现此问题)</i>

但为了万一依然分开出来作为一个选项了



启用后，在轰炸机制开启时，会进行以下操作

- 创建临时频道

- （如创建成功）清空用户名，设置用户名为临时频道，并在频道简介设置正在受到轰炸提示

- （如设置失败）恢复用户名，删除频道


参数:

(<i>可选</i> ) <code>toggle</code> - 开关 (y / n)

别名/快捷命令: <code>boom_username</code>

---
</details>
<details>
<summary>flood_act [action] · 设置轰炸结束后进行的处理方式，默认为 <code>none</code></summary>

>

用法：<code>,pmcaptcha flood_act [action]</code>
设置轰炸结束后进行的处理方式，默认为 <code>none</code>

可用的处理方式如下：

- <code>asis</code> | 与验证失败的处理方式一致，但不会进行验证失败通知

- <code>captcha</code> | 对每个用户进行 <code>CAPTCHA</code> 挑战

- <code>none</code> | 不进行任何操作


参数:

(<i>可选</i> ) <code>action</code> - 处理方式

别名/快捷命令: <code>boom_act</code>

---
</details>
<details>
<summary>custom_rule &lt;rule&gt; · 用户自定义过滤规则，返回<code>True</code>为白名单，否则继续执行下面的规则</summary>

>

用法：<code>,pmcaptcha custom_rule &lt;rule&gt;</code>
用户自定义过滤规则，返回<code>True</code>为白名单，否则继续执行下面的规则

使用 <code>,pmcaptcha custom_rule -c</code> 可删除规则



注意事项：

- 返回<code>True</code>并不代表添加到白名单，只是停止继续执行规则

- 规则发送错误默认返回<code>False</code>（继续执行规则），并透过<code>log</code>输出错误信息



可用参数：

- <code>msg</code> | 触发验证的信息

- <code>text</code> | 触发验证的信息的文本，永远不为<code>None</code>

- <code>user</code> | 用户

- <code>me</code> | 机器人用户（自己）



范例：

<code>text == "BYPASS"</code>



解释：

当文字为“BYPASS”时，认为是白名单用户，不继续执行规则


参数:

<code>rule</code> - 规则

---
</details>
<details>
<summary>collect_logs [toggle] · 查看或设置是否允许 <code>PMCaptcha</code> 收集验证错误相关信息以帮助改进</summary>

>

用法：<code>,pmcaptcha collect_logs [toggle]</code>
查看或设置是否允许 <code>PMCaptcha</code> 收集验证错误相关信息以帮助改进

默认为 <code>Y</code>，收集的信息包括被验证者的信息以及未通过验证的信息记录


参数:

(<i>可选</i> ) <code>toggle</code> - 开关 (y / n)

别名/快捷命令: <code>collect</code>, <code>log</code>

---
</details>
<details>
<summary>change_type [type] · 切换验证码类型，默认为 <code>math</code></summary>

>

用法：<code>,pmcaptcha change_type [type]</code>
切换验证码类型，默认为 <code>math</code>

验证码类型如下：

- <code>math</code> | 计算验证

- <code>img</code> | 图像辨识验证

- <code>sticker</code> | 贴纸验证（发送贴纸即可）



<b>注意：如果图像验证不能使用将回退到计算验证</b>


参数:

(<i>可选</i> ) <code>type</code> - 验证码类型

别名/快捷命令: <code>type</code>, <code>typ</code>

---
</details>
<details>
<summary>change_img_type [type] · 切换图像辨识使用接口，默认为 <code>func</code></summary>

>

用法：<code>,pmcaptcha change_img_type [type]</code>
切换图像辨识使用接口，默认为 <code>func</code>

目前可用的接口：

- <code>func</code> (<i>ArkLabs funCaptcha</i> )

- <code>github</code> (<i>GitHub 螺旋星系</i> )

- <code>rec</code> (<i>Google reCAPTCHA</i> )



请注意， <code>reCAPTCHA</code> 难度相比前两个<a href="https://t.me/c/1441461877/958395">高出不少</a>，

因此验证码系统会在尝试过多后提供 <code>funCaptcha</code> 接口让用户选择


参数:

(<i>可选</i> ) <code>type</code> - 验证码类型

别名/快捷命令: <code>img_type</code>, <code>img_typ</code>

---
</details>
<details>
<summary>img_retry_chance [number] · 图形验证码最大可重试次数，默认为 <code>3</code></summary>

>

用法：<code>,pmcaptcha img_retry_chance [number]</code>
图形验证码最大可重试次数，默认为 <code>3</code>


参数:

(<i>可选</i> ) <code>number</code> - 重试次数

别名/快捷命令: <code>img_re</code>

---
</details>

# 验证方式

<table>
  <tr>
    <th>计算</th>
    <th>贴纸</th>
  </tr>
  <tr>
    <th><img src="https://user-images.githubusercontent.com/100821827/177062976-bcdf3977-216c-436b-be77-e472cc822e36.png"/></th>
    <th><img src="https://user-images.githubusercontent.com/100821827/177063193-e5e6577a-b40b-49b8-a03a-bf5d7a4ca0d8.png"/></th>
  </tr>
</table>

## 图片辨识

<table>
  <tr>
    <th>reCAPTCHA</th>
    <th>FunCaptcha (GitHub)</th>
    <th>FunCaptcha (Original)</th>
  </tr>
  <tr>
    <th><img src="https://user-images.githubusercontent.com/100821827/177063382-b69287cc-829a-49f5-bb0c-fde720618fe2.png"/></th>
    <th><img src="https://user-images.githubusercontent.com/100821827/177063247-2b7c76b1-5bae-4f47-850f-f30a8ce19497.png"/></th>
    <th><img src="https://user-images.githubusercontent.com/100821827/177063364-01074001-afb0-47e9-a479-13b9bfc32542.png"/></th>
  </tr>
</table>

