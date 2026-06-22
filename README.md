# Auto Fib Retracement 自动斐波那契回撤

ATAS 主图自动斐波那契回撤指标。指标会自动识别最近一段有效 ZigZag Swing，并基于 Swing 起点和终点绘制 Fib 回撤与扩展水平线。

## 功能概览

- 自动识别 Pivot High / Pivot Low
- 自动生成最近有效 ZigZag Swing
- 使用 `ATR / Close * 100 * Deviation` 动态偏差阈值过滤噪音
- 支持 `Depth` 控制 Pivot 确认深度
- 支持 Reverse 反向计算
- 支持 Fib 水平线左右延伸
- 支持显示 / 隐藏价格与级别
- 支持 Values / Percent 标签格式
- 支持 Left / Right 标签位置
- 支持相邻 Fib 区间淡色填充
- 支持价格穿越 Fib Level 的轻量圆点提示
- 独立 DLL，可单独导入 ATAS 使用

## 目录结构

```text
AtuoFibRetracement/
├─ AutoFibRetracement.cs
├─ AutoFibRetracement.csproj
├─ README.md
├─ docs/
│  ├─ 使用说明.md
│  └─ 代码逻辑说明.md
└─ release/
   └─ AutoFibRetracement.dll
```

## 编译

默认按 ATAS 安装路径引用依赖：

```powershell
dotnet build .\AutoFibRetracement.csproj -c Release
```

如果 ATAS 安装在其他路径，可以指定 `ATAS_BASE`：

```powershell
dotnet build .\AutoFibRetracement.csproj -c Release -p:ATAS_BASE="D:\Your\ATAS Platform"
```

编译后 DLL 位于：

```text
bin\Release\net10.0-windows\AutoFibRetracement.dll
```

发布版 DLL 位于：

```text
release\AutoFibRetracement.dll
```

## 安装

在 ATAS 中导入 `release\AutoFibRetracement.dll`，然后在指标列表中添加：

```text
Auto Fib Retracement 自动斐波那契回撤
```

## 说明

本指标只负责图表绘制和辅助分析，不包含交易执行功能。
