# /jingjian

A Claude Code skill that cuts a long answer down to the points that actually help. "Jingjian" (精简) is Chinese for "cut it down".

![Before and after /jingjian](images/before-after.png)

## Why I made it

Claude Code's answers are often too long for me. I can understand them, but something that fits on one page, it writes in ten.

(If I can't understand an answer, that's a different problem. For that I use Matt Pocock's [/wait-what](https://github.com/mattpocock/skills).)

First I turned on the official Concise output style and added rules to my CLAUDE.md. But it doesn't work every time. And not every answer needs it. Short answers are fine as they are. So I think it's best if I decide when an answer is too long, and ask for a cut myself.

So I just told it "make it shorter". It did get shorter, but sometimes it cut important points too. Then I tried "keep every fact". It only cut 4 to 15%.

I realized a long answer has maybe 100 points, and only about 15 actually solve my problem. The hard part is the balance: cut a lot, but keep the points that really matter.

## How it works

- It looks at what you asked right before that answer. That's the filter.
- For each point it asks one question: does this help with what you asked this time? If not, cut it.
- It keeps the answer and 3 to 5 main points, plus dates, numbers and risks that would change your decision.
- It keeps every source tag. If it drops them, Claude starts making things up.
- It splits long sentences, one idea per line.
- The last line lists what got cut, so you can still ask for it.
- The target is 1/4 to 1/3 of the original. If the result is still over half, it cuts another round.

On 3 real long answers it kept 36 to 47% of the words. My target is 1/4 to 1/3, so I'm still tuning it.

## Install

```bash
git clone https://github.com/Eriq7/claude-code-jingjian.git
mkdir -p ~/.claude/skills/jingjian
cp claude-code-jingjian/jingjian/SKILL.md ~/.claude/skills/jingjian/
```

## Half-width lines

When a line fills the whole screen, my eyes have to sweep all the way back to the left every line. Half-width lines read much faster for me.

I used to have a rule for this in the skill (about 35 Chinese characters per line), but Claude often went over it. Claude Code has an official setting that wraps the lines for you, so I use that now. Add this to `~/.claude/settings.json`:

```json
{
  "maxProseWidth": 75
}
```

75 is half of my 150-column terminal, so use half of yours (the minimum is 40). It works on all of Claude's answers, not just this skill. Tables and code blocks keep the full width. You need Claude Code v2.1.282 or later.

## Use

When an answer is too long, just say so: "make it shorter", "too long", "why are you telling me all this". Claude runs the skill on its last answer.

You can still type `/jingjian`, and add a note to narrow it, like `/jingjian just the conclusion`.

It doesn't run when you only add "keep it short" to a new question, when you want a file or an email shortened, or when you say you don't understand.

I tested the Chinese version on Opus 5.6, mostly with real messages from my own chats. It ran 30 out of 30 times when it should, and 0 out of 15 when it shouldn't. The English version got all 13 prompts right in a smaller test.

If you only want it when you type it, add `disable-model-invocation: true` to the block at the top of `SKILL.md`.

## 中文版

Chinese original: [zh/jingjian/SKILL.md](zh/jingjian/SKILL.md). Install it the same way, just copy that file instead.
