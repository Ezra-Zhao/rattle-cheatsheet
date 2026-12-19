# 🔏 Rattle 中文速查：让 AI 写的代码自带数学证明

一页看懂 **Rattle**（Anthropic，2026-12-17 开源）：一门长得像 Rust 的编程语言，但每个函数都要带上**契约**，编译时把契约变成数学证明题，证明过不了就编译不过——而且证明一路管到最终生成的 x86 机器码字节。

**作者：** Guangyi Zhao · 2026 年 12 月
**官方仓库：** https://github.com/anthropics/rattle （2026-12-17 上线，Apache 2.0；2026-12-18 本页整理时已约 8,100 星）

> **作者说明：** 本页是作者研读官方公开文档后撰写的原创中文概括，不是官方文档的翻译或复制。代码片段仅引用官方 README 中的短示例并注明出处。Rattle 与 AnTT 的版权归 Anthropic PBC。

---

支持与更多：[GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

## ⚠️ 先说状态：这是研究预览，不是产品

| 事项 | 实际情况（官方 README 原口径） |
|---|---|
| 维护状态 | **Research preview：不维护、不接受贡献** |
| 安全审计 | **未做安全审计**，官方明说不要用于部署、不要拿它验证不可信代码 |
| 已知问题 | Rattle 与 AnTT **都有已知漏洞（known holes）**，且可能还有未知的 |
| 支持平台 | 仅 **x86-64 Linux**，无 glibc；没有包管理器、没有注册表 |
| 证明的终点 | 证明落在「x86 处理器 + Linux 的形式化模型」上，模型与真实硬件的吻合是**测试验证的、不是证明的** |
| 被信任的部分 | 表面语言尚无形式语义，源码→MIR 的前端编译属于**受信任**环节；自举依赖的 AnTT 本身尚未被验证 |
| 无证明构建 | `rattle build --unproved` 可以跳过证明，但官方明确：**这类构建不提供任何保证**，连安全代码都可能破坏内存 |

一句话：它现在的价值是**看清一个方向**，不是拿去上线。

## 一句话定义

> Rattle = Rust 的语法与所有权模型 + 函数级契约（`requires` / `ensures`）+ 一个证明助手（AnTT）+ 一套 x86 形式化模型，让「程序正确」从测试问题变成编译期必须交卷的证明题。

## 为什么值得关注

1. **它瞄准的是 AI 写代码时代的真瓶颈。** 当大模型写下大部分代码，人审不过来、测试覆盖不全。Rattle 的赌注是：人不必逐行读代码，只读一小份**规格（契约）**，实现是否符合规格由机器检查的证明说了算。
2. **验证深度前所未有。** 以往的形式化验证多停在源码或中间层；Rattle 的契约被提升为对 MIR（编译器中间表示）的证明义务，后端每一步降级都要证明保持语义，最终定理落在**可执行文件的字节**在 x86 模型上运行的含义上。
3. **为「模型越来越聪明」而设计。** 官方明说其设计意图是随模型智能扩展：更聪明的模型可以帮着把更复杂实现的证明机械化。仓库还自带两个 Agent Skills 文件（`skills/rattle/SKILL.md`、`skills/antt/SKILL.md`），就是给 AI 编程助手直接读的说明书。
4. **筹码下得很大。** 仓库里不只有一个语言：还有一个自研证明助手、一套能启动 Linux 的 x86 形式化模型、一个自举（用自己编译自己）的编译器，以及把 Lean 数学库 Mathlib 近乎整体（23 万余条定理）翻译并检查通过的战绩。

## 仓库里有什么

| 目录 | 内容 |
|---|---|
| `rattle/` | 语言本体：编译器、程序逻辑、标准库、示例 |
| `antt/` | AnTT：依赖类型论证明助手，契约与证明都写在它里面 |
| `x86-model/` | x86 处理器与 Linux 进程的形式化模型（Lean 与 AnTT 双份实现） |
| `skills/` | 给 AI 助手用的两份 SKILL.md（Rattle 一份、AnTT 一份） |

## 核心概念速查

| 概念 | 一句话理解 |
|---|---|
| 契约（contract） | 写在函数头上的「假设」与「保证」，用 AnTT 命题表达，编译时必须被证明 |
| `requires { P }` | 调用方义务：每个已验证的调用者必须先证明 P 成立；运行时不做任何检查 |
| `ensures { Q }` | 函数保证：只要函数返回，Q 必须成立；返回值在子句里叫 `result` |
| AnTT | Anthropic 自研的证明助手（笛卡尔立方体类型论，语法近 Agda），契约、规格、证明都用它写；详见 [AnTT 速查](antt-cheatsheet.md) |
| MIR | 编译器中间表示，拥有完整的形式语义；契约的证明义务就建立在 MIR 之上 |
| 证明义务 / 目标（goal） | 编译器把契约拆成的待证事实；借用检查器能自动消解常规项，剩下的留给默认策略或手写证明 |
| `specs/` | 每个 crate 存放规格定义（AnTT 写的「词汇表」）的目录，契约只能调用这里的定义，不能调用 Rattle 函数 |
| `ghost`（幽灵代码） | 只存在于证明中的字段与定义，运行时不存在、不花一分钱性能 |
| 模型（Model）/ 不变量（invariant） | 类型在契约眼中的数学替身 / 每个该类型的值都必须恒成立的事实 |
| 自举（bootstrap） | 编译器用 Rattle 写成，再由 AnTT 把它编译出来，最后自编译多次、要求末两次产物逐字节一致 |
| Rust 方言（dialect） | `#![dialect(Rust)]` 或 `.rs` 文件：普通 Rust 写法，溢出/越界改为 panic，可先只拿内存安全证明、零手写证明起步 |
| 线性类型 | Rattle 默认值必须被恰好消费一次；想要 Rust 式「出作用域自动析构」要显式 `#[derive(Drop)]` |

## 契约速查

### 子句与属性一览

| 写法 | 含义 |
|---|---|
| 无契约 | 只保证无未定义行为、除参数/静态量外不做 IO；但仍可能 panic 或不返回 |
| `requires { P }` | 调用前必须成立（调用方证明） |
| `ensures { Q }` | 返回时必须成立 |
| `#[never_panics]` | 保证不 panic |
| `#[total]` | 保证不 panic 且（在无线程饿死时）必然终止；total 代码不做 IO |
| `#[unconfined]` | 放开限制：可以退出进程、任意 IO（如 `println!` 需要它，代价是 `main` 什么都保证不了） |
| `#![total]` / `#[partial]` | 全 crate 默认 total / 单个函数退出 total |

### 例 1：没有边界检查的 `Vec` 访问（出自官方 README）

思路：把「下标在界内」的责任写进 `requires`，由每个调用方去证明，函数体内于是可以放心用裸指针、省掉运行时检查。

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

读法要点：`&` 引用的当前值写作 `x.now`；`&mut` 则有调用前 `x.old` 与借用结束时 `x.new`。契约里 `u8` 就是自然数、`Vec` 就是列表，`≡` 是相等，函数应用不用括号（`specs.IsAt self.now index result.now` 相当于其他语言的 `IsAt(self, index, result)`）。

### 例 2：`&mut` 的前后条件（概括自官方 Guide）

```rattle
pub fn push(&mut self, value: T)
    ensures { self.new ≡ self.old ++ [ value ] }
```

即：「新向量 = 旧向量在末尾接上一个 `value`」。契约描述的是数学值的前后关系，与内存布局无关。

## 运算符即证明义务（与 Rust 最大的不同）

Rattle **不在运行时**检查溢出和越界——每个这类运算都生成一条要你证明的义务：

| 你写的 | 你要证明的 |
|---|---|
| `a + b`、`a - b`、`a * b`、`-a` | 不溢出 |
| `a / b`、`a % b` | `b` 非零，且商不溢出 |
| `a << n`、`a >> n` | `n` 非负且小于 `a` 的位数 |
| `a[i]` | `i` 在界内 |
| `&a[i..j]` | 区间在界内；字符串还要落在字符边界上 |
| `n as u8` | 数值装得下 |
| `f32` / `f64` 算术 | 结果不是 NaN |

想绕开：用 `wrapping_add` 等回绕方法、或 `std::num::MaybeNan<f64>` 显式允许 NaN。循环要配**循环不变量**，循环与递归要终止还要给**度量（measure）**（一个每轮严格变小的数）。

## Rattle vs Rust 对照

| 维度 | Rust | Rattle |
|---|---|---|
| 溢出/越界 | debug 构建运行时检查、panic | 无运行时检查，改为编译期证明义务 |
| panic 后果 | 默认展开（unwind） | 直接 abort（SIGILL），不跑析构 |
| 类型默认 | 仿射（可丢弃） | **线性**（必须消费恰好一次），`Drop`/`Copy` 需显式派生或实现 |
| `str`、`[T]`、`dyn Trait` | 是一等类型 | 不是类型本体，`&[T]`、`Box<dyn Trait>` 是双字库结构体 |
| trait 实现 | 只要求类型对 | 手写 `PartialEq`/`Ord` 等还要**证明其法则**（如传递性） |
| 死锁 | 不保证 | `Mutex<T, Leveled>` 给锁分级并证明取锁顺序，可证无死锁 |
| 泛型编译 | 单态化 | 单态化只是优化选项，也可以像 Swift 那样运行时传尺寸只编译一份；无论哪种只验证一次 |
| 工具链 | cargo + 包注册表 | Bazel 驱动的单仓模式；无过程宏、无构建脚本、无包管理器 |
| 缺失件 | — | 无 `static mut`、`union`、`asm!` 宏、`core::arch`、`include_bytes!`；标准库缺 `mmap`、`io_uring`、不能启动进程 |

## 三大演示（外加两个）

| 演示 | 内容 | 说明 |
|---|---|---|
| 已验证的 zlib | 解压整文件，初步基准约为 libdeflate 的 **1.5 倍**速 | 三份实现共用同一份约 500 行规格，连内联 AVX-512 汇编都被证明 |
| 已验证的光线追踪器 | 从实数物理（渲染方程）一路证到浮点、SIMD 与多线程 | 规格被证明收敛于渲染方程；在数百万形状上与工业级追踪器可比（初步） |
| 已验证的小编译器 | 把一个表达式语言编译成 x86 可执行文件 | 规格就是一个解释器，核心定理只有一行：Linux 装载运行这些字节时，打印的正是解释器的返回值 |
| AnTT × Mathlib | Lean 的 Mathlib 近乎整体翻译成 AnTT 库并检查通过 | 23 万余条定理；冷启动约 6 分钟（16 核，初步计时） |
| x86 模型跑真软件 | 在形式化模型上从复位启动 Linux 到 shell（四核），还能再嵌套一层虚拟机 | GCC、Python、带 JIT 的 Java、nginx、Doom、甚至 Lean 本人都能在模型上跑 |

> 注意分寸：广义黎曼猜想的一个 Lean 证明也被翻译成 1.4 GB 的 AnTT 证明项并检查通过，但官方明确标注**该证明未经同行评审**——检查器验的是「证明项合法」，不等于数学界已认可该成果。

## 构建与上手

| 事项 | 要求 |
|---|---|
| 运行环境 | x86-64 Linux（需 AVX2）、16 GiB 内存、约 10 GB 磁盘、gcc、Bazelisk（作 `bazel`） |
| 从源码自举编译器 | 12 核约 **4–6 小时**，需 **32 GiB 内存** 与 rustup；产物在 `rattle/build/rattle` |
| 单独构建 AnTT | `cargo build --release -p antt`，约 15 分钟、9 GiB 内存（需 rustup 拉取其锁定的 Rust nightly） |
| 第一次构建的心理预期 | 先检查逻辑与标准库一遍，12 核约 5 分钟；全量测试两套分别约 90 分钟与 45 分钟量级 |

常用命令（在 `rattle/` 目录内）：

```sh
echo hello | bazel run //tests/programs/cat   # 证明并运行一个"原样复制输入"的程序
bazel run //PACKAGE:NAME.dev                  # 增量检查：只复查改动处（可加 -- --only 前缀 缩小到指定函数）
bazel build                                   # 完整构建 = 完整验证，证明不过则失败
bazel test //tests/runner/stack:stack_test    # 跑某个 crate 的 #[test]
```

迭代技巧：先用 Rust 方言写普通代码拿内存安全证明；卡住时 `bazel run ...dev` 看未闭合目标（open goals），逐个补不变量或引理——官方 SKILL.md 直言「二十轮以上很正常」。

## 给 AI 助手的工作方式

官方仓 `skills/` 里有两份 Agent Skills 格式的说明书：`skills/rattle/SKILL.md`（写 Rattle、补契约、追目标的工作循环）与 `skills/antt/SKILL.md`（AnTT 语法与策略）。把它们放进你的编程助手的 skills 目录，助手就能按官方套路干活：写规格→跑增量检查→读未闭合目标→先补循环不变量→逐个目标收口→`bazel build` 退出码 0 才算完。红线也写在里面：**不许靠弱化契约、加强 `requires` 或塞 `unproved`/公理来「过关」**。

## 官方文档地图

| 想读什么 | 去哪 |
|---|---|
| 语言导览 | `rattle/docs/GUIDE.md` |
| 语言参考（细节与边角） | `rattle/docs/REFERENCE.md` |
| AnTT 入门 | `antt/docs/primer.md`（及同目录 `primer-*.md` 细则） |
| 威胁模型（信任基与已知漏洞） | `rattle/docs/THREAT_MODEL.md` |
| 手写分离逻辑证明 | `rattle/docs/BY_HAND.md` |
| 学术渊源 | `rattle/RELATED_WORK.md`（RustBelt/Iris、CompCert、MiniRust 等） |

## 更多

- [AnTT 证明助手速查](antt-cheatsheet.md)
- [常见问题 FAQ](faq.md)

---

**声明：** 本仓库为非官方中文速查总结，全部内容为作者原创概括；Rattle、AnTT 及相关名称与代码的版权归 Anthropic PBC（Apache 2.0）。事实以官方仓库为准：https://github.com/anthropics/rattle
