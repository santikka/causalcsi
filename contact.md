---
layout: page
title: Contact
permalink: /contact/
kicker: Get in touch
intro: >-
  Questions about the project or the open positions are welcome.
description: >-
  Contact information for the project on context-specific causal inference at
  the University of Jyväskylä.
---

{::nomarkdown}
<div class="contact-card">
<p class="contact-card__name">{{ site.pi.name }}</p>
<p class="contact-card__role">{{ site.pi.title }}<br>{{ site.project.unit }}<br>{{ site.project.host }}</p>
<p><a class="button" href="mailto:{{ site.pi.email }}">{{ site.pi.email }}</a></p>
{%- if site.pi.profile_url != "" %}
<p><a href="{{ site.pi.profile_url }}">University of Jyväskylä profile</a></p>
{%- endif %}
</div>
{:/}

## Interested in the positions?

Before the official advertisement is out, you are welcome to send an informal
enquiry. Please include a short CV and a few lines about your research
interests, and write "Postdoc" or "Doctoral researcher" in the subject line.
Read more about the [postdoctoral]({{ '/group/' | relative_url }}#postdoc) and
[doctoral]({{ '/group/' | relative_url }}#doctoral) positions.

## Postal address

{::nomarkdown}
<address class="address">{{ site.contact.postal | strip | newline_to_br }}</address>
{:/}

{% if site.contact.visiting != "" %}
**Visiting address:** {{ site.contact.visiting }}
{% endif %}

## Other links

- [University of Jyväskylä]({{ site.logos.jyu_url }})
- [Research Council of Finland]({{ site.logos.rcf_url }})
