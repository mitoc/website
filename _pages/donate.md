---
permalink: /donate
title: Donate to MITOC
description: "Give to MITOC's general fund or the Camelot bunkhouse fund: online, by check, through employer matching, or with stock and other gifts. MITOC also accepts gear donations."
---

{% comment %}
  MITOC has two MIT funds. The general fund's number and form link are set
  here; the bunkhouse fund's come from _data/bunkhouse_settings.yml, which the
  Camelot pages use too.
{% endcomment %}
{% assign general_fund_number = "2720209" %}
{% assign general_fund_link = "https://giving.mit.edu/form/?fundId=2720209" %}
{% assign bunkhouse = site.data.bunkhouse_settings %}

Donations are much appreciated! Your support, continued or new, keeps MITOC as awesome as it is and open to all. All gifts to MITOC are made through MIT.

<div class="row">
  <div class="col-sm-6">
    <p><a href="{{ general_fund_link }}" class="btn btn-primary btn-lg btn-block">Give to MITOC's general fund</a></p>
    <p>Supports the club as a whole. MIT fund {{ general_fund_number }}.</p>
  </div>
  <div class="col-sm-6">
    <p><a href="{{ bunkhouse.donate_link }}" class="btn btn-primary btn-lg btn-block">Give to the Camelot bunkhouse fund</a></p>
    <p>Helps build the new bunkhouse at Camelot, MITOC's cabin near Rumney, NH. MIT fund {{ bunkhouse.facts.fund_number }}. <a href="/camelot">Learn about the project</a>.</p>
  </div>
</div>

## Earmarking a gift

If you'd like your gift to go toward a special project or purpose, email [mitoc-bod@mit.edu](mailto:mitoc-bod@mit.edu?Subject=MITOC%20Donation%20Designation) after you give. Please send us your name, the amount, the date of your donation, and what you'd like it to support. Without a note, gifts to the general fund go toward MITOC's general needs.

## Double your gift with employer matching

Roughly 15 percent of MIT alumni work for companies that match charitable gifts. [Look up your company](https://giving.mit.edu/matching-gifts) to see whether it matches gifts to MIT and how to request a match. When you request one, give the fund number: {{ general_fund_number }} for the general fund or {{ bunkhouse.facts.fund_number }} for the Camelot bunkhouse.

## By check

Make your check payable to MIT Fund {{ general_fund_number }} (general fund) or MIT Fund {{ bunkhouse.facts.fund_number }} (Camelot bunkhouse), enclose the MIT [contribution form](https://giving.mit.edu/check), and mail your check to:

>Massachusetts Institute of Technology<br>
>P. O. Box 412926<br>
>Boston, MA 02241-2926

## Stock, donor-advised funds, IRA gifts, pledges, and larger gifts

For stock, donor-advised funds, IRA gifts, multi-year pledges, and other options, see [MIT's ways to give](https://giving.mit.edu/ways). To talk about a larger gift, or for help directing your gift, email [mitoc-bod@mit.edu](mailto:mitoc-bod@mit.edu). For gifts to the Camelot bunkhouse, you can also email [mitoc-bunkhouse@mit.edu](mailto:mitoc-bunkhouse@mit.edu).

## Is my gift tax deductible?

Yes. Gifts to either fund are charitable gifts to MIT, and you will receive a statement from MIT at the end of the year documenting your tax-deductible contribution.

## Donating gear

MITOC accepts gear donations. Please drop by our office to donate gear, or email [mitoc-owner@mit.edu](mailto:mitoc-owner@mit.edu) with any questions.
