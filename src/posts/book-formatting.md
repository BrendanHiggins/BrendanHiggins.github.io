---
title: "Kerning: Free Software to Format Books"
description: A free, open-source alternative to paid formatters.
date: 2026-12-17
tags:
  - Literature
layout: posts.njk
---

When I finished writing *The Arbiter*, I hit the same wall every indie author hits. The book was done. The editing was done. Now it had to actually look like a book. I tried a lot of different things, and it was painful.

I wasn't happy with the process I came up with. So I looked into it a bit.

Hire a professional formatting service and you are out several hundred dollars, sometimes over a thousand depending on length and complexity. Roll the dice on Fiverr and you might spend less, right up until you get back a broken PDF with weird page breaks and a bad table of contents that you have to pay someone else to fix.

If you decide to do it yourself, the software options are not much better. Vellum is great, assuming you own a Mac and want to drop a couple hundred bucks. Atticus is cheaper, but it still costs money for what amounts to wrapping text in clean margins. Adobe InDesign is complete overkill built for magazine layouts, not novels. Plus, you know...Adobe. Reedsy Studio is free to a point, but you are stuck in their ecosystem.

Formatting a novel should not be this hard, and this expensive. It is a set of rules. Margins, gutters, running headers, drop caps, page numbers, and clean HTML for e-readers. You should feel empowered to format your book, and make corrections down the line if you find a small typo, etc.

So I built [Kerning](https://github.com/BrendanHiggins/Kerning).

## What It Is

Kerning is a free, open-source desktop app built specifically for formatting long-form books. It runs on Electron, keeps everything local, and exports two things: press-ready PDFs for print and store-compliant EPUB 3 files for e-readers.

It is licensed under The Unlicense. Public domain. No subscription, no watermarks, no upsells, and no account required.

It works for paperback, hardback, EPUBC, and KDP KPFs if you convert your EPUB.

## What It Does

* **Real-time facing-page preview.** You see your book as actual spreads (recto and verso) with proper spine binding gutters, not a single scrolling wall of text. You can also toggle a simulated e-reader view.
* **Industry-standard trim sizes.** One click switches between Trade Paperback (5.5×8.5), Digest (5×8), US Trade (6×9), Mass Market, A5, and Royal.
* **Press-ready PDF export.** Powered by modern CSS Paged Media. Asymmetric margins, configurable running heads (author name, chapter title, or book title), folios, and proper section breaks.
* **Store-compliant EPUB 3.** Byte-exact packages with Dublin Core metadata, semantic HTML5, and NCX fallbacks for older e-readers. Easy to convert to `.kpf` with Kindle tools if you are publishing on KDP.
* **Live Markdown editor.** Import an existing `.md` manuscript or write directly in the studio with live pagination updates, word counts, find and replace, and automatic curly quotes. If you wrote your novel in Microsoft Word, or Google Docs just export to markdown. If you don't know how to read/write markdown, go learn. It's not a steep learning curve.
* **Single project file.** Everything lives in a `.kerning` file: your layout rules, font pairings, drop caps, table of contents settings, and linked manuscript. Back this up to your favorite cloud and its yours forever.

## What It Is Not

Kerning is not a word processor. You should still write your book in Word, Google Docs, etc. Once the words are locked in, drop the Markdown into Kerning, pick your trim size and fonts, and hit export. I'm not your boss though, if you want to write your whole book in Markdown you certainly can, of course.

## Try It

The current release will be here: [GitHub](https://github.com/BrendanHiggins/Kerning/releases).

Keep your money for editing, a good cover, or marketing. The formatting itself should be free.
