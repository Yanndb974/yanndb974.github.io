---
ref: home
title: Yann de Boisvilliers
redirect_from: /site-yann-de-boisvilliers/
---
<section class="intro row">
<img class="portrait" src="{{ site.photo | relative_url }}" alt="Portrait of Yann de Boisvilliers" width="800" height="1000">
<div class="body">
<p class="lede">I study why news media look alike in what they cover, and differ in who gets to speak, with French 24-hour news channels as my case.</p>
<p>I am a master’s student in quantitative sociology and computational social science at Institut Polytechnique de Paris. To observe the channels over time, I designed the <a href="{{ '/research/' | relative_url }}#laudisi">Laudisi Observatory</a>, which records four national news channels and seventeen regional stations around the clock.</p>
</div>
</section>

<section aria-labelledby="news">
<h2 id="news">News</h2>
{% include timeline.html items=site.data.news %}
</section>
