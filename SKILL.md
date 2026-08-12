---
name: fieldlink
description: >-
  Build single-file API reference docs with dual-column param/example layout,
  hover-linked field highlighting, sticky TOC, dark/large/wide view modes, and
  zero dependencies. Use when creating or rewriting API reference pages,
  parameter guides, OpenAPI-style docs, or configuration docs that need
  side-by-side examples with field-name hover sync.
license: MIT
metadata:
  author: Jonathan
  version: "1.0"
---

# FieldLink

生成**单文件、零依赖**的接口参考文档：左侧参数说明、右侧可复制示例；悬停参数名时，示例中的同名字段同步高亮。

## 何时使用

- 用户要写 / 改 API 参考、参数指南、配置说明
- 需要双栏（说明 + 示例）、深色模式、大字版或全宽版
- 需要「悬停字段名 → 示例高亮」的可读性

## 工作流

1. **先读模板**：打开 [`assets/template.html`](assets/template.html)，它是完整可运行示例（含样式与交互脚本）。
2. **复制后改内容**：复制该文件，替换标题、目录、正文与示例；**不要拆成多文件**，保持单 HTML。
3. **严格按组件规格**：结构与 CSS 令牌见 [`references/design-system.md`](references/design-system.md)。新文档复用令牌与 class，禁止「大概接近」或写死颜色。
4. **交互按既有实现**：scrollspy、联动高亮、折行、复制、主题切换等见 [`references/interactions.md`](references/interactions.md)。优先复用模板脚本，勿重写算法。
5. **交付前自检**：完成 `references/interactions.md` 末尾清单。

## 核心规则

- **单文件零依赖**：样式、脚本、内容都在一个 HTML 内；无构建、无 CDN。
- **双栏 duo**：左参数 / 右示例；`.duo { align-items: start }` 必须保留，否则 sticky 失效。
- **联动高亮**：只绑 `.p-name`；在同一 `.duo` 内匹配 `span.n` 的 `"字段名"`；只滚 `pre`，不要用会带动页面的 `scrollIntoView`。
- **Host 色点**：`.host.prod` 绿点 = 生产环境；`.host.test` 黄点 = 测试环境。标签必须写「生产环境 / 测试环境」，不要用文档站冒充测试 Host。
- **折叠**：二级参数与枚举用文字胶囊（`details.children` / `efold`），禁止大色块横幅。
- **视图偏好**：`localStorage` key 用文档专属名（模板为 `fieldlinkView`）；主题切换含首帧防闪烁脚本。
- **可访问性**：尊重 `prefers-reduced-motion`；`details/summary` 与 `aria-pressed` 保持完整。

## 设计原则（写文案时）

- 左侧讲机制与取舍，右侧给默认可复制示例；信息不重复。
- 示例按「最小可粘贴单元」拆分（片段面板 `.snips`）。
- 给方向，不给必须照抄的「标准答案」。
- 并列内容必须真正并列，否则改为正文段落。

## 输出约定

- 默认输出**完整 HTML 文件**（可直接打开）。
- 中文产品文档可用中文；模板与 class 名保持英文。
- 若内容来自第三方 API，注明演示性质，并链到官方文档。
