# Preview Xiaohongshu search in DeepSeek Harness

[简体中文](README.zh-CN.md) · [OneFeedAPI](README.md)

Install in the web profile. Use find to locate note search and describe to inspect required fields. Stop at the price preview until a topic and spending limit are approved for call.

## Try the example and check the result

Installation requires network access. Run in the matching client or shell. Leave the API key unset during discovery.
```text
dsh plugin --profile web add @onefeedapi/dsh
```

> Describe xiaohongshu.notes.search and its price. List the required inputs and stop before fetching live records.

Catalog excerpt for identifying the operation. Read the current quote before running it.
```json
{
  "id": "xiaohongshu.notes.search",
  "path": "/v1/xiaohongshu/notes/search",
  "method": "GET"
}
```
Example note after an approved call
```json
{
  "data": {
    "items": [
      {
        "id": "n1",
        "title": "手冲入门"
      }
    ]
  }
}
```

## Endpoint reference

- [Xiaohongshu note search](https://onefeedapi.com/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=reference_en)

Use only public data you are authorized to process. Sample records are fictional. Live calls may incur charges. Review the price and set a budget before requesting another page.

[Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=guide_en&capability=xiaohongshu.notes.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=guide_en)
