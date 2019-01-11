# Welcome to the Glyff Wiki

[![Documentation chat](https://img.shields.io/badge/gitter-Docs%20chat-4AB495.svg)](https://gitter.im/glyff/documentation)

> Glyff wiki covering all things related to Glyff

This is the community maintained wiki covering all sorts of information on the next-generation peer-to-peer technology platform built by Smartex.io LTD, including **Glyff**, _the generalized blockchain for private smart contract development_, as well as any sister protocol. See [here](https://github.com/glyff/wiki/wiki/Glyff-introduction) for an introduction, and other pages in the sidebar.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [Issues and pull requests](#issues-and-pull-requests)
- [Contribution guidelines](#contribution-guidelines)
  - [Introduction](#introduction)
  - [Page titles](#page-titles)
  - [Wikipedia pillars](#wikipedia-pillars)
  - [Translating](#translating)
  - [License and contributor license agreement](#license-and-contributor-license-agreement)
- [Getting started](#getting-started)
- [Downloads](#downloads)
- [Status / Releases / Development timeline / Roadmap](#status--releases--development-timeline--roadmap)
- [Don't get lost](#dont-get-lost)
- [A proposal to move the content in this wiki to a Wikipedia-style wiki site](#a-proposal-to-move-the-content-in-this-wiki-to-a-wikipedia-style-wiki-site)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Issues 

If you have a technical issue with a specific client, application or tool, e.g. those listed [here](https://github.com/glyff/wiki/wiki/Clients,-tools,-dapp-browsers,-wallets-and-other-projects), please ask in the Gitter room of that project, and if your issue is still not resolved, post an issue in the repo for that project. Please only create an issue if you can't fix it by editing yourself, it doesn't get resolved via the [Gitter documentation room](https://gitter.im/glyff/documentation) (including pinging someone who knows how to handle the issue, or asking/finding out who knows then pinging them) and only if it is related to the wiki. 

## Contribution guidelines

### Introduction

For an introduction to GitHub wikis, see [here](https://help.github.com/articles/about-github-wikis/).

Users signed in with GitHub can edit and add pages using a [browser](https://help.github.com/articles/editing-wiki-pages-via-the-online-interface) or [locally](https://help.github.com/articles/adding-and-editing-wiki-pages-locally). To view the wiki locally, ~~scroll to the bottom of the sidebar, and get the link to clone the wiki, (posting here for convenience: https://github.com/glyff/wiki.wiki.git), then~~ press CTRL+ALT+T to open a terminal, run `git clone https://github.com/glyff/wiki.wiki.git` and then view the files from a file explorer or using `cd wiki.wiki; ls; // Enter a command to open a file from a terminal, e.g. gedit Home.md`

### Page titles

**Avoid changing the title of a page**, as the link for it will change. In particular, if you change the title for a page, any link to it will just direct to a blank page. (In the case of this page, also the Wiki tab in the header of this repo, as well as any link to the Home page, will just direct to a list of pages.) If you really want to change the title, then create a new page with the new title, move the contents of the old page to the new page, and update the old page with a redirect link to the new page. If you want to translate a page, create a new page and translate the original there. Consider previewing your changes before saving them, and if you detect any errors, fix them. If you happen to get directed to a page that doesn't exist with a prompt to create a new page, do that, without changing the title. Then check the history of the newly created page. It may be that there is a history of changes to the page that you just created, with the second most recent change (second to you creating the page) being that someone renamed the page. If so, please fix the page (restore it to the revision before the title was changed or redirect to the new page) and tag the person who renamed the page in this issue [here](https://github.com/glyff/wiki/issues/591) or on [Gitter](https://gitter.im/glyff/documentation).

### Wikipedia pillars

Wikipedia has [five pillars](https://en.wikipedia.org/wiki/Wikipedia:Five_pillars) which provide a good standard for contributing that we can adapt for our needs. If you have experience with editing on Wikipedia, then that will help with knowing how to edit this wiki, although the contribution rules are less strict. Referencing facts is a key writing and proofreading task, as well as checking that information is up-to-date (and updating it if otherwise), correcting grammar, typos, and spelling; and making the wiki comprehensive and easy to understand. Other rules, such as a neutral point of view and no original research are desirable, but may be hard to maintain. Notability is less relevant, this wiki is about all things Glyff.

### Translating
The title of the page should start with [Language]: title, e.g. "[German] White Paper" or "[中文] 以太坊Wiki目录". Then add a Table of Contents (ToC) page linking for the language, linking to all pages of that language, and add a link to it in the [footer](https://github.com/glyff/wiki/wiki/_Footer/_edit). 

### License and [contributor license agreement](https://github.com/glyff/wiki/wiki/CC0-license#list-of-contributors)

Please permit your contributions to be under the [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/legalcode) [1](https://creativecommons.org/share-your-work/public-domain/cc0/),  which makes your contributions have no rights reserved, putting them in the public domain. This will help to allow for the dissemination of information about Glyff, the Glyff ecosystem and Web 3 to the public, in a completely permissive manner. To state that you accept your contributions to be under a CC0 license, please add yourself to the list of external contributors [here](https://github.com/glyff/wiki/wiki/CC0-license#list-of-contributors). Otherwise, without adding yourself to the list, your contributions will be all rights reserved. Some previous contributions may have all rights reserved (by contributors that have not agreed to a CC0 license [at pull request 528](https://github.com/glyff/wiki/pull/528)), since no copyright permission was stated explicitly. Until all previous contributors agree to a CC0 license, and to provide clarity of licensing, you may also wish to add a HTML comment to the top of pages or sections that you contribute to, like so: `<!--*Name Surname*, Github username, **email@domain** and/or other contact methods-->`. 

## Getting started

To get the basic concepts of Glyff visit [http://glyff.org](http://glyff.org/). For another introduction targeted for end users but also for developers and others, see [here](https://github.com/glyff/wiki/wiki/Glyff-introduction). If you want to get a deeper understanding, start by reading the [whitepaper](https://github.com/glyff/wiki/wiki/White-Paper) and the [design rationale](https://github.com/glyff/wiki/wiki/Design-Rationale). For a more formal review, read the [yellow paper](https://glyff.github.io/yellowpaper/paper.pdf). If you are interested in being a core developer, find a project that interests you, and start contributing to that (maybe pro-bono initially, until maintainers like you and decide to hire you). For Glyff research and protocol architecture, visit [https://ethresear.ch](https://ethresear.ch/) as well as https://github.com/glyff/wiki/wiki/R&D. If you are interested in developing smart contracts you can see [here](https://en.wikipedia.org/wiki/Glyff#Programming_languages), as well as under [ÐApp Development](https://github.com/glyff/wiki/wiki/%C3%90App-Development) (which is also in the sidebar).

For getting started guides, see here

* [Step-by-Step Guide: Getting Started with Glyff Mist Wallet](https://medium.com/@attores/step-by-step-guide-getting-started-with-glyff-mist-wallet-772a3cc99af4)
* [Create a Hello World Contract in glyff](https://www.glyff.org/greeter)
* [How to create a private Glyff network Comments Feed](https://omarmetwally.wordpress.com/2017/07/25/how-to-create-a-private-glyff-network/)

## Downloads

See [here](https://github.com/glyff/wiki/wiki/Clients).

## Status / Releases / Development timeline / Roadmap

See [here](https://github.com/glyff/wiki/wiki/Releases).

## Don't get lost

If you have any question, check the [FAQS](https://github.com/glyff/wiki/wiki/FAQS) and [Glossary](https://github.com/glyff/wiki/wiki/Glossary).

Wiki pages for node implementations, as follows:

* [glyff-node](https://github.com/glyff/glyff-node/wiki)

