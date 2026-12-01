# MechWiki Design Skill

An agent skill that gives your AI assistant real mechanical-engineering calculators. It collects the working conditions through a form, calls [MechWiki](https://mechwiki.com), and hands back a printable evaluation report with the numbers, the checks, and an isometric sketch where one is available.

[中文说明](#中文说明)

## What it does

- **66 sizing calculators**: servo and stepper sizing for ball screws, belts, rack-and-pinion and rotary tables; cylinder bore and air consumption; vacuum cups; linear guide and bearing life; gears, belts and chains; springs, keys and fits; hydraulics; and more. Browse them at [mechwiki.com/calc](https://mechwiki.com/calc).
- **Motion selection**: describe a move (load, stroke, time, accuracy) and compare cylinder, electric actuator, servo module and direct-drive options.
- **Wiring**: cable-duct fill ratio, whole-machine cable lengths, and cable-carrier sizing.
- **Reports**: every result comes with a standalone HTML report (print to PDF) and a link that reopens the calculator with your inputs filled in.

The skill does not guess formulas. It reads the form definition from the site, asks only for the inputs that matter, and returns what the calculator computed, including warnings and the defaults it assumed.

## Install

As a Claude Code plugin:

```
/plugin marketplace add i-xiaoan/mechwiki-design-skill
/plugin install mechwiki-design@mechwiki-skills
```

With the `skills` CLI:

```bash
npx skills add i-xiaoan/mechwiki-design-skill
```

Or copy the `skills/mechwiki-design` folder into your skills directory by hand. Claude Code, for one user:

```bash
git clone https://github.com/i-xiaoan/mechwiki-design-skill.git
cp -r mechwiki-design-skill/skills/mechwiki-design ~/.claude/skills/
```

Claude Code, for one project: copy it to `.claude/skills/` in the repository instead.

Other agents that support the `SKILL.md` format can load the same folder.

### Codex, Antigravity, Grok Build, WorkBuddy

The skill uses the standard `SKILL.md` format, so it also works outside Claude Code. Copy `skills/mechwiki-design` to the agent's skills directory, or let the `skills` CLI do it with `-a`:

| Agent | Skills directory (user level) | `skills` CLI |
|---|---|---|
| OpenAI Codex | `~/.agents/skills/` | `npx skills add i-xiaoan/mechwiki-design-skill -a codex` |
| Google Antigravity | `~/.gemini/config/skills/` | `npx skills add i-xiaoan/mechwiki-design-skill -a antigravity` |
| Grok Build | `~/.grok/skills/` | `npx skills add i-xiaoan/mechwiki-design-skill -a grok` |
| WorkBuddy | `~/.workbuddy/skills/` | copy the folder by hand |

Antigravity can also install the repository as a plugin: `agy plugin install https://github.com/i-xiaoan/mechwiki-design-skill`.

Project-level installs go in `.agents/skills/` (Codex, Antigravity) or `.grok/skills/` (Grok Build).

Network access: the skill calls `https://mechwiki.com`. Codex and Antigravity run commands without network by default. In Codex, set `network_access = true` under `[sandbox_workspace_write]` in `~/.codex/config.toml`; in Antigravity, allow `mechwiki.com` when asked.

## Try it

Ask your assistant something like:

- "Size a pneumatic cylinder to lift 12 kg vertically at 0.5 MPa."
- "A ball screw moves 40 kg over 300 mm in 0.8 s. Which servo do I need?"
- "What is the fill ratio of a 60 × 40 mm duct with four Ø10 and two Ø8 cables?"

Sample reports are in [`skills/mechwiki-design/samples`](skills/mechwiki-design/samples).

## Good to know

- The skill needs network access to `mechwiki.com`. No account or API key is required.
- The public endpoint is rate limited per visitor per day. If you hit the limit, the skill gives you the calculator page with your inputs so you can continue in the browser.
- Results are engineering estimates. Check them against the manufacturer's catalogue before you order, and have a qualified engineer review anything safety-critical or lifting-related.
- The calculators and the reports are in Chinese at the moment. Your assistant can translate the results.

## License

The skill files in this repository are released under the [MIT License](LICENSE). The MechWiki website, its calculators, content and API are not part of this repository and remain the property of MechWiki.

---

## 中文说明

这是一个给 AI 助手用的机械设计技能包。助手按表单向你收集工况，调用 [MechWiki](https://mechwiki.com) 的计算器，返回一份可打印的评估报告：数值、校核提示，以及带轴测示意图的计算器会附图。

### 能做什么

- **66 个选型计算器**：丝杠、同步带、齿轮齿条、转盘的伺服和步进选型，气缸缸径与耗气量，真空吸盘，导轨和轴承寿命，齿轮、带、链，弹簧、键、配合，液压等。目录见 [mechwiki.com/calc](https://mechwiki.com/calc)。
- **从动作出发选型**：给出负载、行程、时间、精度，比较气缸、电缸、伺服模组和直驱方案。
- **布线计算**：线槽槽满率、整机下单线长、拖链选型。
- **评估报告**：每次计算都有一份独立的 HTML 报告（可打印成 PDF），以及一个带参数的链接，点开就回到网页计算器继续调。

技能不自己编公式。它读取网站的表单定义，只问会影响结果的参数，返回计算器算出的结果，包括警告和用到的默认值。

### 安装

Claude Code 里可以用 `/plugin marketplace add i-xiaoan/mechwiki-design-skill` 再 `/plugin install mechwiki-design@mechwiki-skills` 安装；或者用 `npx skills add i-xiaoan/mechwiki-design-skill`；也可以手动把 `skills/mechwiki-design` 文件夹复制到技能目录。Claude Code 个人使用放 `~/.claude/skills/`，项目内使用放仓库的 `.claude/skills/`。其他支持 `SKILL.md` 格式的助手可以直接加载这个文件夹。

Codex、Antigravity、Grok Build、WorkBuddy 也认这个格式：Codex 放 `~/.agents/skills/`，Antigravity 放 `~/.gemini/config/skills/`，Grok Build 放 `~/.grok/skills/`，WorkBuddy 放 `~/.workbuddy/skills/`。Codex 和 Antigravity 默认不联网，需要放行 `mechwiki.com`，做法见上面英文部分。

### 试一下

- “0.5 MPa 下垂直顶升 12 kg，选多大的气缸？”
- “滚珠丝杠带 40 kg 负载，0.8 秒走 300 mm，伺服怎么选？”
- “60 × 40 的线槽放四根 Φ10 和两根 Φ8，槽满率多少？”

报告样例在 [`skills/mechwiki-design/samples`](skills/mechwiki-design/samples)。

### 说明

- 需要能访问 `mechwiki.com`，不用注册，不用密钥。
- 公开接口按访客每天限次。超限时技能会给出带参数的网页入口，可以在浏览器里继续。
- 结果是工程估算。下单前请对照厂家样本复核；涉及人身安全或吊装的，请由有资质的工程师确认。
- 需要具体型号时，带着这组参数到网页上用小柏助手继续选型。

### 许可

本仓库的技能文件按 [MIT 许可](LICENSE) 发布。MechWiki 网站、计算器、内容和接口不属于本仓库，权利归 MechWiki 所有。
