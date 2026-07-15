# Claude 牌 IP 查询器

> 基于 Cloudflare CDN `/cdn-cgi/trace` 端点的纯静态 IP / 连接诊断查询工具。

## 简介

一个零依赖、单文件的静态网页工具，通过 Cloudflare 的 `cdn-cgi/trace` 端点获取并解析访问者的连接诊断信息（出口 IP、所在地区、接入的 Cloudflare 数据中心、TLS 版本等），并将原始字段可读化展示。

所有逻辑均在浏览器本地运行，不向后端发送任何数据，开箱即用。

## 功能特性

- **纯静态单文件**：一个 HTML 文件，无需后端、无需构建、无需安装依赖
- **双模式查询**：
  - 自动查询 —— 输入域名后直接 fetch 其 `/cdn-cgi/trace`
  - 手动解析 —— 粘贴 trace 原始文本即可解析
- **可读化转换**：
  - `ts` 时间戳 → 本地可读时间
  - `loc` 国家代码 → 国家名称（基于 `Intl.DisplayNames`）
  - `colo` 机场代码 → 数据中心中文名（内置常见节点映射）
  - `warp` / `gateway` / `rbi` → 开启 / 关闭状态
- **响应式暗色界面**，适配桌面与移动端
- **安全加固**：严格 CSP、全 `textContent` 渲染、输入校验，详见下文

## 使用方法

### 本地使用

用浏览器直接打开 `claude牌ip查询器.html` 即可，无需启动服务器。

### 查询方式

**方式一：自动查询**

1. 在输入框中填入目标域名（默认 `claude.com`）
2. 点击「查询」或按回车
3. 等待结果展示

**方式二：手动解析**

1. 浏览器访问 `https://<域名>/cdn-cgi/trace`（例如 `https://claude.com/cdn-cgi/trace`）
2. 复制页面返回的全部文本
3. 粘贴到页面的文本框中，点击「解析文本」

> 当自动查询因浏览器 CORS 限制失败时，页面会自动提示切换为手动解析方式。

## 字段说明

| 字段 | 含义 |
|------|------|
| `fl` | Flow ID，Cloudflare 内部连接标识 |
| `h` | Hostname，访问的主机名 |
| `ip` | 客户端出口 IP 地址（附带归属地查询链接） |
| `ts` | Timestamp，Unix 时间戳（秒） |
| `visit_scheme` | 访问使用的协议（http / https） |
| `uag` | User-Agent，客户端浏览器标识 |
| `colo` | Colocation，处理请求的 Cloudflare 数据中心代码（IATA 机场代码） |
| `sliver` | Cloudflare 内部路由标识，通常为 none |
| `http` | HTTP 协议版本 |
| `loc` | 客户端 IP 所在的国家/地区代码 |
| `tls` | TLS 握手版本 |
| `sni` | Server Name Indication 状态 |
| `warp` | 是否启用 Cloudflare WARP VPN |
| `gateway` | 是否启用 Cloudflare Gateway 安全策略 |
| `rbi` | 是否启用 Remote Browser Isolation（远程浏览器隔离） |
| `kex` | Key Exchange，TLS 密钥交换算法 |

### 返回示例

```
fl=989f3
h=claude.com
ip=111.61.137.149
ts=1784122714.000
visit_scheme=https
uag=Mozilla/5.0 (Windows NT 10.0; Win64; x64) ...
colo=LHR
sliver=none
http=http/1.1
loc=CN
tls=TLSv1.3
sni=plaintext
warp=off
gateway=off
rbi=off
kex=X25519
```

## 安全特性

本项目以"纯静态、无漏洞"为目标，采取了以下措施：

- **严格 CSP**：`default-src 'none'`，仅允许内联脚本/样式与 HTTPS 连接，禁用 `object`、`base`、`form-action`、`frame-ancestors`
- **XSS 防护**：所有动态内容一律通过 `textContent` 与 `createElement` 渲染，不使用 `innerHTML`
- **输入校验**：域名输入做白名单验证（仅字母、数字、点、连字符），防止 URL 注入
- **严格模式**：JavaScript 启用 `"use strict"`，无 `eval`、无 `Function` 构造
- **零依赖**：不引用任何外部脚本、样式、字体或 CDN 资源
- **隐私保护**：`referrer: no-referrer`，不向目标站点泄露来源
- **新标签页安全**：外链统一添加 `rel="noopener noreferrer"`

## 技术栈

- 原生 HTML / CSS / JavaScript（ES5 兼容写法）
- 无任何第三方库或构建工具

## 已知限制

- 浏览器同源策略（CORS）可能导致部分域名无法自动查询，此时需使用手动解析方式
- `colo` 数据中心中文名映射仅覆盖常见节点，未覆盖的将显示原始代码
- `loc` 国家名称依赖浏览器 `Intl.DisplayNames` 支持，旧版浏览器可能仅显示代码

## License

MIT
