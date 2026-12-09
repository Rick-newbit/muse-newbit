# muse-newbit

Muse 满血版 AGENTS.md：主动性学习＋并行派遣＋记忆自整理，一套搞定。

让 Muse 越用越顺手，而不是越用越累：主智能体负责听令、派活、盯进度、验收、汇报；遇到不会的先自学，不装死；记忆先记流水账，再定期归类整理。

## 里面有什么

- `AGENTS.md` —— 全局规则，只管「什么时候」：核心规则（时效性、服从度）、并行派遣、主动性学习、记忆整理、隐私防火墙五块
- `MEMORY.md` —— 记忆总入口的空白模板：上面路由表、下面流水账，格式和例子都写好了，AI 照着填
- `custom-skills/active-learning/` —— 主动性学习：被触发后「怎么学」的完整流程
- `custom-skills/memory-curator/` —— 记忆整理：把流水账归类成方法、规矩、决策、收藏

AGENTS.md 管触发，skill 管执行，两边分工，不重叠。

## 怎么装

别自己拷文件，让你的 Muse 来装——它会先体检、先问你，你拍板了它再动手。把下面这段话复制给它：

```
去 github.com/Rick-newbit/muse-newbit 帮我装这套满血 AGENTS。先别动手，先给我一份安装询问单：
1）先体检：看看我家目录现在有没有 AGENTS.md、MEMORY.md、memory/ 文件夹、custom-skills 里的同名 skill，分别是什么情况；
2）再询问：对着体检结果逐项让我选——要不要先备份；AGENTS.md 是全新安装，还是把新规则合并进我现有的；记忆模板是只补空架子，还是跳过；同名 skill 是换新版，还是留旧版；
3）我全选完你再执行。装完列个清单：装了什么、合并了什么、跳过了什么、备份在哪。
```

为什么要先问：这套东西进的是你自己的家目录，你原有的规则和记忆都是你的家当，不能说盖就盖。先体检、再对着实际情况做取舍，拍板的是你，AI 只负责摆清楚和执行——这样装，不丢东西，也不冲乱你原来的配置。

```
<家目录>/
├── AGENTS.md
├── MEMORY.md            # 路由表 + 流水账（仓库附空白模板）
├── memory/scenes/       # 大类文件（仓库附空白模板）
│   ├── 用户.md
│   ├── 规矩.md
│   ├── 方法.md
│   ├── 信息.md
│   ├── 事项.md
│   ├── 决策.md
│   └── 收藏.md
└── workspace/custom-skills/
    ├── active-learning/SKILL.md
    └── memory-curator/SKILL.md
```

## 许可证

MIT License，见 `LICENSE`。

作者：HoneyBiu（X）/ Rick-newbit（GitHub）
