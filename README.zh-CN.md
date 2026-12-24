# DeepSeek Harness 小红书搜索与费用预览

[English](README.en.md) · [OneFeedAPI](README.md)

在 web 配置中安装后，先用 find 定位笔记搜索，再用 describe 看必填项。看到参数和价格就停止。只有决定查询具体主题并设置限价后才执行 call。

## 示例与结果核对

安装命令需要联网。请在对应客户端或终端执行，首次配置先不填密钥。
```text
dsh plugin --profile web add @onefeedapi/dsh
```

> 只查看 xiaohongshu.notes.search 的入参和费用，列出必填项后停止，不查询真实数据。

用于核对操作的目录字段节选，价格请读取当前回执。
```json
{
  "id": "xiaohongshu.notes.search",
  "path": "/v1/xiaohongshu/notes/search",
  "method": "GET"
}
```
授权查询后的笔记结构示例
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

## 相关接口与参数

- [小红书笔记搜索](https://onefeedapi.com/zh/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=reference_zh)

仅使用已授权的公开数据。样例中的记录是虚构的。实时请求可能计费，翻页前请查看单次费用并设置预算。

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=guide_zh&capability=xiaohongshu.notes.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=dsh-onefeedapi&utm_content=guide_zh)
