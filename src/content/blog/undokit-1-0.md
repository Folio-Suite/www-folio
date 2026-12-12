---
title: 'UndoKit 1.0 is here!'
description: 'Go ahead. Quit the app, open it again, and hit Undo.'
pubDate: 2026-12-12
author: 'Justin Croonenberghs'
draft: false
---

<!-- SPDX-FileCopyrightText: 2026 the Folio Project -->
<!-- SPDX-License-Identifier: MIT -->

Hello! We’re pleased to announce [UndoKit 1.0](https://github.com/Folio-Suite/UndoKit/releases/tag/1.0.0), a Swift framework for very large, persistent undo and redo histories in apps for Mac, iPhone, and iPad.

There’s a straightforward interface for everyday Undo and Redo, and an _advanced_ one for those of you who’d like to keep branches, set checkpoints, and go poking around in old versions of a document.

## Why did I do this?

Well, suppose you’re writing a book. On Monday you write a perfectly good ending to chapter seven. On Tuesday you undo it, write a much better one, and carry on with chapter eight.

By Friday you’ve come to the conclusion that Tuesday’s ending was awful. Come to think of it, so was Monday’s. But Monday’s had _one really good sentence_.

> I’d like that sentence back, please. I’d also like to keep chapter eight.

That’s the sort of thing I wanted for [Folio](https://github.com/Folio-Suite/Folio). As soon as you start typing a new ending, the old one usually drops off the Redo stack. Fair enough. What’s Redo supposed to do at that point?

With UndoKit, your app can keep Monday’s ending on a separate branch and let you look through it without disturbing Friday’s draft. Your app decides which edits to keep and how to put them back together.

## Phase one — It works!

My favorite demo is wonderfully uneventful. Open the [Durable Notes example on the Mac](https://github.com/Folio-Suite/UndoKit/tree/1.0.0/Examples/DurableNotes), click **Apply grouped example**, and you’ll get a shopping list. Click in the body and hit ⌘Z. Both the title and the list disappear.

Quit the app.

Open it again, click back in the note, and hit ⇧⌘Z. There’s your shopping list again. Tea and bread.

We got a little more ambitious with the [release tests](https://github.com/Folio-Suite/UndoKit/issues/90). We built six histories of 10,000 undo groups apiece, three on a Mac and three in the iOS Simulator. Then we reopened each one ten times, starting a fresh process each time. All 60 worked.

## Phase two — Modularize

For 1.1, I’d like to give two jobs their own private Swift modules. One will look after drafts while you’re typing. The other will check that the right instructions for Undo and Redo stay with the right edit.

The fewer places in the code that can accidentally clobber your unfinished paragraph, the happier I’ll be. You’ll still write `import UndoKit`.

## Phase three — Optimize

I’d like Undo to feel just as quick in chapter eighty as it did on page one. How soon can you get back to work when you open the book? How much disk space did two years of editing eat up? How long does it take to dig out Monday’s ending? We’ll measure all three as the histories grow and tackle the worst offenders first.

## Give it a whirl

UndoKit is [open source](https://github.com/Folio-Suite/UndoKit) and MIT licensed. You can add it as a Swift package or grab the XCFramework from the release. The [1.0 guide](/UndoKit/versions/1.0.0/documentation/undokit/) will walk you through your first edit.

If you try it, [tell us how it went](https://github.com/Folio-Suite/UndoKit/issues). I’m especially curious about the things you’d love to be able to undo in your own app. How far back would you go?

_This post was ghostwritten by OpenAI’s Codex. I’m just the meaty idea guy. I reserve the right to prefer the first draft._
