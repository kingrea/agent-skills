---
name: disclosure-audit
description: 'Audit an existing screen (a dashboard, settings page, admin panel or other technical interface) for information that has not earned its place, and recommend what to cut, merge, quieten, show on request or move behind an action. Use this whenever the user says a page feels cluttered, busy, noisy or overwhelming, asks what can be removed, hidden or simplified on a screen, mentions progressive disclosure, details on demand, redundant warnings, too many badges or alerts, or "too much information", even if they never say "audit". It is subtractive only: it does not propose styling or layouts, and it is not an accessibility review or a general design critique.'
---

# Disclosure audit

Technical interfaces accumulate. Each element was added by someone asking "could this be useful?", and almost anything could be. This audit asks a harder question: what does the person need on screen to do what they came for? Everything else has to argue for its place.

That reverses the usual burden. Here an element is removed or demoted unless there is a reason to keep it, because "it might help someone" is how the page got crowded in the first place.

The audit is subtractive. It says what to cut, combine, quieten or move, and describes what is left. It does not say how the page should look. Layout, styling and components stay open for whoever designs it, so the audit never locks in visual decisions.

It recommends. Do not change code or file work items unless the user asks.

## 1. Fix the page's job

Before judging anything, write down:

- **Who** comes to this page, and how often.
- **The most common thing they come to do**: one action, or one question they want answered.
- **What they must see** to do that.

Every later verdict depends on this. The same badge is essential on a page people visit to check status and noise on a page people visit to add something.

Find the job in the code first: the route and its permissions, what the primary button does, the README or changelog entry for the page. If that leaves it open and the user is there to ask, ask one question, about the most common action. If you cannot ask, pick the most likely job and state it as an assumption at the top of the report so it can be corrected.

A page can serve two audiences, such as administrators and members. Record each one. An element can be right for one and noise for the other, and the verdict can say so.

The user may ask about part of a page: one kind of card, one state, one panel. Fix the job of that part too, because it can differ from the page's. A page whose main button is "Add" still has cards for things already added, and a person looking at one of those is checking it or fixing it, not adding. Judge the elements in scope against the part's job, and name the page's job in a clause so the difference is visible.

## 2. Inventory what a person can see

List every visible element: headings, introductory text, each line of text inside a card or row, badges, alerts, icons that carry meaning, buttons, links, fields, and empty-state messages.

Much clutter is conditional, so read the template and whatever feeds it, and follow strings into helper functions, where the wording often lives. Then walk the states:

- nothing set up yet
- some things set up
- everything fine
- something broken or needing attention
- each role that sees a different page

For each element, note when it appears. For anything inside a repeated item, note how often it repeats: one line per card on a page of twelve cards is twelve lines.

If a screenshot or a running app is available, look at it as well. The code tells you the states; the screen tells you how much weight each element has.

Two things to mark while listing:

**Clusters.** A cluster is several elements that state one fact. A working item might say so with a badge, a sentence, a coloured box and a "last checked" line. A failure might appear as a red box, an alert and a banner that all carry the same reason. Record each cluster as one entry and list its members. Most of the noise on a crowded page is here, and it cannot be seen when every member is judged alone: each looks reasonable, and the problem is that there are four of them.

**Text the page passes through.** Some text is not written in the page. It arrives from an API, a plugin or another repository and the page shows it whole: a description each integration supplies, the sentence a health check returns. Follow it to its source when you can reach it and read real examples, because the slot in the template says nothing about how long or repetitive the content is. Note who supplies it. If the source is out of reach, say so in the report and judge the slot alone.

## 3. Test each element

Take each element through these tests in order. The first test it fails gives its verdict. The order matters: the early tests remove whole elements, so the later ones are not spent polishing something that should not be there.

A cluster goes through as a unit and gets one verdict, which says what survives. Usually that is *merge*, naming the member that stays. Then put the survivor through the tests on its own: the one remaining statement that everything is fine can still fail test 2, and the verdict becomes "merge into the last-checked line, quieten".

Passed-through text has two possible fixes in two places: what the page does with the slot (show it, show it on request, drop it) and what the supplier writes into it. The verdict is about the slot. A change to the supplied wording may belong to someone else, so it goes under "Questions for you" with the owner named.

**1. Does it show something that exists, or something that could exist?**
A page that lists every possible item makes people find the three real ones among twelve that are not. What could exist is a catalogue, and a catalogue belongs behind an action such as an "Add" button or a picker.
Fails → *behind an action*.
Exception: when choosing from the catalogue is the job, as on a first run with nothing set up or a marketplace page.

**2. Does it ask for more attention than it needs?**
Attention is for exceptions. A warning on most rows teaches people to ignore warnings, and "OK" on every row is the same noise in green. "Not configured" is usually the default condition, not a problem. Severity should match what the person has to do: warning styling means act now.
Fails → *cut* when it reports the normal condition; *quieten* when it is true and useful but dressed as more urgent than it is.
Exception: a page whose job is confirming that things are fine, such as a status page. There, "healthy" is the answer.

**3. Is the fact already stated on this screen?**
This includes the same fact in different words, and a statement that reads the same on every item and could be said once for the whole list.
Fails → *merge*: keep the single best instance, the one nearest where the person acts or the most specific, and cut the rest.
A statement that differs from item to item is not a repeat, even when each item carries one. It passes this test and is judged by the later ones.

**4. Does it explain how the system works, rather than what is true or what the person can do?**
Text written from the builder's side describes mechanisms: inheritance rules, resolution order, where a value is stored. People using the page want the outcome.
Fails → *cut*, or *reword* as the outcome when the outcome is not stated elsewhere.
Example: "No override at organisation or team level" becomes "Using the default", or nothing if the default is the normal case.

**5. Is it needed for the most common action?**
What is not needed for it is shown when asked for: an expandable section, a detail view, an "Advanced" group. Where options depend on an earlier choice, show them after that choice is made and not before.
Fails → *on request*.
Do not apply this to something used on most visits. Each extra click to reach it is a cost paid every time.

**6. Is a label doing work that position could do?**
This is for a label or sentence that takes different values on different items and so sorts them into kinds: "Expiring soon" on some keys, "Shared" on some connections. The items can often be grouped by kind, and then the label has nothing left to say. Grouping and order are structure, not styling.
Fails → *regroup*.
Tests 3 and 6 both deal with something on every item, and they split on whether it varies. The same on every item: test 3, say it once. Different between items: this test, because merging it into one statement would lose which item is which.
An element that passes all six: *keep*.

## 4. Check what each cut costs

For every element not kept, ask who relied on it and where they find it now. There are three answers:

- Nobody relied on it. The cut stands.
- Someone did, and it is still one obvious step away. The cut stands.
- Someone did, and it is now hidden from a person who would not know to look. The cut has opened a gap.

The third case is how progressive disclosure fails. Hiding works when people know the hidden thing exists and go to it on purpose. It fails for anything the person has to be told about. So anything that needs action is never only on request: close the gap by surfacing just the exceptions, in a smaller form.

Example: a page of API keys hides revoked and expired keys behind "Show inactive". That is right for old keys, but a key that expired yesterday and is still being called by a live service is now invisible to the person who has to replace it. Surface that one key, not the whole inactive list.

Then check the states again. If everything on a page moved behind an action, the empty page must point at that action.

Leave warnings about destructive or irreversible actions in place, along with anything legal, security or compliance related. Those are exceptions by nature.

## 5. Report

Give the report in the reply, in this shape:

```markdown
**Page:** <name> (<main file or files>)
**Scope:** <only for an audit of part of a page: what is covered, and what was left out>
**Job:** <who> comes here to <most common action>. <Confirmed by the user | Assumed from the code, with the evidence in a clause>

<Two or three sentences: the main thing wrong, and what the page becomes.>

| Element | When it shows | Verdict | Why |
|---|---|---|---|
| <its opening words, or a name for a cluster> | <state, and how often it repeats> | <verdict> | <test number and a few words> |

**Smaller cuts:** <element: verdict; element: verdict>
**Kept:** <the elements that passed, in one line>

**Notes**
- <only for a verdict that needs more than its row: a close call, or an exception to it>

**Gaps the cuts open**
- <what would be lost, who needs it, and how it is surfaced instead>

**The page afterwards**
<A short description, state by state, of what a person sees. Content and order only, no layout or styling: say what is on request, not which control holds it.>

**Questions for you**
- <only decisions that would change a verdict>
```

The report is held to the standard it sets. A person reads the table by running an eye down the Verdict column, and a cell that wraps over five lines stops that. So:

- **Element** is the opening words of the text, enough to find it by search, or a short name for a cluster with its members ("Working status: badge, green box, result sentence"). When an element has several wordings, quote one and add "and variants".
- **When it shows** is a few words.
- **Why** is the test number and a clause.
- A verdict that needs more goes in a line under "Notes", and its row stays short. Most rows need no note.

A row looks like this:

```markdown
| "Active" badge, green "Key is valid" line | Every working key | cut | 2: reports the normal case |
```

Order the table by how much each row removes, largest first, and keep it to the rows that change the page, about ten at most. The rest go on the "Smaller cuts" line as element and verdict. Kept elements go on one line, not a row each: the normal case is quiet in the report as well. Leave out "Scope", "Smaller cuts", "Notes", "Gaps" or "Questions" when there is nothing to put there.

The verdicts are: *keep*, *cut*, *merge* (say into what), *quieten*, *reword*, *on request*, *behind an action*, *regroup*.

## Judgement calls

- **Dense is not the same as cluttered.** A dashboard with forty numbers, each different and each used, passes. The audit targets repetition, unneeded attention and things nobody needs for the task, not quantity. Do not move data that people compare at a glance behind clicks.
- **Unsure between cutting and showing on request?** Choose on request. It is cheaper to be wrong about.
- **Reduce, do not invent.** Regrouping existing information is in scope. New features are not. If the page is missing something, say so under "Questions for you" and leave it there.
- **Name the trade when there is one.** Some verdicts are close. Say what the other choice was and what would tip it, in a line under "Notes", so the user can overrule it knowingly.
