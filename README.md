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

1. 把 `AGENTS.md`、`MEMORY.md` 和 `memory/` 文件夹放进家目录（scenes 里是四个大类的空白模板，写着各自的格式和例子）
2. 把 `custom-skills/` 里的两个 skill 连文件夹放进工作区的 `custom-skills/`——仓库里的文件夹名和 Muse 实际用的完全一致，照原样搬，不用改名——自己装的技能都放这里；系统自带的 skills 目录是官方的，只读、还会被更新覆盖，别往里放
3. 跟 Muse 说一句「读一下 AGENTS.md，以后按它办事」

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

PolyForm Noncommercial 1.0.0：个人免费使用，禁止商业使用。见 `LICENSE`。

作者：HoneyBiu（X）/ Rick-newbit（GitHub）
