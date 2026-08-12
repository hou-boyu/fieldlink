# FieldLink

单文件接口参考文档模板与 [Agent Skill](https://agentskills.io/specification)：零依赖、双栏布局，悬停参数名时右侧示例字段同步高亮。

*A single-file, zero-dependency API reference template and Agent Skill. Hover a parameter name to highlight the matching field in the example pane.*

## 特性

- **单文件零依赖**：一个 HTML 装下样式、交互与内容，无构建、无外部资源。
- **参数联动高亮（field link）**：悬停左侧参数名，右侧示例同名字段高亮，必要时仅在代码块内滚动定位。
- **双栏吸附**：参数在左、示例在右；示例随滚动钉在顶部。
- **粘性目录 + scrollspy**：以视口 35% 为阅读参考线，短末节触底兜底。
- **深色 / 大字 / 全宽**：外观跟随系统或手动锁定；选择保存在 localStorage。
- **按条复制的片段面板**、按需折行、胶囊式折叠、完整键盘可达与 `prefers-reduced-motion`。

## 作为 Agent Skill 使用

本仓库符合 Anthropic 发布的 Agent Skills 开放规范：

```text
fieldlink/
├── SKILL.md                 # 技能入口（name + description + 指令）
├── assets/template.html     # 可运行模板
├── references/              # 设计系统与交互规格
├── LICENSE
└── README.md
```

将整个目录安装到支持 Agent Skills 的客户端后，在「写接口文档 / API reference」类任务中，Agent 会按 `SKILL.md` 加载本规范并基于 `assets/template.html` 生成文档。

## 直接当模板用

1. 复制 [`assets/template.html`](assets/template.html)，替换标题、目录与正文；
2. 组件规格见 [`references/design-system.md`](references/design-system.md)；
3. 交互与交付自检见 [`references/interactions.md`](references/interactions.md)；
4. 无全局顶栏时可删掉 `.topnav-space`，并把 `scroll-padding-top` 调至约 24px。

页内以 Claude Messages API 为**演示内容**（非官方文档）；权威信息以官方为准。Host 卡片：**绿点 = 生产环境**，**黄点 = 测试环境**（示例中的测试 Host 为示意地址）。

## 组件一览

| 组件 | 说明 |
|---|---|
| 参数列表 | 等宽参数名 + 类型 + 描述，悬停联动示例高亮 |
| 双栏 duo | 说明左 / 示例右吸附，窄屏单列 |
| Host 卡 | 绿点生产 / 黄点测试，域名点击复制 |
| 胶囊折叠 | 二级参数、枚举默认收起 |
| 代码块 / 片段面板 | 语法配色、折行、整块或按条复制 |
| 视图开关 | 自动/浅色/深色、大字版、全宽版 |

## License

[MIT](LICENSE) © Jonathan
