# 检索、入库与全文回读

连接地址见 [本机配置](local-configuration.md)。以下示例中的标识符均应从本次任务真实响应中取得，不直接复用历史实例。

## 1. 连接用户的 Edge

WebBridge 请求格式：

```json
{
  "action": "navigate",
  "args": {
    "url": "https://ieeexplore.ieee.org/",
    "newTab": true,
    "group_title": "Paper Management"
  },
  "session": "paper-management-current-task"
}
```

发送至 `POST http://127.0.0.1:10086/command`，请求头 `Content-Type: application/json`。新任务使用自己的 session；优先 `snapshot` 读取页面，用其返回的 `@e` 定位符执行 `fill`、`click`。新导航或快照后重新取得定位符。

若用户要求操作原有页面，按 WebBridge 技能使用 `find_tab`。`active=true` 要求该页面确实是用户当前前台标签；如果返回没有匹配页面，不能因此判定用户没有登录。可在同一 Edge 浏览器配置中新建 IEEE 标签复用其会话。

确认页面中的机构权限提示及可用正文/PDF入口，再执行搜索。仅出现 `Personal Sign In` 不代表机构访问失效；机构订阅与个人登录是两件事。

## 2. 获取题录与原始 PDF

在真实搜索结果中筛选候选，进入论文详情页，取得题录和来源。对普通字段优先用页面文本或标准 citation 元数据；IEEE 页面可按需读取 `window.xplGlobal.document.metadata` 中的文献字段。

已验证的字段：

```text
title, doi, authors[].firstName, authors[].lastName,
publicationTitle, publicationDate, publicationYear,
startPage, endPage, isbn[].value, publisher, confLoc,
articleNumber, pdfUrl, pdfPath
```

不要把整份页面元数据直接留存，其中可能有 `userInfo`；挑选题录所需字段。日期、出版物和论文类型应按实际页面核对，不能只从文章编号猜测。

IEEE 的“PDF”通常指向 `stamp/stamp.jsp?...arnumber=...`，这是包装页，**不是 PDF 文件**。已验证流程：

1. 从论文页点击真实 PDF 链接，打开包装页。
2. 读取包装页 `<iframe src>` 属性，取得对应 `stampPDF/getPDF.jsp?...` 的真实 PDF 地址。
3. 在该 Edge 页面内按用户当前权限访问该地址。直接在论文页用 `fetch` 访问包装页曾失败；先按正常链接打开包装页后，浏览器内访问其 iframe 地址成功。
4. 使用浏览器会话下载实际 PDF；必要时通过页面 `fetch(url, {credentials: 'include'})` 获得 Blob，由 `FileReader.readAsDataURL` 转出后，调用端解码写入 `.temp/`。不要把 Base64 内容输出到聊天或日志。
5. 检查 HTTP 状态、`Content-Type` 与文件头 `%PDF-`，防止把登录页、错误页或包装页当成 PDF。遇到访问限制或认证挑战时停止自动下载并请用户处理，不绕过权限。

浏览器内读取到的 iframe 地址来自当前页面，不固定拼接历史地址或会话参数。不要将浏览器 Cookie 提取后写入技能配置。

## 3. 查重并确认集合

本地 API 请求默认使用 `Zotero-API-Version: 3`。常用只读路由：

```text
GET /api/users/0/collections
GET /api/users/0/collections/{collectionKey}/items/top
GET /api/users/0/items?q={encodedQuery}&qMode=everything&limit=100
GET /api/users/0/items/{itemKey}
GET /api/users/0/items/{itemKey}/children
```

将搜索结果中的 `data.DOI` 去前缀、去空格并忽略大小写后与目标 DOI 比较，同时核对标题。无 DOI 时使用标题、作者和年份辅助判定。查询结果未覆盖全库时处理分页，不把“前 100 条没有”直接认定为不存在。

通过 Connector 查询当前写入目标：

```text
POST http://127.0.0.1:32119/connector/getSelectedCollection
Content-Type: application/json
X-Zotero-Connector-API-Version: 3

{}
```

响应包含 `libraryID`、`libraryName`、`libraryEditable`、`filesEditable`、集合 `id` 和 `name`，也可能包含大量 `tags/targets`。日志仅输出目标信息，避免打印整个文库标签列表。

Connector 默认写入当前选中集合。它的集合数字 `id` 与本地 API 的集合 `key` 不同；通过集合列表核对。若用户指定的集合与当前目标不符，先选择正确集合，或按实际 Zotero 版本确认 `/connector/updateSession` 的目标格式后更新本次保存会话；不向错误集合试写。

## 4. 保存题录

用户已明确授权添加时，使用一次随机 `sessionID`，并为本次题录设置唯一的 Connector `id`。只保存选定文献，不做批量下载。

```text
POST http://127.0.0.1:32119/connector/saveItems
Content-Type: application/json
X-Zotero-Connector-API-Version: 3
```

请求结构示例：

```json
{
  "sessionID": "本次生成的UUID",
  "uri": "真实IEEE论文详情页URL",
  "items": [
    {
      "id": "本次Connector条目标识符",
      "itemType": "conferencePaper",
      "title": "真实标题",
      "creators": [
        {"creatorType": "author", "firstName": "真实名", "lastName": "真实姓"}
      ],
      "proceedingsTitle": "真实会议论文集名称",
      "date": "页面核实的出版日期",
      "DOI": "真实DOI",
      "url": "真实论文详情页URL",
      "abstractNote": "来源明确的摘要",
      "libraryCatalog": "IEEE Xplore",
      "attachments": [],
      "tags": []
    }
  ]
}
```

这是数据结构示例，不能原样提交占位内容。期刊论文使用 `journalArticle` 与 `publicationTitle`、`volume`、`issue` 等实际字段；会议论文使用 `conferencePaper` 和 `proceedingsTitle`。缺失字段省略，不编造。中文、特殊字符采用 UTF-8 JSON 编码。

成功状态实测为 `201`，响应体可能为空，不无条件执行 JSON 解析。本机 Zotero 10 的 `/saveItems` 会忽略传入附件并等待 Connector 后续上传，因此不能只把一个 PDF URL 放入 `attachments` 就声称 PDF 已保存。

写入超时或返回异常时，先按 DOI/标题重新查询是否已经创建。题录已存在时复用，不重复执行保存。`sessionID` 与 Connector `id` 只属于导入会话，**不是 Zotero 条目键**。

## 5. 将原始 PDF 保存为子附件

同一个保存会话中上传已取得的 PDF：

```text
POST http://127.0.0.1:32119/connector/saveAttachment
Content-Type: application/pdf
X-Zotero-Connector-API-Version: 3
X-Metadata: {"sessionID":"与saveItems相同","parentItemID":"items[0].id","title":"Full Text PDF","url":"真实来源URL"}

请求体为原始PDF二进制字节。
```

`X-Metadata` 是 JSON 字符串；HTTP 头中的非 ASCII 内容需要 JSON 转义，例如 Python `json.dumps(metadata, ensure_ascii=True)`。库需允许保存文件。成功状态实测为 `201`，响应体可为空。

随后重新查询父条目及其 `/children`，核对：

- 父条目 DOI、标题及目标 `collections` 正确；
- 子附件 `itemType=attachment`、`contentType=application/pdf`；
- 附件确实由 Zotero 保存，并能读取正文。

若题录已成功、附件失败，只补附件，不再创建父条目。Connector 会话失效后不要凭空复用 session；按当前服务支持的方式恢复附件导入。

## 6. 通过 MCP 检索并回读正文

直接连接 HTTP MCP 时，发送 JSON-RPC，设置 `Content-Type: application/json` 和 `Accept: application/json, text/event-stream`。依服务实际响应处理 JSON 或事件流，以及需要时的 `Mcp-Session-Id`。本机当前插件实测可返回普通 JSON。

先初始化，再按返回能力与 schema 调用：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {"name": "paper-management", "version": "1.0"}
  }
}
```

如服务要求，发送 `notifications/initialized`，然后 `tools/list`。本机已验证：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "search_library",
    "arguments": {"title": "本次论文标题或关键词", "limit": 5, "mode": "minimal"}
  }
}
```

用具体附件键读取，能排除仅返回父条目摘要的情况：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "get_content",
    "arguments": {"attachmentKey": "真实附件键", "mode": "complete", "format": "text"}
  }
}
```

`get_item_details` 返回题录与附件信息；`get_content` 返回正文。只需定位段落时使用较短模式，用户要求完整内容或需要验证全文时再使用 `complete`。检查 `result.isError`、实际文本长度、正文段落及截断信息，不只判断 HTTP 200。

本地全文与文件路径接口：

```text
GET /api/users/0/items/{attachmentKey}/fulltext
GET /api/users/0/items/{attachmentKey}/file/view/url
```

`/fulltext` 实测返回 JSON，包括 `content`、`indexedPages` 和 `totalPages`。文件路径接口在本机实测返回**纯文本 `file:///...` URL**，不能按 JSON 解析；需要时做 URL 解码并核对路径。未完成索引不等于 PDF 不存在，先核对附件；可用 MCP 附件读取能力继续处理。不要为了修复全文索引而修改数据库。

## 7. 完成条件

只有满足以下事实，才报告完整闭环成功：浏览器搜到了真实论文；授权范围内完成查重和题录入库；原始 PDF 为正确父条目的子附件；从 Zotero 的附件索引或 MCP 内容接口读取到了正文。

报告所用来源与集合、实际新增或复用的条目、PDF 与全文状态。用条目键让用户定位；不要把网页摘要称为“从 Zotero 读出的全文”。按需总结正文内容，避免无关地输出整篇论文。

调用 WebBridge `close_session` 清理自己创建的任务标签，遵守其借用标签释放语义；不要关闭其他会话或用户原有标签。删除 `.temp/` 中的临时 PDF、导入会话和分析副本，保留 Zotero 正式附件及必要的配置备份。
