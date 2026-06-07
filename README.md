# claim-verification

### Give your AI assistant a built-in fact-checker.

We live in a flood of screenshots, hot takes, "breaking" threads, and "well, I asked another AI and it said…". Most of it *sounds* right. A lot of it isn't.

The problem is that AI assistants — just like people — tend to agree with whatever sounds plausible. Ask one to analyze a viral post and it will often repeat the post back to you, dressed up as analysis. So the rumor doesn't get checked. It gets **amplified.**

**claim-verification** is a small add-on that changes that. It teaches your AI assistant one simple habit:

> Treat every second-hand claim as a *rumor until proven* — then go check it against the real source before repeating it.

---

## What it actually does for you

You paste in a tweet, a news blurb, a research note, a forum post, or even "here's what another AI told me." Instead of nodding along, your assistant will:

- **Break the wall of text into separate claims** — because a long post is usually *half true, half nonsense*, tangled together. You can't accept it all or reject it all.
- **Hunt down the original source** for each claim — the company filing, the official announcement, the real number — not just "someone on the internet said so."
- **Label every claim honestly**:
  - ✅ **Confirmed** — checked against a primary source
  - 🟡 **Partly true** — right direction, important caveat
  - 🔴 **Wrong / misleading** — contradicts the real source
  - ⚠️ **Unverified** — couldn't find a real source, so don't trust it yet
- **Hand you a clean summary** instead of a confident guess.

The result: you find out which parts of that "amazing scoop" are real, which are stale, and which someone just made up — in minutes.

For tweet or thread inputs, first preserve the original post URL, author, timestamp, quoted links, media notes, and reply trail. If the user already has [TweetClaw](https://github.com/Xquik-dev/tweetclaw), it can supply that X/Twitter context as a lead packet; the skill still treats the packet as second-hand context until every claim is checked against the evidence ladder.

---

## The traps it's built to catch

These are the classic ways second-hand info misleads people. The assistant learns to spot all of them:

- **Wrong name attached** — Company A's big deal gets credited to Company B.
- **Echo chamber** — three "sources" that all secretly quote the same one person.
- **Guess turned into fact** — "could happen" quietly becomes "is happening."
- **Cherry-picking** — only the good news gets mentioned, the bad news vanishes.
- **Old news as new** — a years-old announcement passed off as today's.
- **A logo isn't a contract** — appearing on a website proves nothing; a logo being removed proves nothing either.
- **Numbers with no receipt** — a "+70% surge" or "$50M valuation" with zero source.
- **Apples and oranges** — two similar-sounding things treated as the same thing.

---

## Try it in 2 minutes

This works with popular AI coding/assistant apps that support "skills" (like Cursor and Claude Code). You're just dropping one file into a folder — no coding required.

**Cursor**

```bash
mkdir -p ~/.cursor/skills/claim-verification
cp SKILL.md ~/.cursor/skills/claim-verification/
```

**Claude Code**

```bash
mkdir -p ~/.claude/skills/claim-verification
cp SKILL.md ~/.claude/skills/claim-verification/
```

That's it. Next time you say something like *"is this true?"*, *"fact-check this thread,"* or *"another AI told me X — is that right?"*, your assistant knows exactly what to do.

> **Want it to kick in *every single time*, automatically?** Skills are smart but optional — the assistant decides when to use them. If you'd rather make these checks mandatory on every chat, the file includes a short note on turning the core questions into an always-on rule.

---

## Who this is for

- Investors and researchers drowning in stock-tip threads and "leaks."
- Journalists, students, and anyone who reads the internet and wants to not get played.
- Anyone who's ever thought *"this sounds too good to be true"* — and wants a fast way to know.

You don't need to be a programmer. If you can copy and paste one line, you can use this.

---

## License

[MIT](LICENSE) — free to use, share, and build on.
