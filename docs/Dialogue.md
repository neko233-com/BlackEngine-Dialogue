# Dialogue 参考

`blackengine-dialogue` 1.0.0 · 单入口 `src/Dialogue.wang` · 纯 Wang，无外部依赖 · 最新 Wang 规范（类方法 + `Status` 枚举 + List 新方法 + `@Test`）。

## 快速上手

```wang
import "../BlackEngine-Dialogue/src/Dialogue.wang" as dlg;

let sc = dlg.DlgCompile(text);
if (!sc.ok) { Io.Println(sc.Report()); return 1; }
let r = dlg.DlgNew(sc, "");            // 空 start = 从首个节点开始
while (true) {
    if (r.IsReady()) { Io.Println(r.Speaker() + "：" + r.Line()); r.Advance(); continue; }
    if (r.IsChoose()) { r.Choose(0); continue; }
    break;
}
```

规则：无墙钟、无随机、无文件/GPU 访问、无全局可变状态；同一脚本 + 同一变量 = 同一条路径。

## 剧本 DSL

| 语法 | 含义 |
| --- | --- |
| `# 注释` | 整行注释；空行忽略 |
| `:: 节点名` | 开新节点；首个节点为默认起点；重名报错 |
| `@who 名字` | 之后台词的说话人（按节点保存） |
| `@set 键 值` | 双引号值存字符串变量（去引号），否则数字存整数表（非数字则按字符串） |
| `@add 键 数字` / `@sub 键 数字` | 整数变量加减（缺省从 0 起） |
| `@go 节点` | 当前节点台词/选项处理完后跳转 |
| `@end` | 显式结束 |
| `@if 键 运算符 值 -> 节点` | 条件成立时立即跳转；运算符 `>= <= != == > <`；字符串用 `== "文本"` / `!= "文本"` |
| `> [if 条件] 文本 -> 节点` | 条件选项；不满足时仍列出但 `passive = true`（不可选） |
| `> 文本 -> 节点` | 无条件选项 |
| 普通行 | 台词，支持 `{键}` 插值（先查字符串表，再查整数表） |

- 命令（`@set`/`@add`/`@sub`/`@if`）在台词与选项之前按出现顺序执行。
- `Substr`/下标是字符语义；不是字节。

## `Script`

| 方法 / 字段 | 说明 |
| --- | --- |
| `ok` / `error` / `errors` | 编译是否成功、首个错误、全部错误（带 `line N:` 前缀） |
| `start` / `nodes` / `lineTotal` | 默认起点 / 节点表 / 可执行行总数 |
| `NodeCount()` / `NodeIndex(id)` | 节点数 / 下标（未知 `-1`） |
| `ErrorCount()` / `ErrorAt(i)` | 错误数 / 第 i 条错误（越界 `""`） |
| `Unreachable()` | 从 `start` 出发不可达的节点 id 列表（按声明顺序） |
| `Report()` | 多行文本报告：节点数、行数、错误列表或不可达节点列表 |

`DlgCompile(text)`：编译并做结构校验（重名节点、空节点名、`@go`/选项/`@if` 目标不存在、`@set` 参数数、坏数字、坏条件、未闭合 `[if`、空选项文本、节点外语句、空剧本）。校验失败 `ok = false`。

## `Runner`

| 方法 | 说明 |
| --- | --- |
| `Status()` | `dlg.Status.Ready / Choose / Done / Broken` |
| `IsReady()` / `IsChoose()` / `IsDone()` / `IsBroken()` | 状态快捷判断 |
| `Error()` | Broken 原因（未知跳转 / 选项全被挡 / 命令循环） |
| `Node()` / `NodeVisits(id)` | 当前节点 / 节点访问次数（未知 `-1`） |
| `LineIndex()` / `LineTotal()` | 当前行下标 / 当前节点总行数 |
| `Advance()` | 推进到下一条台词；返回是否仍为 `Ready`（`false` = 需要 `Choose` 或已结束） |
| `Speaker()` / `Line()` / `LineRaw()` | 当前说话人 / 插值后台词 / 原文台词 |
| `Interp(text)` | 对任意文本做 `{键}` 插值，缺键保留原文并累加 `Missing()` |
| `Missing()` | 缺键次数（`Restart` / `RestartFresh` 清零） |
| `OptionCount()` | 当前可见选项数（仅 `Choose` 状态） |
| `Options()` | 全部选项（含 passive）的新 `Opt` 拷贝 |
| `Choose(i)` | 选第 i 个**可见**选项（跳过 passive），成功跳转 |
| `HistoryCount()` / `HistoryAt(i)` | 进入过的节点序列 |
| `SetNum(k,v)` / `Num(k)` / `HasNum(k)` | 整数变量（缺省 `0`） |
| `SetStr(k,v)` / `Str(k)` / `HasStr(k)` | 字符串变量（缺省 `""`） |
| `VarCount()` | 整数变量 + 字符串变量数量 |
| `Restart(start)` / `RestartFresh(start)` | 从指定节点（空 = 默认起点）重开；`Fresh` 先清空变量 |

- `DlgNew(sc, start)`：脚本失败直接返回 `Broken`；`start` 未知同样 `Broken`。
- 进入节点先 `visits += 1`、写入历史，再执行命令，遇到台词或节点边界停下。
- 节点选项全被条件挡住 → `Broken`，错误 `all options blocked`。

## 工具函数 / 类型

- `Fields(s)`：按空白切词（字符语义）。
- `ParseNum(s) -> Num { ok, v }`：只接受可选负号 + 十进制数字。
- `Opt`：`text / target / condKey / condOp / condVal / condStr / condIsStr / taken / passive`。
- `Version()` 返回 `"1.0.0"`。

## 边界

不做富文本标记、语音/立绘绑定、存档合并、正则与表达式求值器。不做多语言表 —— 文案交给 Locale 库。
## 深度补充

- 算术命令：`@mul key n`、`@div key n`、`@mod key n`（编译期拒绝坏数字与除/模零字面量；运行期除法零会置 `Broken`）。`@div`/`@mod` 为整数截断语义。
- `Runner.ChoiceCount()` / `ChoiceAt(i)`：按选择顺序记录选过的选项文本（`Restart` 清零）。
- `Runner.IsVisited(id)`：`NodeVisits(id) > 0` 便捷判断。
