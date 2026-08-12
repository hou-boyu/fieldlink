# 设计系统规格

本文件是 `assets/template.html` 的组件规格说明。新文档直接复用这些值，不要"大概接近"。

## 1. 设计令牌

浅色为默认主题；深色令牌通过两条路径生效——系统偏好（`@media(prefers-color-scheme:dark)` + `:root:not([data-theme="light"])`）或手动锁定（`:root[data-theme="dark"]`）。**所有组件只允许引用令牌，禁止写死颜色**，否则深色模式漏色。

```css
:root{  /* 浅色（默认） */
  --ink:#1d1d1f; --sub:#6e6e73; --muted:#86868b;
  --hair:#e0e0e0; --hair-soft:#f0f0f0;
  --accent:#0066cc; --accent-hover:#0071e3;
  --canvas:#ffffff; --pearl:#f5f5f7; --card:#ffffff;
  --warn-bg:#fff8e6; --warn-ink:#8a5a00;
  --code-ink:#343437; --sx-cm:#707f8c; --sx-k:#ad3da4; --sx-s:#d12f1b; --sx-n:#0f68a0;
  --hl-bg:#fde68a; --hl-ink:#7c4a03; --ring:rgba(0,102,204,.25);
  --sans:"SF Pro Display","SF Pro Text",-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",system-ui,sans-serif;
  --mono:"SF Mono",ui-monospace,Menlo,Consolas,monospace;
  --ease:cubic-bezier(.16,1,.3,1);
  color-scheme:light;
}
/* 深色（同一组值写两处：手动锁定 + 跟随系统） */
:root[data-theme="dark"]{
  --ink:#f2f2f4; --sub:#a6a6ad; --muted:#84848c; --hair:#38383d; --hair-soft:#2b2b30;
  --accent:#3f9bff; --accent-hover:#66b0ff; --canvas:#151517; --pearl:#202024; --card:#26262a;
  --warn-bg:#332a12; --warn-ink:#e6c37a;
  --code-ink:#d6d6dc; --sx-cm:#8a929c; --sx-k:#d8a6f0; --sx-s:#ff9e9e; --sx-n:#7cbdff;
  --hl-bg:#57470f; --hl-ink:#ffd97a; --ring:rgba(63,155,255,.35);
  color-scheme:dark;
}
body{letter-spacing:-.01em;-webkit-font-smoothing:antialiased;line-height:1.55}
html{scroll-behavior:smooth;scroll-padding-top:88px}
```

令牌语义：`--card` 是卡面/胶囊/片段的表面色（浅色下即白）；`--code-ink` 代码正文；`--sx-*` 语法四色（注释/关键字/字符串/键名）；`--hl-*` 联动高亮；`--ring` 悬停描边。

- 焦点态：`:focus-visible{outline:2px solid var(--accent);outline-offset:3px;border-radius:8px}`
- 顶栏占位：`.topnav-space{height:64px}`，用于接入方的全局固定顶栏；无固定顶栏时删除，并把 `scroll-padding-top` 调至约 24px

## 2. 版式

```css
.layout{max-width:1340px;margin:0 auto;padding:0 24px 100px;
  display:grid;grid-template-columns:200px minmax(0,1fr);gap:48px}
@media(max-width:900px){.layout{display:block}}   /* 目录隐藏 */
section{margin-top:64px;scroll-margin-top:88px}
```

- h1 `clamp(34px,4.6vw,46px)` w600 ls-.026em；h2 `clamp(26px,3.2vw,34px)`；h3 20px
- h2 里的参数芯片：`.pname{font-family:var(--mono);font-size:.62em;background:var(--pearl);border-radius:9px;padding:2px 12px}`
- 段落文本**不设 max-width ch 上限**（双栏内由列宽自然约束）
- 行内代码 `.ic{font-family:var(--mono);font-size:.9em;background:var(--pearl);border-radius:5px;padding:0 6px}`——**无边框**；琥珀提示条内用 `background:#f6ecd2` 变体

## 3. 目录（TOC）

```css
.toc{position:sticky;top:88px;align-self:start;padding-top:44px}
.toc a{display:block;font-size:13px;color:var(--sub);padding:6px 0 6px 14px;
  border-left:2px solid var(--hair-soft)}
.toc a.on{color:var(--accent);border-left-color:var(--accent);font-weight:500}
.toc a.lv2{padding-left:28px;font-size:12.5px}   /* 二级条目 */
```

## 4. 双栏 duo（参数左 / 示例右吸附）

```css
.duo{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:28px;
  align-items:start;margin-top:4px}          /* align-items:start 必须有，否则 sticky 失效 */
.duo-r{min-width:0;position:sticky;top:88px}
.duo-r .code pre{max-height:calc(100vh - 210px)}  /* 吸附时完整可见，内部自滚 */
.duo-r .snips{max-height:calc(100vh - 210px);overflow:auto}
@media(max-width:1080px){.duo{display:block}.duo-r{position:static}}
```

## 5. 参数列表（Stripe 式）

```css
.params{margin-top:20px;border-top:1px solid var(--hair)}
.param{padding:16px 2px;border-bottom:1px solid var(--hair-soft)}
.p-name{font-family:var(--mono);font-size:14px;font-weight:650;cursor:default;
  border-radius:5px;padding:0 4px;margin-left:-4px}
.p-name:hover{background:var(--pearl);color:var(--accent)}   /* 联动高亮的可交互暗示 */
.p-type{font-family:var(--mono);font-size:12px;color:var(--muted)}
.p-desc{font-size:14px;color:var(--sub);margin-top:6px;line-height:1.65}
```

### 二级参数折叠（胶囊式，禁止灰横幅）

```html
<details class="children">
  <summary><span class="pm"></span><span class="wc">展开 jsonObject 的 7 个子参数</span><span class="wo">收起子参数</span></summary>
  <div class="children-body"> …若干 .param… </div>
</details>
```
```css
details.children>summary{list-style:none;display:inline-flex;align-items:center;gap:7px;
  padding:6px 14px;border:1px solid var(--hair);border-radius:999px;font-size:12.5px;
  color:var(--sub);background:#fff;width:fit-content;cursor:pointer}
details.children>summary:hover{color:var(--accent);border-color:var(--accent)}
details.children>summary .pm::before{content:"+"}
details.children[open]>summary .pm::before{content:"−"}
details.children[open]>summary .wc,details.children:not([open])>summary .wo{display:none}
.children-body{margin-top:10px;padding:2px 16px 6px;border:1px solid var(--hair-soft);
  border-radius:12px;background:#fff;animation:childIn .35s var(--ease)}
```
文案格式固定：`展开 <父名> 的 N 个子参数` / `收起子参数`；枚举用 `查看 N 个枚举值` / `收起枚举值`（class `efold`，同款样式）。

## 6. 枚举/取值对照（左芯片右描述）

```css
.enum .er{display:grid;grid-template-columns:150px minmax(0,1fr);gap:14px;
  align-items:start;padding:9px 2px;border-bottom:1px solid var(--hair-soft)}
.enum .er:last-child{border-bottom:0}
.enum .ek{justify-self:start;font-family:var(--mono);font-size:12px;font-weight:600;
  background:var(--pearl);border-radius:6px;padding:2px 9px;margin-top:1px}
.enum .ev{font-size:13px;color:var(--sub);line-height:1.6}
@media(max-width:640px){.enum .er{grid-template-columns:1fr;gap:4px}}
```
左列宽按内容 150–170px（大字版 190px 左右）。**无外框、无格子底色**——只有细分隔线。

## 7. 代码块（浅色，禁黑终端）

```css
.code{margin-top:20px;background:var(--pearl);border-radius:16px;overflow:hidden}
.code-head{display:flex;align-items:center;gap:8px;padding:10px 16px;border-bottom:1px solid var(--hair)}
.code-title{font-family:var(--mono);font-size:11.5px;color:var(--muted);margin-right:auto}
/* margin-right:auto 保证复制按钮永远贴右，不随折行按钮显隐移动 */
.code pre{padding:16px 18px;font-size:12.5px;line-height:1.7;color:#343437;max-height:460px;overflow:auto}
.code pre.wrap{white-space:pre-wrap;word-break:break-all}
```

语法配色（浅色主题取值如下，深色主题经由令牌自动切换；**选择器要同时覆盖 .code pre 和 .snip pre**）：

```css
.code pre .cm,.snip pre .cm{color:#707f8c}   /* 注释 */
.code pre .k,.snip pre .k{color:#ad3da4}     /* 关键字/数字/布尔 */
.code pre .s,.snip pre .s{color:#d12f1b}     /* 字符串 */
.code pre .n,.snip pre .n{color:#0f68a0}     /* 键名/标识符 */
```
着色规则：JSON token 正则逐个染；带冒号后缀的字符串是键（n），否则是值（s）；SSE 行的 `data:` 前缀染注释灰。

## 8. 片段面板 .snips（逐条复制的配置示例）

```html
<div class="snips ap">
  <div class="snips-head"><span class="snips-title">提醒策略配置示例 · 点击任一片段复制</span></div>
  <div class="sgroup">
    <div class="sg-title">pro 套餐<span class="sg-sub">默认开启提醒</span></div>
    <div class="snip"><div class="lb">开启提醒（指定提前量，单位分钟）</div>
      <pre>{ <span class="n">"type"</span>: <span class="s">"enabled"</span>, <span class="n">"leadMinutes"</span>: <span class="k">30</span> }</pre></div>
  </div>
  <div class="snips-foot">leadMinutes 建议 5 – 1440；超出范围按边界值处理。</div>
</div>
```

要点：
- 组标题 `.sg-title` = 分组名，`.sg-sub` = 该组的默认行为（全篇用同一套"默认开启 X / 默认关闭 X"口径）
- `.lb` 标签 = 动词短语，说明"这条做什么"
- 复制内容 = **可直接粘贴的最小单元**（如不带外层键名的纯对象）；点击 pre 复制，toast 回显首行
- 复制图标：mask-image 线性 SVG，`opacity:0` hover 浮现变蓝；多行块 `top:9px`，单行块（JS 检测无 `\n` 加 `.one`）`top:50%;transform:translateY(-50%)`；pre 加 `padding-right:34px` 防压字
- `.snips-head` 在面板内 sticky（`position:sticky;top:0`）

## 9. 提示框

```css
.note{margin-top:18px;background:var(--pearl);border-radius:14px;padding:15px 18px;
  font-size:14px;color:var(--sub);line-height:1.68}
.note.warn{background:var(--warn-bg);color:var(--warn-ink)}
.note ul{margin:8px 0 10px 18px}
.note li{margin-top:7px;line-height:1.7}    /* 行距曾被指出过小，保持这个值 */
```
用途：`.note` 补充说明/取舍；`.note.warn` 风险症状、高频事故（标题如「两个高频事故」）。

## 10. 视图开关 + 大字版规格

- 开关 `.opt` 胶囊放正文右上（`.view-opts`，在 h1 之上），按下态蓝底白字，`aria-pressed`
- 大字版 = **约 +30% 且含标题**：h1→clamp(42,5.4vw,56) h2→clamp(32,3.8vw,42) h3→26；描述 18、枚举描述 17、代码 15.5/1.75、note 18、目录 16。枚举左列同步加宽。经验：只放大 10% 左右的"大字版"体感不明显，标题不跟着放大会头轻脚重。
- 全宽版：`.layout{max-width:none;padding:0 36px}`
- localStorage key 按文档取名（模板为 `fieldlinkView`），try/catch 降级；切换后必须重跑 updateWrapButtons() 和 spy()

## 11. 其他组件

- Host 卡：珍珠底卡片，`.hl::before` 圆点（`.host.prod` 生产绿 / `.host.test` 测试黄），标签文案固定为「生产环境」「测试环境」，域名点击复制。演示第三方 API 若无公开测试 Host，可用 `api-test.example.com` 等示意地址并在文案中标明。
- 端点条：`.method` POST 蓝底白字圆角徽标 + mono URL（点击复制）+ 右侧复制胶囊
- 步骤列表：`ol.steps` 圆片序号（26px 珍珠底），关键量加粗
