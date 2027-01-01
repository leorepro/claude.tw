---
name: add-event
description: Add, update or archive a community event on the claude.tw homepage (index.html). Use when the user says 上新活動、新增活動、公告活動、更新活動、把活動放進歷史 or gives a Luma link for a new Claude Community Taiwan event.
---

# Add / archive an event on claude.tw

The whole site is one file: `index.html`. Events live in two sections:

- `#upcoming` (近期活動): one `<article class="ev-c">` card per upcoming event, or the `.no-upcoming` empty state when there is none.
- `#past-events` (歷史活動): a `.past-list` of `<a class="past-item">` rows, **newest first**.

All CSS for both already exists in the `<style>` block (`/* Upcoming: event card */` and `/* Past events */`). Do not add new CSS for a normal event; reuse the classes below.

## 1. Collect the facts first

Ask the user for anything missing — never invent times, venues or rules. Usually it is all on the Luma page.

| Field | Example |
|---|---|
| Luma URL | `https://luma.com/claude-9gpx` |
| Title (usually English, shared by zh/en) | `Taipei \| Claude Code Workshop` |
| Date + weekday | 2026-11-26, 週四 / THU |
| Time range | `18:30 – 21:00` |
| Venue (zh / en) | 臺北・南港 / Nangang, Taipei |
| Approval required? | yes → show the flag |
| One-paragraph description (zh / en) | what people will learn or do |
| Agenda: time + item (+ optional sub line) | `19:10 Workshop — Claude Code Mods` |
| Main session to highlight | the workshop / talk slot |
| 要帶什麼 / 現場提供 / 報名須知 | laptop, snacks, cancellation rule |

Everything user-visible is bilingual. If the user only gives Chinese, write the English yourself and show it to them.

## 2. Upcoming card template

Replace the `.no-upcoming` block (or add another `<article>` after an existing one, earliest event first) inside `#upcoming`, after the `.section-head` div:

```html
            <article class="ev-c">
                <header class="ev-c-head">
                    <div class="ev-c-date"><span>NOV</span><span class="d">26</span><span><span class="zh">週四</span><span class="en">THU</span></span></div>
                    <div class="ev-c-info">
                        <h3 class="ev-title">Taipei | Claude Code Workshop</h3>
                        <div class="ev-c-meta">
                            <span>18:30 – 21:00</span>
                            <span><span class="zh">臺北・南港</span><span class="en">Nangang, Taipei</span></span>
                            <span class="flag"><span class="zh">需主辦審核</span><span class="en">Approval required</span></span>
                        </div>
                    </div>
                    <a class="btn btn-primary ev-cta" href="LUMA_URL" target="_blank" rel="noopener noreferrer"><span class="zh">報名參加 ↗</span><span class="en">Register ↗</span></a>
                </header>
                <div class="ev-c-body">
                    <section>
                        <p class="ev-desc"><span class="zh">中文說明</span><span class="en">English description</span></p>
                        <ol class="ev-tl">
                            <li><span class="t">18:30</span><span class="dot" aria-hidden="true"></span><span class="what"><span class="name"><span class="zh">報到</span><span class="en">Check-in</span></span></span></li>
                            <li class="hl"><span class="t">19:10</span><span class="dot" aria-hidden="true"></span><span class="what"><span class="name">Workshop — 主題</span><span class="sub"><span class="zh">補充一行</span><span class="en">One-line detail</span></span></span></li>
                            <!-- one <li> per agenda item -->
                        </ol>
                    </section>
                    <aside class="ev-c-side">
                        <div class="ev-c-tile">
                            <h4 class="ev-label"><span class="zh">要帶什麼</span><span class="en">WHAT TO BRING</span></h4>
                            <p><span class="zh">…</span><span class="en">…</span></p>
                        </div>
                        <div class="ev-c-tile">
                            <h4 class="ev-label"><span class="zh">現場提供</span><span class="en">ON SITE</span></h4>
                            <p><span class="zh">…</span><span class="en">…</span></p>
                        </div>
                        <div class="ev-c-tile">
                            <h4 class="ev-label"><span class="zh">報名須知</span><span class="en">GOOD TO KNOW</span></h4>
                            <p><span class="zh">…</span><span class="en">…</span></p>
                        </div>
                    </aside>
                </div>
            </article>
```

### Style rules (what makes the card look right)

- **Date badge** `.ev-c-date`: three lines — 3-letter English month in caps (`NOV`), day number in `.d` (no leading zero), weekday as `週四` / `THU`.
- **Meta row** `.ev-c-meta`: time range with an en dash and spaces (`18:30 – 21:00`), then venue, then optional `.flag` for 需主辦審核 / Approval required (or another short warning such as 名額有限). Drop the flag if it does not apply.
- **Venue**: show only what Luma shows publicly. If the address is released after approval, give district only (臺北・南港).
- **CTA**: always `報名參加 ↗` / `Register ↗` to the Luma page, with `target="_blank" rel="noopener noreferrer"`.
- **Description** `.ev-desc`: one paragraph, 1–3 sentences, says what attendees will do or take away.
- **Agenda** `.ev-tl`: 24h `HH:MM` start times only, in order. Mark the one main session with `class="hl"` (filled dot, bold name). Use `.sub` for an optional second line (length, sign-up note). Keep names short — 報到 / Check-in, 開場 / Opening, 休息 / Break, 自由交流 / Networking.
- **Side tiles** `.ev-c-tile`: keep the three in this order: 要帶什麼 / WHAT TO BRING, 現場提供 / ON SITE, 報名須知 / GOOD TO KNOW. Skip a tile only if there is truly nothing to say. Each is one short `<p>`.
- **Bilingual**: every visible string is `<span class="zh">…</span><span class="en">…</span>` (the `中 / EN` toggle hides one via `.lang-zh .en, .lang-en .zh`). Text identical in both languages (event title, times, `Workshop — …`) can stay plain.
- Escape `&` as `&amp;` in HTML text.
- Use full-width `・` between place parts in Chinese, `·` in English.

## 3. Moving a finished event into history

When an event's date has passed:

1. Delete its `<article class="ev-c">` from `#upcoming`. If none remain, put back the empty state:

```html
            <div class="no-upcoming">
                <img src="scr/assets/clawd/clawd-coffee.png" alt="" aria-hidden="true">
                <div>
                    <h3><span class="zh">敬請期待下一個活動</span><span class="en">More good times ahead</span></h3>
                    <p><span class="zh">讓好點子再醞釀一下。新活動消息，將在這裡與你見面。</span><span class="en">A little time for fresh ideas to brew. Watch this space for our next gathering.</span></p>
                </div>
            </div>
```

2. Add a row at the **top** of `.past-list`:

```html
                <a class="past-item" href="LUMA_URL" target="_blank" rel="noopener noreferrer">
                    <time class="past-date" datetime="2026-11-26">2026.11.26</time>
                    <span class="past-body">
                        <span class="past-title">Taipei | Claude Code Workshop</span>
                        <span class="past-desc"><span class="zh">地點・一句話說明做了什麼。</span><span class="en">Venue · One sentence on what happened.</span></span>
                    </span>
                    <span class="past-cta"><span class="zh">活動頁</span><span class="en">Event page</span> ↗</span>
                </a>
```

- `datetime` is ISO `YYYY-MM-DD`; the visible date is `YYYY.MM.DD`.
- `.past-desc` pattern: `地點・說明` / `Venue · description`, written in past/neutral tense, one sentence, condensed from the card's description and main agenda item.
- Titles with zh/en versions use the two spans; English-only titles stay plain.

## 4. Other places to check

- `<head>` meta (`description`, `og:description`, `twitter:description`) hold an evergreen community description. Leave them unless the user asks to promote a specific event.
- The hero buttons link to `#upcoming`; no change needed.

## 5. Verify

1. Start the preview with `preview_start` name `claude-tw` (python http.server on port 4173, config in `.claude/launch.json`).
2. Check the `#upcoming` and `#past-events` sections in both languages (click `中 / EN`).
3. Check at mobile width (375px): the card collapses to one column, no horizontal scroll.
4. Screenshot as proof.

## 6. Commit

Commit message style is a short English imperative summary, e.g. `Announce Nov 26 Claude Code Workshop with redesigned event card`, `Move September 20 Build Day to past events`. On `main`, "commit 並 push" means push straight to `origin/main`.
