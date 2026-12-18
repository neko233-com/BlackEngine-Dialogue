# Dialogue233 参考

`blackengine-dialogue233` 1.0.0 · 单入口 `src/Dialogue233.wang` · 纯 Wang，无外部依赖。

一句话：**剧本写成文本，编译成节点图，运行时逐行推进**。写手改 `.wang` 里的原始字符串或独立 `.dlg` 文本都能上，不需要美术/程序陪着改。

---

## 1. DSL 语法

一行一条，行首空白与整行 `#` 注释会被忽略。

| 语法 | 含义 |
| --- | --- |
| `:: 节点名` | 开始一个节点；首个节点即默认起点；重名报错 |
| `@who 名字` | 设定当前节点的说话人，对其后的台词生效 |
| `@set 键 值` | 赋值。`"引号"` 包住 = 字符串，纯数字 = 整数 |
| `@add 键 数字` | 整数累加（负数即减） |
| `@sub 键 数字` | 整数累减 |
| `@if 键 运算符 值 -> 节点` | 条件跳转，运算符 `>= <= == != > <` |
| `@go 节点` | 节点末尾无条件跳转 |
| `@end` | 标记节点终止（无选项、无跳转时其实也会终止，写上更清楚） |
| `> 选项文本 -> 节点` | 选项 |
| `> [if 键 运算符 值] 选项文本 -> 节点` | 带条件的选项，不满足时**可见但不可选** |
| 其他非空行 | 台词，支持 `{键}` 插值 |

示例：

```
:: shop
@who 老板
你好，{player}。今天有 {gold} 块预算吧？
> 买杯咖啡 -> buy
> [if gold>=100] 买整套设备 -> rich
> 什么都不买 -> leave
```

## 2. 插值

- `{键}` 先查字符串表，再查整数表；命中即替换。
- 查不到时**原样保留**并把 `missing` 计数 +1 —— 开发期一眼能看出缺哪个变量，不会静默变成空字。

## 3. 编译

```wang
let sc = dlg.DlgCompile(text);
if (!sc.ok) {
    Io.Println(dlg.DlgReport(sc));   // 带行号的错误清单
}
```

编译期做且只做**结构**校验：

- 重复节点名
- `@go` / `@if` / 选项指向不存在的节点
- 选项缺少 `-> 目标`
- `[if ...]` 未闭合或条件无法解析
- 节点之外的语句
- `@set/@add/@sub` 缺参数、数字格式非法
- 空剧本

另外 `DlgReport` 会做**可达性分析**，列出没人能跳到的孤儿节点。

## 4. 运行

```wang
let r = dlg.DlgNew(sc, "");          // "" = 用编译期认定的起点
dlg.DlgStatus(r);                    // Ready / Choose / Done / Broken
dlg.DlgSpeaker(r);                   // 当前说话人
dlg.DlgLine(r);                      // 当前台词（已插值）
dlg.DlgAdvance(r);                   // 推进一句；false = 该选项或结束了
dlg.DlgOptions(r);                   // 当前选项（含 passive）
dlg.DlgChoose(r, 0);                 // 选第 0 个"可见"选项
```

状态机：

```
Ready --Advance--> Ready | Choose | Done
Choose --Choose(i)--> Ready | Choose | Done
任意 --结构错误--> Broken
```

要点：

- `DlgOptions` 返回**全部**选项，条件不满足的标 `passive = true`。想置灰就置灰，想隐藏就过滤掉，读的时候自己决定 —— 库不替你猜 UI。
- `DlgChoose(i)` 的 `i` 是**可见项**的序号（跳过 `passive`），所以"置灰但不隐藏"的 UI 一定要用返回列表里的顺序算下标，别直接用 `DlgOptions` 的下标。
- 节点边界：台词读完 → 有选项则 `Choose`；无选项但有 `@go` 则自动跳；都没有则 `Done`。目标节点会在同一次调用里进入并推出第一句，调用方不需要"再推一帧"。
- 一个节点内所有选项都被条件挡住 → `Broken` 并给出原因，不会卡死。
- `@set/@add/@if` 在每次进入节点时按行序执行；`@if` 命中即跳走，后续行不再执行。
- 防死循环：单节点命令链超过 10000 次判定为 `Broken`。

## 5. 变量与统计

| 函数 | 说明 |
| --- | --- |
| `DlgSetNum` / `DlgNum` / `DlgHasNum` | 整数变量，未定义读作 `0` |
| `DlgSetStr` / `DlgStr` | 字符串变量，未定义读作 `""` |
| `DlgVarCount` | 变量总数 |
| `DlgNode` / `DlgNodeVisits` | 当前节点 / 某节点被进入次数 |
| `DlgHistoryCount` / `DlgHistoryAt` | 进入过的节点序列（回放、成就、测试断言都能用） |
| `DlgMissing` | 插值缺键累计次数 |
| `DlgLineIndex` / `DlgLineTotal` | 节点内进度 |
| `DlgRestart(r, start)` | 回起点，清空历史与 `missing`，保留变量表 |

`DlgRestart` 刻意**保留变量**：二周目继承数值是常态，要清空就自己 `DlgSetNum(r, k, 0)`。

## 6. 工具函数

| 函数 | 说明 |
| --- | --- |
| `Version()` | `"1.0.0"` |
| `Fields(s)` | 按空白切词，不产生空项（`Split(" ")` 会产生空串） |
| `ParseNum(s)` | `ok` + `v`；只接受可选负号 + 十进制，`"1.5"`、`"1a"`、`"-"` 均失败 |
| `Interp(r, text)` | 单独对任意文本做插值（UI 复用同一套变量） |
| `DlgReport(sc)` | 人类可读的编译报告 |

## 7. 测试与限制

```powershell
$wang = "..\BlackEngine\build\toolchain\wang.exe"
& $wang check src\Dialogue233.wang
& $wang test tests -j 1          # 13 passed
& $wang run examples\Demo.wang
```

明确不做：

- 不做富文本标记（`[b]`、`<color>`）—— 交给渲染层的局部样式表。
- 不做语音/立绘绑定 —— 用 `DlgNode` / 台词序号做键，外部表查资源。
- 不做分支存档合并 —— 变量表是 `Map<string,int64>` + `Map<string,string>`，序列化交给 Save233。
- 不做正则、不做表达式求值器：条件只有"单变量 vs 常量"六种比较。要复杂逻辑就写 `@go` 到节点里用台词+选项表达，或者外部在 `DlgAdvance` 之间改变量。