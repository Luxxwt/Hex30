# Hex30-Lean

[English](README.md) | **中文**

本仓库给出 Friedman 六角格 `1-2-4-5-6` 问题的一个自包含 Lean 4 形式化证明：
最少需要 **30** 个格子。

问题要求：有限连通、无重复格，每格度数只能是 `1, 2, 4, 5, 6`，并且这五种度数
各出现相同次数。下界证明允许图形有孔。

形式化的主要结论：

| 定理 | 含义 |
| --- | --- |
| `H30.upper` | 存在恰好 30 个格子的合法构造。 |
| `H30.lower` | 任意合法构造至少有 30 个格子。 |
| `H30.optimum` | 最小值恰好为 30。 |

本仓库不主张首次发现该结果。

## 题目来源

Erich Friedman, Math Magic, problem 1216：
<https://erich-friedman.github.io/mathmagic/1216.html>

## 仓库结构

| 路径 | 说明 |
| --- | --- |
| [`Hex30.lean`](Hex30.lean) | 完整的 Lean 4 证明。 |
| [`hex.js`](hex.js) | 独立 JavaScript 程序，检查 30 格构造以及小规模中心格闭邻域计数。 |
| [`verified/`](verified/) | 原始验证日志。 |
| [`lean-toolchain`](lean-toolchain) | 固定 Lean 工具链版本（`leanprover/lean4:v4.37.1`）。 |
| [`.github/workflows/verify.yml`](.github/workflows/verify.yml) | GitHub Actions 工作流，自动检查 Lean 证明与 JavaScript 构造检查。 |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | 仓库文件的 SHA-256 校验和。 |

## 环境要求

- **Lean 4.37.1**（仅使用 `Std`，不依赖 Mathlib）。
- **Node.js**（可选，仅运行 `hex.js` 时需要）。

证明使用命令行 `lean` 可执行文件检查。可用
[elan](https://github.com/leanprover/elan) 安装固定版本：

```bash
elan toolchain install leanprover/lean4:v4.37.1
```

## 验证

在仓库根目录执行：

```bash
lean --version
lean Hex30.lean
node hex.js
```

`lean Hex30.lean` 应无错误结束，最后三行是主要定理的公理检查：

```text
'H30.upper' depends on axioms: [propext, Classical.choice, Quot.sound]
'H30.lower' depends on axioms: [propext, Classical.choice, Quot.sound]
'H30.optimum' depends on axioms: [propext, Classical.choice, Quot.sound]
```

`node hex.js` 应输出：

```text
1 1 7
2 9 10
3 99 12
4 1194 14
5 15198 16
witness 30 30 0,6,6,0,6,6,6 enclosed empty cells 0
```

原始输出保存在 [`verified/Lean.log`](verified/Lean.log) 与
[`verified/Node.log`](verified/Node.log)。GitHub Actions 会在每次 push 和
pull request 时运行同样的检查。

Windows 上若 `lean` 不在 `PATH` 中，可以直接调用 Lean 4.37.1 安装目录中的
`lean.exe`，例如：

```powershell
& "C:\path\to\lean-4.37.1\bin\lean.exe" Hex30.lean
```

## 证明概览

格子用 `Int × Int` 表示，`H30.ds` 给出六个六角格邻居方向。谓词
`H30.Valid` 对应题目条件：无重复格、连通、度数属于允许集合，并且度数
`1, 2, 4, 5, 6` 的出现次数相同。

- `H30.upper` 验证显式的 30 格构造。
- `H30.lower` 证明不存在少于 30 格的合法构造。
- `H30.optimum` 合并上下界，得到精确最优值。

证明只依赖 Lean 标准公理 `propext`、`Classical.choice` 和 `Quot.sound`，
由 `#print axioms` 输出确认。

## 许可

本仓库采用 [MIT License](LICENSE)。
