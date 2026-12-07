# 架构图 HTML 模板

给用户看的架构图用这三个模板生成。每个模板都是一个自包含的 HTML 文件：CSS、JS、SVG 都在文件里，不联网、不加载 CDN、不调用外部 skill，用浏览器直接打开就能看。

| 模板 | 适合画什么 | 布局 |
|---|---|---|
| `flow.html` | 流程、调用链、数据流 | 横向分列 |
| `layered.html` | 分层架构、部署层次 | 纵向分层 |
| `sequence.html` | 多个参与者按时间顺序交互 | 时序图 |

## 生成步骤

1. A 在 `design.md` 的“架构图”一节写一个 JSON 数据对象（格式见下）。
2. 选一个模板，复制到 `<过程目录>/architecture.html`。不要把模板改坏；要改就改复制出来的文件。
3. 把复制出来的文件里 `const DIAGRAM = { ... };` 整个对象换成 `design.md` 里的数据。JSON 对象可以直接作为 JS 对象字面量使用（键名加引号或不加都可以）。
4. 用浏览器打开 `architecture.html`。页面顶部如果出现黄色“模板检查发现问题”，先修数据，再给用户看。
5. 把 `architecture.html` 的绝对路径给用户。

不要为了画图临时引入 Mermaid、archify 或别的外部工具。模板放不下时，精简节点、换一种模板，或者拆成两张图。

## 通用字段（flow / layered）

```json
{
  "title": "订单导出：改动涉及的模块",
  "subtitle": "箭头表示调用或数据流向；标签说明传递的内容。",
  "columns": ["入口", "服务", "存储"],
  "nodes": [
    {
      "id": "page",
      "col": 0,
      "row": 0,
      "title": "订单页",
      "status": "unchanged",
      "desc": "用户点击导出"
    },
    {
      "id": "api",
      "col": 1,
      "row": 0,
      "title": "导出接口",
      "status": "added",
      "desc": "接收导出请求，生成 CSV"
    }
  ],
  "edges": [
    { "from": "page", "to": "api", "label": "导出请求" }
  ]
}
```

- `title`：一句话标题，建议写成“<需求名>：改动涉及的模块”。
- `subtitle`：一句话说明箭头和颜色的含义。
- `nodes`：每个模块一个节点。`id` 用来给箭头引用，必须唯一。
- `status`：`added`（新增）、`changed`（修改）、`unchanged`（不变，默认值）。
- `desc`：一句话说明这个模块在这个需求里做什么。
- `col` / `row`：从 0 开始的格子坐标。同一个格子里不要放两个节点；页面会提示重叠。
- `edges`：箭头。`from` / `to` 是节点 `id`，`label` 写调用或数据的内容，尽量短。
- `columns`：flow 用的列标题，按顺序对应 `col`。

layered 模板把 `columns` 换成 `layers`，节点用 `layer` 指定层号，其余相同：

```json
{
  "title": "订单导出：分层视图",
  "subtitle": "每一行是一层；箭头表示跨层调用或数据流向。",
  "layers": [
    { "title": "接入层", "desc": "接收用户请求" },
    { "title": "服务层", "desc": "业务逻辑" },
    { "title": "存储层", "desc": "数据与文件" }
  ],
  "nodes": [
    {
      "id": "api",
      "layer": 0,
      "col": 0,
      "title": "导出接口",
      "status": "added",
      "desc": "接收导出请求"
    },
    {
      "id": "svc",
      "layer": 1,
      "col": 0,
      "title": "订单服务",
      "status": "changed",
      "desc": "查询订单"
    }
  ],
  "edges": [
    { "from": "api", "to": "svc", "label": "查询订单" }
  ]
}
```

## 时序模板字段（sequence）

```json
{
  "title": "订单导出：请求与响应",
  "subtitle": "从上到下按时间顺序；虚线表示返回或异步消息。",
  "participants": [
    { "id": "user", "name": "用户", "status": "unchanged" },
    { "id": "api", "name": "导出接口", "status": "added" }
  ],
  "messages": [
    { "from": "user", "to": "api", "label": "点击导出" },
    { "from": "api", "to": "user", "label": "下载文件", "type": "return" }
  ]
}
```

- `participants`：参与者按数组顺序从左到右排列。`name` 尽量短。
- `messages`：按时间顺序从上到下排列。
- `type`：`sync`（调用/请求，默认，实线实心箭头）、`return`（返回，虚线空心箭头）、`async`（异步，虚线实心箭头）。
- `from` 和 `to` 相同时画成自调用的小环。

## 什么时候用哪种

- 想知道“请求从哪进、经过谁、最后写到哪里” → `flow.html`
- 想强调“哪些层被改了、层与层之间怎么调用” → `layered.html`
- 想强调“先后顺序、谁先返回、有没有异步” → `sequence.html`

## 规模限制

- flow / layered：节点不超过 12 个，列或层不超过 5 个。
- sequence：参与者不超过 8 个，消息不超过 20 条。

超过时先精简：只画这次改动涉及的模块和关系，不要把整个系统的调用图搬进来。实在需要更多信息，在 `design.md` 的“架构图”一节按“图 1 / 图 2”写多份数据，分别存为 `architecture-1.html` 和 `architecture-2.html`，都在审批稿里链接；不要改模板的布局逻辑。

## 约定

- 图描述的是**方案**，不是现有代码。模块、箭头和标签都以 `design.md` 的“架构图”一节为准，不增删。
- 图里的文字用用户的语言。模板里的界面文字（图例、新增/修改/不变标签、页脚）也要一起翻译；用户使用其他语言时，把 `lang` 也改掉。
- 新增、修改、不变三种状态要标出来；没有变化的模块也可以画，帮助用户理解位置。
- 页面上的黄色检查提示不是装饰：有提示就先修数据，别把带警告的图发给用户。
