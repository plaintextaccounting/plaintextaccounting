% Plain Text Accounting

---
toc: false
...


<!-- For editing tips, see ../README.md -->

<div style="float:right; width:30%; margin:0 1em; z-index:-1;">
<img src="images/pta-avatar.jpg" width=200 style="border-radius:50%;">
</div>

<div id="intro" style="font-size:larger;">

Welcome!
***Plain text accounting*** is a way of doing bookkeeping and accounting with plain text files
and efficient, command-line-friendly software like Ledger, hledger, or Beancount.

<div id="sitemap">

<!-- keep synced with section TOCs below -->
**Quick links**\
**[[What is Plain Text Accounting ?]]**
<small>
,  **[[FAQ|PTA FAQ]]**
, [[Cookbook|PTA Cookbook]]
</small>
\
**[News & discussion](#news-discussion):**
<small>
  [chat](https://matrix.to/#/#plaintextaccounting:matrix.org)
, [forum](https://forum.plaintextaccounting.org)
, [reddit](https://www.reddit.com/r/plaintextaccounting/new)
, [mastodon](https://fosstodon.org/tags/plaintextaccounting)
, [twitter](https://x.com/search?q=plaintextaccounting&src=typed_query&f=live)
, [bluesky](https://bsky.app/search?q=plaintextaccounting)
</small>
\
**[Docs](#docs):**
<small>
  [PTA app comparisons](#pta-app-comparisons)
, [PTA app docs](#pta-app-docs)
, [Accounting basics](#accounting-basics)
, [Intros](#intros)
, [Cheatsheets](#cheatsheets)
, [Cookbooks](#cookbooks)
, [FAQs](#faqs)
, [Slides](#slides)
, [Videos](#videos)
</small>
\
**[Software](#software):**
<small>
  **[PTA apps](#pta-apps)**
, [PTA apps feature matrix](#pta-apps-feature-matrix)
, [AI](#ai)
, [Distros/setups](#distrossetups)
, [Data conversion/import](#data-conversionimport)
, [Data generation](#data-generation)
, [Editor plugins](#editor-plugins)
, [Formatting](#formatting)
, [Invoicing](#invoicing)
, [Price fetching](#price-fetching)
, [Reporting](#reporting)
, [Time logging](#time-logging)
, [UI, terminal](#ui-terminal)
, [UI, GUI](#ui-gui)
, [UI, web](#ui-web)
, [UI, mobile](#ui-mobile)
, [Utilities](#utilities)
, [Workflows](#workflows)
, [Libraries](#libraries)
</small>
</div>

This site is a portal to the PTA community and its tools, docs, and practices,
made with love by [Simon&nbsp;Michael](https://joyful.com) (PTA fan and hledger project leader).
Updates to the [repo](https://github.com/plaintextaccounting/plaintextaccounting) are welcome.
If you find this useful and resources allow, [[finance.html|donating]] is a great way to help.
Here are our [[finance.html#reports|financial reports]].
Thank you sponsors, including:
</div>

<div id="sponsors-container">

- [<img width=300 height=70 src="https://beanhub.io/images/beanhub-sponsor-logo.svg">\
  A modern accounting book app based on Beancount and Git](https://beanhub.io)
</div>

## News & discussion

**Chat**
- [#plaintextaccounting chat](https://matrix.to/#/#plaintextaccounting:matrix.org)
- [plaintextaccounting matrix space](https://matrix.to/#/#plaintextaccounting-space:matrix.org)
- [#plaintextaccounting IRC channel](https://web.libera.chat/#plaintextaccounting)
- [project chats](#pta-apps)
\
**Blogs & articles**
- See the PTA forum's [News category](https://forum.plaintextaccounting.org/c/news/6) and [RSS feed](https://forum.plaintextaccounting.org/latest.rss?order=created)
- [[blogs|Older blogs & articles, 2006-2024]]
\
**PTA forum**
- [forum.plaintextaccounting.org](https://forum.plaintextaccounting.org)
\
**Reddit**
- [/r/plaintextaccounting](https://www.reddit.com/r/plaintextaccounting/new)
\
**Lemmy**
- [lemmy.world/c/plaintextaccounting](https://lemmy.world/c/plaintextaccounting?sort=New)
\
**Hacker News**
- [stories](https://hn.algolia.com/?query=plain%20text%20accounting&sort=byDate&prefix=false&page=0&dateRange=all&type=story)
- [comments](https://hn.algolia.com/?query=plain%20text%20accounting&sort=byDate&prefix=false&page=0&dateRange=all&type=comment)
\
**Mastodon**
- [#plaintextaccounting](https://fosstodon.org/tags/plaintextaccounting)
- [#ledgercli](https://fosstodon.org/tags/ledgercli)
- [#hledger](https://fosstodon.org/tags/hledger)
- [#beancount](https://fosstodon.org/tags/beancount)
\
**Twitter**
- [plaintextaccounting](https://x.com/search?q=plaintextaccounting&src=typed_query&f=live)
- [#plaintextaccounting](https://x.com/hashtag/plaintextaccounting?f=live)
- [#ledgercli](https://twitter.com/hashtag/ledgercli?f=live)
- [#hledger](https://twitter.com/hashtag/hledger?f=live)
- [#beancount](https://twitter.com/hashtag/beancount?f=live)
- [LedgerTips 2014-2018](https://twitter.com/LedgerTips)
\
**Bluesky**
- [plaintextaccounting](https://bsky.app/search?q=plaintextaccounting)
- [#plaintextaccounting](https://bsky.app/hashtag/plaintextaccounting)
\
**Stack Exchange**
- [ledger-cli tag](https://money.stackexchange.com/questions/tagged/ledger-cli?tab=newest)
- [ledger-cli search](https://money.stackexchange.com/search?tab=newest&q=ledger-cli)
- [hledger tag](https://money.stackexchange.com/questions/tagged/hledger?tab=newest)
- [hledger search](https://money.stackexchange.com/search?tab=newest&q=hledger)
<!-- - [beancount](https://money.stackexchange.com/search?tab=newest&q=beancount) -->
\
**Project specific**
- [Project mail lists](#pta-apps)
- [This Week In Hledger](https://hledger.org/news.html)
\
**plaintextaccounting.org site**
- [commits](https://github.com/plaintextaccounting/plaintextaccounting/commits/master)
- [contributors](https://github.com/plaintextaccounting/plaintextaccounting/graphs/contributors)
- [issues](https://github.com/plaintextaccounting/plaintextaccounting/issues?q=is%3Aissue+)
- [email the site admin](mailto:webmaster@plaintextaccounting.org)

## Docs

**
  [PTA app comparisons](#pta-app-comparisons)
, [PTA app docs](#pta-app-docs)
, [Accounting basics](#accounting-basics)
, [Intros](#intros)
, [Cheatsheets](#cheatsheets)
, [Cookbooks](#cookbooks)
, [FAQs](#faqs)
, [Slides](#slides)
, [Videos](#videos)
**

### PTA app comparisons

- **[PTA apps](#pta-apps)**
- **[PTA apps feature matrix](#pta-apps-feature-matrix)**
- **[[FAQ#which-pta-app-should-i-choose|FAQ: Which PTA app should I choose ?]]**
- [Syntax Quick Reference](quickref/)
- [hledger and Ledger](https://hledger.org/ledger.html),
  [hledger and Beancount](https://hledger.org/beancount.html),
  [hledger and other software](https://hledger.org/cookbook.html#other-software) 2014, 2019, 2022, 2023..
- [Matthias Kauer: Command Line Accounting – A look at the various ledger ports](http://www.matthiaskauer.com/2015/08/command-line-accounting-a-look-at-the-various-ledger-ports/) 2015
- [beancount mail list: Another Ledger user's perspective](https://groups.google.com/d/msg/beancount/QV4qgpFbtJ8/9fSgMw-XGC8J) 2015
- [Beancount: A Comparison of Beancount and Ledger](https://docs.google.com/document/d/1dW2vIjaXVJAf9hr7GlZVe3fJOkM-MtlVjvCO1ZpNLmg) 2014
- [ledger list: ledger vs hledger vs beancount or how to choose the right cli client](https://groups.google.com/d/topic/ledger-cli/__yuMVjrOH0/discussion) 2014
<!-- gone - [Omari Norman: Why Penny](http://massysett.github.io/penny/why-penny.html) 2013 -->
<!-- gone - [Fabrice Niessen: Why Ledger?] 2010 -->

### PTA app docs

- [Ledger](https://www.ledger-cli.org/docs.html)
- [hledger](https://hledger.org/doc.html)
- [Beancount](https://beancount.github.io/docs)
- [rustledger](https://rustledger.github.io/about/why-rustledger.html)
- [Ledger (Go)](https://howeyc.github.io/ledger)
- [Tackler](https://tackler.fi/docs)
- [pta](https://mandoc.bsd.lv/pta)

### Accounting basics

- **[[FAQ|PTA FAQ]]**
- [hledger: Accounting basics](https://hledger.org/accounting-basics.html)
- [hledger: Accounting links](https://hledger.org/accounting.html)
- [Beancount: The Double-Entry Counting Method](https://docs.google.com/document/d/100tGcA4blh6KSXPRGCZpUlyxaRUwFHEvnz_k9DyZFn4)
- [Accounting for Computer Scientists](https://martin.kleppmann.com/2011/03/07/accounting-for-computer-scientists.html)
- [PractiBalance](https://practibalance.com) - journal entry exercises: write the debits and credits for a transaction and see which line is wrong
- [Accounting for Dragons](https://web.archive.org/web/20260608085201/https://podcastle.org/2009/10/09/pc-miniature-38-accounting-for-dragons/)

### Intros

- [[What is Plain Text Accounting?]]
- [Getting Started With Ledger](https://rolfschr.github.io/gswl-book/latest.html)
- [hledger: Get Started](https://hledger.org/start.html)
- [Getting Started with Beancount](https://beancount.github.io/docs/getting_started_with_beancount/)
- [Tackler: Quickstart](https://tackler.e257.fi/docs/quickstart/)
- [[Don't Sink Your First Attempts at Plaintext Accounting]]
- [Program your Finances: Command-line Accounting](https://www.petekeen.net/keeping-finances-with-ledger)
- [Plain Text Accounting Workshop](https://github.com/colindean/plaintextaccounting_workshop)
- [[Cookbook.html#getting-started|PTA Cookbook: Getting started]]
- [BeanHub Academy](https://academy.beanhub.io)
- [Lazy Beancount](https://lazy-beancount.xyz/)
- [Personal Accounting In Ledger](https://leanpub.com/personal-accounting-in-ledger) (book)
- [Ledger Basics Manual](https://idunnfreya.com/en/projects/manual-ledger/) / [Manual básico de Ledger](https://idunnfreya.com/es/proyectos/manual-ledger/) (english, spanish)

### Cheatsheets

- [Syntax Quick Reference](quickref/)
- [Ledger CLI cheatsheet](https://devhints.io/ledger)
- [Beancount Syntax Cheat Sheet](https://beancount.github.io/docs/beancount_cheat_sheet/)
- [Beginners corner: a basic hledger transaction](https://hledgerfan.com/beginners-corner-a-basic-hledger-transaction/)
- [(Almost) everything you wanted to know about hledger transactions](https://hledgerfan.com/almost-everything-you-wanted-to-know-about-hledger-transactions/)
- [hledger: Journal cheatsheet](https://hledger.org/hledger.html#journal-cheatsheet)
- [hledger: CSV rules cheatsheet](https://hledger.org/hledger.html#csv-rules-cheatsheet)

### Cookbooks

- **[[Cookbook|PTA Cookbook]]**
- [Beancount cookbook](https://beancount.github.io/docs/command_line_accounting_cookbook/)
- [hledger cookbook](https://hledger.org/cookbook.html)
- [Ledger wiki](https://github.com/ledger/ledger/wiki)
- [PTA Forum](https://forum.plaintextaccounting.org)
- [Reddit: plaintextaccounting](https://www.reddit.com/r/plaintextaccounting/new)


### FAQs

- **[[FAQ|PTA FAQ]]**
- [hledger FAQ](https://hledger.org/faq.html)
- [Ledger FAQ](https://github.com/ledger/ledger/wiki/FAQ)

### Slides

- [Marcus Rohrmoser: Buchhaltung, Hacker Art](https://unix-freunde.mro.name/archiv/2026-06-17T220000-buchhaltung.html) (2026, german)
- [Youngbin Han: Plain Text Accounting with hledger](https://docs.google.com/presentation/d/17kkPlLOFhpwfEIhHfT0hJ1PRmZ6-Tq7JIAdTAhjp24A/preview?pru=AAABmo3qmB4*fWFiJB8Z7cZwQbc72JsTjA&slide=id.g38f1acd61f5_0_19) (2025, korean and english)
- [Simon Michael: Inside hledger: an architectural tour and how-to](https://rawcdn.githack.com/simonmichael/hledger/4013a81af8dd2804c73ecac18fb3e7e4745a4275/doc/haskellerz/haskellerz.slidy.html) 2021
- [Michael Lynch: An introduction to plaintext accounting](https://decks.mtlynch.io/plaintext-acccounting/) 2021
- [Andreas Pauley: Purely Functional Personal Finance](https://pauley.org.za/functional-finance-hledger/) 2018
<!-- gone - [Ledger CLI Accounting for Geeks](http://blog.loadingdata.nl/accounting-for-geeks/) 2014 -->
- [Matthew Turland: Hacking Your Finances for Fun and Profit](https://matthewturland.com/slides/ledger-stats/) 2013
<!-- gone - [Ledger and Text based Accounting](http://www.adamsinfoserv.com/AISTWiki/pub/AIS/Presentations/Ledger.pdf) 2009 -->

### Videos

(PTA videos are currently hard to [find](https://www.youtube.com/results?search_query=plaintextaccounting)
on youtube because of slop - if you find good ones, let me know.)

- [TORGiren DevOpses: hledger part 1](https://www.youtube.com/watch?v=sq3E-TKufh0) (2026, 10m, polish)
- [O Clementino: Gerencie suas finanças como um hacker](https://www.youtube.com/watch?v=YG2I2Z8nfoo) (2026, 20m, brazilian portuguese)
- [Coder Kaylee: Hledger in 10 Minutes: The Ultimate CLI Tool](https://www.youtube.com/watch?v=hshDr2Af2RU) (2025, 5m)
- [hledger add](https://www.youtube.com/watch?v=rh5EFnm0t_M) and
  [hledger web](https://www.youtube.com/watch?v=zOjvSYCvXNc) from Youngbin Han's talk (2025, 1m, korean)
- [Thanga Ayyanar: Ledger CLI](https://www.youtube.com/watch?v=PQKOiU_spHg) (tamil) 2024 <!-- 03-31 -->
- [Edwin Espinoza: Ledger CLI, Personal finance in the command line](https://www.youtube.com/watch?v=EWjoblLoD3k) 2023 <!-- 04-23 -->
- [Prakash Joshi Pax: How to Use Obsidian to Track Your Expenses](https://www.youtube.com/watch?v=UPyy52MfC3Q) 2022 <!-- 12-23 -->
- [Peter Berger: Plain Text Accounting: An Opinionated View](https://www.youtube.com/watch?v=ZDF7xVtKLu0&t=1s) 2022 <!-- 09-02 -->
- [Glenn Ramsey: Plain text accounting for fun and profit](https://youtube.com/watch?v=lazZwTmAEHs) 2022  <!-- 08-26 -->
- [季路LJ: Beancount |简略记账说明](https://www.youtube.com/watch?v=tmkR6umON4A) 2021 <!-- 06-17 -->
- [Robert Nielsen: hledger fan channel](https://www.youtube.com/channel/UCZLxXTjOqLzq4z5Jy0AyWSQ) short hledger beginner lessons, 2019-2021 <!-- 2019-05-27..2021-04-03 -->
- [Simon Michael: Inside hledger: an architectural tour and how-to](https://www.youtube.com/watch?v=6PKmZSHxu0c) 2021 <!-- 05-01 -->
- [Brian Ryall: Managing Your Finances Using Python](https://www.youtube.com/watch?v=mFzctYkktXQ) 2020 <!-- 07-25 -->
- [Steve Anderson: Plain Text Accounting: How to do Signed Number Accounting](https://www.youtube.com/watch?v=FLbe3X3FiT8) 2019 <!-- 12-21 -->
- [Quiliro Ordóñez: ledger-mode lightning talk](https://archive.org/details/ledger-mode_EmacsConf2019) 2019 <!-- 11-02 -->
- [Dickson S. Guedes: Cuide de suas FINANÇAS pessoais ou profissionais usando TEXTO](https://www.youtube.com/watch?v=HmbZh8lWnmE&list=PLqkknzu_rt6mxltdQ4XBS9AEuL8c-JLUH) 2019 <!-- 10-02 -->
- [John Nduli: Plain Text Accounting](https://www.youtube.com/watch?v=GpcD1iH-ZJg) 2019 <!-- 09-22 -->
- [Jean Louis: GNU Emacs database accounting and rant on text ledgers](https://www.youtube.com/watch?v=ixbUQ2wikM0) 2019 <!-- 08-09 -->
- [Cindy Zimmerman: Triple Entry Accounting, Ledger-cli, The blocktree hash tree - Guld Ledger File Format](https://www.youtube.com/watch?v=C0ie2v_FiNU) 2018 <!-- 04-26 -->
- [Colin Dean: Plaintext Accounting with the ledger ecosystem](https://www.youtube.com/watch?v=FJtaM43PgXQ) 2017 <!-- 10-01 -->
- [Colin Dean: Plain Text Accounting](https://www.youtube.com/watch?v=8r5Cp66k4PA) 2017 <!-- 07-12 -->
- [Simon Michael: Hands-on with hledger](https://www.youtube.com/watch?v=H_CdGzLbc7A) 2016 <!-- 09-02 -->
- [Chris Vollick: hledger, an open source accounting tool](https://www.youtube.com/watch?v=-WahFvxhCRc) 2016 <!-- 04-28 -->
- [Austin Walker: Conquering Your Finances with Emacs and Ledger](https://www.youtube.com/watch?v=cjoCNRpLanY) 2016 <!-- 02-18 -->
- [Simon Michael, Randal Schwartz, Simon Phipps: FLOSS Weekly 375: hledger](https://www.youtube.com/watch?v=Xjl-wVJcYpE)
  ([3m overview](https://www.youtube.com/watch?v=qS2UcDV_lbs),
  [show notes](https://twit.tv/shows/floss-weekly/episodes/375))
   2016 <!-- 02-16 -->
- [John Wiegley, Randal Schwartz, Aaron Newcomb: FLOSS Weekly 150: Ledger](https://www.youtube.com/watch?v=TDqrrH-gTt0)
  ([show notes](https://twit.tv/shows/floss-weekly/episodes/150))
  2011

## Software

<!-- mostly-alphabetical -->

**[PTA apps](#pta-apps)
, [PTA apps feature matrix](#pta-apps-feature-matrix)
, [AI](#ai)
, [Distros/setups](#distrossetups)
, [Data conversion/import](#data-conversionimport)
, [Data generation](#data-generation)
, [Editor plugins](#editor-plugins)
, [Formatting](#formatting)
, [Invoicing](#invoicing)
, [Price fetching](#price-fetching)
, [Reporting](#reporting)
, [Time logging](#time-logging)
, [UI, terminal](#ui-terminal)
, [UI, GUI](#ui-gui)
, [UI, web](#ui-web)
, [UI, mobile](#ui-mobile)
, [Utilities](#utilities)
, [Workflows](#workflows)
, [Libraries](#libraries)
**

### PTA apps

To start doing plain text accounting, try one (or more) of the apps below.
Generally it's possible to migrate data between them.
Here's the [PTA apps star history](https://www.star-history.com/?repos=simonmichael%2Fhledger%2Cledger%2Fledger%2Cbeancount%2Fbeancount%2Crustledger%2Frustledger%2Cad-si%2FTransity%2Choweyc%2Fledger%2Chrj%2Fabandon%2Czhang-accounting%2Fzhang%2Ctackler-ng%2Ftackler%2Csboehler%2Fknut&type=date&logscale=&legend=top-left).

<style>
th, td { border:none; padding-top:0; padding-bottom:0; border-bottom:thin solid #ddd; vertical-align:top; }
th { width:30%; }
th:first-child { width:10%; }
th:first-child, td:first-child { white-space:nowrap; }
</style>

<!--
Markdown table syntax: https://pandoc.org/README.html#tables
Active projects are sorted by stars (and then committers/activity). All projects seem to have stars these days.
Inactive projects are sorted by start date then last release date.
-->
| Project            | Code                         | Start  | Last release | ~Committers | ~Stars | Discussion, ~size
|--------------------|------------------------------|--------|:------------:|------------:|-------:|-----------------------------------------------------------------------------------------------------
| [Ledger]           | [C++][ledger-src]            | 2003   | 2025         |         245 |   5.9k | [mail list][ledger-mail]&nbsp;900, [IRC][#ledger:libera.chat]&nbsp;70
| [Beancount]        | [python][beancount-src]      | 2008   | 2026         |         103 |   5.5k | [mail list][beancount-mail]&nbsp;880, [matrix][beancount-matrix]&nbsp;40, [matrix&nbsp;(fava)][fava-matrix]&nbsp;260, [IRC][#beancount:libera.chat]&nbsp;20
| [hledger]          | [haskell][hledger-src]       | 2007   | 2026         |         204 |   4.8k | [mail list][hledger-mail]&nbsp;250, [matrix][#hledger:matrix.org]&nbsp;270, [IRC][#hledger:libera.chat]&nbsp;80
| Transity           | [purescript][transity-src]   | 2018   | 2020         |           8 |    650 | [matrix][transity-matrix]
| [Ledger (Go)] (howeyc) | [go][ledger-go-src]      | 2013   | 2025         |          12 |    470 |
| Abandon            | [scala][abandon-src]         | 2013   | 2024         |          11 |    180 | [matrix][abandon-matrix]
| [zhang]            | [rust/ts][zhang-src]         | 2023   | 2024         |           5 |    180 |
| [Tackler]          | [rust][tackler-src]          | 2017   | 2026         |           3 |    120 | [matrix][#tackler:matrix.org], [github][tackler-discussions]
| [rustledger]       | [rust][rustledger-src]       | 2025   | 2026         |           1 |     66 | [github][rustledger-discussions]
| knut               | [go][knut-src]               | 2020   | 2024         |           3 |     60 |
| [acc]              | [rust][acc-src]              | 2020   | 2026         |           1 |     49 | [github][acc-discussions]
| [ledg]             | [ts][ledg]                   | 2021   | 2025         |           1 |     45 |
| plutus             | [python][plutus-src]         | 2025   |              |           1 |     30 |
| limabean           | [clojure/rust][limabean-src] | 2025   | 2026         |           1 |     24 | [github][limabean-discussions]
| [Centjes]          | [haskell][centjes-src]       | 2023   |              |           1 |     16 |
| coin               | [go][coin-src]               | 2019   | 2025         |           1 |     13 |
| Tare Money         | [ts][tare-money-src] (Obsidian plugin) | 2026 | 2026 |           1 |      9 |
| sledger            | [C][sledger-src]             | 2024   |              |           1 |      3 |
| ledgerkit          | [python][ledgerkit-src]      | 2026   |              |           1 |      1 |
| Ruby Ledger        | [ruby][ruby_ledger-src]      | 2026   |              |           1 |      1 |
| <br>**Past/inactive**  |                          |        |              |             |        |
| budget-cli         | [ts][budget-cli]             | 2023   |              |           3 |     12 |
| mynt               | [rust][mynt-src]             | 2023   |              |           1 |        |
| awk-pta            | [awk][awk-pta-src]           | 2022   |              |           1 |     20 |
| bankroll           | [rust][bankroll-src]         | 2020   | 2020         |           1 |      1 |
| [pta]              | [perl][pta-src]              | 2020   | 2020         |           1 |        |
| blossom            | [F#][blossom-src]            | 2020   |              |           1 |     30 |
| ledger.bash        | [bash/awk][ledger.bash]      | 2020   |              |           1 |      7 |
| rust\_ledger       | [rust][rust_ledger-src]      | 2019   | 2021         |           4 |     90 |
| Goledger (mescanne)| [go][goledger-mescanne-src]  | 2019   | 2020         |           1 |     30 |
| [beans]            | [haskell][beans-src]         | 2019   | 2019         |           2 |     24 |
| [Prudent]          | js, [addons][prudent-src]    | 2018   |              |           1 |        | [\@PrudentLedger][prudent-chat]
| .Net Ledger        | [C#][nledger-src]            | 2017   | 2023         |           1 |    164 | [matrix][nledger-matrix]
| [monescript]       | [js][monescript-src]         | 2017   | 2018         |           1 |     12 |
| Go Ledger (abourget)| [go][go-ledger-abourget-src] | 2016  |              |           3 |     40 |
| uledger            | [python][uledger-src]        | 2015   |              |           1 |     17 |
| pacioli            | [python][pacioli-src]        | 2013   |              |           1 |     31 |
| ledger.pl          | [perl][ledger.pl-src]        | 2013   |              |           1 |      6 |
| Penny              | haskell                      | 2012   | 2014         |             |        |
| UMM                | [haskell][UMM-hackage]       | 2009   | 2010         |             |        |
| sm-Ledger          | [squeak][smalltalk-src]      | 2007   |              |             |        |
| cl-ledger          | [lisp][cl-ledger-src]        | 2007   |              |           4 |     66 |

[plaintextaccounting.org]: https://plaintextaccounting.org
[/r/plaintextaccounting]: https://www.reddit.com/r/plaintextaccounting
[#plaintextaccounting:libera.chat]: https://web.libera.chat/#plaintextaccounting
[#plaintextaccounting:matrix.org]: https://matrix.to/#/#plaintextaccounting:matrix.org

[abandon-src]: https://github.com/hrj/abandon
[abandon-matrix]: https://matrix.to/#/#hrj_abandon:gitter.im

[acc]: https://github.com/rudolfschmidt/acc
[acc-src]: https://github.com/rudolfschmidt/acc
[acc-discussions]: https://github.com/rudolfschmidt/acc/discussions
[awk-pta-src]: https://github.com/filiphanes/awk-pta
[mynt-src]: https://git.sr.ht/~kmaasrud/mynt

[Beancount]: https://beancount.github.io/
[Beancount2]: https://beancount.github.io
[beancount-src]: https://github.com/beancount/beancount/
[beancount-issues]: https://github.com/beancount/beancount/issues
[beancount-mail]: https://groups.google.com/forum/#!forum/beancount
[#beancount:libera.chat]: https://web.libera.chat/#beancount
[beancount-matrix]: https://matrix.to/#/#beancount:matrix.org
[fava-matrix]: https://matrix.to/#/#beancount_fava:gitter.im

[beans]: https://sboehler.github.io/beans
[beans-src]: https://github.com/sboehler/beans

[blossom-src]: https://github.com/blossom-hub/blossom
[budget-cli]: https://github.com/joshcanhelp/budget-cli

[cl-ledger-src]: https://github.com/ledger/cl-ledger

[coin-src]: https://github.com/mkobetic/coin

[Ledger (Go)]: https://howeyc.github.io/ledger/
[ledger-go-src]: https://github.com/howeyc/ledger

[goledger-mescanne-src]: https://github.com/mescanne/goledger

[go-ledger-abourget-src]: https://github.com/abourget/ledger

[hledger]: https://hledger.org
[hledger-src]: https://github.com/simonmichael/hledger
[hledger-code]: https://code.hledger.org
[hledger-issues]: https://github.com/simonmichael/hledger/issues
[hledger-mail]: https://mail.hledger.org/
[#hledger:matrix.org]: https://matrix.to/#/#hledger:matrix.org
[#hledger:libera.chat]: https://web.libera.chat/#hledger

[knut-src]: https://github.com/sboehler/knut

[Ledger]: https://www.ledger-cli.org
[ledger-src]: https://github.com/ledger/ledger
[ledger-issues]: https://github.com/ledger/ledger/issues
[#ledger:libera.chat]: https://web.libera.chat/#ledger
[ledger-mail]: https://list.ledger-cli.org/

[ledger.bash]: https://github.com/benjaminogles/ledger.bash
[ledger.pl-src]: https://github.com/dimonf/ledger.pl

[ledgerkit-src]: https://github.com/ctosullivan/ledgerkit

[limabean-src]: https://github.com/tesujimath/limabean
[limabean-discussions]: https://github.com/tesujimath/limabean/discussions

[monescript]: https://monescript.github.io/
[monescript-src]: https://github.com/monescript/monescript

[nledger-src]: https://github.com/dmitry-merzlyakov/nledger
[nledger-matrix]: https://matrix.to/#/#nledger_Lobby:gitter.im

[pacioli-src]: https://github.com/mdipierro/pacioli

[plutus-src]: https://github.com/nickjj/plutus

[pta]: https://mandoc.bsd.lv/pta
[pta-src]: https://cvsweb.bsd.lv/pta/

[prudent]: https://prudent.me
[prudent-src]: https://github.com/PrudentMe
[prudent-chat]: https://twitter.com/PrudentLedger

[ruby_ledger-src]: https://github.com/aburoos/ruby_ledger

[Centjes]: https://centjes.cs-syd.eu
[centjes-src]: https://github.com/NorfairKing/centjes

[rust_ledger-src]: https://github.com/ebcrowder/rust_ledger

[rustledger]: https://rustledger.github.io
[rustledger-src]: https://github.com/rustledger/rustledger
[rustledger-discussions]: https://github.com/rustledger/rustledger/discussions

[bankroll-src]: https://gitlab.com/dantuck/bankroll

[sledger-src]: https://github.com/noocsharp/sledger

[smalltalk-src]: https://gist.github.com/simonmichael/bb611dba654ccb1573e1

[Tackler]: https://tackler.e257.fi
[tackler-src]: https://github.com/tackler-ng/tackler
[tackler-discussions]: https://github.com/tackler-ng/tackler/discussions
[#tackler:matrix.org]: https://matrix.to/#/#tackler:matrix.org

[tare-money-src]: https://github.com/TheKalpit/tare-money

[transity-src]: https://github.com/feramhq/transity
[transity-demo]: https://www.feram.io/transity
[transity-matrix]: https://matrix.to/#/#feramhq_transity:gitter.im

[uledger-src]: https://github.com/danpat/uledger

[UMM-hackage]: https://hackage.haskell.org/package/UMM

[ledg]: https://github.com/SitanHuang/ledg

[zhang-src]: https://github.com/zhang-accounting/zhang
[zhang]: https://zhang-accounting.kilerd.me/

<!-- [compare at openhub](https://www.openhub.net/p/_compare?project_0=Ledger&project_1=hledger&project_2=beancount) -->

<details>
<summary>
### PTA apps feature matrix
</summary>

Here's a comparison of the big three PTA apps' main features,
plus some relevant third-party tools in italics, <!-- notable likely-to-be-usable ones -->
and some geeky technical specs that you may not care about.
Corrections and suggestions are appreciated.
Last updated: 2024-09
 
<style>
td:first-child strong a {
  text-decoration:none;
  color:inherit;
}
</style>

|                                 | Ledger                                                           | hledger                                                                                                                     | Beancount
|---------------------------------|------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------
|
| <br>**<a name="user-interfaces" href="#user-interfaces">User interfaces</a>**
| [CLI]:                          | [ledger][ledger manual]                                                        | [hledger][hledger manual]                                                                                                                  | [beanquery]
| [TUI]:                          | *[regdel]*                                                       | [hledger add], [hledger-ui], *[hledger-iadd]*, *[puffin]*                                                                   | *[bean-add]*
| [GUI]:                          | *[Prudent]*, *[ledgerble]*, *[addtrans]*                         | *[fruit-credits]*                                                                                                           |
| [WUI]:                          | *[ledgeraccounting]*, *[paisa]*, *[cashier]*, *[ledgible]*, *[ledger (howeyc)]*, *[ledger-web (vifon)]*, *[ledger-web (peterkeen)]*, *[ledger-analytics]*, *[node-ledger-web]*  | [hledger-web], *[ledgeraccounting]*, *[paisa]*, *[cashier]*  | *[fava]*, *[paisa]*, *[BeanHub]*
| [Android]:                      | *[cashier]*, *[NanoLedger]*                                      | *[cashier]*, *[MoLe]*, *[NanoLedger]*                                                                                       | *[Beancount Mobile CE]*, *[beancount-mobile (xuhcc)]*
| [IOS]:                          |                                                                  |                                                                                                                             | *[Beancount Mobile CE]*
|
| <br>**<a name="getting-started" href="#getting-started">Getting-started</a>**
| Easy install and setup:         | yes                                                              | yes                                                                                                                         | no
| CLI help:                       | general --help, also available as [man page][ledger man]         | general and command-specific --help, [commands summary][hledger commands summary], [built-in asciinema demos][hledger demo] | command-specific --help
| [TLDR] short help:              | [ledger][ledger tldr]                                            | [hledger][hledger tldr] and [commands][hledger balance tldr], also built-in                                                |
| User manual formats:            | [web][ledger manual web]                                         | [web][hledger manual web], info, [man][hledger man], also built-in info/man/text with [jump to topic]                       | [web][beancount manual web]
| Active support channels:        |                                                                  | [chat][hledger chat], [mail list][hledger mail list], [forum], [reddit]                                                     | [mail list][beancount mail list]
|
| <br>**<a name="data-formats" href="#data-formats">Data formats</a>**
| Input formats:                  | [journal (ledger)], [timeclock][timeclock (ledger)], [csv][csv (ledger)]  | [journal (hledger)], [timeclock][timeclock (hledger)], [timedot], [csv, tsv, ssv, \*sv][csv (hledger)]             | [journal (beancount)]
| Output formats:                 | text, [csv, xml, lisp][ledger output format]                     | [text, html, csv, tsv, fods, beancount, sql, json][hledger output format]                                                         | text, ?
|
| <br>**<a name="commands" href="#commands">Commands</a>**
| Commands:                       | [accounts][l  accounts], [balance][l  balance], [cleared][l  cleared], [commodities][l  commodities], [convert][l  convert], [csv][l  csv], [entry][l  entry], [emacs][l  emacs], [equity][l  equity], [lisp][l  lisp], [payees][l  payees], [pricemap][l  pricemap], [pricedb][l  pricedb], [prices][l  prices], [print][l  print], [register][l  register], [select][l  select], [source][l  source], [stats][l  stats], [tags][l  tags]  | [accounts][h accounts], [activity][h activity], [add][h add], [aregister][h aregister], [balance][h balance], [balancesheet][h balancesheet], [balancesheetequity][h balancesheetequity], [cashflow][h cashflow], [check][h check], [close][h close], [codes][h codes], [commodities][h commodities], [demo][h demo], [descriptions][h descriptions], [diff][h diff], [files][h files], [help][h help], [import][h import], [incomestatement][h incomestatement], [payees][h payees], [prices][h prices], [print][h print], [notes][h notes], [register][h register], [rewrite][h rewrite], [roi][h roi], [stats][h stats], [tags][h tags], [test][h test]  | beancount: [check][b check], [doctor][b doctor], [example][b example], [format][b format]
| Add-on commands:                |                                                                  | [bar][h bar], [check-fancyassertions][h check-fancyassertions], *[edit][h edit]*, [git][h git], *[iadd][h iadd]*, *[interest][h interest]*, *[lots][h lots]*, [move][h move], [pijul][h pijul], *[plot][h plot]*..  | beanquery: [balances][b balances], [journal][b journal], [print][b print], [select][b select]
|
| <br>**<a name="configuration" href="#configuration">Configuration</a>**
| Config file:                    | [general options][l config]                                      | [general and command-specific options][h config]                                                                            | ?
| Extensibility:                  | [built-in expression language][l expression lang], [embedded python][l python], *[HTTP-JSON][l http api]*           | [add-on commands][h addons], [haskell library][h lib], [HTTP-JSON][h http api]  | [data-modifying plugins][b plugins], [python library][b lib]
|
| <br>**<a name="other-features" href="#other-features">Other features</a>**
| Account names:                  | [any][l account names]                                           | [any][h account names]                                                                                                      | [capitalised, no spaces, english top level names][b account names]
| Account types awareness:        | no                                                               | [yes][h account types]                                                                                                      | yes
| Budget report:                  | [built-in][l budget]                                             | [built-in][h budget]                                                                                                        | *[fava][b budget]*
| Charting tools:                 | *[paisa]*, etc..                                                 | [activity][h activity], [hledger-bar][h bar], [hledger-web][hledger-web], *[hledger-plot][h plot]*, *[paisa]*, etc..        | *[fava]*, *[paisa]*..
| Commodity names:                | [any, on left or right, optional][l commodity names]             | [any, on left or right, optional][h commodity names]                                                                        | [2-24 uppercase letters / digits / punctuation, on right, required][b commodity names]
| Data importing:                 | [built-in from CSV][l convert], *[others][import tools]*..       | [built-in from any input format][h import], *[others][import tools]*..                                                      | [beangulp] framework, *[beancount_reds_importers] framework*, *[beancount-import] library*, *[others][import tools]*..
| Data deduplication:             | [checksum-based (requires unique CSV records)][l convert]        | [date-based (requires date-ordered CSV records)][h dedupe]                                                                  | ?
| Date range:                     | 1400-01-01 to 9999-12-31                                         | 0000-01-01 onward                                                                                                           | 0001-01-01 to 9999-12-31
| Generate postings by rule:      | [built-in][l gen postings]                                       | [built-in][h gen postings]                                                                                                  | ?
| Generate recurring transactions:| [built-in][l gen transactions]                                   | [built-in][h gen transactions]                                                                                              | *[beancount-repete]*
| International number notations: | no                                                               | [yes][h intl numbers]                                                                                                       | no
| Lot management:                 | [lot matching syntax][l lot matching], [lots report][l lot report], [revaluation transactions][l lot revaluation], *[lotter]*  | [manual][h lot manual], *[hledger-lots][h lots]*, *[hledger-move][h move]*, *[lotter]*  | [lot matching syntax][b lot matching], ?
| Multi-period balance reports:   | no                                                               | [yes][h multiperiod bal]                                                                                                    | *[fava]*
| Pivoting:                       | [on single tag][l pivot]                                         | [on one or more tags / other fields][h pivot]                                                                               | no
| Precision (journal):            | 254 significant digits                                           |  "unlimited" integer digits + 255 decimal digits                                                                            | 28 significant digits
| Precision (internal):           | ["unlimited" (rational numbers)][l internal precision]           | ["unlimited" integer digits + 255 decimal digits][h internal precision]                                                     | [28 significant digits][b internal precision]
| Precision (balancing):          | [max precisions in local entry][l balancing precision]           | [global commodity precisions][h balancing precision]                                                                        | [max precisions in local entry / 2 (configurable)][b balancing precision]
| Precision (display):            | [inferred commodity precision, or a default max precision of 6][l display precision]  | [inferred / specified commodity precision, or a default max precision of 8][h display precision]       | [inferred commodity precision, or a default max precision of 0 (configurable)][b display precision]
| Price fetching:                 | *[pricehist]*                                                    | *[pricehist][h pricehist]*                                                                                                  | [beanprice], *[pricehist]*
| Querying:                       | [cli options][l query opts], [custom query expressions][l query args]  | [cli options][h query opts], [custom query expressions][h query args], *[sql][h sql]*                                 | [SQL-like beancount query language][b query]
| REPL:                           | built-in                                                         | [haskell GHCI][h ghci]                                                                                                      | [beanquery][beanquery repl], python
| Shell completions:              | [bash (commands, flags, maybe accounts)][l bash completions]     | [bash (commands, flags, flag values, query types, journal data)][h bash completions]                                        |
| Unrealised gains report:        | [--unrealized][l ugains]                                         | [--gain][h ugains], [roi][h roi]                                                                                            | *[fava]*
| Validation:                     | [configurable][l validation]                                     | [configurable][h validation]                                                                                                | [always strict][b validation]
| Miscellaneous:                  | ?                                                                | [standard financial reports][h std financial reports]                                                                       | ?
|                                 |                                                                  | [customisable account display order][h account display order]                                                               |
|                                 |                                                                  | customisable amount styles for [input][h input amount styles] and [output][h output amount styles]                          |
|                                 |                                                                  | [documentation-first development][h doc-first dev]                                                                          |
|                                 |                                                                  | [regular releases][h releases]                                                                                              |
|                                 |                                                                  | [regression bounties][h reg bounties]                                                                                       |

</details>

<!-- Link targets used in the above table and elsewhere. Last checked: 2024-09-27 -->

<!-- user interfaces -->

[CLI]:                      https://en.wikipedia.org/wiki/Command-line_interface
[TUI]:                      https://en.wikipedia.org/wiki/Text-based_user_interface
[GUI]:                      https://en.wikipedia.org/wiki/Graphical_user_interface
[WUI]:                      https://en.wikipedia.org/wiki/Web_application
[Android]:                  https://en.wikipedia.org/wiki/Android_(operating_system)
[IOS]:                      https://en.wikipedia.org/wiki/IOS
[ledger manual]:                 https://ledger-cli.org/doc/ledger3.html
[hledger manual]:                 https://hledger.org/hledger.html
[beanquery]:                https://github.com/beancount/beanquery

[regdel]:                   https://github.com/guillaumechereau/regdel
[hledger add]:              https://hledger.org/hledger.html#add
[hledger-ui]:               https://hledger.org/hledger-ui.html
[hledger-web]:              https://hledger.org/hledger-web.html
[hledger-iadd]:             https://github.com/hpdeifel/hledger-iadd
[puffin]:                   https://github.com/siddhantac/puffin
[bean-add]:                 https://github.com/simon-v/bean-add
[Prudent]:                  https://prudent.me
[ledgerble]:                https://github.com/sbridges/ledgerble
[addtrans]:                 https://github.com/Rudd-O/ledgerhelpers/blob/master/doc/addtrans.md
[fruit-credits]:            https://codeberg.org/dz4k/fruit-credits
[ledgeraccounting]:         https://github.com/thecount2a/ledgeraccounting
[paisa]:                    https://paisa.fyi
[cashier]:                  https://github.com/alensiljak/cashier
[cashier-demo]:             https://cashier.alensiljak.eu.org/#/home
[ledgible]:                 https://github.com/lipidity/ledgible
[ledger (howeyc)]:          https://github.com/howeyc/ledger
[ledger-web (vifon)]:       https://vifon.github.io/ledger-web
[ledger-web (peterkeen)]:   https://github.com/peterkeen/Ledger-Web
[NanoLedger]:               https://f-droid.org/en/packages/be.chvp.nanoledger
[ledger-analytics]:         https://github.com/kendricktan/ledger-analytics
[node-ledger-web]:          https://github.com/slashdotdash/node-ledger-web
[Beancount Mobile CE]:      https://beancount.io
[beancount-mobile (xuhcc)]: https://github.com/xuhcc/beancount-mobile
[MoLe]:                     https://fossdroid.com/a/mole.html
[BeanHub]:                  https://beanhub.io
[fava]:                     https://beancount.github.io/fava
[beancount-repete]:         https://github.com/jpluscplusm/beancount-repete

<!-- help -->

[tldr]:                     https://tldr.sh
[ledger tldr]:              https://tldr.inbrowser.app/pages/common/ledger
[hledger tldr]:             https://tldr.inbrowser.app/pages/common/hledger
[hledger balance tldr]:     https://tldr.inbrowser.app/pages/common/hledger-balance
[ledger manual web]:        https://ledger-cli.org/doc/ledger3.html
[hledger manual web]:       https://hledger.org/start.html#manuals
[beancount manual web]:     https://beancount.github.io/docs/
[jump to topic]:            https://hledger.org/hledger.html#help

[forum]:                    https://forum.plaintextaccounting.org
[reddit]:                   https://reddit.com/r/plaintextaccounting
[hledger chat]:             https://matrix.hledger.org
[hledger mail list]:        https://list.hledger.org
[beancount mail list]:      https://groups.google.com/g/beancount

[hledger commands summary]: https://hledger.org/hledger.html#commands
[hledger demo]:             https://hledger.org/hledger.html#demo
[hledger quick start]:      https://hledger.org/start.html
[ledger quick start]:       https://ledger-cli.org/doc/ledger3.html#Start-a-Journal-File
[ledger install]:           https://ledger-cli.org/download.html
[hledger install]:          https://hledger.org/install.html

[ledger man]:               https://manned.org/man/ledger
[hledger man]:              https://manned.org/man/hledger
[bean-query man]:           https://manned.org/man/bean-query
[bean-check man]:           https://manned.org/man/bean-check

<!-- data formats -->

[journal (ledger)]:      https://ledger-cli.org/doc/ledger3.html#Journal-Format
[journal (hledger)]:     https://hledger.org/hledger.html#journal
[journal (beancount)]:   https://beancount.github.io/docs/beancount_language_syntax/
[csv (ledger)]:          https://ledger-cli.org/doc/ledger3.html#The-convert-command
[csv (hledger)]:         https://hledger.org/hledger.html#csv
[timeclock (ledger)]:    https://ledger-cli.org/doc/ledger3.html#Time-Keeping
[timeclock (hledger)]:   https://hledger.org/hledger.html#timeclock
[timedot]:               https://hledger.org/hledger.html#timedot
[ledger output format]:  https://ledger-cli.org/doc/ledger3.html#Basic-Reporting-Commands
[hledger output format]: https://hledger.org/hledger.html#output-format

<!-- commands -->

<!-- ledger command urls as of 2024-09-27. Canonical names are decided by --help of homebrew ledger 3.3.2_6. -->
[l accounts]:    https://ledger-cli.org/doc/ledger3.html#accounts
[l balance]:     https://ledger-cli.org/doc/ledger3.html#The-balance-command
[l cleared]:     https://ledger-cli.org/doc/ledger3.html#Cleared-Report
[l commodities]: https://ledger-cli.org/doc/ledger3.html#commodities
[l convert]:     https://ledger-cli.org/doc/ledger3.html#The-convert-command
[l csv]:         https://ledger-cli.org/doc/ledger3.html#The-csv-command
[l entry]:       https://ledger-cli.org/doc/ledger3.html#xact
[l emacs]:       https://ledger-cli.org/doc/ledger3.html#The-lisp-command
[l equity]:      https://ledger-cli.org/doc/ledger3.html#The-equity-command
[l lisp]:        https://ledger-cli.org/doc/ledger3.html#The-xml-command
[l payees]:      https://ledger-cli.org/doc/ledger3.html#payees
[l pricemap]:    https://ledger-cli.org/doc/ledger3.html#The-pricemap-command
[l pricedb]:     https://ledger-cli.org/doc/ledger3.html#prices-and-pricedb-commands
[l prices]:      https://ledger-cli.org/doc/ledger3.html#prices-and-pricedb-commands
[l print]:       https://ledger-cli.org/doc/ledger3.html#The-print-command
[l register]:    https://ledger-cli.org/doc/ledger3.html#The-register-command
[l select]:      https://ledger-cli.org/doc/ledger3.html#select
[l source]:      https://ledger-cli.org/doc/ledger3.html#source
[l stats]:       https://ledger-cli.org/doc/ledger3.html#stats
[l tags]:        https://ledger-cli.org/doc/ledger3.html#tags

<!-- hledger command urls as of 1.40 2024-09-27 -->
[h accounts]:           https://hledger.org/hledger.html#accounts
[h activity]:           https://hledger.org/hledger.html#activity
[h add]:                https://hledger.org/hledger.html#add
[h aregister]:          https://hledger.org/hledger.html#aregister
[h balance]:            https://hledger.org/hledger.html#balance
[h balancesheet]:       https://hledger.org/hledger.html#balancesheet
[h balancesheetequity]: https://hledger.org/hledger.html#balancesheetequity
[h cashflow]:           https://hledger.org/hledger.html#cashflow
[h check]:              https://hledger.org/hledger.html#check
[h close]:              https://hledger.org/hledger.html#close
[h codes]:              https://hledger.org/hledger.html#codes
[h commodities]:        https://hledger.org/hledger.html#commodities
[h demo]:               https://hledger.org/hledger.html#demo
[h descriptions]:       https://hledger.org/hledger.html#descriptions
[h diff]:               https://hledger.org/hledger.html#diff
[h files]:              https://hledger.org/hledger.html#files
[h help]:               https://hledger.org/hledger.html#help
[h import]:             https://hledger.org/hledger.html#import
[h incomestatement]:    https://hledger.org/hledger.html#incomestatement
[h payees]:             https://hledger.org/hledger.html#payees
[h prices]:             https://hledger.org/hledger.html#prices
[h print]:              https://hledger.org/hledger.html#print
[h notes]:              https://hledger.org/hledger.html#notes
[h register]:           https://hledger.org/hledger.html#register
[h rewrite]:            https://hledger.org/hledger.html#rewrite
[h roi]:                https://hledger.org/hledger.html#roi
[h stats]:              https://hledger.org/hledger.html#stats
[h tags]:               https://hledger.org/hledger.html#tags
[h test]:               https://hledger.org/hledger.html#test

<!-- hledger main addon command urls as of 2024-09-27 -->
[h bar]:                   https://hledger.org/scripts.html#hledger-bar
[h check-fancyassertions]: https://hledger.org/scripts.html#hledger-check-fancyassertions
[h edit]:                  https://hledger.org/scripts.html#hledger-edit
[h git]:                   https://hledger.org/scripts.html#hledger-git
[h iadd]:                  https://hledger.org/scripts.html#hledger-iadd
[h interest]:              https://hledger.org/scripts.html#hledger-interest
[h lots]:                  https://hledger.org/scripts.html#hledger-lots
[h move]:                  https://hledger.org/scripts.html#hledger-move
[h pijul]:                 https://hledger.org/scripts.html#hledger-pijul
[h plot]:                  https://hledger.org/scripts.html#hledger-plot

<!-- beancount command urls as of 2024-09-27 -->
[b check]:   https://beancount.github.io/docs/running_beancount_and_generating_reports/#bean-check
[b doctor]:  https://beancount.github.io/docs/running_beancount_and_generating_reports/#bean-doctor
[b example]: https://beancount.github.io/docs/running_beancount_and_generating_reports/#bean-example
[b format]:  https://beancount.github.io/docs/running_beancount_and_generating_reports/#bean-format

<!-- beancheck command urls as of 2024-09-27 -->
[b balances]: https://github.com/beancount/beanquery/blob/7577b6c1b93cfdecd76e9c5f466e0ab96bddd045/beanquery/shell.py#L585
[b journal]:  https://github.com/beancount/beanquery/blob/7577b6c1b93cfdecd76e9c5f466e0ab96bddd045/beanquery/shell.py#L570
[b print]:    https://github.com/beancount/beanquery/blob/7577b6c1b93cfdecd76e9c5f466e0ab96bddd045/beanquery/shell.py#L490
[b select]:   https://github.com/beancount/beanquery/blob/7577b6c1b93cfdecd76e9c5f466e0ab96bddd045/beanquery/shell.py#L512

<!-- configuration -->

[l config]:          https://ledger-cli.org/doc/ledger3.html#Basic-options
[h config]:          https://hledger.org/hledger.html#config-files
[l expression lang]: https://ledger-cli.org/doc/ledger3.html#Value-Expressions
[l python]:          https://ledger-cli.org/doc/ledger3.html#Embedded-Python
[l http api]:        https://vifon.github.io/ledger-web/
[h addons]:          https://hledger.org/hledger.html#add-on-commands
[h lib]:             https://hledger.org/scripting.html#hledger-lib-scripts
[h http api]:        https://hledger.org/hledger-web.html#json-api
[b plugins]:         https://beancount.github.io/docs/external_contributions/#plugins
[b lib]:             https://beancount.github.io/docs/api_reference/

<!-- other features -->

[l account names]:          https://ledger-cli.org/doc/ledger3.html#Structuring-your-Accounts
[h account names]:          https://hledger.org/hledger.html#account-names
[b account names]:          https://beancount.github.io/docs/beancount_language_syntax/#accounts
[l budget]:                 https://ledger-cli.org/doc/ledger3.html#Budgeting
[h budget]:                 https://hledger.org/hledger.html#budgeting
[b budget]:                 https://fava.pythonanywhere.com/example-beancount-file/help/budgets
[beangulp]:                 http://github.com/beancount/beangulp
[beancount_reds_importers]: https://github.com/redstreet/beancount_reds_importers
[beancount-import]:         https://github.com/jbms/beancount-import
[l commodity names]:        https://ledger-cli.org/doc/ledger3.html#Commodities-and-Currencies
[h commodity names]:        https://hledger.org/hledger.html#commodity
[b commodity names]:        https://beancount.github.io/docs/beancount_language_syntax/#commodities-currencies
[import tools]:             https://plaintextaccounting.org/#data-importconversion
[h dedupe]:                 https://hledger.org/hledger.html#date-skipping
[l gen postings]:           https://ledger-cli.org/doc/ledger3.html#Automated-Transactions
[h gen postings]:           https://hledger.org/hledger.html#auto-postings
[l gen transactions]:       https://ledger-cli.org/doc/ledger3.html#Periodic-Transactions
[h gen transactions]:       https://hledger.org/hledger.html#periodic-transactions
[h intl numbers]:           https://hledger.org/hledger.html#amounts
[l lot matching]:           https://ledger-cli.org/doc/ledger3.html#Buying-and-Selling-Stock
[l lot report]:             https://ledger-cli.org/doc/ledger3.html#Lot-notes
[l lot revaluation]:        https://ledger-cli.org/doc/ledger3.html#index-_002d_002drevalued
[h lot manual]:             https://hledger.org/investments.html#what-about-lots-
[b lot matching]:           https://beancount.github.io/docs/beancount_language_syntax/#costs-and-prices
[lotter]:                   https://src.d10.dev/lotter/doc/tip/README.md
[h multiperiod bal]:        https://hledger.org/hledger.html#report-intervals
[l pivot]:                  https://ledger-cli.org/doc/ledger3.html#index-_002d_002dpivot-TAG-1
[h pivot]:                  https://hledger.org/hledger.html#pivoting
[h pricehist]:              https://hledger.org/scripts.html#pricehist

[l internal precision]:     https://ledger-cli.org/doc/ledger3.html#Integer-Amounts
[l display precision]:      https://ledger-cli.org/doc/ledger3.html#Integer-Amounts
[l balancing precision]:    https://hledger.org/ledger.html#balancing-precision

[h internal precision]:     https://hledger.org/1.40/hledger.html#rounding
[h display precision]:      https://hledger.org/1.40/hledger.html#commodity-display-style
[h balancing precision]:    https://hledger.org/hledger.html#transaction-balancing

[b internal precision]:     https://beancount.github.io/docs/precision_tolerances/#representational-issues
[b display precision]:      https://beancount.github.io/docs/precision_tolerances/
[b balancing precision]:    https://beancount.github.io/docs/precision_tolerances/

[pricehist]:                https://gitlab.com/chrisberkhout/pricehist
[beanprice]:                https://github.com/beancount/beanprice
[l query opts]:             https://ledger-cli.org/doc/ledger3.html#Report-Filtering
[l query args]:             https://ledger-cli.org/doc/ledger3.html#Building-Reports
[h query opts]:             https://hledger.org/hledger.html#options
[h query args]:             https://hledger.org/hledger.html#queries
[h sql]:                    https://hledger.org/sqlite.html
[b query]:                  https://beancount.github.io/docs/beancount_query_language/
[h ghci]:                   https://hledger.org/DEVWORKFLOWS.html#use-ghci
[beanquery repl]:           https://beancount.github.io/docs/beancount_query_language/#making-queries
[l bash completions]:       https://github.com/ledger/ledger/blob/master/contrib/ledger-completion.bash
[h bash completions]:       https://hledger.org/hledger.html#shell-completions
[l ugains]:                 https://ledger-cli.org/doc/ledger3.html#index-_002d_002dunrealized
[h ugains]:                 https://hledger.org/hledger.html#balance-report-types
[l validation]:             https://ledger-cli.org/doc/ledger3.html#Error-Checking-and-Calculation-Options
[h validation]:             https://hledger.org/hledger.html#check
[b validation]:             https://beancount.github.io/docs/getting_started_with_beancount/#brief-syntax-overview
[h account types]:          https://hledger.org/hledger.html#account-types
[h std financial reports]:  https://hledger.org/hledger.html#part-4-commands
[h account display order]:  https://hledger.org/hledger.html#account-display-order
[h input amount styles]:    https://hledger.org/hledger.html#amounts
[h output amount styles]:   https://hledger.org/hledger.html#commodity-display-style
[h doc-first dev]:          https://hledger.org/PULLREQUESTS.html#documentation-first
[h releases]:               https://hledger.org/RELEASING.html#release-types
[h reg bounties]:           https://hledger.org/REGRESSIONS.html


### Distros/setups

Some alternate distributions/setups for the PTA apps.

| Name                        | Uses                  | Start | Last update | ~Stars
|-----------------------------|-----------------------|-------|:-----------:|-------:
| [Full-fledged hledger]      | hledger               | 2019  |     2025    |    500
| [hledger-flow]              | hledger               | 2019  |     2026    |    200
| [Lazy Beancount]            | beancount             | 2024  |     2026    |    100
| [hledger-youtube-business]  | hledger               | 2025  |     2025    |     60
| [rtrLEDGER]                 | hledger               | 2020  |     2020    |     20
| [docker-finance]            | hledger, hledger-flow | 2021  |     2026    |      -

[Full-fledged hledger]:     https://github.com/adept/full-fledged-hledger
[hledger-flow]:             https://github.com/apauley/hledger-flow
[Lazy Beancount]:           https://lazy-beancount.xyz
[hledger-youtube-business]: https://github.com/KayleeBeyene/hledger-youtube-business
[rtrLEDGER]:                https://github.com/rotorkunstkultur/rtrledger
[docker-finance]:           https://gitea.evergreencrypto.co/EvergreenCrypto/docker-finance

[beanhub]:   https://beanhub.io
[beanhub-academy]: https://academy.beanhub.io
[beanhub-src]: https://github.com/launchplatform

### AI

- [accountant24](https://github.com/machulav/accountant24) - local-first multi-model AI agent using hledger
- [Setup Claude Code to work with hledger and Obsidian](https://www.mandalivia.com/obsidian/hledger-obsidian-personal-finance-with-claude-code/) - Claude Code as the agent layer for hledger in an Obsidian vault
- [Countbean](https://github.com/CPUtester5465/countbean-plugin) - Claude Code plugin and MCP server for Beancount, with optional countbean.com integration
- [Beanhand](https://github.com/Rudd-O/beanhand) - AI-assisted Beancount ledger management: import scans/photos of receipts as transactions, associate receipts to existing transactions and organize them, add detail to transactions using their associated documents
- [Agents Finance – hledger](https://agentsfinance.io/erps/hledger/) and [Beancount](https://agentsfinance.io/erps/beancount/) pages: real write-ups of plain-text accounting run with Claude Code and other AI agents, each with source and what was tested

### Data conversion/import

#### General
<!-- - [acceptarium](https://codeberg.org/plaintextaccounting/acceptarium) brainstorming tooling for scanning data from receipts -->
- [Ledger](https://www.ledger-cli.org/3.0/doc/ledger3.html#Comma-Separated-Values-files) and [hledger](https://hledger.org/csv.html) have CSV conversion built in. Also:
- bean-identify, bean-extract, bean-file - import tools provided by Beancount v2
- [bank-statement-reconciliation-kit](https://github.com/ijuaner/bank-statement-reconciliation-kit) offline US/EU bank CSV running-balance auditor (integer cents, 2x OCR sign-flip detection) with Beancount (closing balance assertions), Ledger/hledger, and QBO/OFX 1.02 exporters (node/python, zero deps)
- [beanborg](https://github.com/luciano-fiandesio/beanborg) Advanced transaction importer with auto-categorization (python)
- [beancount-import](https://github.com/jbms/beancount-import) web app/framework for converting various formats to beancount (python)
- [beancount-openbanking-io](https://github.com/open-banking-io/clients/tree/main/beancount) beangulp importer syncing EEA & UK bank transactions over PSD2, decrypted client-side; no eIDAS certificate, no per-account daily rate-limit (python)
- [beancount-reds-importers](https://github.com/redstreet/beancount_reds_importers) Simple importers and tools for Beancount. A framework to allow you to easily write your own importers.
- [beancount2ledger](https://github.com/beancount/beancount2ledger) beancount to h/ledger converter (python)
- [beancounttools](https://github.com/tarioch/beancounttools) importers, plugins and price fetchers for beancount (python)
- [beanhub-extract](https://github.com/LaunchPlatform/beanhub-extract) Simple Python library for extracting all kinds of bank export CSV files into standardized transaction data objects
- [beanhub-import](https://github.com/LaunchPlatform/beanhub-import) Declarative idempotent rule-based beancount transaction import engine in Python consumes data extracted by [beanhub-extract](https://github.com/LaunchPlatform/beanhub-extract)
- [beanscrape](https://surebeans.net/beanscrape/) CLI tool that automates using your browser to scrape bank data to beancount (C#)
- [buchhaltung](https://hackage.haskell.org/package/buchhaltung) CSV/FinTS/HBCI/OFX to *ledger conversion/deduplication (haskell)
- [Costflow](https://docs.costflow.io) convert one line message to beancount/*ledger format
- [csv2beancount](https://github.com/PaNaVTEC/csv2beancount) CSV to beancount converter (clojure)
- [CSV2Ledger](https://launchpad.net/csv2ledger) CSV to *ledger converter (perl)
- [csv2ledger.el](https://codeberg.org/joostkremers/csv2ledger) CSV to *ledger converter (emacs lisp)
- [double-entry-generator](https://github.com/deb-sig/double-entry-generator) Rule-based double-entry bookkeeping importer (from Alipay/WeChat/Huobi etc. to Beancount)
- [FinancialBeancount](https://github.com/CacinieP/FinancialBeancount) ceancount converter/deduplicator for Alipay, WeChat Pay, bank statements, CSV, XLSX, PDF (python)
- [finfetch](https://github.com/natepmay/finfetch) local web app for downloading csv from your banks via Plaid (categorised, deduplicated, plus edits and deletions)
- [fints2ledger](https://github.com/MoritzR/fints2ledger) FinTS/HBCI to csv to *ledger or beancount journals (python)
- [grisbi2Ledger](https://github.com/Hawk777/grisbi2ledger) Grisbi to *ledger converter
- [gsheet-csv.hs](https://github.com/simonmichael/hledger/blob/master/bin/gsheet-csv.hs) a script to download Google sheets (haskell)
- [hledger-Excel](https://github.com/phobo3s/hledger-Excel) Excel spreadsheet to *ledger journal converter (visual basic for applications)
- [hledger-import-dsl](https://github.com/hpdeifel/hledger-import-dsl) alternate, programmable CSV converter for hledger
- [hledger-to-influxdb](https://github.com/barrucadu/hledger-scripts#hledger-to-influxdb) hledger to InfluxDB converter (haskell)
- [hledger2beancount](https://github.com/tjroth/hledger2beancount) hledger to beancount converter (haskell)
- [homebank2ledger](https://github.com/chazmcgarvey/homebank2ledger) HomeBank to ledger and beancount converter (perl)
- [icsvledger](https://github.com/quentinsf/icsv2ledger) interactive CSV to *ledger converter (python)
- [into-ledger](https://github.com/manishrjain/into-ledger) CSV to *ledger converter
- [invoice2data](https://github.com/invoice-x/invoice2data) extract data from PDF invoices (python)
- [jali](https://git.darmstadt.ccc.de/jali/jali) downloader/importer to *ledger (python)
- [ldgclip](https://gitlab.com/IanTwenty/ldgclip) import bank transactions via the clipboard with one click (bash/awk)
- [Ledger (Go)](https://github.com/howeyc/ledger) has limport, a CSV to *ledger converter
- [ledger-autosync](https://gitlab.com/egh/ledger-autosync) OFX download, OFX to *ledger conversion, deduplication
- [ledgerbridge](https://github.com/MugenLab/ledgerbridge) OFX 1.x/2.x/QFX, QIF, CAMT.053 and CSV to beancount, hledger or Firefly III CSV; verifies opening + transactions == closing balance and refuses to write output when it doesn't (python, stdlib only)
- [ledger-guesser](https://github.com/j3k0/ledger-guesser) neural network for generating entries like past ones, can be used with ledger-autosync (js)
- [ledger-myexpenses](https://github.com/ony/ledger-myexpenses) MyExpenses android app sqlite db to *ledger conversion (python, 2017)
- [ledgermyexpenses](https://gitlab.com/IanTwenty/ledgermyexpenses) sync MyExpenses android app to/from Ledger (bash, 2023)
- [ledger-to-beancount](https://github.com/glasserc/ledger-to-beancount/) yet another simple ledger to beancount converter (python)
- [ledger-tutorials](https://github.com/tlvince/ledger-tutorials) convert Pete Keen's tutorials to ebook format
- [ledger2beancount](https://github.com/beancount/ledger2beancount) h/ledger to beancount converter (perl)
- [ledger2beancount.py](https://gist.github.com/travisdahlke/71152286b0a8826249fe) *ledger to beancount converter (python)
- [limabean-harvest](https://github.com/tesujimath/limabean-harvest) - Beancount importer with transaction pairing across accounts (clojure/rust)
- [moneymoney-ledger](https://github.com/lukasbestle/moneymoney-ledger) MoneyMoney export extension for *ledger
- [plaid2text](https://github.com/madhat2r/plaid2text) Plaid API to *ledger/beancount download/conversion
- [private-apple-pay-shortcuts](https://github.com/scales-baby/private-apple-pay-shortcuts) Apple Shortcuts recipes that log iPhone Apple Pay taps to a CSV file, ready for CSV import rules; also a small parser for bank alert messages (typescript/swift)
- [reckon](https://github.com/cantino/reckon) smart interactive/non-interactive CSV to *ledger converter
- [slc](https://github.com/marvinpinto/slc) generates Ledger accounting entries, works with generic CSV files as well as the Stripe API
- [smart_importer](https://github.com/johannesjh/smart_importer) library for building smarter CSV to beancount/Fava converters
- [Tiller](https://www.tillerhq.com) service to download from mostly-US banks to google or microsoft spreadsheets (commercial but pretty good)
- [total_recall](https://github.com/eval/total_recall) CSV to *ledger converter
- [WalletFeed](https://walletfeed.app/guides/apple-card-to-github/) iPhone app that writes Apple Card, Apple Cash and Savings transactions from Apple Wallet to Beancount or hledger files in a private GitHub repository, one file a month, kept up to date (commercial)

#### GnuCash
- [WolfgangFahl/pynomina](https://github.com/WolfgangFahl/pynomina) (updated 2025) interconversion between many formats, including gnucash-xml and beancount
- [piecash/scripts/ledger.py](https://github.com/sdementen/piecash/blob/master/piecash/scripts/ledger.py) (updated 2024) gnucash-sql to ledger
- [lodenrogue/gnucash2ledger](https://github.com/lodenrogue/gnucash2ledger) (2023) gnucash-xml to ledger
- [tfree87/gnucash2ledger](https://github.com/tfree87/gnucash2ledger) (2021) gnucash-xml to *ledger
- [gnucash-xml-to-ledger-dat](https://github.com/icyflame/gnucash-xml-to-ledger-dat) (2020) gnucash-xml to ledger
- [gnucash-to-beancount](https://github.com/henriquebastos/gnucash-to-beancount/) (2017) gnucash-sqlite to beancount
- [cookthebooks](https://github.com/colemannugent/cookthebooks) (2017) gnucash-xml to ledger
- [pygnucash/gnucash2ledger.py](https://github.com/MatzeB/pygnucash/blob/master/gnucash2ledger.py) (2014) gnucash-sqlite to ledger
<!-- sync: https://github.com/simonmichael/hledger_site/blob/master/src/gnucash.md -->

#### Intuit
- [outofit](https://github.com/rcaputo/outofit) QuickBooks to *ledger converter
- [plaid2qif](https://github.com/ebridges/plaid2qif) Download transactions from plaid as QIF or CSV files
- [qb2ledger](https://gist.github.com/genegoykhman/3765100) QuickBooks General Journal CSV to *ledger converter
- [QIFtoLedger](https://github.com/Kolomona/QIFtoLedger) (Bank of America's) QIF to *ledger converter

#### KMyMoney
- [kmymoney2ledgers](https://github.com/isabekov/kmymoney2ledgers) KMyMoney to *ledger/beancount converter (python)
- [kmymoney2ledgers.awk](https://github.com/isabekov/kmymoney2ledgers.awk) KMyMoney to *ledger/beancount converter (Awk)

#### YNAB
- [beancount-ynab](https://github.com/hoostus/beancount-ynab) Import YNAB4 (legacy desktop-based version) into beancount
- [beancount-ynab5](https://github.com/hoostus/beancount-ynab5) Import YNAB5 (cloud-based version) transactions into beancount
- [ynab-to-ledger](https://github.com/jaredtconnor/ynab-to-ledger) YNAB5 (transactions) to *ledger converter (2025)
- [ynab-to-ledger](https://github.com/vermiceli/ynab-to-ledger) You Need A Budget (YNAB) to *ledger converter. Handles multiple currencies, multiple number formats, reconciliation, memos, transfers, and split transactions
- [ynab_to_ledger](https://github.com/pgr0ss/ynab_to_ledger) YNAB to *ledger converter

### Data generation

- [beancount-extract-price](https://github.com/Mayeu/beancount-scripts) generate prices transactions based on your beancount ledger (python)
- [DepreciateForLedger](https://github.com/tazzben/DepreciateForLedger) generate *ledger depreciation transactions (python)
- [hledger-interest](https://hackage.haskell.org/package/hledger-interest) generate *ledger interest entries (haskell)
- [ledger-ts](https://github.com/hamsterbase/ledger-ts) typescript EDSL for generating beancount journals (ts)
- [ledgerbil](https://github.com/scarpent/ledgerbil) schedule recurring txns, interactive reconcile, date sorting
- [LedgerScheduler](https://github.com/tazzben/LedgerScheduler) move entries from one file to another when they come due (python)
- [lotter](https://src.d10.dev/lotter) generate postings for capital gain/loss (go)
- [recurring](https://hub.darcs.net/simon/ledgertools/browse/recurring) generate recurring *ledger entries (python)
- [reorder-journal.sh](https://github.com/amitaibu/hledger-example/blob/master/reorder-journal.sh) sort hledger entries, preserving directives/comments at top of file (bash)

### Editor plugins

See also: [hledger: Editor configuration](https://hledger.org/editors.html)

#### Emacs
- [beancount-mode](https://github.com/beancount/beancount-mode)
- [hledger-mode](https://github.com/narendraj9/hledger-mode)
- [ledger-mode](https://ledger-cli.org/doc/ledger-mode.html) (good for hledger also)

#### JetBrains IDEs (IntelliJ, PyCharm, etc.)
- [Ledger CLI](https://plugins.jetbrains.com/plugin/15405-ledger-cli)

#### Nano
- [scopatz/nanorc](https://github.com/scopatz/nanorc/blob/master/ledger.nanorc)

#### Sublime
- [sublime-ledger-syntax](https://github.com/moeffju/sublime-ledger-syntax)

#### TextMate
- [Ledger.tmbundle](https://github.com/lifepillar/Ledger.tmbundle)

#### VIM
- [vim-ledger](https://github.com/ledger/vim-ledger)
- [vim-beancount](https://github.com/nathangrigg/vim-beancount)
- [hledger-vim](https://github.com/anekos/hledger-vim)
- [cmp-beancount](https://github.com/crispgm/cmp-beancount)
- [ledg-vim](https://github.com/SitanHuang/ledg/tree/ledg2/vim)

#### VS Code
- [hledger-vscode](https://github.com/mhansen/hledger-vscode) (2017..)
- [vscode-beancount](https://marketplace.visualstudio.com/items?itemName=Lencerf.beancount) (2023..)
- [vscode-ledger-mode](https://github.com/glasser/vscode-ledger-mode) (2026)
- [ledger](https://marketplace.visualstudio.com/items?itemName=mariosangiorgio.ledger) (2016)
- [ledg](https://marketplace.visualstudio.com/items?itemName=SitanHuang.ledg) (2026)

### Formatting

- [beancount-black](https://github.com/LaunchPlatform/beancount-black) opinionated beancount file formatter
- [beancount-black web app](https://app.beanhub.io/tools/beancount-formatter) opinionated beancount file formatter as a web-based app
- [hledger-fmt](https://github.com/mondeja/hledger-fmt) opinionated hledger file formatter

### Invoicing

- [kairos](https://github.com/kairosdotapp/kairos) generate invoices from hledger timedot files (go)

### Price fetching

- [bean-price](https://docs.google.com/document/d/1thYRAMell_QT1Da1F_laprSs6BlROZjyK_h3V8qHW9c) Beancount's price fetching tool (python)
- [hledger-stockquotes](https://github.com/prikhi/hledger-stockquotes) download market prices for your hledger commodities (haskell)
- [ledger-get-prices](https://github.com/nathankot/ledger-get-prices) download market prices (ruby)
- [LedgerStockUpdate](https://github.com/adchari/LedgerStockUpdate) update a Ledger price database (go)
- [market-prices](https://github.com/barrucadu/hledger-scripts#market-prices) download market prices from several sources (python)
- [market-prices.hs](https://gist.github.com/maralorn/a288329af50955dff353e5529f377488) small, easy to adapt script to scrape market data from the internet (Haskell)
- [pricehist](https://gitlab.com/chrisberkhout/pricehist) fetch and format historical price data, with support for multiple sources and output formats (python)
- [the-solipsist/scripts](https://github.com/the-solipsist/scripts/) download prices for your hledger commodities, including indian commodities (bash)
- [unirate-prices](https://github.com/UniRate-API/unirate-prices) print currency price directives for Ledger/hledger/Beancount from the [UniRate API](https://unirateapi.com) (shell)
- [update-stocks-hledger in .net](https://github.com/oraculum/update-stocks-hledger) fetching stocks market prices and currency exchange rates from Yahoo Finance

### Reporting

- [beancount-zakat](https://github.com/WildeBeast2521/beancount-zakat) zakat calculation for beancount & fava (python+js)
- [budget_report](https://github.com/sulemankm/budget_report) budget reporting with beancount (python)
- [gainstrack](https://github.com/glorat/gainstrack) personal wealth analysis app with beancount export (scala+ts)
- [hledger-diff](https://hackage.haskell.org/package/hledger-diff) report differing transactions between two journals (haskell)
- [hledger-irr](https://hackage.haskell.org/package/hledger-irr) calculate an account's internal rate of return (superseded by [roi](https://hledger.org/hledger.html#roi)) (haskell)
- [hledger-lit](https://github.com/adept/hledger-lit) show multiple charts in web browser (python)
- [hledger-sankey](https://github.com/adept/hledger-sankey) Script + HTML files to plot income next to expense money flows from an hledger ledger file (shell + js)
- [hledger-tools](https://github.com/rmuratov/hledger-tools) generating charts from hledger (ts)
- [hledger-vega](https://github.com/xitian9/hledger-vega) makes configurable [vega-lite](https://vega.github.io/vega-lite/) charts from hledger (shell)
- [hreports](https://pypi.org/project/hreports) customise hledger reports with templates and PDF output (python)
- [ledger-plot](https://github.com/Tagirijus/ledger-plot) interactive tool for making GNUplot charts from Ledger (python)
- [ledger-plots](https://github.com/esovetkin/ledger-plots) R package & script to make charts from Ledger (R)
- [r-ledger](https://github.com/trevorld/r-ledger) an R package for reading and reporting on ledger/hledger/beancount files (R)
- [TaxingLots](https://framagit.org/jkepler/TaxingLots) calculates capital gains for a ledger journal (python)

### Time logging

- [org2tc](https://github.com/jwiegley/org2tc) org to timeclock converter
- [on-modify.timetrack.py](https://gist.github.com/wbsch/d977b0ac29aa1dfa4437) taskwarrior hook for timeclock output
- [t](https://github.com/nuex/t) ledger timeclock shellscript
- [tim](https://github.com/MatthiasKauer/tim) time logging/reporting tool using hledger
- [timekeeping-template](https://github.com/bbarker/timekeeping-template) time logging/reporting examples/how-to using hledger
- [toggl2timeclock.py](https://codeberg.org/scy/toggl2timeclock) Toggl CSV export to timeclock converter

### UI, terminal

- [bean-add](https://github.com/simon-v/bean-add) interactive transaction entry tool (python, 2021..)
- [dravik](https://github.com/Yaser-Amiri/dravik) TUI for hledger viewing (python, 2025)
- [hledger add](https://hledger.org/hledger.html#add) interactive transaction entry tool (built-in command, 2009..)
- [hledger-edit](https://pypi.org/project/hledger-utils/) open any subset of transactions in your editor (python, 2023)
- [hledger-iadd](https://github.com/hpdeifel/hledger-iadd) TUI for h/ledger transaction entry (haskell, 2015..)
- [hledger-textual](https://github.com/thesmokinator/hledger-textual) TUI for hledger viewing/entry/editing (python, 2026)
- [hledger-tui](https://github.com/lucabello/hledger-tui) TUI for hledger viewing (python, 2025)
- [hledger-ui](https://hackage.haskell.org/package/hledger-ui) TUI for h/ledger viewing (haskell, 2015.., [video](https://asciinema.org/a/29665))
- [ladd](https://github.com/ninewise/dotfiles/blob/master/local/bin/ladd) create and edit a new *ledger transaction by fuzzy-matching past descriptions (shell, 2020)
- [ladder](https://github.com/plwg/ladder) TUI for hledger transaction entry, a souped-up hledger add (rust, 2026)
- [ldash](https://codeberg.org/md-weber/ldash) TUI for viewing portfolio, net worth and monthly budget (rust, 2026)
- [ldgr](https://github.com/brandonpittman/ldgr) command line tool to add/sort/tag ledger files (ruby, 2017)
- [ledger xact](https://www.ledger-cli.org/3.0/doc/ledger3.html#xact) history-aware transaction generator (built-in command, 2004..)
- [ledger-add](https://github.com/Tagirijus/ledger-add) TUI for h/ledger transaction entry (python, 2024)
- [puffin](https://github.com/siddhantac/puffin) TUI for hledger viewing (go, 2023..)
- [regdel](https://github.com/guillaumechereau/regdel) TUI for viewing Ledger files (python, 2016)

### UI, GUI

- [BeanDesk](https://github.com/SuperDaniel-cn/BeanDesk) desktop client and GAAP financial workbench for Beancount / Fava (tauri+react, 2026)
- [favagtk](https://gitlab.gnome.org/johannesjh/favagtk/) app of Fava web UI for beancount viewing (python+gtk, 2022..)
- [Finzytrack](https://finzytrack.com) GUI for beancount with optional local/cloud AI integration (python, ts, 2026)
- [fruit-credits](https://codeberg.org/dz4k/fruit-credits) data entry/reporting GUI for hledger (vala+gnome, 2024)
- [hledger-macos](https://github.com/thesmokinator/hledger-macos) mac app for viewing/editing (swift, 2026)
- [ledgeline](https://github.com/zmre/ledgeline) cross platform accounting app based on hledger (rust+ts, 2026)
- [Ledgera](https://github.com/thesmokinator/ledgera/) cross platform accounting app based on hledger (rust+ts, 2026)
- [ledgerble](https://github.com/sbridges/ledgerble) reporting GUI with charts & adjustable reports (js, 2019)
- [ledgerhelpers](https://github.com/Rudd-O/ledgerhelpers) misc. GUI tools + helper library (python+gtk, 2016..)
- [Prudent][prudent] integrated journal editing/importing/reporting GUI for Ledger (closed source, mac, js, 2019)
- [Surebeans](https://surebeans.net) hledger-compatible YNAB clone, providing data entry, budgeting, reports (closed source, cross platform, C#, 2026)

### UI, web

- [BeanHub](https://beanhub.io) web UI for beancount viewing, data entry with a Git repository (closed source with [open source tools](https://beanhub.io/open-source/), python, 2022)
- [cash](https://github.com/jon49/cash) offline-capable web UI for data entry to CSV (js, 2024)
- [discourse-hledger](https://gitea.kosmos.org/raucao/discourse-hledger) (ruby+js, 2026, [ann](https://meta.discourse.org/t/hledger-plugin-render-plain-text-accounting-journals-in-topics/413437))
- [fava](https://github.com/beancount/fava) web UI for beancount viewing (python, 2016.., [demo](https://fava.pythonanywhere.com/))
- [finfetch](https://github.com/natepmay/finfetch) local web app for downloading csv from your banks via Plaid (ts, 2025)
- [hledger-web](https://hackage.haskell.org/package/hledger-web) web UI for *ledger viewing, data entry
  (haskell, 2010.., [demo](https://demo.hledger.org), [Sandstorm app](https://apps.sandstorm.io/app/8x12h6p0x0nrzk73hfq6zh2jxtgyzzcty7qsatkg7jfg2mzw5n90))
- [hledger-webuix](https://github.com/yga01/hledger-webuix) one-page local web app for hledger viewing, adding, editing (html+js, 2026)
- [Ledger (Go)](https://github.com/howeyc/ledger) web UI for viewing ledger transactions, reports, and porfolios (go+js, 2021..)
- [Ledger Web](https://github.com/peterkeen/Ledger-Web) ledger HTML reporting system (ruby+postgres, 2011)
- [Ledger Web](https://vifon.github.io/ledger-web) web UI/API for ledger viewing, data entry ([python](https://github.com/vifon/ledger-web), 2019)
- [ledger-analytics](https://github.com/kendricktan/ledger-analytics) web UI for ledger data analytics (js, 2018)
- [ledger-dashboard](https://github.com/Ikke/ledger-dashboard) web UI for ledger viewing, data entry (python, 2015)
- [ledgeraccounting](https://github.com/thecount2a/ledgeraccounting) web UI for hledger: data entry, basic reports and budgets (python+js, 2018)
- [ledgible](https://github.com/lipidity/ledgible) web UI for ledger viewing, data entry (python+js, 2016)
- [muhasib-e-hledger](https://gitlab.com/shivjm/muhasib-e-hledger) web UI for hledger reports (rust, 2024)
- [mymoney](https://github.com/dlmcpaul/mymoney) web UI for ledger viewing and some data entry (java, 2026)
- [nextcloud-hledger](https://github.com/37Rb/nextcloud-hledger) hledger UI on the Nextcloud file-sharing/web-app platform (php, 2021)
- [node-ledger-web](https://github.com/slashdotdash/node-ledger-web) web UI for ledger viewing (js, 2014)
- [Paisa](https://paisa.fyi) web UI or desktop app for ledger, hledger and beancount ([go/js/ts](https://github.com/ananthakumaran/paisa), 2022.., [demo](https://demo.paisa.fyi))
- [Ruby Ledger Rails](https://github.com/aburoos/ruby_ledger-rails) mountable Rails engine with balance/reigster web UI for ruby_ledger journals (ruby, 2026)
- [WealthPulse](https://github.com/readysetmark/WealthPulse) web UI for ledger viewing, price fetching (F#+js, 2013)

### UI, mobile

- [Beanbook](https://github.com/pintofi/beanbook) mobile app (Android, kotlin, 2026..)
- [Beancount Mobile CE](https://github.com/stargately/beancount-mobile) mobile app (Android/IOS, ts, 2020..)
- [beancount-mobile](https://github.com/xuhcc/beancount-mobile) data entry app (Android, ts, 2019)
- [beanviz](https://apps.apple.com/us/app/beanviz/id6768042012) report viewing app (IOS, 2026)
- [cashier][cashier-demo] mobile or desktop client for ledger and hledger-web (Android/Desktop, [js][cashier], 2019)
- [cone](https://f-droid.org/en/packages/info.tangential.cone/) data entry app for the h/ledger format (Android, [dart](https://github.com/bradyt/cone), 2019)
- [ledgedroid](https://github.com/hnvy/ledgedroid) full-featured hledger-like app with data entry & reports (Android, kotlin, 2026)
- [MoLe](https://fossdroid.com/a/mole.html) mobile client for hledger-web (Android, [java](https://git.ktnx.net/?p=mobile-ledger.git), 2020)
- [NanoLedger](https://f-droid.org/en/packages/be.chvp.nanoledger) data entry app for h/ledger (Android, kotlin, 2023..)
- [P-Lens](https://p-lens.jp/en/) data entry app for pachinko/pachislot results as an hledger journal, running hledger in WebAssembly (PWA, Japanese only, [ts+rust](https://github.com/p-lens-dev/p-lens), 2026..)
- [receiptdroid](https://github.com/hnvy/receiptdroid) offline receipt scanner, an addon for ledgedroid (Android, kotlin, 2026)
- [hledger.org: Mobile apps](https://hledger.org/mobile.html)


### Utilities

- [beanhub-cli](https://github.com/LaunchPlatform/beanhub-cli) beancount command line tools come with features like formatter, [beanhub-import](https://github.com/LaunchPlatform/beanhub-import) and a [beanhub-forms](https://github.com/LaunchPlatform/beanhub-forms) web app
- [bean-sort](https://github.com/tesujimath/bean-sort) naive sorting for Beancount files

### Workflows

- [docker-finance] hledger/hledger-flow/docker-based system for tracking, reporting, and metadata analysis of traditional and cryptocurrency finances
- [Full-fledged hledger](https://github.com/adept/full-fledged-hledger) scripts and detailed tutorial for generating hledger journals from CSV files (haskell, shell)
- [hledger-flow](https://github.com/apauley/hledger-flow) command-line tool to generate hledger (or Ledger) journals from CSV files (haskell)
- [rtrledger](https://github.com/rotorkunstkultur/rtrledger) another hledger journals from CSV files system, designed for chaotic German freelancers (shell etc.)
- [Lazy Beancount](https://github.com/Evernight/lazy-beancount) Beancount packaged in Docker with additional plugins and tools

### Libraries

- [beancount-parser-lima](https://docs.rs/beancount-parser-lima/latest/beancount_parser_lima/) another Beancount parser in Rust using [Logos](https://docs.rs/logos/latest/logos/) and [Chumsky](https://docs.rs/chumsky/latest/chumsky/)
- [beancount-parser](https://docs.rs/beancount-parser/latest/beancount_parser/) a Beancount parser in Rust using [nom](https://docs.rs/nom/latest/nom/)
- [beancount-parser](https://github.com/LaunchPlatform/beancount-parser) standalone [Lark-based](https://github.com/lark-parser/lark) beancount syntax parser (not relying on the beancount library)
- [beancount-txn-elisp](https://sr.ht/~trs-80/beancount-txn-elisp/) a library to read/parse and write/insert individual Beancount transactions, implemented in Emacs Lisp
- [BeanHub API](https://api.beanhub.io/redoc) SaaS API for operating on hosted beancount repositories and [beanhub-forms](https://github.com/LaunchPlatform/beanhub-forms)
- [beanhub-forms](https://github.com/LaunchPlatform/beanhub-forms) a library provides data types and processors of custom beancount forms for inputting repeating similar entries easily
- [beanhub-web-react](https://github.com/LaunchPlatform/beanhub-web-react) react components for beancount entry input forms and [beanhub-forms](https://github.com/LaunchPlatform/beanhub-forms)
- [gledger](https://github.com/gledger/gledger) Go package to interface with Ledger (go)
- [hledger-lib](https://github.com/simonmichael/hledger/tree/master/hledger-lib) library for parsing and generating reports from *ledger files (haskell)
- [hledger-web](https://github.com/simonmichael/hledger/tree/master/hledger-web) the web app includes a JSON API server for *ledger files (haskell)
- [ledgerhelpers](https://github.com/Rudd-O/ledgerhelpers) extends Ledger's python library (python)
- [ledgerkit](https://github.com/ctosullivan/ledgerkit) command line reports / python library / DataFrame export for hledger files (python)
- [magicbeans](https://github.com/ericaltendorf/magicbeans/) Beancount extensions for cryptocurrency tax tracking and reporting
- [node-hledger](https://github.com/rstacruz/node-hledger) Node.js API for *ledger files (js)
- [pyhledger](https://github.com/btittelbach/pyhledger) python scripts for parsing / converting to hledger format (python)
- [ruby_ledger](https://github.com/aburoos/ruby_ledger) parser and library for h/ledger-format files, plus CLI (ruby)
