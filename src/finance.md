% Finance

---
toc: true
...

This organisation should be solvent and self-sustaining - but currently is not!
If you find this work useful, and you are in a position to help financially, your support is much appreciated!

## Donate

### Become a sponsor

You can have a linked logo and tagline on the [PTA home page](index.html). Contact me!

### Cover project costs

Eg domain, hosting and discourse fees.
In 2024, I set up the PTA forum as an alternative to Reddit;
see [PTA forum news, 2024-03-18](https://forum.plaintextaccounting.org/t/pta-forum-news-2024-03-18/207)
and [A trial of Discourse for Plain Text Accounting discussions](https://forum.plaintextaccounting.org/t/a-trial-of-discourse-for-plain-text-accounting-discussions/5)
and [People who have used Reddit for more than 10 years, what is your current opinion on the site?](https://www.reddit.com/r/TheoryOfReddit/comments/1t9uwl7/people_who_have_used_reddit_for_more_than_10/) (2026).

- [![github](https://img.shields.io/badge/Support_PTA_via-Github-limegreen "Sponsor the project leader via Github")](https://github.com/sponsors/plaintextaccounting)
- <span id="paypal-pta-button"></span>
<!-- - [![liberapay](https://img.shields.io/badge/Support_PTA_via-Liberapay-limegreen "Sponsor the project leader via Liberapay")](https://liberapay.com/plaintextaccounting) -->

### Support Simon

Simon Michael maintains and caretakes various PTA community resources, including
the plaintextaccounting.org and forum.plaintextaccounting.org websites,
the plaintextaccounting umbrella organisation on Github,
the plaintextaccounting matrix space and chat room,
and the #plaintextaccounting IRC channel.

- [![github](https://img.shields.io/badge/Support_Simon_via-Github-limegreen "Sponsor the project leader via Github")](https://github.com/sponsors/simonmichael)
- <span id="paypal-sm-button"></span>
<!-- - [![liberapay](https://img.shields.io/badge/Support_PTA_via-Liberapay-limegreen "Sponsor the project leader via Liberapay")](https://liberapay.com/simonmichael) -->

### Support other PTA curators

The plaintextaccounting subreddit is managed by [Colin Dean](https://www.reddit.com/user/colindean).

### Support your PTA software developers

Many folks worked hard to make plain text accounting possible.

John Wiegley kicked off the plain text accounting movement with Ledger:
<https://github.com/ledger/ledger> > Sponsor

Martin Blais created the popular Beancount:
<https://github.com/beancount/beancount> > Sponsor

Simon Michael maintains hledger:
<https://hledger.org/sponsor.html>

You can find more project websites at [PTA apps](index.html#pta-apps).

### What are the fees for donating ?

0% to ~13%, depending on donation method; see [hledger's Sponsor page](https://hledger.org/sponsor.html) for details.

<script src="https://www.paypalobjects.com/donate/sdk/donate-sdk.js" charset="UTF-8"></script>
<script>

PayPal.Donation.Button({
env:'production',
hosted_button_id:'JDD3EZEA8JV6S',
image: {
src:'https://img.shields.io/badge/Support_PTA_via-Paypal-limegreen',
alt:'Support PTA via Paypal',
title:'Support PTA via Paypal',
}
}).render('#paypal-pta-button');

PayPal.Donation.Button({
env:'production',
hosted_button_id:'YPRN7KXV8LAQJ',
image: {
src:'https://img.shields.io/badge/Support_Simon_via-Paypal-limegreen',
alt:'Support Simon via Paypal',
title:'Support Simon via Paypal',
}
}).render('#paypal-sm-button');

</script>

## Financial reports

Produced with plain text accounting, of course ([source](https://github.com/plaintextaccounting/plaintextaccounting/tree/master/finance)).
Most reports are rounded to US dollars.

<!-- Everything below is regenerated -->

### Balance sheet

<style>
table {border-collapse:collapse}
th, td {padding-left:1em}
th.account, td.account {padding-left:0;}
td.date, span.amount {white-space:nowrap}
.border-left-single {border-left:1px solid}
.border-left-double {border-left:3px double}
.border-right-single {border-right:1px solid}
.border-right-double {border-right:3px double}
.border-top-single {border-top:1px solid}
.border-top-double {border-top:3px double}
.border-bottom-single {border-bottom:1px solid}
.border-bottom-double {border-bottom:3px double}
td:nth-child(1) {white-space:nowrap}
tr:nth-child(odd) td {background-color:#eee}
</style>
<link rel="stylesheet" href="hledger.css">
<table>
<tr><th></th><th>2024-12-31</th><th>2025-12-31</th><th>2026-12-31</th></tr>
<tr><td colspan="4" class="account"><b>Assets</b></td></tr>
<tr><td class="account border-top-double"><b>Total:</b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">0</span></b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">0</span></b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">0</span></b></td></tr>
<tr><td colspan="4"> </td></tr>
<tr><td colspan="4" class="account"><b>Liabilities</b></td></tr>
<tr><td class="account">sm</td><td align="right" class="amount"><span class="amount">$47</span></td><td align="right" class="amount"><span class="amount">$347</span></td><td align="right" class="amount"><span class="amount">$440</span></td></tr>
<tr><td class="account border-top-double"><b>Total:</b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">$47</span></b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">$347</span></b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">$440</span></b></td></tr>
<tr><td colspan="4"> </td></tr>
<tr><td class="account border-top-double"><b>Net:</b></td><td align="right" class="amount coltotal negative border-top-double"><b><span class="amount">$-47</span></b></td><td align="right" class="amount coltotal negative border-top-double"><b><span class="amount">$-347</span></b></td><td align="right" class="amount coltotal negative border-top-double"><b><span class="amount">$-440</span></b></td></tr>
</table>

### Income statement

<style>
table {border-collapse:collapse}
th, td {padding-left:1em}
th.account, td.account {padding-left:0;}
td.date, span.amount {white-space:nowrap}
.border-left-single {border-left:1px solid}
.border-left-double {border-left:3px double}
.border-right-single {border-right:1px solid}
.border-right-double {border-right:3px double}
.border-top-single {border-top:1px solid}
.border-top-double {border-top:3px double}
.border-bottom-single {border-bottom:1px solid}
.border-bottom-double {border-bottom:3px double}
td:nth-child(1) {white-space:nowrap}
tr:nth-child(odd) td {background-color:#eee}
</style>
<link rel="stylesheet" href="hledger.css">
<table>
<tr><th></th><th>2024</th><th>2025</th><th>2026</th><th>Total</th><th>Average</th></tr>
<tr><td colspan="6" class="account"><b>Revenues</b></td></tr>
<tr><td class="account">github:$25 a month</td><td align="right" class="amount"><span class="amount">$420</span></td><td align="right" class="amount"><span class="amount">$300</span></td><td align="right" class="amount"><span class="amount">$376</span></td><td align="right" class="amount rowtotal"><span class="amount">$1096</span></td><td align="right" class="amount rowaverage"><span class="amount">$365</span></td></tr>
<tr><td class="account">github:$5 a month</td><td align="right" class="amount"><span class="amount">0</span></td><td align="right" class="amount"><span class="amount">0</span></td><td align="right" class="amount"><span class="amount">$71</span></td><td align="right" class="amount rowtotal"><span class="amount">$71</span></td><td align="right" class="amount rowaverage"><span class="amount">$24</span></td></tr>
<tr><td class="account">github:$25 one time</td><td align="right" class="amount"><span class="amount">$25</span></td><td align="right" class="amount"><span class="amount">0</span></td><td align="right" class="amount"><span class="amount">0</span></td><td align="right" class="amount rowtotal"><span class="amount">$25</span></td><td align="right" class="amount rowaverage"><span class="amount">$8</span></td></tr>
<tr><td class="account">github:$2 a month</td><td align="right" class="amount"><span class="amount">0</span></td><td align="right" class="amount"><span class="amount">0</span></td><td align="right" class="amount"><span class="amount">$10</span></td><td align="right" class="amount rowtotal"><span class="amount">$10</span></td><td align="right" class="amount rowaverage"><span class="amount">$3</span></td></tr>
<tr><td class="account">github:$5 one time</td><td align="right" class="amount"><span class="amount">$5</span></td><td align="right" class="amount"><span class="amount">0</span></td><td align="right" class="amount"><span class="amount">0</span></td><td align="right" class="amount rowtotal"><span class="amount">$5</span></td><td align="right" class="amount rowaverage"><span class="amount">$2</span></td></tr>
<tr><td class="account">github:$3 one time</td><td align="right" class="amount"><span class="amount">$3</span></td><td align="right" class="amount"><span class="amount">0</span></td><td align="right" class="amount"><span class="amount">0</span></td><td align="right" class="amount rowtotal"><span class="amount">$3</span></td><td align="right" class="amount rowaverage"><span class="amount">$1</span></td></tr>
<tr><td class="account border-top-double"><b>Total:</b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">$453</span></b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">$300</span></b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">$457</span></b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">$1210</span></b></td><td align="right" class="amount colaverage border-top-double"><b><span class="amount">$403</span></b></td></tr>
<tr><td colspan="6"> </td></tr>
<tr><td colspan="6" class="account"><b>Expenses</b></td></tr>
<tr><td class="account">hosting:</td><td align="right" class="amount"><span class="amount">$500</span></td><td align="right" class="amount"><span class="amount">$600</span></td><td align="right" class="amount"><span class="amount">$550</span></td><td align="right" class="amount rowtotal"><span class="amount">$1650</span></td><td align="right" class="amount rowaverage"><span class="amount">$550</span></td></tr>
<tr><td class="account border-top-double"><b>Total:</b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">$500</span></b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">$600</span></b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">$550</span></b></td><td align="right" class="amount coltotal border-top-double"><b><span class="amount">$1650</span></b></td><td align="right" class="amount colaverage border-top-double"><b><span class="amount">$550</span></b></td></tr>
<tr><td colspan="6"> </td></tr>
<tr><td class="account border-top-double"><b>Net:</b></td><td align="right" class="amount coltotal negative border-top-double"><b><span class="amount">$-47</span></b></td><td align="right" class="amount coltotal negative border-top-double"><b><span class="amount">$-300</span></b></td><td align="right" class="amount coltotal negative border-top-double"><b><span class="amount">$-93</span></b></td><td align="right" class="amount coltotal negative border-top-double"><b><span class="amount">$-440</span></b></td><td align="right" class="amount colaverage negative border-top-double"><b><span class="amount">$-147</span></b></td></tr>
</table>

### Running balance

<div id="running">
<style>
table {border-collapse:collapse}
th, td {padding-left:1em}
th.account, td.account {padding-left:0;}
td.date, span.amount {white-space:nowrap}
.border-left-single {border-left:1px solid}
.border-left-double {border-left:3px double}
.border-right-single {border-right:1px solid}
.border-right-double {border-right:3px double}
.border-top-single {border-top:1px solid}
.border-top-double {border-top:3px double}
.border-bottom-single {border-bottom:1px solid}
.border-bottom-double {border-bottom:3px double}
</style>
<link rel="stylesheet" href="hledger.css">
<table>
<thead><tr><th>date</th><th>description</th><th>otheraccounts</th><th>amount</th><th>balance</th></tr></thead>
<tbody><tr><td class="date">2024-03-30</td><td>Discourse.org | begin $50/mo hosting at Discourse, with an advance from SM | RECURRING PAYMENT AUTHORIZED ON 03/30</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-50</span></td></tr>
<tr><td class="date">2024-04-11</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$25</span></td><td align="right" class="amount negative"><span class="amount">$-25</span></td></tr>
<tr><td class="date">2024-04-18</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$5</span></td><td align="right" class="amount negative"><span class="amount">$-20</span></td></tr>
<tr><td class="date">2024-04-23</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$3</span></td><td align="right" class="amount negative"><span class="amount">$-17</span></td></tr>
<tr><td class="date">2024-04-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-67</span></td></tr>
<tr><td class="date">2024-05-26</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$120</span></td><td align="right" class="amount"><span class="amount">$53</span></td></tr>
<tr><td class="date">2024-05-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount"><span class="amount">$3</span></td></tr>
<tr><td class="date">2024-06-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-47</span></td></tr>
<tr><td class="date">2024-07-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-97</span></td></tr>
<tr><td class="date">2024-08-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-147</span></td></tr>
<tr><td class="date">2024-09-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-197</span></td></tr>
<tr><td class="date">2024-10-20</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$300</span></td><td align="right" class="amount"><span class="amount">$103</span></td></tr>
<tr><td class="date">2024-10-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount"><span class="amount">$53</span></td></tr>
<tr><td class="date">2024-11-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount"><span class="amount">$3</span></td></tr>
<tr><td class="date">2024-12-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-47</span></td></tr>
<tr><td class="date">2025-01-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-97</span></td></tr>
<tr><td class="date">2025-02-28</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-147</span></td></tr>
<tr><td class="date">2025-03-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-197</span></td></tr>
<tr><td class="date">2025-04-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-247</span></td></tr>
<tr><td class="date">2025-05-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-297</span></td></tr>
<tr><td class="date">2025-06-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-347</span></td></tr>
<tr><td class="date">2025-07-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-397</span></td></tr>
<tr><td class="date">2025-08-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-447</span></td></tr>
<tr><td class="date">2025-09-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-497</span></td></tr>
<tr><td class="date">2025-10-20</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$300</span></td><td align="right" class="amount negative"><span class="amount">$-197</span></td></tr>
<tr><td class="date">2025-10-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-247</span></td></tr>
<tr><td class="date">2025-11-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-297</span></td></tr>
<tr><td class="date">2025-12-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-347</span></td></tr>
<tr><td class="date">2026-01-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-397</span></td></tr>
<tr><td class="date">2026-02-28</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-447</span></td></tr>
<tr><td class="date">2026-03-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-497</span></td></tr>
<tr><td class="date">2026-04-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-547</span></td></tr>
<tr><td class="date">2026-05-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-597</span></td></tr>
<tr><td class="date">2026-06-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-647</span></td></tr>
<tr><td class="date">2026-07-20</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$25</span></td><td align="right" class="amount negative"><span class="amount">$-622</span></td></tr>
<tr><td class="date">2026-07-20</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$76</span></td><td align="right" class="amount negative"><span class="amount">$-546</span></td></tr>
<tr><td class="date">2026-07-20</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">$-25</span></td><td align="right" class="amount negative"><span class="amount">$-571</span></td></tr>
<tr><td class="date">2026-07-30</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-621</span></td></tr>
<tr><td class="date">2026-08-31</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-671</span></td></tr>
<tr><td class="date">2026-09-04</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$2</span></td><td align="right" class="amount negative"><span class="amount">$-669</span></td></tr>
<tr><td class="date">2026-09-08</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$11</span></td><td align="right" class="amount negative"><span class="amount">$-658</span></td></tr>
<tr><td class="date">2026-09-16</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$2</span></td><td align="right" class="amount negative"><span class="amount">$-656</span></td></tr>
<tr><td class="date">2026-10-01</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-706</span></td></tr>
<tr><td class="date">2026-10-17</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$2</span></td><td align="right" class="amount negative"><span class="amount">$-704</span></td></tr>
<tr><td class="date">2026-10-20</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$300</span></td><td align="right" class="amount negative"><span class="amount">$-404</span></td></tr>
<tr><td class="date">2026-11-02</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-454</span></td></tr>
<tr><td class="date">2026-11-15</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$2</span></td><td align="right" class="amount negative"><span class="amount">$-452</span></td></tr>
<tr><td class="date">2026-11-16</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$60</span></td><td align="right" class="amount negative"><span class="amount">$-392</span></td></tr>
<tr><td class="date">2026-11-17</td><td>github sponsor</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">$2</span></td><td align="right" class="amount negative"><span class="amount">$-390</span></td></tr>
<tr><td class="date">2026-12-01</td><td>Discourse.org</td><td>expenses:hosting</td><td align="right" class="amount negative"><span class="amount">$-50</span></td><td align="right" class="amount negative"><span class="amount">$-440</span></td></tr>
</tbody></table>
</div>

### General journal

<div id="txns">
<style>
table {border-collapse:collapse}
th, td {padding-left:1em}
th.account, td.account {padding-left:0;}
td.date, span.amount {white-space:nowrap}
.border-left-single {border-left:1px solid}
.border-left-double {border-left:3px double}
.border-right-single {border-right:1px solid}
.border-right-double {border-right:3px double}
.border-top-single {border-top:1px solid}
.border-top-double {border-top:3px double}
.border-bottom-single {border-bottom:1px solid}
.border-bottom-double {border-bottom:3px double}
</style>
<link rel="stylesheet" href="hledger.css">
<table>
<tr><th class="border-bottom-double">txnidx</th><th class="border-bottom-double">date</th><th class="border-bottom-double">date2</th><th class="border-bottom-double">status</th><th class="border-bottom-double">code</th><th class="border-bottom-double">description</th><th class="border-bottom-double">comment</th><th class="border-bottom-double">account</th><th class="border-bottom-double">amount</th><th class="border-bottom-double">commodity</th><th class="border-bottom-double">debit</th><th class="border-bottom-double">credit</th><th class="border-bottom-double">posting-status</th><th class="border-bottom-double">posting-comment</th></tr>
<tr><td rowspan="2" align="right" valign="top">2</td><td rowspan="2" valign="top" class="date">2024-03-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org | begin $50/mo hosting at Discourse, with an advance from SM | RECURRING PAYMENT AUTHORIZED ON 03/30</td><td rowspan="2" valign="top">discussion: https://forum.plaintextaccounting.org/t/-/5</td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">35</td><td rowspan="2" valign="top" class="date">2024-04-11</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: USA, tier: $25 one time</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-25.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">25.00</span></td><td></td><td></td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">25.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">25.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">36</td><td rowspan="2" valign="top" class="date">2024-04-18</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: ARE, tier: $5 one time</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-5.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">5.00</span></td><td></td><td></td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">5.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">5.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">37</td><td rowspan="2" valign="top" class="date">2024-04-23</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: CHL, tier: $3 one time</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-3.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">3.00</span></td><td></td><td></td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">3.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">3.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">3</td><td rowspan="2" valign="top" class="date">2024-04-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">38</td><td rowspan="2" valign="top" class="date">2024-05-26</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: United States of America, tier: $25 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-120.49</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">120.49</span></td><td></td><td>prorated:</td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">120.49</span></td><td>$</td><td align="right" class="amount"><span class="amount">120.49</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">4</td><td rowspan="2" valign="top" class="date">2024-05-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">5</td><td rowspan="2" valign="top" class="date">2024-06-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">6</td><td rowspan="2" valign="top" class="date">2024-07-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">7</td><td rowspan="2" valign="top" class="date">2024-08-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">8</td><td rowspan="2" valign="top" class="date">2024-09-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">39</td><td rowspan="2" valign="top" class="date">2024-10-20</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: United States of America, tier: $25 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-300.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">300.00</span></td><td></td><td></td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">300.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">300.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">9</td><td rowspan="2" valign="top" class="date">2024-10-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">10</td><td rowspan="2" valign="top" class="date">2024-11-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">11</td><td rowspan="2" valign="top" class="date">2024-12-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">12</td><td rowspan="2" valign="top" class="date">2025-01-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">13</td><td rowspan="2" valign="top" class="date">2025-02-28</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">14</td><td rowspan="2" valign="top" class="date">2025-03-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">15</td><td rowspan="2" valign="top" class="date">2025-04-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">16</td><td rowspan="2" valign="top" class="date">2025-05-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">17</td><td rowspan="2" valign="top" class="date">2025-06-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">18</td><td rowspan="2" valign="top" class="date">2025-07-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">19</td><td rowspan="2" valign="top" class="date">2025-08-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">20</td><td rowspan="2" valign="top" class="date">2025-09-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">40</td><td rowspan="2" valign="top" class="date">2025-10-20</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: United States of America, tier: $25 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-300.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">300.00</span></td><td></td><td></td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">300.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">300.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">21</td><td rowspan="2" valign="top" class="date">2025-10-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">22</td><td rowspan="2" valign="top" class="date">2025-11-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">23</td><td rowspan="2" valign="top" class="date">2025-12-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">24</td><td rowspan="2" valign="top" class="date">2026-01-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">25</td><td rowspan="2" valign="top" class="date">2026-02-28</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">26</td><td rowspan="2" valign="top" class="date">2026-03-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">27</td><td rowspan="2" valign="top" class="date">2026-04-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">28</td><td rowspan="2" valign="top" class="date">2026-05-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">29</td><td rowspan="2" valign="top" class="date">2026-06-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">41</td><td rowspan="2" valign="top" class="date">2026-07-20</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: United States of America, tier: $25 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-25.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">25.00</span></td><td></td><td>prorated:</td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">25.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">25.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">42</td><td rowspan="2" valign="top" class="date">2026-07-20</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: United States of America, tier: $25 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-75.62</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">75.62</span></td><td></td><td>prorated:</td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">75.62</span></td><td>$</td><td align="right" class="amount"><span class="amount">75.62</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">43</td><td rowspan="2" valign="top" class="date">2026-07-20</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: United States of America, tier: $25 a month</td><td>revenues:github</td><td align="right" class="amount"><span class="amount">25.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">25.00</span></td><td></td><td></td><td>prorated:</td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-25.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">25.00</span></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">30</td><td rowspan="2" valign="top" class="date">2026-07-30</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">31</td><td rowspan="2" valign="top" class="date">2026-08-31</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">44</td><td rowspan="2" valign="top" class="date">2026-09-04</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: USA, tier: $2 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-2.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">2.00</span></td><td></td><td>prorated:</td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">2.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">2.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">45</td><td rowspan="2" valign="top" class="date">2026-09-08</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: USA, tier: $5 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-11.34</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">11.34</span></td><td></td><td>prorated:</td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">11.34</span></td><td>$</td><td align="right" class="amount"><span class="amount">11.34</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">46</td><td rowspan="2" valign="top" class="date">2026-09-16</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: USA, tier: $2 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-2.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">2.00</span></td><td></td><td></td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">2.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">2.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">32</td><td rowspan="2" valign="top" class="date">2026-10-01</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">47</td><td rowspan="2" valign="top" class="date">2026-10-17</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: USA, tier: $2 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-2.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">2.00</span></td><td></td><td></td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">2.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">2.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">48</td><td rowspan="2" valign="top" class="date">2026-10-20</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: United States of America, tier: $25 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-300.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">300.00</span></td><td></td><td></td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">300.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">300.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">33</td><td rowspan="2" valign="top" class="date">2026-11-02</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">49</td><td rowspan="2" valign="top" class="date">2026-11-15</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: USA, tier: $2 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-1.80</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">1.80</span></td><td></td><td>prorated:</td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">1.80</span></td><td>$</td><td align="right" class="amount"><span class="amount">1.80</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">50</td><td rowspan="2" valign="top" class="date">2026-11-16</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: USA, tier: $5 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-60.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">60.00</span></td><td></td><td>prorated:</td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">60.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">60.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">51</td><td rowspan="2" valign="top" class="date">2026-11-17</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">github sponsor</td><td rowspan="2" valign="top">country: USA, tier: $2 a month</td><td>revenues:github</td><td align="right" class="amount negative"><span class="amount">-2.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">2.00</span></td><td></td><td></td></tr>
<tr><td>liabilities:sm</td><td align="right" class="amount"><span class="amount">2.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">2.00</span></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2" align="right" valign="top">34</td><td rowspan="2" valign="top" class="date">2026-12-01</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">*</td><td rowspan="2" valign="top"></td><td rowspan="2" valign="top">Discourse.org</td><td rowspan="2" valign="top"></td><td>liabilities:sm</td><td align="right" class="amount negative"><span class="amount">-50.00</span></td><td>$</td><td></td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td></tr>
<tr><td>expenses:hosting</td><td align="right" class="amount"><span class="amount">50.00</span></td><td>$</td><td align="right" class="amount"><span class="amount">50.00</span></td><td></td><td></td><td></td></tr>
</table>
</div>
