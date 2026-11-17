# 本机连接配置

以下是 **2026-11-17 实测配置**，用于快速定位；每次任务仍需检查当前状态。版本、端口与登录均可能变化。

## Edge 与 IEEE Xplore

| 项目 | 本机配置 |
| --- | --- |
| 浏览器 | Microsoft Edge，用户自己的浏览器配置及登录会话 |
| 桥接工具 | Kimi WebBridge |
| CLI | `C:/Users/18431/.kimi-webbridge/bin/kimi-webbridge` |
| 本地服务 | `http://127.0.0.1:10086` |
| 命令入口 | `POST /command` |
| 实测版本 | daemon `v1.9.7`；浏览器扩展 `2.0.37` |
| 浏览器操作说明 | `C:/Users/18431/.codex/skills/kimi-webbridge/SKILL.md` |
| IEEE 权限 | 上次页面显示 `Access provided by: Southeast University` |

在 PowerShell 中检查：

```powershell
& 'C:/Users/18431/.kimi-webbridge/bin/kimi-webbridge' status
```

仅 `running=true` 且 `extension_connected=true` 才能继续浏览器操作。服务未启动时按桥接技能启动；扩展未连接时请用户在 Edge 中启用扩展。上次登录成功不代表当前仍有权限。

T3 共享预览浏览器之前访问 IEEE 曾显示 `Unusual Traffic Detected (Error 418)`；同次任务的 Edge 机构会话可以正常访问。遇到验证或访问限制应检查用户当前会话，不把个人账号登录与机构订阅权限混为一谈。

## Zotero Desktop

| 项目 | 本机配置 |
| --- | --- |
| 程序 | `D:/zotero/zotero.exe` |
| 实测版本 | Zotero `10.0.8` |
| 配置目录 | `C:/Users/18431/AppData/Roaming/Zotero/Zotero/Profiles/lzsaqqvx.default` |
| 偏好文件 | 上述目录下 `prefs.js` |
| 数据目录 | `C:/Users/18431/Zotero` |
| 本地用户库 API 前缀 | `/api/users/0`；本机用户库 ID 实测为 `1` |
| 本地 API 与 Connector | `http://127.0.0.1:32119` |
| MCP | `http://127.0.0.1:32120/mcp`，Streamable HTTP |
| MCP 健康信息 | `GET http://127.0.0.1:32120/mcp/status` |
| 插件 | `Zotero MCP Plugin 1.7.0`，来源 `https://github.com/cookjohn/zotero-mcp` |
| MCP 写入 | 当前未开启；通过 Connector 完成指定文献的导入 |

原始 `23119/23120` 端口在当次环境中无法绑定，Zotero 日志出现 `nsIServerSocket.init` / `NS_ERROR_CONNECTION_REFUSED`；更换为 `32119/32120` 后两个服务均响应。**不要未经探测改回默认端口，也不要断言旧端口永久不可用。**

对应偏好：

```javascript
user_pref("extensions.zotero.httpServer.port", 32119);
user_pref("extensions.zotero.httpServer.localAPI.enabled", true);
user_pref("extensions.zotero.zotero-mcp-plugin.mcp.server.port", 32120);
```

本地 HTTP 服务与 MCP 服务已按插件默认值启用；偏好文件中没有显式 `enabled` 项不等于服务被禁用，应以服务响应为准。若确需修改偏好，先正常退出 Zotero，备份至 `.temp/`，修改后重启并检查。若还有设置窗口导致未退出，先处理该窗口，不在运行中改写 `prefs.js`，不默认强制结束进程。

## Codex 配置

`C:/Users/18431/.codex/config.toml` 已配置全局 MCP 服务：

```toml
[mcp_servers.zotero]
url = "http://127.0.0.1:32120/mcp"
```

使用 `codex mcp get zotero` 检查。若配置丢失且用户已授权配置接入，可使用：

```powershell
codex mcp add zotero --url http://127.0.0.1:32120/mcp
```

配置文件存在不证明本轮工具已加载。当前工具列表没有 Zotero 工具时，可在当前机器直接使用该 MCP HTTP 地址；不要为此反复重装插件或把“配置成功”报告成“实际调用成功”。

## 官方 Zotero 技能与代理

本机已安装的 Zotero 技能及辅助脚本：

```text
C:/Users/18431/.codex/plugins/cache/openai-curated-remote/zotero/0.1.2/skills/zotero/SKILL.md
C:/Users/18431/.codex/plugins/cache/openai-curated-remote/zotero/0.1.2/skills/zotero/scripts/zotero.py
```

插件缓存版本路径可能变化，找不到时通过当前技能目录重新定位，不依赖固定版本存在。

辅助脚本默认访问 `23119`，本机使用时须在该进程的环境中覆盖端口，并确保回环地址不走代理：

```powershell
$env:ZOTERO_LOCAL_BASE_URL = 'http://127.0.0.1:32119'
$env:NO_PROXY = (@($env:NO_PROXY, '127.0.0.1', 'localhost', '::1') | Where-Object { $_ }) -join ','
python 'C:/Users/18431/.codex/plugins/cache/openai-curated-remote/zotero/0.1.2/skills/zotero/scripts/zotero.py' status --json
```

以上是当前 PowerShell 进程的临时设置，不是已写入系统的全局环境变量。直接通过 Python 请求本地服务时，已验证可使用 `urllib.request.build_opener(urllib.request.ProxyHandler({}))` 避开系统代理。

诊断优先级：

1. 检查 Zotero 正在运行，探测 `/api/`、`/connector/ping`、`/mcp/status`。
2. 区分代理超时、连接被拒绝、端口绑定失败与接口错误；不要把任何超时都认定为 API 开关未启用。
3. 必要时用 `Get-NetTCPConnection` 检查监听，或对候选端口做一次绑定后立即释放。
4. 需要启动日志时，正常退出后可用 `-ZoteroDebugText`，把标准输出和错误输出重定向至任务 `.log/`。排查结束后恢复普通启动，避免持续记录文库内容。

## 已验证实例，仅供核对

当次使用用户当前 `rotate element` 集合，沿用机械旋转反射阵主题，成功检索、查重、导入原始 PDF，并从 Zotero 回读正文：

- 集合键：`UZWY34X9`；当次 Connector 集合数字 ID 为 `64`。导入前必须重新查询，不能硬编码目标 ID。
- 论文：A 3-D-Printed Mechanically Rotating 1-Bit Reconfigurable Reflectarray Element with 90°-Arc Cylindrical Walls。
- DOI：`10.23919/ACES-China66523.2025.11333205`。
- IEEE 页面：`https://ieeexplore.ieee.org/document/11333205/`。
- Zotero 条目键：`HJBCCSAU`；PDF 附件键：`G63I3BHT`。
- 本地全文 API 验证：3 页全部索引；正文约 1.2 万字符。
- MCP `search_library` 返回该条目，`get_content` 可读取对应 PDF 的设计、仿真和结论。

这篇论文已经入库，不能为验证技能再次导入。以上键只描述本机历史状态，不应作为新任务的默认论文或集合。
