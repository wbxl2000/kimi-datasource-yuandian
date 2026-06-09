# kimi-datasource (yuandian_law 测试版)

Kimi Code 的数据源插件,在官方版基础上**新增了法律数据源 `yuandian_law`(元典法律数据库)**,
用于中国法律法规与司法案例检索。本仓库用于手动安装测试。

> 这是从官方 `kimi-datasource` 插件 fork 出来的测试分发,版本 `3.3.0`。

## 包含什么

- 全部原有数据源:股票财务、Yahoo Finance、世界银行、天眼查、arXiv、Google Scholar
- **新增 `yuandian_law`**:法律法规检索(`yd_law_search`)+ 司法案例检索(`yd_case_search`)
- **每次调用结果末尾打印 trace 行**:`[kimi-datasource] request-id: … · tool-call-id: …`,
  方便把失败请求和后端日志对账

## 安装(在 Kimi Code 里)

1. 先确保已登录:在 Kimi Code 里执行 `/login`(插件要读 `~/.kimi-code` 的凭据)。
2. 打开插件管理:`/plugins` → 选择从来源安装,粘贴本仓库地址:

   ```
   https://github.com/wbxl2000/kimi-datasource-yuandian
   ```

   （也可指定分支/标签,例如 `https://github.com/wbxl2000/kimi-datasource-yuandian/tree/main`）
3. 安装完成后执行 `/new` 让插件生效。

## 测试法律数据源

直接用斜杠技能问一个法律问题,例如:

```
/kimi-datasource 民法典关于居住权的规定
```

模型会先 `get_data_source_desc("yuandian_law")` 读接口说明,再 `call_data_source_tool` 检索,
结果会落盘成 CSV,并在末尾带上 `request-id` / `tool-call-id`。

## 看 request id

每次数据源调用的返回文本末尾都会有一行:

```
[kimi-datasource] request-id: <后端返回的 x-request-id，若有> · tool-call-id: <本次请求的 X-Msh-Tool-Call-Id>
```

- `tool-call-id` 是插件每次请求都会生成并通过 `X-Msh-Tool-Call-Id` 头发给后端的,后端日志可据此对账。
- `request-id` 仅当后端响应头带了 `x-request-id` / `x-trace-id` 之类时才出现。

报错(如参数用错的 `PARAMETER_ERROR`)时同样会带这行,方便定位。

## 卸载

在 `/plugins` 里移除 `kimi-datasource` 即可。
