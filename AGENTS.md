# AGENTS

- 库名 `blackengine-dialogue233` 1.0.0，单入口 `src/Dialogue233.wang`；不拆多文件（Wang 不跨文件导出类型）。
- 公开 API 全部 PascalCase，类字段 snake_case，内部 helper 可 snake_case。
- **字符 vs 字节**：`string.Len()` 与 `Substr(start, len)` 都是**字符（Unicode 标量）下标**；`AsBytes()` 才给字节。二者绝不能混用，混用会触发 `not a char boundary` 崩溃。历史教训写在这里，别重犯。
- 无三目运算符；`val` 是保留字不可作字段名；字符串里裸 `{` 会被当插值，剧本/JSON 一律 `r##"..."##`。
- 状态常量是函数（`StatusReady()`），不能当裸常量用；比较时必须带括号。
- `Substr` 参数是 int32；`List/Len` 返回 int32，`ToString` 前要显式转。
- 规则：无墙钟、无随机、无文件/GPU 访问、无全局可变状态。同一脚本 + 同一变量 = 同一路径。
- 改动后必跑：`wang check src\Dialogue233.wang`、`wang test tests -j 1`（必须 13/13）、`wang run examples\Demo.wang`。
- 新增 DSL 语法必须同时补：`docs/Dialogue233.md` 语法表 + 编译期结构校验 + 测试用例。
- 编译期只做结构校验（重名节点、悬空跳转、选项无目标、节点外语句）；语义错误一律在 `Script.errors` 里给出带行号的中文原因，不抛异常、不静默通过。
