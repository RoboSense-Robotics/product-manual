# product-manual

RoboSense 公司产品手册（MkDocs Material），部署于 GitHub Pages

## 技术栈

| 类别 | 技术 |
| --- | --- |
| 文档框架 | [MkDocs](https://www.mkdocs.org/) + [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) |
| 多语言 | [mkdocs-static-i18n](https://github.com/ultrabug/mkdocs-static-i18n)（`docs/zh/`、`docs/en/`） |
| Markdown 扩展 | `admonition`、`pymdownx.details`、`pymdownx.snippets`、`pymdownx.superfences`（含 Mermaid）、`pymdownx.arithmatex`、`attr_list`、`md_in_html` |
| 公式 | MathJax 3（CDN） |
| 样式 | `docs/stylesheets/extra.css`（表格、图片、品牌色等） |
| 字体 | Noto Sans SC / Roboto（正文）、Roboto Mono（代码） |
| 部署 | GitHub Actions → GitHub Pages（`site_url` 子路径 `/product-manual/`） |
| 运行环境 | Python 3.x |

## 本地预览

```bash
python -m venv .venv
source .venv/bin/activate
pip install mkdocs-material mkdocs-static-i18n
mkdocs serve
```

浏览器打开终端提示的地址（含 `/product-manual/` 子路径）

## 用户级 systemctl 常驻预览

适合本机后台常驻 `mkdocs serve`，无需 root。先完成上一节的虚拟环境与依赖安装。

创建 `~/.config/systemd/user/product-manual.service`：

```ini
[Unit]
Description=RoboSense product-manual (MkDocs)
After=network.target

[Service]
Type=simple
WorkingDirectory=/home/sti/Github/product-manual
ExecStart=/home/sti/Github/product-manual/.venv/bin/mkdocs serve --dev-addr=0.0.0.0:8000
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
```

将路径中的用户名与仓库目录按本机实际路径修改后执行：

```bash
systemctl --user daemon-reload
systemctl --user enable --now product-manual
systemctl --user status product-manual
```

常用命令：

```bash
systemctl --user restart product-manual
systemctl --user stop product-manual
journalctl --user -u product-manual -f
```

用户级服务默认在未登录时不运行。若需开机无登录也启动：

```bash
loginctl enable-linger $USER
```

## 添加文档

1. 在 `docs/zh/`、`docs/en/` 下各新增同名 `.md`（如 `EM4.md`）
2. 在 `mkdocs.yml` 的 `nav` 中按平台分类登记（EM / E / R）
3. 在 `docs/zh/index.md`、`docs/en/index.md` 对应平台章节补充链接

## 插入本地图片

图片放在 `docs/assets/<产品>/`（小写简称），与手册一并发布。示例：`docs/assets/em4/`

| 目录 | 对应手册 |
| --- | --- |
| `docs/assets/em4/` | `docs/zh/EM4.md` |
| `docs/assets/<产品>/` | 其他产品同理 |

在 `docs/` 下的 Markdown 中引用（路径相对于该 `.md` 文件）：

```markdown
![图 1 示意图](assets/em4/example.png)
```

表格单元格内：`![](assets/em4/wire-harness.jpg)`。本地用 `mkdocs serve` 确认显示。

**单独一行**的 `![](assets/...)` 会在页面中**水平居中**，默认最大宽度约 360px（见 `extra.css`）。

### 控制图片缩放

`mkdocs.yml` 已启用 `attr_list`，可在图片后加 **class** 或 **width**（须在 `mkdocs serve` 中预览）：

```markdown
![](assets/em4/end.jpg){: .manual-img--lg }
```

| class | 最大宽度（约） |
| --- | --- |
| `manual-img--sm` | 200px |
| `manual-img--md` | 360px（与默认单行图一致） |
| `manual-img--lg` | 560px |
| `manual-img--xl` | 720px |
| `manual-img--full` | 100% 正文宽 |

指定像素宽度（高度按比例缩放）：

```markdown
![](assets/em4/end.jpg){ width="480" }
```

图下居中标题：

```
![](assets/em4/4.4.jpg)
<p align="center" style="font-size: 0.9em; color: gray;">示意图</p>
```

注意：不要用以 `/` 开头的绝对路径（GitHub Pages 在 `/product-manual/` 子路径下会 404）

## 语义化提示框（Admonitions）

`mkdocs.yml` 已启用 `admonition` 与 `pymdownx.details`，可在手册中用带颜色与图标的提示框突出**警告、重要说明、操作提示**等，替代纯加粗段落或列表。

须在 `mkdocs serve` 的浏览器中预览；IDE 自带 Markdown 预览**不会**渲染提示框样式。

### 固定展开

以 `!!!` 开头，第二行起正文**缩进 4 个空格**（或 1 个 Tab）：

```markdown
!!! warning "警告"
    使用过程应严格遵守，否则可能导致轻微伤害或财产损失。

!!! info "重要"
    使用过程应遵守，否则可能导致产品受损。

!!! tip "提示"
    使用过程应足够重视，以发挥产品最大价值。
```

### 默认折叠

以 `???` 开头，适合篇幅较长的补充说明；点击标题展开。若需**默认展开**，改用 `???+`：

```markdown
??? note "可折叠说明"
    较长的补充说明……
```

### 常用类型

| 前缀 | 典型用途 |
| --- | --- |
| `warning` | 警告、安全须知 |
| `danger` | 严重危险、禁止操作 |
| `info` | 重要信息 |
| `tip` | 使用技巧、建议 |
| `note` | 一般补充说明 |

标题引号内可自定义中文，例如 `!!! warning "请按以下要求，规范使用本产品"`。

### 参考示例

- `docs/zh/EM4.md` → **1.2 使用规范**、**1.3 违规操作**（正文来自 `docs/snippets/safety-reminder.md`）

## 文本片段复用（Snippets）

多本手册中常出现相同段落（如安全提示、法律声明）。请把可复用内容放在 `docs/snippets/`，在手册里用 **include** 引用，避免复制粘贴后难以统一修改。

`mkdocs.yml` 已启用 `pymdownx.snippets`，检索路径为 `docs/`。

### 写法

在手册 Markdown 中单独一行写入（路径相对于 `docs/`）：

```markdown
--8<-- "snippets/safety-reminder.md"
```

构建时 MkDocs 会把片段文件**原样插入**当前位置，Admonitions、图片、表格等语法与写在手册里相同。

### 路径与图片

- 片段内图片路径仍相对于 `docs/`，与引用它的手册一致，例如 `![](assets/em4/1.5-1.jpg)`。
- 若 EMX 与 EM4 共用法律声明但图片不同，可拆成 `shared/legal-notice.md` + 各产品单独的小节片段。

### 截取片段中的部分行（可选）

只引用某几行时，在路径后加 `:起始行:结束行`（行号从 1 起算）：

```markdown
--8<-- "snippets/safety-reminder.md:1:14"
```

### 参考示例

- 片段：`docs/snippets/safety-reminder.md`
- 引用：`docs/zh/EM4.md` → **1 安全提示**

## 表题 + 居中灰表头数据表

适用于 FOV、简要参数对照等**行数不多、列数 2～4 列**的表格，版式与 PDF 手册中的「表1、表2」一致：表题居中、表格整体居中、表头灰底加粗、单元格文字居中、带边框。

样式定义在 `docs/stylesheets/extra.css`（`manual-table-caption`、`manual-table-wrap`）。表格外层用 `<div markdown="1">` 包裹（依赖 `mkdocs.yml` 中的 `md_in_html`）。

**不要**在表格后写 `{: .manual-data-table }`：会被当成表格多出一行，页面上出现 `{:` 字样。

### 写法模板

```markdown
正文说明文字……

<p class="manual-table-caption">表1 EM4-T FOV</p>

<div class="manual-table-wrap" markdown="1">

| 规格 | 水平方向 | 垂直方向 |
| --- | --- | --- |
| 120° × 25° FOV | -60° ~ +60° | -12.5° ~ +12.5° |

</div>
```

要点：

- **表题**：`<p class="manual-table-caption">表X …</p>`
- **表格**：写在 `manual-table-wrap` 的 div 内，前后各空一行；`markdown="1"` 不可省略
- **预览**：须在 `mkdocs serve` 的浏览器中查看；IDE 自带 Markdown 预览**不会**应用 `extra.css`

### 参考示例

`docs/zh/EM4.md` → **2.3 FOV 分布** →「表1 EM4-T FOV」；**2.4 规格参数** →「表2 相关参数规格」（`manual-spec-grid-table` + `spec-footnotes`）。

### 与其它表格样式的区别

| 样式类 / 写法 | 适用场景 |
| --- | --- |
| `manual-table-wrap` | 表题 + 居中小表（本节） |
| `manual-spec-grid-table` | 规格参数分栏表（节标题 + 四列，见 EM4 **2.4 表2**） |
| `packet-def-table` | 协议字段、寄存器定义（多列、可 rowspan） |
| `product-protocol-table` | 产品协议一览（MSOP 合并行；见 EM4 **4.3 表7**，配合 `packet-def-table`） |
| `msop-data-table` | MSOP / point data 字段定义（双行表头可 `colspan`；见 EM4 **表8～表11**，配合 `packet-def-table`） |
| `compression-block-table` | 压缩块结构（12 列 `colspan`；见 EM4 **表12**，须外包 `manual-table-scroll-wrap` 防越界） |
| `difop-packet-table` | DIFOP 字段表（分组 `rowspan`；见 EM4 **表13、表14**，须外包 `manual-table-scroll-wrap`） |
| `fault-troubleshoot-table` | 故障排查两列表（见 EM4 **表15**） |
| `connector-pin-table` | 接插件引脚定义（标题行 + 型号 `rowspan`；见 EM4 **附录 A**） |
| `wire-harness-table` | 线束说明（含合并单元格，HTML 表格；见 EM4 **3.1.1 表4**） |

