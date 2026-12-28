# Whyse

**Agentic coding, without being left in the dark.**

Whyse works like a senior colleague next to your AI agent. It guides you when you're unsure, builds to your specs when you're sure, and shows you what was chosen, so you learn while it builds and stay the owner.

<img src="assets/whyse.gif" width="100%" alt="AI stacks the blocks of a project while its owner is left in the dark. Whyse opens it up and shows three choices the AI made. The owner gets help choosing where the model runs, gives specs for the framework, and challenges how the data was split. AI keeps building meanwhile, and the whole project becomes theirs.">

AI agents can build a lot while you watch, and it's easy to end up in the dark. It works, but you don't know what was decided or why.

Whyse is a skill for AI coding agents. Use it if you build with AI and want to learn while you do it, keep up with what the agent is doing, and be able to explain the result. Say it like "wise".

## Start

```
npx skills add fammad/whyse
```

This asks which of your AI tools to install it for. Then open a project and type `/whyse`, or `$whyse` in Codex. You can type your answers or dictate them, in any language.

Whyse is plain text in the open [Agent Skills](https://agentskills.io) format, which Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot and others can read. It's new and hasn't been tried in most of them yet, so please open an issue if something doesn't work in yours.

<details>
<summary>Install without npx</summary>

Clone it into your tool's skills folder:

```
git clone https://github.com/fammad/whyse ~/.claude/skills/whyse    # Claude Code
git clone https://github.com/fammad/whyse ~/.agents/skills/whyse    # Codex
git clone https://github.com/fammad/whyse ~/.cursor/skills/whyse    # Cursor
git clone https://github.com/fammad/whyse ~/.gemini/skills/whyse    # Gemini CLI
git clone https://github.com/fammad/whyse ~/.copilot/skills/whyse   # GitHub Copilot
```

</details>

## How it works

1. **Set up.** Whyse asks what you want to make, how you would do it, whether there is hardware, and which tools you've chosen. If you haven't chosen, it helps you compare.
2. **Split the work.** Each task goes to you, to AI, or to both of you together. You decide.
3. **Build.** You make the choices that shape the project, such as the framework, the architecture, the data pipeline and how you evaluate it. The AI handles the small ones and lists what matters. While you think, it carries on with work that doesn't depend on your answer. How much runs in parallel depends on your AI tool.
4. **Catch up.** You get a short report: what is done, how it works, what was chosen for you, and what is still unsure.
5. **Finish.** You go through what is left. If you want, you get a one-page final report with your own reflection, and you choose what to save for future projects.

A choice made by AI becomes yours when you decide to keep it and write down why.

## Commands

You only need `/whyse`. The rest are shortcuts, and you can also say them in your own words.

| Type | When |
|---|---|
| `/whyse catchup` | You want to know what the AI did and why |
| `/whyse stuck` | Something doesn't work, in code or hardware |
| `/whyse learn` | You want to understand something you need now |
| `/whyse decide` | A choice would be hard to undo |
| `/whyse wrap` | You finished a piece of work |
| `/whyse from ../old-project` | You want lessons from an earlier project |

## It works for you

- **Not sure?** It explains the options, says which one it would take, and you choose.
- **Sure?** Give it the specs and it builds to them. It speaks up only if something would break.
- **Don't agree?** Challenge it. See below.

Whyse doesn't test you, score you or slow you down. It asks when your answer changes the work, and otherwise carries on. Skip any question and it picks a sensible default, then lists it so you can come back to it. In a hurry, say "just do it".

## You can challenge it

AI often sounds sure when it shouldn't be. So with each important choice, Whyse also tells you what speaks against it and what it hasn't checked. When you push back, it looks again. It changes the choice if you're right, and shows you the evidence if you're not.

## It stays in your folder

While you work, everything is in `WHYSE.md` in your project folder: tasks, decisions, choices made by AI, and what you learned. At the end you can add `WHYSE-REPORT.md`, a page you can share or attach to your work. You can read, edit or delete both.

Whyse keeps no profile of you and saves nothing anywhere else. You pick which decisions and lessons to save, and they move to a new project only when you ask with `/whyse from`. Two things are outside its control: your AI tool may have its own memory, and your conversation goes to the company behind the model you use, as in any other session.

## Why I made it

When I built [GazeMap](https://github.com/fammad/GazeMap), a model that estimates where someone is looking, I didn't know training pipelines well and sometimes trusted the AI without knowing why. I went back to the paper and worked until I understood what each change did. I wanted a tool that works that way with me from the start.

There is research behind the worry. In a [trial with 52 mostly junior developers](https://www.anthropic.com/research/AI-assistance-coding-skills), the group using AI scored 50% on a quiz about the code they had just written, against 67% for the group without it. How people used the AI made a difference. Whether Whyse helps has not been tested.

## Related work

- [grill-me and teach](https://github.com/mattpocock/skills) interview you about a plan, and give lessons on a topic.
- [know-your-code](https://github.com/MinitJain/know-your-code) teaches and quizzes you on your changes before you push.
- [learning-opportunities](https://github.com/DrCatHicks/learning-opportunities) offers learning exercises while you build. It shaped the rule to ask one question and stop.

Whyse borrows ideas from these and puts ownership in the middle: one list of what the AI chose, and one place where you make each choice yours.

## Limits

The AI can be wrong, about the work and about your reasons, so argue with it. It can't see your hardware or your screen unless you show it. For a team, install it inside the project, so everyone gets the same version.

Made by Fuad Mammadov. MIT licence.
