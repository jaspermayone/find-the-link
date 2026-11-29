---
name: find-the-link
description: Find the resource behind a "comment X and I'll DM you the link" social post without commenting. Use for any Instagram, TikTok, X, Threads, LinkedIn or YouTube link where the creator gates a tool, repo, template, prompt pack, guide or product behind a comment, DM or follow, and whenever the user says "find the thing" or "what is this link". Works attended or headless.
---

# Find the link

Creators gate links behind a comment because comments increase reach. An automation tool (ManyChat and similar) then sends the link by DM. The goal is to give the user the public URL so they do not have to comment, or to tell them fast and honestly that no public URL exists.

The resource is public in most cases where the creator shows a thing someone else made. It is frequently not public when the creator made the file themselves. Step 2 separates these cases because they need different effort.

## Headless runs

The skill must complete with no person present (a scheduled task, `claude -p`, a script). In a headless run:

- Do not ask questions. Make the decision and state it in the result.
- Always end with the result block from Step 5. The first line is a fixed status that a script can read.
- If you cannot read the post, return `UNREADABLE` with the reason. Do not guess the contents from the URL.

## Step 1. Read the post

You need the creator handle, what the resource is, and the trigger keyword. Use the first source that works:

1. Text in the prompt. If the caller supplied the caption, a transcript or a screenshot with the URL, use that and go to Step 2.
2. A normal fetch of the URL without tracking parameters (remove everything after the `?`). Instagram and TikTok usually refuse it.
3. A browser tool. This can be the user's browser, an in-app browser, or a headless browser such as a Playwright MCP server. Open the post in a new tab and read the page text. A public Instagram post shows the full caption, the date and recent comments without sign-in. Close the sign-up popup if it covers the page. Do not log in. Then open the creator profile and read the bio and the bio link. If the bio names a second account (a founder or a personal account), read that bio too. Close the tabs you opened.
4. Attended only: ask the user one time for the caption or a screenshot.
5. Headless with no source that worked: return `UNREADABLE`.

A headless browser can get a login wall where a normal browser does not. If the page text has no caption, treat the post as not read and continue down the list.

Do not use a scraper service, a mirror or a cache. Do not search the web for the post shortcode. It does not work.

Write down:

- Creator handle, display name, follower count
- The name of the resource, if the post gives one
- The type: repo, app, website, template, PDF guide, prompt or command pack, course, product
- The trigger keyword
- Exact phrases from the caption that you can search for
- Everything the caption says about the contents (file names, command names, feature list)
- Each person or product that the caption credits as the source

## Step 2. Decide which case this is

- Case A, third-party thing. The creator shows a tool, repo, prompt or product that someone else made. A caption that credits another person ("thanks to X for the prompt") is this case. Search for the thing itself. The creator is not the source. Success is likely.
- Case B, creator's own free file. A guide, template, prompt pack, command set or checklist the creator made. It is public only if the creator put it on a link hub, a website, a newsletter or another platform. Small accounts with no bio link usually send a private file by DM only.
- Case C, creator's own paid product or lead magnet. The DM goes to a checkout page or an email signup. Find the landing page and report the gate.

## Step 3. Search

Run independent searches in the same turn. Stop when you have a verified match.

Case A:

1. The credited person or the resource name, plus the topic. Official site, the original post, GitHub, Product Hunt, app store, launch threads.
2. If the name is not known, the described features plus the type ("open source tool that does X github").

Cases B and C:

1. The bio link and link hub from Step 1 (Linktree, Beacons, Stan Store, the creator's own domain).
2. The creator's brand name and real name plus the resource topic. This finds a website, newsletter (Substack, beehiiv), Gumroad or Notion page.
3. An exact caption phrase in quotes. Creators cross-post the same caption to LinkedIn, X, Threads, TikTok and YouTube, and those platforms allow a bare link.
4. The keyword plus the handle. Other people sometimes quote the DM link.

Search budget for Case B: one pass of the four searches above. If the creator has no bio link, no website and no cross-post, stop. More searches do not help, and they return unrelated results that look similar.

Before you report `NOT_PUBLIC` for Case B, read the creator's adjacent posts (the pinned posts and the posts before and after this one). They do not usually contain the link, but they frequently give more of the contents, for example a part 2 that lists the other half of a pack.

## Step 4. Verify

Fetch the candidate page before you report it. A search snippet of an unrelated page is not verification. A candidate is a match only if details agree with the post: the same name, the same features or file names, the same author, or the creator's own page links to it.

Exception: some sites refuse the fetch (x.com does). If the search result is the post itself, and its text shows the same author and the same content that the caption describes, you can accept it. Say in the evidence line that you verified from search result text.

Match labels:

- Exact: the resource the DM sends, or the original source of the thing shown
- Likely: the name or features agree but one detail is not confirmed. Say which detail.
- Equivalent: a different public resource that does the same job. Say what is different.

Do not report a guess as Exact. Do not report an Equivalent that you did not open. A wrong link wastes more of the user's time than "not found".

## Step 5. Result block

Always end with this block. Keep the field names and the order. Leave a field empty if it does not apply.

```
STATUS: FOUND | NOT_PUBLIC | UNREADABLE
URL:
RESOURCE:
MATCH: Exact | Likely | Equivalent
GATE: none | email signup | paid ($X) | DM only
CREATOR: @handle
KEYWORD:
EVIDENCE: one line
CONTENTS: what the post says is in the resource
READ_VIA: prompt text | fetch | browser
```

In an attended run, put one or two plain sentences above the block and then give the options that apply:

- If the original source is different from the creator, say so.
- If the status is `NOT_PUBLIC` and the page text shows the user's own handle in the comments, tell them they already commented and the DM should arrive.
- If the status is `NOT_PUBLIC` and the resource is prompts, commands, a checklist or a template that the caption describes, offer to write an equivalent from that description. Label it as your version, not the creator's file. In a headless run, do not write it unless the prompt asked for it.

## Limits

- Do not comment, DM, follow, like, or sign in to a social platform for the user. Avoiding that is the purpose of the skill.
- Do not enter the user's email address in a signup form. Report the gate and let the user decide.
- Do not go around a paywall or look for leaked copies of paid material. If the resource is paid, give the official page and the price.
- Read pages only in a browser tab or with the fetch tool. No scraper services, mirrors or caches.
