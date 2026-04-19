# 把人类判断蒸馏成 Claude agent skills
### Distilling human judgment into Claude agent skills

AI 越来越聪明，但更好的判断仍然来自人。我把书、letter、podcast 里"想清楚了"的判断，蒸馏成 agent 可以**按需加载**的 skill。

> AI keeps getting smarter, but better judgment still comes from humans. I distill that judgment from books, letters, and podcasts into skills an agent can load on demand.

## 在做 / Building

**[MasterSkills.md](https://masterskills.md)** — a library of Claude agent skills · 一个 Claude agent skill 图书馆。

每个 skill 都从一个具体 source 蒸馏而来。唯一的标准：

> 加载之后，Claude 在这一类问题上的回答**测得到地**比之前好。
> Not more structured. Not more faithful. Not more like the thinker. **Better.**

## Featured skills

| Skill | What it does |
|---|---|
| [`distill-to-skill`](https://github.com/EdLuxAI/distill-to-skill) | The meta-framework: turn any book / letter / podcast into a skill that meets the bar above |
| [`trumps-ten-commandments-skills`](https://github.com/EdLuxAI/trumps-ten-commandments-skills) | 9 skills for identifying and countering dominance-seeking leadership tactics |
| [`li-lu-worldly-wisdom`](https://github.com/EdLuxAI/li-lu-worldly-wisdom) | 18 mental models + 8-step decision framework from Li Lu's 139-book reading list |
| [`money-brain`](https://github.com/EdLuxAI/money-brain) | 搞钱脑 — a monetization-thinking engine |

## How to use

Drop a skill folder into `~/.claude/skills/`. Claude loads it when the situation matches.

把 skill 文件夹放进 `~/.claude/skills/`，Claude 在匹配场景时会自动加载。

---

Hong Kong · [masterskills.md](https://masterskills.md)
