# BlackEngine-Dialogue233

给 BlackEngine / Wang 游戏用的**文本驱动剧情运行时**：写手写剧本，编译成节点图，运行时逐行推进 —— 变量、条件选项、分支跳转、文本插值全都有。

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
import "Dialogue233.wang" as dlg;

let sc = dlg.DlgCompile(STORY);
if (!sc.ok) { Io.Println(dlg.DlgReport(sc)); return 1; }

let r = dlg.DlgNew(sc, "");
Io.Println(dlg.DlgSpeaker(r) + "：" + dlg.DlgLine(r));
dlg.DlgAdvance(r);
```

## 装

```powershell
git clone https://github.com/neko233-com/BlackEngine-Dialogue233.git
```

```wang
import "../BlackEngine-Dialogue233/src/Dialogue233.wang" as dlg;
```

## 能力

| 能力 | 说明 |
| --- | --- |
| 剧本 DSL | `::` 节点 / `@who` / `@set @add @sub` / `@if` / `@go` / `@end` / `>` 选项 |
| 条件选项 | `> [if gold>=100] ...`，不满足时可见但不可选（`passive`），UI 自己决定置灰还是隐藏 |
| 文本插值 | `{key}` 查字符串表与整数表，缺键**保留原文**并计数，不静默吞字 |
| 编译期校验 | 重名节点、悬空跳转、选项无目标、未闭合条件、节点外语句，全部带行号报错 |
| 可达性分析 | `DlgReport` 直接列出孤儿节点 |
| 运行统计 | 节点访问次数、历史节点序列、缺键次数、节点内进度 |
| 安全网 | 选项全被条件挡住 → `Broken` 报原因；单节点命令链 >10000 → `Broken`，不卡死 |

完整 API 与语义约定见 [`docs/Dialogue233.md`](docs/Dialogue233.md)。

## 边界

不做富文本标记、语音/立绘绑定、存档合并、正则与表达式求值器。条件只有"单变量 vs 常量"六种比较 —— 够用，且能被策划读懂。

## 测试

```powershell
$wang = "..\BlackEngine\build\toolchain\wang.exe"
& $wang check src\Dialogue233.wang
& $wang test tests -j 1              # 13 passed
& $wang run examples\Demo.wang
```

## 版本

1.0.0 — 首版，DSL + 12 个 API 分组。

## License

MIT