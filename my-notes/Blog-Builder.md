---
tags:
  - starting_point
  - website
maturity: young
status: to activate
created: 2026-11-29T18:39:24+01:00
updated_count: 0
updated: 2026-11-29T18:39:24+01:00
viewed: 2026-11-29T18:39:24+01:00
description: Blog builder from my notes
---
> [!note] Initial Idea
> So far, my initial idea is to have a `Publish` property on my notes (which is false by default) and a python script with a CLI interface (probably using [Typer](https://typer.tiangolo.com/))
> and then using that script I can create an static website from my public notes to put on my [github page](https://nimannv.github.io/)

I've changed my approach; I don't want to have a separate property for that. Probably it's enough to have a conventional tag for that! 

> Why? First of all, to prevent an increasing number of properties and make it complex, I consider tags the main criteria to categorize notes for any purpose. 
> Also, I'm thinking maybe I want to create different blogs and websites!

It should be something like this:
The CLI tool gives:
- The vault path 
- Blog Tag: Tags that the app considers for the blog notes.
- Home Page Tag: Tags that the app consider (in addition to the Blog Tag) for the [[Blog-Home-Page]]
- The Template directory
- output directory


The app turns each blog note (with proper tags) into an HTML content based on some [rules](html-generator-rules) and the [HTML template](Blog-builder-Templates.md) for notes in the. and puts them into the folder.

It also creates a `PageIndex.json` that keeps all HTML content links, and their properties, so that the Index.html (which is a single-page application probably in React) can search and load them 
And the result in the output directory should be something like this:



---
# To Do:
- [ ] How it works?