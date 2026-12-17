---
layout: post
title: "Reading Notes: Matt Might's Productivity Tips for Academics, Ten Years Later"
description: "Distilled notes on Matt Might's 2015 academic productivity guide—what still holds up, and what needed updating for remote work, cloud tooling, and algorithmic feeds."
date: 2025-11-20
last_updated: 2026-12-17
tags: [Academic Life, Research Tools, Reflections]
giscus_comments: true
author: Arnold
toc:
  sidebar: right
---

In 2015, Matt Might published a widely read list of [productivity tips for graduate students and academics](https://matt.might.net/articles/productivity-tips-hints-hacks-tricks-for-grad-students-academics/). Ten years later, the specific software he recommended—OfflineIMAP, SVN, Mailbox, Google Reader—is mostly gone, yet his underlying model of how work actually gets done has aged remarkably well.

These notes keep the principles that still hold up and update the parts that broke once remote work, cloud sync, and smartphones became the default.

## 1. The Core Model: Engineer Transaction Costs

Matt's framework rests on three rules:

1. Lower the transaction cost of productive behavior.
2. Raise the transaction cost of counterproductive behavior.
3. Minimize opportunity cost—do what you are uniquely positioned to do, and stop rebuilding everything yourself just because you can.

> Mold your life so that the path of least resistance is the path of maximum productivity.

His pull-up bar story makes the point better than any abstract framework. Mounted on his bedroom doorframe, the bar brought the cost of doing pull-ups to near zero, so he did them every day without relying on discipline. Once someone took the bar down and left it on the floor, reinstalling it took ten seconds—and he stopped doing pull-ups for years.

Willpower is a fragile resource; friction is reliable. Most "laziness" is just an environment where the wrong action is ten seconds easier than the right one.

## 2. Distractions: From `/etc/hosts` to Algorithmic Feeds

Matt's diagnosis of compulsive site-checking still hits the mark: intermittent reinforcement (checking a feed 100 times for one rewarding hit) creates the hardest habits to break. His fix was blunt—edit `/etc/hosts`, funnel reading through RSS, and block time-wasters permanently on his work laptop.

What changed since 2015 is the opponent. Blocking a few websites on a laptop no longer solves much when the real sink is short-form video, infinite scroll, and push notifications living in your pocket. Even his tip to "ditch cable TV for Netflix and Hulu" aged ironically: streaming became its own autoplay trap.

In practice, a graduated friction ladder works better than all-or-nothing bans for most people:

- **Add small barriers first:** log out of social platforms after each session, delete social apps from your phone (keep browser access only), disable non-essential notifications, or use tools like Cold Turkey, Freedom, or One Sec.
- **Separate consumption from discovery:** use RSS (Feedly, Inoreader, NetNewsWire) or curated newsletters so reading happens on a schedule instead of by reflex.
- **Keep your phone out of reach during deep work:** physical distance beats software blockers.
- **Make entertainment intentional:** decide what to watch *before* opening a streaming app, rather than letting autoplay run in the background.

## 3. Workspace and Hardware: What Aged Out

Several of Matt's physical heuristics assume a tenured professor's 2015 setup:

- **"Never work from home" and "move your books to the office."** Digital libraries, PDFs, and hybrid work erased the old physical boundary between office and home. Many graduate students and early-career researchers do not even have permanent offices. The principle still stands, though—you just have to build the boundary digitally (separate OS user accounts or browser profiles for work vs. leisure, and a fixed desk ritual if you work from home).
- **"Make your laptop your centralized data store."** In 2015, cloud sync was flaky; today, local-only storage is usually backwards. Cloud storage handles routine multi-device access, while proper automated backups (Time Machine, external drives, 3-2-1) protect against accidental deletion—remembering that sync is not backup.
- **One hardware tip that still pays off:** keep a spare charger at each place you regularly work. With USB-C, a single compact GaN adapter covers laptop, tablet, and phone.

## 4. Communication: Email Got Easy, Chat Became Mandatory

Matt's elaborate 2015 email rig (Gmail forwarding + OfflineIMAP + `notmuch` + `mutt` + vim) is largely obsolete—modern clients handle multi-account inboxes, offline caching, and full-text search out of the box.

What *did not* become obsolete are his behavioral rules: **turn off email notifications, process mail in fixed batches, and turn repeated answers into public posts or docs.** Write once, link many times.

Where his advice genuinely broke down is instant messaging. Telling people to "turn off IM; urgent things can call or email" no longer works when Slack, Teams, or Discord is how labs and engineering teams coordinate. The workable alternative is boundary management rather than disappearance:

- Mute non-essential channels and check chat on a cadence (e.g., every 60–90 minutes) instead of reacting live.
- Default to asynchronous communication with clear context in threads, and reserve "Do Not Disturb" blocks for writing and analysis.

## 5. Academic Tooling: The Stack Completely Shifted

A few 2015 recommendations are pure time capsules now:

- **Version control & writing:** CVS and SVN are gone. Git + GitHub/GitLab won for code, and Overleaf (with Git sync) or Google Docs won for collaborative papers.
- **Self-hosted group servers:** Spinning up your own virtual server for email, wikis, and repos rarely makes sense anymore compared to managed institutional tools, GitHub organizations, and shared Zotero libraries (with institutional HPC or cloud credits reserved for actual compute).
- **Reference management:** Manual BibTeX breaks the moment you juggle multiple papers. **Zotero** (paired with BetterBibTeX for LaTeX) covers almost every modern writing workflow for free.
- **Salvaging dead time:** Podcasts, audiobooks, and offline paper reading still turn commutes into useful time—with one caveat Matt didn't emphasize enough: not every idle five minutes needs to be filled. Unstructured boredom is often where ideas settle.

## 6. Three Habits That Are Completely Timeless

Strip away the 2015 tools, and three ideas from the essay carry most of the weight:

1. **Productive procrastination.** If you are stalling on a hard task, stall by working on a *different* useful task with a later deadline—cleaning code, organizing references, drafting a future proposal—rather than scrolling. Keep one main project and one lower-friction backup project alive at the same time.
2. **Lower the cost of starting right now.** The moment you know you will write a paper, build a tool, or send an important email, create the skeleton immediately: the empty repo with a README, the Overleaf project with section headers, or the draft email with a blank `To:` field. Turning an abstract intention into an existing file slashes the activation energy the next time you have twenty spare minutes.
3. **Iterate toward "good enough," not perfection.** As Matt puts it, *one good-enough paper that got submitted is worth an infinite number of perfect papers that don't exist.* In research, perfectionism often hides fear of judgment behind high standards. Be uncompromising on core methodology and data integrity; ship drafts, internal notes, and early prototypes at "good enough" so feedback can shape them early.

The meta-lesson is simple: tools churn every few years, while friction and human psychology barely budge. Keep the principles, throw out the outdated apps, and design your default path so that doing the right work takes less effort than avoiding it.
