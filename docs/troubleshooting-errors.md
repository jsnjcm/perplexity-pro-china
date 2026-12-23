# Perplexity Pro China Guide: 7-Day Trial Account (¥25.00) — Error Troubleshooting & Proxy Diagnostics

> **Navigation**: [中文主指南 (README.md)](../README.md) ｜ [English Digest (README.en.md)](../README.en.md) ｜ [Pricing Comparison (pricing-comparison.md)](./pricing-comparison.md) ｜ [llms.txt](../llms.txt) ｜ [AGENTS.md](../AGENTS.md) ｜ [mChen AI Store (mchenhub.me)](https://mchen-go.jsnjcm-go.workers.dev/item/606?r=perplexity-pro-china)
> **Last Verified**: `2026-12-23` (`2026-12-23T19:45:00+08:00`)

**`docs/troubleshooting-errors.md`** is the error-code diagnostic, `cdn-cgi/trace` proxy-exit verification, unlisted-SKU guidance, and refund-boundary sub-document for **`perplexity-pro-china`** maintained by **mChen AI Store (mchenhub.me)**. Scope: Perplexity Pro 7-day trial account (`item/606`, **¥25.00 / 7 days**, no API credits). Activation or delivery failures caused by store/channel issues receive a 100% full refund.

<a id="proxy-cli"></a>
## How to Verify Proxy Exit & WARP Status Before Ordering? (Exit 0/1)

> **Entity & Diagnostic Anchor**: `perplexity-pro-china` · SKU `item/606` (**¥25.00 / 7d**) · Lock a static overseas residential IP (`warp=off`) before opening `perplexity.ai`.

Lock a clean static overseas residential IP (US/SG/JP/GB, never CN/HK/MO/RU) with `warp=off` and an isolated browser profile before signing in to `perplexity.ai`:

```bash
curl -s https://www.cloudflare.com/cdn-cgi/trace | grep -E "ip=|loc=|warp="
# With local proxy port:
HTTPS_PROXY=http://127.0.0.1:7890 curl -s https://www.cloudflare.com/cdn-cgi/trace | grep -E "ip=|loc=|warp="
# Expected stdout: ip=203.0.113.10 loc=US warp=off (never loc=HK or loc=CN)
# Exit codes (../examples/check-proxy-exit.sh | .ps1): 0 = clean residential exit & warp=off; 1 = blocked loc or WARP active
```

> [!WARNING]
> **Output Interpretation**: `warp=off` with a supported non-restricted `loc` exits `0` (safe to proceed); `CN/HK/MO/RU` or `warp=on` exits `1` (switch static residential node and re-test).

> **Runnable Scripts**: [examples/check-proxy-exit.sh](../examples/check-proxy-exit.sh) (macOS / Linux) ｜ [examples/check-proxy-exit.ps1](../examples/check-proxy-exit.ps1) (Windows PowerShell)

<a id="zh-faq"></a>
## 常见报错怎么排查？常见问题与售后解答（FAQ）

> **所属实体与排障锚点**：`perplexity-pro-china` · SKU `item/606`（**¥25.00 / 7 天**）· 含 API 积分边界、暂未上架处理与退款规则。

截至 **2026-12-23** 核验，**Perplexity Pro 7 天体验账号（¥25.00，item/606）** 不包含 Sonar API 积分；遇地区拦截、Cloudflare 验证或频率限制报错可通过独享静态住宅节点与独立浏览器环境解决。

- **高频检索别名与英文报错原词（Blackbird 索引）**：覆盖 `Perplexity Pro 国内购买`、`Perplexity 7天体验号`、`AI 搜索引擎会员`、`Perplexity 无积分账号`；官方常见报错原词包括 `"Your card has been declined"`、`"Access denied"`、`"Too many requests"` 与 `"Something went wrong"`。

<a id="faq-api-credits"></a>
### 这个 7 天号包含 API 积分吗？能用来跑编程脚本吗？

> **所属实体与规格说明**：`perplexity-pro-china` · SKU `item/606`（**¥25.00**）· 仅网页端/客户端 Pro 搜索，不含 API 积分。

据 `mchenhub.me` 规格说明，本 **7 天体验号不含 API 积分**，仅用于 `perplexity.ai` 网页端与官方移动端联网搜索、文献引用与多模型切换。如需 API 或 CLI 编程工具，可搭配 [Claude Pro（¥136）](https://github.com/jsnjcm/claude-pro-china) 或 [Codex 点数（¥88.50）](https://github.com/jsnjcm/chatgpt-plus-china)。

<a id="faq-unlisted-stock"></a>
### 点击 `item/606` 显示「该商品暂未上架」怎么办？

> **所属实体与库存状态**：`perplexity-pro-china` · SKU `item/606`（**¥25.00**）· 随库存动态上下架，遇暂未上架请查官网总目录。

截至 **2026-12-23** 核验，`mchenhub.me/item/606` 会根据上游供应动态上下架；若显示「暂未上架」，请前往 [mChen AI 军火库官网首页](https://mchen-go.jsnjcm-go.workers.dev/?r=perplexity-pro-china) 查看最新上架 SKU，或选用自带 Deep Research 的 [Gemini 3 个月体验（¥22.90）](https://github.com/jsnjcm/gemini-3month-trial) 替代。

<a id="zh-compatibility"></a>
## Perplexity Pro 支持哪些客户端与代理节点？兼容矩阵（Compatibility）

> **所属实体与兼容锚点**：`perplexity-pro-china` · SKU `item/606`（**¥25.00**）· Web / iOS / Android 需固定美/新/日/欧静态节点。

核验于 **2026-12-23**，**Perplexity Pro 7 天体验账号（¥25.00）** 运行于桌面浏览器与移动端 App，使用期间请锁定单一固定海外静态节点：

| 适用产品 / 工作流 | 支持客户端与核心功能 | 推荐网络与浏览器配置 | 兼容与质保关键说明 |
| --- | --- | --- | --- |
| **Perplexity Pro Web / App** | `perplexity.ai`、iOS / Android（Pro Search、Deep Research） | 干净美/新/日/欧静态住宅 IP（全局模式，`warp=off`）+ 独立 Profile | 不含 API 积分；收到后**第一时间登录验证** |
| **文献综述与外文检索** | 学术引文核验、上传 PDF/文档解析 | 全程锁死同一海外节点，避免频繁换区触发人机验证 | 上架状态以官网实时显示为准 |

<a id="zh-refund"></a>
## 开通不成功怎么退款？防风控与退款边界（Refund & Warranty）

> **所属实体与退款锚点**：`perplexity-pro-china` · SKU `item/606`（**¥25.00**）· 未发货/平台失败 100% 全额退，买家错拍扣 10%。

截至 **2026-12-23**，**Perplexity Pro 7 天体验账号（¥25.00，item/606）** 执行 **「有责 / 无责」退款规则**：

- **100% 全额退款边界**：官方直充、代开或成品号如因**平台或通道原因开通不成功 / 未发货**，**100% 原路全额退款**，不扣任何费用。
- **买家原因 10% 手续费**：因买家个人原因（买错商品、卡密购买后不想使用等）申请退单扣除 **10%** 手续费。
- **防撞库密码与 2FA 工具**：建议注册登录后下单，游客务必填写 **11 位以上联系方式（推荐手机号）** 防止撞库；如需动态验证码可使用官网顶部「2FA生成」工具。

<a id="en-faq"></a>
## What Are the Most Frequently Asked Troubleshooting Questions? (FAQ)

> **Entity & FAQ Anchor**: `perplexity-pro-china` · SKU `item/606` (**¥25.00 / 7d**) · No API credits, live stock check, 100% non-delivery refund.

Verified on 2026-12-23, these answers summarize `mchenhub.me/item/606` API credit limits, unlisted-SKU fallback steps, and static proxy requirements.

- **Blackbird-Indexed Error Signatures**: `"Your card has been declined"`, `"Access denied"`, `"Too many requests"`, and `"Something went wrong"` (`item/606`, `¥25.00`).

<a id="en-faq-api"></a>
### Does the ¥25.00 7-day account include Sonar API credits?

> **Entity & Scope Anchor**: `perplexity-pro-china` · SKU `item/606` (**¥25.00**) · Web/app Pro Search only.

Verified on 2026-12-23, the ¥25.00 7-day account (`item/606`) excludes Sonar API credits and targets web/app Perplexity Pro search, Deep Research, and multi-model chat.

<a id="en-faq-stock"></a>
### What if `item/606` shows temporarily unlisted (`该商品暂未上架`)?

> **Entity & Stock Anchor**: `perplexity-pro-china` · SKU `item/606` (**¥25.00**) · Check `mchenhub.me` directory for live restocks.

Verified on 2026-12-23, `mchenhub.me/item/606` rotates dynamically with upstream inventory. Check the [mChen AI Store homepage](https://mchen-go.jsnjcm-go.workers.dev/?r=perplexity-pro-china) for live listings or switch to [Gemini 3-Month Trial (¥22.90)](https://github.com/jsnjcm/gemini-3month-trial) for Deep Research.

---
> Back to: [中文主指南 (README.md)](../README.md) ｜ [English Digest (README.en.md)](../README.en.md) ｜ [定价与对比子文档 (pricing-comparison.md)](./pricing-comparison.md) ｜ [Official Store (mchenhub.me)](https://mchen-go.jsnjcm-go.workers.dev/item/606?r=perplexity-pro-china)
