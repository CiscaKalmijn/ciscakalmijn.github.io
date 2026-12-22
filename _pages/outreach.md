---
title: "Outreach"
layout: page
permalink: /outreach/
---

<div class="jumbotron">
<h2>Contributed events</h2>
{% assign contributed_outreach = site.data.outreach | where: "role", "contributed" | sort: "start_date" | reverse %}
{% for entry in contributed_outreach %}

{% include outreach_template.html entry=entry %}

{% endfor %}
</div>

<div class="jumbotron">
<h2>Organised events</h2>
{% assign organised_outreach = site.data.outreach | where: "role", "organised" | sort: "start_date" | reverse %}
{% for entry in organised_outreach %}

{% include outreach_template.html entry=entry %}

{% endfor %}
</div>

<div class="jumbotron">
<h2>Attended events</h2>
{% assign attended_outreach = site.data.outreach | where: "role", "attended" | sort: "start_date" | reverse %}
{% for entry in attended_outreach %}

{% include outreach_template.html entry=entry %}

{% endfor %}
</div>

