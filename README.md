# BlackEngine-Dialogue

BlackEngine 官方纯 Wang 文本剧情运行时：写手写剧本，编译成节点图，运行时逐行推进 —— 变量、条件选项、分支跳转、文本插值全都有。

零依赖、零系统调用，纯 Wang。

```
:: shop
@who 老板
你好，{player}。今天有 {gold} 块预算吧？
> 买杯咖啡 -> buy
> [if gold>=100] 买整套设备 -> rich
> 什么都不买 -> leave
```

```wang
import "Dialogue.wang" as dlg;

let sc = dlg.DlgCompile(STORY);
if (!sc.ok) { Io.Println(sc.Report()); return 1; }

let r = dlg.DlgNew(sc, "");
Io.Println(r.Speaker() + "：" + r.Line());
r.Advance();
```

## 装

```powershell
git clone https://github.com/neko233-com/BlackEngine-Dialogue.git
```

```wang
import "../BlackEngine-Dialogue/src/Dialogue.wang" as dlg;
```

## 能力

| 能力 | 说明 |
| --- | --- |
| 剧本 DSL | `::` 节点 / `@who` / `@set @add @sub` / `@if` / `@go` / `@end` / `>` 选项 |
| 条件 | 数字六种比较 `>= <= != == > <`；字符串变量支持 `==` / `!=` 与双引号字面量（`@if` 与选项条件都可用） |
| 条件选项 | `> [if gold>=100] ...`，不满足时可见但不可选（`passive`），UI 自己决定置灰还是隐藏 |
| 文本插值 | `{key}` 查字符串表与整数表，缺键**保留原文**并计数，不静默吞字 |
| 类型化状态 | `Status` 枚举：`Ready / Choose / Done / Broken`，`IsReady` 等快捷判断 |
| 编译期校验 | 重名节点、悬空跳转、选项无目标、条件语法错、节点外语句，全部带行号报错 |
| 可达性分析 | `Script.Unreachable()` 列出孤儿节点，`Report()` 给全文报告 |
| 运行统计 | 节点访问次数、历史节点序列、缺键次数、节点内进度、变量计数 |
| 工具方法 | `Restart(start)` 保留变量重入；`RestartFresh(start)` 清空变量重开一局 |
| 安全网 | 选项全被条件挡住 → `Broken` 报原因；单节点命令链 >10000 → `Broken`，不卡死 |

完整 API 与语义约定见 [`docs/Dialogue.md`](docs/Dialogue.md)。

## 边界

不做富文本标记、语音/立绘绑定、存档合并、正则与表达式求值器。条件只有"单变量 vs 常量"六种比较（含字符串相等）—— 够用，且能被策划读懂。

## 测试

```powershell
& wang check src\Dialogue.wang
& wang test tests -j 1              # 17 passed（解释器）
& wang run examples\Demo.wang
```

## 版本

1.0.0 — 方法式 API + `Status` 枚举 + 字符串条件 + `Unreachable` / `RestartFresh`。

## License

MIT