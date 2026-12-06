# 保险库 · Vault

单文件、零依赖、零联网的本地加密密码管理器。

线上：https://1qw478.github.io/vault/

## 加密设计

| 项目 | 选择 | 原因 |
|---|---|---|
| 密钥派生 | PBKDF2-SHA256，600,000 次迭代，16 字节随机盐 | 故意慢，抬高暴力破解成本；OWASP 2023 对 SHA256 的推荐值 |
| 对称加密 | AES-256-GCM | 认证加密，密文被篡改会解密失败 |
| IV | 每次保存重新生成 12 字节随机 IV | AES-GCM 复用 IV 会直接泄露密钥 |
| 密钥对象 | `CryptoKey` with `extractable: false` | JS 拿不到密钥原始字节 |
| 主密码 | 不存储、不上传、只用于派生 | 忘记即无法恢复（设计如此） |

## 存储内容

localStorage 里只有一个键 `vault.rec.v1`：

```json
{
  "v": 1,
  "kdf": { "alg": "PBKDF2-SHA256", "iter": 600000, "salt": "<base64>" },
  "iv": "<base64, 12 bytes>",
  "ct": "<base64, AES-GCM ciphertext>"
}
```

没有明文、没有主密码、没有密钥。`vault.cfg.v1` 只存自动锁定时长这类非敏感设置。

## 为什么不会外传

页面头部的 CSP：

```
default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline';
img-src 'self' data:; manifest-src 'self'; connect-src 'none';
form-action 'none'; base-uri 'none'
```

`connect-src 'none'` 让 `fetch` / `XMLHttpRequest` / `WebSocket` / `sendBeacon` 全部被浏览器拒绝。
打开 F12 → Network，刷新页面，除了页面自身的 3 个静态文件之外不会出现任何请求。

## 其他防护

- 所有条目用 `document.createElement` + `textContent` 渲染，从不拼 `innerHTML`，存入 `<img onerror=...>` 也只会被当文本显示。
- 无操作自动锁定（默认 5 分钟，可调 1 分钟–1 小时/不锁）。
- 复制密码后 30 秒尝试清空剪贴板。
- 密码默认遮罩，点眼睛才显示。
- 错误提示不区分「密码错」与「数据损坏」。
- 密码生成器用 `crypto.getRandomValues` + 拒绝采样（避免取模偏差）。

## 边界（诚实的部分）

- 挡不住键盘记录器、恶意浏览器扩展、被控制的设备。
- localStorage 与 origin 绑定：换域名、清缓存、换浏览器都会丢，请定期「导出加密备份」。
- 主密码忘了就是永久打不开，没有任何后门。
- 手机与电脑是两份独立的库，需要手动导出/导入同步。

## 本地使用

直接双击 `index.html`（需要支持 Web Crypto 的浏览器；file:// 下 Chrome/Edge 可用）。
或起一个本地服务：

```powershell
python -m http.server 8790 --bind 127.0.0.1 --directory .
```

## 文件

- `index.html` — 全部逻辑与样式
- `manifest.json` — PWA 清单
- `icon.svg` — 图标
