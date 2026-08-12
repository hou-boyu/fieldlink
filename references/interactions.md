# 交互实现要点与坑

全部原生实现（无框架、无外部脚本），IIFE + "use strict"。每个交互都要过 `prefers-reduced-motion` 检查。

## 1. TOC scrollspy（踩过坑，用这个算法）

**错误做法**：`el.offsetTop <= scrollY + 120`（标题过顶才高亮）——与实际阅读位置不符，且短末节永远高亮不到。

**正确做法**：
```js
function spy(){
  var refY = (window.innerHeight||document.documentElement.clientHeight) * 0.35; // 视口 35% 参考线
  var cur = ids[0];
  ids.forEach(function(id){
    var el = document.getElementById(id);
    if(el && el.getBoundingClientRect().top <= refY) cur = id;
  });
  var doc = document.documentElement;                       // 触底兜底：短末节
  if(window.innerHeight + window.scrollY >= doc.scrollHeight - 4) cur = ids[ids.length-1];
  ids.forEach(function(id){ links[id].classList.toggle("on", id===cur); });
}
```
scroll 监听用 rAF 节流（tick 标志位）。锚点跳转依赖 `html{scroll-padding-top:88px}` + `section{scroll-margin-top:88px}`。

## 2. 双栏吸附（sticky）

- `.duo{align-items:start}` 是命门：grid 子项默认 stretch，右栏被拉到整行高就没有吸附空间了。
- 吸附高度控制：右侧代码 `max-height:calc(100vh - 210px)` 内部自滚，保证吸附时整块可见。
- **层叠上下文陷阱**：`animation-fill-mode:forwards` 会给元素建立层叠上下文，DOM 靠后的兄弟会盖住前面元素里 z-index 再高的下拉/弹层。解法：给弹层的祖先显式 `position:relative;z-index:80`，被盖元素 `z-index:1`。

## 3. 悬停参数名 → 示例字段高亮

- 绑定在 `.p-name` 上（不要绑 .param，嵌套参数会冒泡触发父级）。
- 匹配：`'"'+name+'"' === span.n 的 textContent`，作用域限定在**同一个 .duo** 内的 `.duo-r pre`，多处命中全部加 `.hl`。
- 高亮样式：`background:#fde68a;color:#7c4a03;border-radius:4px;box-shadow:0 0 0 2px #fde68a`。
- 首个命中处若在 pre 可视区外：**只滚 pre 不动页面**——手算 getBoundingClientRect 差值后 `pre.scrollTo({behavior: REDUCE?"auto":"smooth"})`，横纵向都处理。不要用 `scrollIntoView`（会连页面一起滚）。

## 4. 折行开关（按需出现）

```js
function updateWrapButtons(){
  document.querySelectorAll(".code").forEach(function(block){
    var wbtn=block.querySelector(".code-wrap"), pre=block.querySelector("pre");
    if(!wbtn||!pre) return;
    if(pre.classList.contains("wrap")){ wbtn.style.display=""; return; } // 已折行保留按钮以便还原
    wbtn.style.display = (pre.scrollWidth > pre.clientWidth + 1) ? "" : "none";
  });
}
```
触发时机：初始 + `resize`（rAF 节流）+ `load`（字体加载后度量会变）+ 视图开关切换后。
按钮态：`.on` 蓝底白字 + `aria-pressed`。折行样式 `pre.wrap{white-space:pre-wrap;word-break:break-all}`。

**布局坑**：把"推到右侧"的 `margin-left:auto` 放在折行按钮上，按钮隐藏时复制按钮会跳位。正确：`.code-title{margin-right:auto}`，两个按钮永远贴右。

## 5. 点击复制（统一封装）

```js
function copyText(text){
  if(navigator.clipboard && window.isSecureContext){ return navigator.clipboard.writeText(text); }
  /* execCommand 降级：隐藏 textarea select + copy */
}
```
- 所有复制都 toast 回显（复制了什么，长内容截 40 字 + " …"）。
- toast：底部居中深色毛玻璃胶囊，2s 自动消失，`pointer-events:none`。
- 复制目标：命令芯片 / 域名 / 端点 URL / 整块代码（textContent 自动去标签）/ 单条片段。

## 6. 片段复制图标（单行居中、多行右上）

```js
if(pre.textContent.trim().indexOf("\n")===-1) pre.classList.add("one");
```
```css
.snip pre::after{content:"";position:absolute;right:10px;top:9px;width:14px;height:14px;
  background:var(--muted);-webkit-mask:url("data:image/svg+xml,…复制图标…") center/contain no-repeat;
  opacity:0}
.snip pre.one::after{top:50%;transform:translateY(-50%)}
.snip pre:hover::after{opacity:1;background:var(--accent)}
```
图标用 mask + background-color 实现变色（不能直接给 ::after 塞 SVG 换色）。

## 7. 滚动渐显

```js
var io=new IntersectionObserver(cb,{threshold:.15,rootMargin:"0px 0px -8% 0px"});
```
- 目标元素统一加 `.ap`（初始 opacity:0 translateY(20px)，.in 复位，transition .7–.8s var(--ease)）。
- **首屏补挂**：observe 之后立刻手动检查 `rect.top < vh*0.92` 的元素直接 `.in`，避免首屏空白等待。
- 组内错峰：同组元素按索引设 `transitionDelay = step*i`（卡片 70–110ms、折叠组 60ms、标签 30ms）。
- reduce-motion：媒体查询里把 .ap 与全部 hero 动画 `opacity:1!important;transform:none!important;animation:none!important`。

## 8. 外观切换（自动 / 浅色 / 深色）

- 三态循环按钮：`auto → light → dark → auto`；auto 移除 `data-theme` 属性交还给系统媒体查询，锁定态设 `data-theme="light|dark"`。
- **防闪烁**：在 `<head>` 内、CSS 之后放一段极小的同步脚本，首帧前从 localStorage 恢复锁定主题——否则"系统浅色 + 用户锁深色"会先白一下再变黑。
- 主题值与其他视图偏好存同一个 prefs 对象（`{large, wide, theme}`），同一 key、同一 try/catch 降级。
- `<meta name="color-scheme" content="light dark">` + 令牌块里的 `color-scheme`，让滚动条与表单控件跟随主题。

## 9. 视图开关持久化

```js
var PREF_KEY="fieldlinkView";   // 每份文档独立 key
try{ localStorage... }catch(e){ /* 静默降级为会话内 */ }
```
apply() 同步三处：body class、按钮 .on、aria-pressed。切换后重跑 updateWrapButtons() + spy()。

## 10. 交付前自检清单

- [ ] `<style>`/`</style>`、`<script>`/`</script>` 各恰好 1 对
- [ ] script 内 `{}` 与 `()` 计数相等
- [ ] `<div` 计数 == `</div>` 计数；`<details` == `</details>`；着色 `<span` == `</span>`
- [ ] 原文关键内容全部在场（对源材料逐关键词 assert）
- [ ] 无草稿/内部备注残留、无 emoji 图标（图标统一线性 SVG）
- [ ] 品牌名标准大写/代码字面量小写、单位写法统一（如 `64k tokens`）、同一概念全篇一套措辞
- [ ] 折行按钮只出现在溢出块；复制按钮位置不随折行按钮显隐移动
- [ ] reduce-motion 下所有动画关闭；键盘可达（details/summary 原生、focus-visible）
- [ ] 深色模式逐屏走查：无写死颜色漏网（全局搜 `#fff`、`#343437` 等应仅存在于令牌定义中）；锁定深色后刷新无闪白
