# DeepSeek Harness 小红书搜索与费用预览 · Preview Xiaohongshu search in DeepSeek Harness

[中文教程](README.zh-CN.md) · [English guide](README.en.md)

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=readme_zh&capability=xiaohongshu.notes.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=readme_zh) · [Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=readme_en&capability=xiaohongshu.notes.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=readme_en)

在 web 配置中安装后，先用 find 定位笔记搜索，再用 describe 看必填项。看到参数和价格就停止。只有决定查询具体主题并设置限价后才执行 call。

Install in the web profile. Use find to locate note search and describe to inspect required fields. Stop at the price preview until a topic and spending limit are approved for call.

| 中文接口文档 | API reference |
|---|---|
| [小红书笔记搜索](https://onefeedapi.com/zh/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=reference_zh) | [Xiaohongshu note search](https://onefeedapi.com/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=reference_en) |

**Access and billing.** Discovery is free. Live queries require a OneFeedAPI key and may incur charges, including for empty results and certain errors.

**密钥与费用**　预览接口和价格免费。实时查询需要 OneFeedAPI 密钥，失败请求不扣费，成功返回空列表可能计费。请先确认每次请求的金额上限。

Install in a DSH profile with Node.js 20+ and npx on PATH.

```sh
dsh plugin --profile web add @onefeedapi/dsh
```

Restart the profile. The plugin starts the pinned OneFeedAPI MCP bridge via npx. First launch downloads the bridge from npm. Set ONEFEED_API_KEY in the host environment only for authenticated operations. Use a dedicated limited key. Do not place secrets in prompts or shared files.

免费试用提示词：请用 find 和 describe 查小红书笔记搜索参数与单页费用，确认价格后停下，不要执行 call。

Try “Find the Douyin trends API and explain its cost. Stop before calling it.” Use find and describe without a key. Live call requires a positive max_price in USD per request. Successful empty pages may use credits. Failed requests are free. Confirm the total budget first. Never auto-retry. Use account for balance and read_more for saved results. The MCP bridge enforces a per-call cap, not an aggregate budget.

[Setup](https://onefeedapi.com/mcp/) · [Pricing](https://onefeedapi.com/pricing/)

Community connector by OneFeedAPI. No affiliation with DeepSeek. Local configuration and bridge tests do not imply marketplace approval.

## License

The [MIT License](LICENSE) covers the connector in this repository. It does not grant API credits or rights to the hosted service, the separately distributed MCP bridge or third-party content.

**[DeepSeek Harness 接入自检](https://onefeedapi.com/zh/integrations/deepseek-harness/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=field_note)**

先让助手列出公众号文章查询所需的账号字段。若只得到参数和价格，说明完成了接口发现，还没有读取文章。

A schema preview confirms discovery. A live article lookup needs a funded key.
