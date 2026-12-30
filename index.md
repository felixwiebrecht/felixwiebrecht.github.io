---
layout: default
title: Home
tkey: ""
---
<link rel="stylesheet" href="{{ '/assets/css/home.css' | relative_url }}?v={{ site.time | date: '%s' }}">

<section class="hero">
  <div class="hero-text">
    <p class="hero-role">Political scientist, University of Liverpool</p>
    <h1>I use data to make sense of politics.</h1>
    <p class="hero-lede">I build datasets, design measures and analyse evidence on parliaments, elections, political elites, democracy and public policy. I am the creator of <a href="/pear/">PEAR</a>, a global dataset on more than 275,000 members of parliament.</p>
    <div class="hero-actions">
      <a class="hbtn hbtn-main" href="/pear/">Explore PEAR</a>
      <a class="hbtn" href="/consulting/">Work with me</a>
    </div>
  </div>
  <img class="hero-photo" src="/assets/images/profile.jpg" alt="Felix Wiebrecht">
</section>

<section class="feature feature-main">
  <h2>PEAR, my dataset on parliamentary elites</h2>
  <p>PEAR stands for Parliamentary Elites in Authoritarian Regimes. It covers 1,150 parliaments in 149 countries since 1945 and shows how old their members are, how many are women, which parties they belong to, and how many keep their seats.</p>
  <a href="/pear/"><img src="/assets/images/pear-map-home.png" alt="World map from the PEAR Data Explorer showing the share of women MPs by country in 2025"></a>
  <p class="feature-cap">Share of women MPs, 2025. <a href="/pear/">Open the PEAR Data Explorer</a></p>
</section>

<section class="questions">
  <h2>Questions from my academic research</h2>
  <p>I build datasets, design indicators, run surveys, and analyse statistics and text. These are some of the questions I have studied.</p>
  <ul>
    <li><a href="/publications/impact-of-democracy-development/paper.pdf" target="_blank">Does democracy improve people's lives?</a><span>Review of the scientific evidence since 2010</span></li>
    <li><a href="/publications/autocratization-is-reversed/paper.pdf" target="_blank">Can democratic decline be reversed?</a><span>Novel data on 102 turnarounds since 1900</span></li>
    <li><a href="/publications/from-aid-to-empowerment/paper.pdf" target="_blank">Does democracy aid strengthen civil society?</a><span>Aid data for 128 countries</span></li>
    <li><a href="/publications/disinformation-and-regime-survival/paper.pdf" target="_blank">Does disinformation help governments survive?</a><span>148 countries, 2000&ndash;2022</span></li>
    <li><a href="/publications/environmental-antecedents/paper.pdf" target="_blank">What makes public officials willing to innovate?</a><span>Survey of 403 officials in China</span></li>
    <li><a href="/publications/partysystems-democraticpositions-regimechanges/paper.pdf" target="_blank">How democratic are party systems?</a><span>A new global index</span></li>
  </ul>
</section>

<section class="advice">
  <h2>Analysis and advice for organisations</h2>
  <p>I advise organisations that need reliable evidence on politics. My work includes <a href="/consulting/#briefings">briefings on parliaments and elections</a>, <a href="/consulting/#pea">political economy analysis</a>, <a href="/consulting/#data">data and evidence reviews</a>, and <a href="/consulting/#workshops">workshops and talks</a>.</p>
  <p>I have consulted for the Westminster Foundation for Democracy, Southeast Asian Parliamentarians Against Corruption (SEAPAC) and the Swedish Council for Higher Education.</p>
</section>

<section class="about">
  <h2>About me</h2>
  <p>I am a Lecturer (Assistant Professor) in Politics at the University of Liverpool and a Research Associate at the V&#8209;Dem Institute, home to one of the largest datasets on democracy, where I previously worked as a Postdoctoral Research Fellow. I received my PhD from the Chinese University of Hong Kong.</p>
  <p>My research covers parliaments, political elites and public policy across the world, with regional expertise in China and Southeast Asia. My articles have appeared in the <em>British Journal of Political Science</em>, <em>The China Quarterly</em> and the <em>Journal of Peace Research</em>, among others.</p>
  <p>My research has been covered by <a href="https://www.vox.com/politics/464459/trump-american-democracy-u-turns" target="_blank">Vox</a>, <a href="https://www.brookings.edu/articles/global-democracy-is-more-resilient-than-you-may-think/" target="_blank">Brookings</a> and <a href="https://www.lesoir.be/733201/article/2026-03-08/pourquoi-les-guerres-de-changement-de-regime-sont-rarement-fructueuses" target="_blank">Le Soir</a>.</p>
  <ul class="about-links">
    <li><a href="mailto:felix.wiebrecht@liverpool.ac.uk">Email</a></li>
    <li><a href="https://www.linkedin.com/in/felixwiebrecht" target="_blank">LinkedIn</a></li>
    <li><a href="https://bsky.app/profile/felixwiebrecht.bsky.social" target="_blank">Bluesky</a></li>
    <li><a href="https://twitter.com/felixwiebrecht" target="_blank">Twitter / X</a></li>
    <li><a href="https://scholar.google.com/citations?user=-fER2twAAAAJ&hl=en&oi=ao" target="_blank">Google Scholar</a></li>
    <li><a href="https://orcid.org/0000-0002-9159-5024" target="_blank">ORCID</a></li>
    <li><a href="/CV.pdf" target="_blank">CV</a></li>
  </ul>
</section>

<section class="writing">
  <h2>Writing for a wider audience</h2>
  <ul>
    <li><a href="https://theconversation.com/daniel-ortega-of-nicaragua-plans-to-scrap-elections-what-that-says-about-todays-autocrats-288403" target="_blank">Daniel Ortega of Nicaragua plans to scrap elections</a><span>The Conversation, 2026</span></li>
    <li><a href="/blog/who-sits-in-authoritarian-parliaments/">Who sits in authoritarian parliaments?</a><span>Blog, 2026</span></li>
    <li><a href="https://www.wfd.org/what-we-do/resources/understanding-authoritarian-ecosystem" target="_blank">Understanding the authoritarian ecosystem</a><span>Westminster Foundation for Democracy, 2026</span></li>
    <li><a href="https://www.bpb.de/shop/zeitschriften/apuz/autoritarismus-2026/580689/perfekte-welle/" target="_blank">Perfekte Welle? 25 Jahre weltweite Autokratisierung</a><span>Aus Politik und Zeitgeschichte, 2026 (in German)</span></li>
  </ul>
</section>

<h2 class="home-h2">News</h2>

<ul class="news-list">
  {% for item in site.data.news limit: 5 %}
  <li class="news-item"><span class="news-date">{{ item.date }}</span> {% if item.url %}<a href="{{ item.url }}" target="_blank">{{ item.text }}</a>{% else %}{{ item.text }}{% endif %}</li>
  {% endfor %}
</ul>

{% if site.data.news.size > 5 %}
<ul class="news-list news-hidden" id="news-extra" style="display:none;">
  {% for item in site.data.news offset: 5 %}
  <li class="news-item"><span class="news-date">{{ item.date }}</span> {% if item.url %}<a href="{{ item.url }}" target="_blank">{{ item.text }}</a>{% else %}{{ item.text }}{% endif %}</li>
  {% endfor %}
</ul>
<button class="news-toggle" id="news-toggle">Show all</button>
{% endif %}

<script>
var toggle = document.getElementById('news-toggle');
if (toggle) {
  toggle.addEventListener('click', function () {
    var extra = document.getElementById('news-extra');
    var open = extra.style.display === 'block';
    extra.style.display = open ? 'none' : 'block';
    toggle.textContent = open ? 'Show all' : 'Show less';
  });
}
</script>
