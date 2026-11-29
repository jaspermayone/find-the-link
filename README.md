# find-the-link

An agent skill that finds the resource behind a "comment LINK and I'll DM you" post. It does not comment.

Many social posts show a tool, a prompt or a template, and then ask you to comment a keyword to get the link by DM. The DM frequently does not arrive. In most cases the resource is already public. This skill reads the post, decides where the resource is likely to be, and searches for it.

## Install

```sh
npx skills add jaspermayone/find-the-link
```

Or copy `SKILL.md` into a `find-the-link` folder in the skills directory of your agent, for example `~/.claude/skills/find-the-link/SKILL.md`.

## Use

Give your agent a post URL:

```
find the link: https://www.instagram.com/reel/...
```

The skill always ends with a fixed result block:

```
STATUS: FOUND
URL: https://x.com/brunovolpato/status/2124706066516885709
RESOURCE: Bruno Volpato's Wi-Fi diagnosis prompt (X thread)
MATCH: Exact
GATE: none
CREATOR: @sourcetms
KEYWORD: link
EVIDENCE: the caption credits "Bruno Volpato on X", and the thread author and topic agree
CONTENTS: a prompt that makes an AI agent diagnose and optimize Wi-Fi from the terminal
READ_VIA: browser
```

`STATUS` is `FOUND`, `NOT_PUBLIC` or `UNREADABLE`. A script can read the first line, so the skill also works in a headless run.

## How it works

1. **Read the post.** The skill uses text in the prompt, then a normal fetch, then a browser tool. A public Instagram post shows its full caption in a browser tab without sign-in.
2. **Decide the case.** The caption shows who made the resource.
   - Someone else made it (the caption credits a person or a product). The resource is public. Search for the original.
   - The creator made it. The resource is public only if the creator put it on a link hub, a website or another platform.
   - It is a paid product or a lead magnet. Find the landing page and report the gate.
3. **Search.** The creator's own files get a budget of one pass.
4. **Verify.** A candidate is a match only if the name, the features or the author agree with the post.
5. **Report.** The result is labelled `Exact`, `Likely` or `Equivalent`.

## What you need

- An agent that reads `SKILL.md` files and has web search.
- For Instagram and TikTok: a browser tool, or the caption pasted into the prompt. Those sites refuse a normal fetch. Without one of the two, the result is `UNREADABLE`.

## Limits

The skill does not do these things:

- Comment, DM, follow, like or sign in to a social platform.
- Enter your email address in a signup form.
- Go around a paywall or look for leaked copies of paid material.
- Use scraper services, mirrors or caches.

When the resource exists only in the creator's DM automation, the skill reports `NOT_PUBLIC` and stops. No search can find a file that is not on the web.

## Tests

| Post | Case | Result |
|---|---|---|
| A reel that credits another person's Wi-Fi prompt | Third-party resource | `FOUND`, Exact. One page read and one search. |
| A reel that offers the creator's own set of 14 Claude Code commands | Creator's own files | `NOT_PUBLIC`. No bio link, no website, no cross-post. |

Not tested yet:

- A headless browser. Instagram can show a login wall to one.
- Posts from TikTok, Threads, LinkedIn and YouTube as the input.

## Report a wrong result

Open an issue with the post URL and the result block. A wrong `Exact` label is the most important type of report.

## License

MIT
