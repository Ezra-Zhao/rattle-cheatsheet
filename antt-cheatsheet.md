# 🐜 AnTT 速查：Rattle 背后的证明助手

**AnTT** 是 Anthropic 为 Rattle 配套自研的证明助手：一个实现**笛卡尔立方体类型论（Cartesian cubical type theory）**的依赖类型系统，语法风格接近 Agda。Rattle 的契约、规格（`specs/`）与证明（`proofs/`）全部用 AnTT 书写。

**作者：** Guangyi Zhao · 2026 年 12 月 · 官方文档：`antt/docs/primer.md`（官方仓 https://github.com/anthropics/rattle ）

> **作者说明：** 本页为原创概括，非官方文档翻译。AnTT 的版权归 Anthropic PBC。

## 它和 Lean / Agda 的关键区别

| 维度 | AnTT 的做法 |
|---|---|
| 等式 | 等式就是**路径类型** `x ≡ y`（区间 `𝕀` 上的函数）；`refl`、`sym`、`ap`、函数外延性都是普通库定义，不靠特殊机制 |
| 目标状态 | **没有可变的目标状态**（与 Lean 不同）；`rw`、`simp`、`omega` 等「策略」本身是项，遵循双向类型检查规则 |
| 定义透明性 | 定义**默认不透明**，靠「受控展开」（`unfolding` 行 / `abbrev`）显式打开——为了缓存与可预测性 |
| 内核 | 有一个极小内核，会复核 elaborator 产出的每一项 |
| 规模化 | 按声明并行检查 + 缓存；冷启动检查 Mathlib 移植版（23 万余条定理）约 6 分钟（16 核，初步） |
| 设计取向 | 面向「以 AI 代理撰写为主的大型验证工程」：隐式参数与实例求解刻意选更可预测的算法，代价是人（或代理）有时要多写标注 |
| 经典数学 | 排中律、选择公理等按项目自选（`Prim.Axiom.lem` / `Prim.Axiom.ac`），用了哪些公理会被打印出来并传染给依赖方 |

## 五个命令

| 命令 | 用途 |
|---|---|
| `antt check --allow-holes 文件` | 日常工作命令：列出一个文件的目标（goals）与错误，允许留洞 |
| `antt check src` | 收官命令：无洞、无错误才退出码 0 |
| `antt info 文件:行:列` | 看某处是什么：洞的目标、名字的类型与定义位置 |
| `antt type 文件 名字` | 打印某个定义的类型（`antt nf` 看范式，`antt print` 看内核收下的原文） |
| `antt report 文件` | 把检查结果输出为 JSON，含每条声明的步数成本 |

退出码：0 = 接受；1 = 拒绝（文本有错或未完成）；2 = 调用方式错误；3 = 无法判定（撞步数/内存/栈上限，或 AnTT 自身缺陷）。

## 从 Lean / Agda / Rocq 过来：找不到的东西在这里

| 你想找的 | AnTT 里写什么 |
|---|---|
| `sorry` / `admit` | 留洞 `?`（可命名 `?name`），用 `--allow-holes` 检查 |
| `postulate` | `axiom f : A`（只有签名、无定义）；检查默认拒绝，须把全名列入项目的 `axioms` 名单，结论标 `accepted:with-axioms` |
| `by tac` 证明脚本 | 没有脚本；`rw`、`simp`、`search`、`grw`、`cc`、`omega`、`grind`、`grind_qf`、`hlevel`、`assumption`、`reify`、`first_of` 都是**项级调用** |
| `linarith` / `ring` / `decide` | 没有；原生自然数的线性算术用 `omega`（会展开乘积），`grind` 再并上等式与分情况 |
| 类型类 / instance 搜索 | 用记录 + 实例参数 `⦃m : Monoid A⦄` + 标 `instance` 的定义；没有强制转换（coercion） |
| `Prop` / `Set` | 宇宙是 `Type 0`、`Type ℓ`；「命题」= 至多一个元素（`IsProp`）的类型，「集合」= 路径成命题的类型（`IsSet`） |
| `∧` / `∨` | 合取写 `×`，析取写 `◌∨₁◌`（或用 `⊎` 做情况分析） |
| `fun x => e` | `λ x. e`（点号收尾绑定符） |
| `rfl` / `symm` / `trans` / `congr` | `refl` / `sym` / `p ∙ q` / `ap` |
| `if c then a else b` | `cond c a b`（`std.Bool`），或 `elim c [ true ↦ a \| false ↦ b ]` |
| `import` / `open` | `from M use a, b`；名字默认私有，`pub` 才公开 |
| `#check` / `#eval` | 命令行 `antt type` / `antt info` / `antt nf`（`--proofs` 连证明一起归约） |
| `@[reducible]` / `opaque` | `abbrev`（可穿透）/ 默认即不透明，临时打开写 `unfolding f` |
| 余归纳 / 流（stream） | 没有 codata；用 `std.M` 的 M-类型（W-类型在 `std.W`） |
| `maxHeartbeats` | `--step-limit N` |

## 语法易错点（实测向）

- **运算符两边必须留空格**：`n+n` 是一个名字；写 `n + n`、`x ≡ y`。`◌`（U+25CC）是运算符的参数占位符，如 `◌≡◌`、`¬◌`。
- **没有类型标注语法**：不能写 `(e : T)`，要用带类型的 `let x : T = e in …` 或给辅助定义写签名。
- **隐式参数按名给**：`f {x = e}`；实例参数用 `⦃o = e⦄`。AnTT 从不猜隐式参数——留空多半会报「unsolved」，照报错提示补即可。
- **数字字面量不能进模式**：`f 0 = …` 不行，要写 `f zero = …`。
- **模式里的裸名字会「绑变量」而非匹配**：拼错的构造器名会变成万能匹配变量（AnTT 会警告）；想匹配构造器要确保它在作用域内，或写全 `ℕ.zero`。
- **递归必须是结构递归**：对子项递归才认；其他情形用燃料（fuel）参数或 `WellFounded.fix`。
- **`×` 是扁平的**：`(a : A) × P a × Q a` 是三字段 `.0 .1 .2`，与 `(a : A) × (P a × Q a)` 不是一回事，元组嵌套必须与类型严格对应。
- 注释是 `-- …` 与 `{- … -}`；布局靠缩进；`λ`、`→`、`≡` 等符号没有 ASCII 替身。

## 一个完整小例子（出自官方 AnTT README）

用高阶归纳类型定义「无序的自然数多重集」`Bag`：交换相邻元素被声明为一条**路径构造器**，于是任何 `Bag` 上的函数都必须尊重无序性——`sum` 在交换情形下要给出等式成立的证明：

```antt
from std.Nat use add_left_comm, zero, ℕ, ◌+◌
from std.Path use refl, ◌≡◌

infixr 5 ◌∷◌
data Bag : Type 0 where
  [] : Bag
  ◌∷◌ : ℕ → Bag → Bag
  swap : (x y : ℕ) (xs : Bag) → x ∷ y ∷ xs ≡ y ∷ x ∷ xs

sum : Bag → ℕ
sum [] = zero
sum (x ∷ xs) = x + sum xs
sum (swap x y xs i) = add_left_comm x y (sum xs) i
```

## 在 Rattle 里 AnTT 出现在哪

| 位置 | 内容 |
|---|---|
| 函数头上的子句 | `requires { … }` / `ensures { … }` 里的命题 |
| `specs/` | 规格定义（契约的词汇表），契约只能引用这里和编译器生成的名字 |
| `proofs/` | 逐个「目标」的证明；编译器为每个函数生成一个 `needs` 记录类型，证明就是把这个记录填满 |
| `proofs/Invariants.antt` | 循环不变量与终止度量 |
| `proofs/Lib.antt` | 可设默认策略（如 `auto`）兜底未手写的目标 |

证明的日常循环：写 `?` 占位 → `antt check --allow-holes` 看目标与已知事实（`known.…`）→ 按分支 `elim` + `grind_qf` 之类收口 → 常用事实先在函数体里用 `prove! { … }` 立成局部引理 → 实在不行先查库里有没有现成引理（用 ripgrep 搜库源码，AnTT 没有按名/按命题搜索的功能）。

## 规模与可信基

- AnTT 已检查的战绩：Mathlib 近乎整体移植（23 万余条定理）；广义黎曼猜想某 Lean 证明的 1.4 GB 证明项（官方注明**未同行评审**）。
- 可信基要点（详见官方仓 `antt/README.md` 的 Trusted base 与 Rattle 的威胁模型）：AnTT 的生产实现是 Rust 写的，宿主构建时应开 `overflow-checks = true`；**AnTT 本身目前未经验证**，且与 Rattle 一样属研究预览、有已知问题，切勿用于生产判定。

---

**声明：** 本页为非官方中文速查，原创概括；AnTT 版权归 Anthropic PBC（Apache 2.0）。事实以官方仓库为准：https://github.com/anthropics/rattle
