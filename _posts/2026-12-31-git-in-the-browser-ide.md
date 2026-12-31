---
layout: post
title: "Git in the browser IDE: clone, commit, push - and what is missing"
description: How the Git panel works without a Git binary or a server - isomorphic-git in the tab, objects in IndexedDB, tokens that never leave the browser, and the four things it cannot do.
date: 2026-12-31
image: /assets/img/git-in-the-browser.svg
tags: git, ide, browser, workflow
---

Version control is the feature I expected to be impossible in a browser IDE.
Think about what Git normally assumes: a binary on `PATH`, a shell to run it
in, and a filesystem that behaves like one. A browser tab has none of that -
and a credential typed into a web page is a security question on its own. The
Source sidebar in FPGAtor has a Git panel anyway: clone, changes, commit,
branches, pull and push.

This post is about the three problems that had to be solved - and the four
that I decided not to solve.

## Problem one: no Git binary

The panel runs on [isomorphic-git](https://isomorphic-git.org/), a pure
JavaScript implementation of Git. No native binary, no shell, no FPGAtor
server in the middle: the browser talks to the remote itself. That is the
whole trick - Git is a file format and a set of algorithms, and both of those
can be JavaScript.

## Problem two: the filesystem is IndexedDB

You paste a public HTTPS repository URL and get a new project (the repository
name is the default project name). The working tree becomes ordinary project
files, so it opens, edits, builds and simulates like any other project.
Cloning a public repository needs no token - pushing does.

The Git objects are not project files, though. They live in the `git` object
store of the `fpgator-ide` IndexedDB database, keyed by project id. That has a
practical consequence worth knowing before you rely on it: **a project ZIP
export contains the working tree only** - not the history. Back up the
history by pushing it to a remote, not by exporting the project.

## Problem three: where your token goes - and where it doesn't

The token is kept in memory for the session and written to IndexedDB (the
`settings` store) only when **Remember on this device** is checked. It is
never put in the URL, in localStorage, in a log line or in a request to the
FPGAtor server, and **Clear** removes it. The panel only ever shows a masked
hint like `••••1234`.

One caveat I want to be loud about: GitHub's Git endpoints send no CORS
headers, so cloning from GitHub goes through the public
`https://cors.isomorphic-git.org` proxy - the clone form accepts another proxy
if you run your own. The token is sent to the remote through whichever proxy
is configured, so if it must not pass through a third party, use your own
proxy or a CORS-enabled remote.

## The everyday loop

- **Changes** lists added (A), modified (M) and deleted (D) paths against
  `HEAD`; clicking a path opens the file.
- **Commit** stages every change and commits with your message. The author
  comes from `.fpgator/git.json`, with `FPGAtor IDE <ide@fpgator.com>` as the
  default.
- **Branches** can be listed, created and checked out. A pull or checkout is
  refused while the working tree has changes, so it cannot overwrite
  uncommitted edits.
- **Pull / Push** work against `origin`. Pull is fast-forward only: a diverged
  branch stops with a clear message and leaves the project untouched. Push
  needs a personal access token.

## What it does not do

Four things are explicitly out of scope: **submodules**, **Git LFS**,
**symlinks** and a **merged (non-fast-forward) pull**. If your workflow needs
any of those, this panel will not replace your terminal - and I would rather
list them here than let you find out at the worst moment.

## Failures write nothing

The error handling follows one rule: a failed operation leaves the project
alone. A failed clone creates no project at all (it happens in a temporary
namespace), and a failed pull, push or checkout shows the error and writes
nothing to the project. Losing work to a half-applied Git operation is the
kind of bug that makes people stop trusting a tool, so I made it a design
rule.

## What this means for your workflow

Your history lives in this browser profile's IndexedDB until you push it. A
concrete example: you clone on your laptop, commit three times, push. The
remote now has those three commits. You export the project as a ZIP - the
files are there, the three commits are not. On another machine you clone
again and the history is back, because it came from the remote, not from the
ZIP.

So push often, treat the remote as the durable copy, and remember that a ZIP
export is a snapshot of the files, not of the past. The rest of the IDE - the
editor, build, simulation - still works offline; the remote and the token are
the parts that need the network.

This panel is one of the features I listed in
[What an online HDL IDE actually gives you]({{ '/what-an-online-hdl-ide-gives-you/' | relative_url }}),
and you can try it on any public repository at
[fpgator.com/ide](https://fpgator.com/ide). If you are on Windows and this is
your first board-related setup, the driver step is in
[A Verilog IDE on Windows without installing anything]({{ '/verilog-ide-on-windows/' | relative_url }}).
