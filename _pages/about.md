---
permalink: /
title: ""
redirect_from:
  - /about/
  - /about.html
---
{%- assign author = site.author -%}

<div class="deco deco--left" aria-hidden="true">
  <i class="st st--b" style="left:64px;top:96px"></i>
  <i class="st st--w" style="left:96px;top:96px"></i>
  <i class="st st--w" style="left:64px;top:128px"></i>
  <i class="st st--b" style="left:32px;top:128px"></i>
  <i class="st st--b" style="left:96px;top:160px"></i>
  <i class="st st--w" style="left:128px;top:288px"></i>
  <i class="st st--b" style="left:64px;top:384px"></i>
  <i class="st st--w" style="left:96px;top:416px"></i>
  <i class="st st--b" style="left:64px;top:448px"></i>
  <i class="st st--w" style="left:32px;top:608px"></i>
  <i class="st st--b" style="left:96px;top:672px"></i>
  <i class="st st--b" style="left:64px;top:704px"></i>
  <i class="st st--w" style="left:96px;top:704px"></i>
  <i class="st st--b" style="left:32px;top:864px"></i>
  <i class="st st--w" style="left:128px;top:928px"></i>
</div>
<div class="deco deco--right" aria-hidden="true">
  <i class="st st--w" style="right:96px;top:64px"></i>
  <i class="st st--b" style="right:64px;top:192px"></i>
  <i class="st st--b" style="right:96px;top:192px"></i>
  <i class="st st--w" style="right:96px;top:224px"></i>
  <i class="st st--w" style="right:64px;top:224px"></i>
  <i class="st st--b" style="right:32px;top:224px"></i>
  <i class="st st--b" style="right:128px;top:352px"></i>
  <i class="st st--w" style="right:64px;top:512px"></i>
  <i class="st st--b" style="right:96px;top:544px"></i>
  <i class="st st--w" style="right:64px;top:576px"></i>
  <i class="st st--b" style="right:32px;top:736px"></i>
  <i class="st st--w" style="right:96px;top:800px"></i>
  <i class="st st--b" style="right:64px;top:832px"></i>
  <i class="st st--b" style="right:96px;top:960px"></i>
</div>
<div class="progress" aria-hidden="true"><span class="progress__stone" id="progress-stone"></span></div>
<a class="totop" href="#about" id="totop">Top</a>

<nav class="sidenav" aria-label="Sections">
  <a href="#about" class="is-active">About</a>
  <a href="#news">News</a>
  <a href="#research">Research</a>
  <a href="#beyond">Off the clock</a>
</nav>

<header class="intro" id="about">
  <div class="intro__text">
    <h1>{{ author.name }}</h1>
{% capture intro %}{% include_relative includes/intro.md %}{% endcapture %}
{{ intro | markdownify }}
    <p class="links">
      <a href="mailto:{{ author.email }}">{% include icon.html name="mail" %}Email</a>
      {% if author.googlescholar %}<a href="{{ author.googlescholar }}" target="_blank" rel="noopener">{% include icon.html name="scholar" %}Google Scholar</a>{% endif %}
      {% if author.github %}<a href="https://github.com/{{ author.github }}" target="_blank" rel="noopener">{% include icon.html name="github" %}GitHub</a>{% endif %}
      {% if author.linkedin %}<a href="https://www.linkedin.com/in/{{ author.linkedin }}" target="_blank" rel="noopener">{% include icon.html name="linkedin" %}LinkedIn</a>{% endif %}
      {% if author.twitter %}<a href="https://x.com/{{ author.twitter }}" target="_blank" rel="noopener">X</a>{% endif %}
      {% if author.cv %}<a href="{{ author.cv | relative_url }}" target="_blank" rel="noopener">{% include icon.html name="file" %}CV</a>{% endif %}
    </p>
  </div>
  <div class="intro__photo">
    <img src="{{ author.avatar | relative_url }}" alt="{{ author.name }}">
  </div>
</header>

<section id="news">
  <h2>News</h2>
  <ul class="news">
  {% for item in site.data.news %}
    <li><time>{{ item.date }}</time><span>{{ item.text | markdownify | remove: '<p>' | remove: '</p>' }}</span></li>
  {% endfor %}
  </ul>
</section>

<section id="research">
  <h2>Research</h2>
  <div class="papers">
  {% for p in site.data.publications %}
    {% assign authors = p.authors | replace: "*", "<sup>*</sup>" | replace: "Yi Luo", "<strong>Yi Luo</strong>" %}
    <article class="paper{% unless p.image %} paper--noimg{% endunless %}">
      {% if p.image %}
      <div class="paper__img"><img src="{{ p.image | relative_url }}" alt="" loading="lazy"></div>
      {% endif %}
      <div class="paper__text">
        <p class="paper__title">{% if p.url %}<a href="{{ p.url }}" target="_blank" rel="noopener">{{ p.title }}</a>{% else %}{{ p.title }}{% endif %}</p>
        <p class="paper__authors">{{ authors }}</p>
        <p class="paper__venue"><em>{{ p.venue }}</em>, {{ p.year }}{% if p.note %} <span class="paper__note">{{ p.note }}</span>{% endif %}</p>
        {% if p.links %}<p class="paper__links">{% for l in p.links %}<a href="{{ l.url }}" target="_blank" rel="noopener">{% if l.name == "RSNA News" %}{% include icon.html name="link" %}{% else %}{% include icon.html name="file" %}{% endif %}{{ l.name }}</a>{% endfor %}</p>{% endif %}
      </div>
    </article>
  {% endfor %}
  </div>
</section>

<section id="beyond">
  <h2>Off the clock</h2>
  <div class="beyond">
    <div class="beyond__text">
      <p>Away from the keyboard I play <strong>Go</strong>, which taught me more about patience and reading ahead than any course did. I also play <strong>soccer</strong> and <strong>basketball</strong>, and in winter I head for the mountains to <strong>ski</strong>.</p>
      <ul class="hobbies">
        <li>{% include icon.html name="go" %}Go</li>
        <li>{% include icon.html name="soccer" %}Soccer</li>
        <li>{% include icon.html name="basketball" %}Basketball</li>
        <li>{% include icon.html name="ski" %}Skiing</li>
      </ul>
      <p>If you play Go too, the board is yours. Black moves first.</p>
      <p class="beyond__status"><span id="go-turn">Black to play</span> · <span id="go-caps">Captures 0 : 0</span> · <button type="button" id="go-reset">Clear board</button></p>
    </div>
    <div class="beyond__board">
      <svg id="go" viewBox="0 0 200 200" role="img" aria-label="A 19 by 19 Go board you can play on"></svg>
    </div>
  </div>
</section>

<script>
(function () {
  var links = [].slice.call(document.querySelectorAll('.sidenav a'));
  var secs = links.map(function (a) { return document.querySelector(a.getAttribute('href')); });
  function spy() {
    var y = window.scrollY + window.innerHeight * 0.35, cur = 0;
    secs.forEach(function (s, i) { if (s.offsetTop <= y) cur = i; });
    if (window.innerHeight + window.scrollY >= document.body.scrollHeight - 4) cur = secs.length - 1;
    links.forEach(function (a, i) { a.classList.toggle('is-active', i === cur); });
    var max = document.documentElement.scrollHeight - window.innerHeight;
    var f = max > 0 ? Math.min(1, window.scrollY / max) : 0;
    document.getElementById('progress-stone').style.top = (f * 100) + '%';
    document.getElementById('totop').classList.toggle('is-visible', window.scrollY > 400);
  }
  window.addEventListener('scroll', spy, { passive: true });
  spy();
})();
</script>

<script>
(function () {
  var N = 19, P = 10, O = 10, NS = 'http://www.w3.org/2000/svg';
  var svg = document.getElementById('go'), turnEl = document.getElementById('go-turn'), capEl = document.getElementById('go-caps');
  var board, turn, caps, last;
  function el(name, attrs) { var e = document.createElementNS(NS, name); for (var k in attrs) e.setAttribute(k, attrs[k]); return e; }
  function at(x) { return O + x * P; }
  function group(x, y) {
    var c = board[y][x], seen = {}, stones = [], libs = 0, stack = [[x, y]];
    seen[x + ',' + y] = 1;
    while (stack.length) {
      var s = stack.pop(); stones.push(s);
      [[1,0],[-1,0],[0,1],[0,-1]].forEach(function (d) {
        var nx = s[0] + d[0], ny = s[1] + d[1], k = nx + ',' + ny;
        if (nx < 0 || ny < 0 || nx >= N || ny >= N || seen[k]) return;
        seen[k] = 1;
        if (board[ny][nx] === 0) libs++;
        else if (board[ny][nx] === c) stack.push([nx, ny]);
      });
    }
    return { stones: stones, libs: libs };
  }
  function play(x, y) {
    if (board[y][x]) return;
    board[y][x] = turn;
    var other = 3 - turn, taken = 0;
    [[1,0],[-1,0],[0,1],[0,-1]].forEach(function (d) {
      var nx = x + d[0], ny = y + d[1];
      if (nx < 0 || ny < 0 || nx >= N || ny >= N || board[ny][nx] !== other) return;
      var g = group(nx, ny);
      if (g.libs === 0) g.stones.forEach(function (s) { board[s[1]][s[0]] = 0; taken++; });
    });
    if (!taken && group(x, y).libs === 0) { board[y][x] = 0; return; } // no suicide
    caps[turn] += taken; last = [x, y]; turn = other; draw();
  }
  function draw() {
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', { x: 0, y: 0, width: 200, height: 200, rx: 5, fill: '#F2F7FD', stroke: '#D5E3F3' }));
    for (var i = 0; i < N; i++) {
      svg.appendChild(el('line', { x1: O, y1: at(i), x2: at(N - 1), y2: at(i), stroke: '#002D72', 'stroke-width': .4, opacity: .55 }));
      svg.appendChild(el('line', { x1: at(i), y1: O, x2: at(i), y2: at(N - 1), stroke: '#002D72', 'stroke-width': .4, opacity: .55 }));
    }
    [3, 9, 15].forEach(function (a) { [3, 9, 15].forEach(function (b) { svg.appendChild(el('circle', { cx: at(a), cy: at(b), r: 1.1, fill: '#002D72' })); }); });
    [].forEach(function (s) { svg.appendChild(el('circle', { cx: at(s[0]), cy: at(s[1]), r: 1.6, fill: '#002D72' })); });
    for (var y = 0; y < N; y++) for (var x = 0; x < N; x++) {
      if (board[y][x]) {
        svg.appendChild(el('circle', { cx: at(x), cy: at(y), r: 4.5, fill: board[y][x] === 1 ? '#002D72' : '#fff', stroke: '#002D72', 'stroke-width': .5 }));
        if (last && last[0] === x && last[1] === y) svg.appendChild(el('circle', { cx: at(x), cy: at(y), r: 1.5, fill: '#68ACE5' }));
      } else {
        var hit = el('rect', { x: at(x) - P / 2, y: at(y) - P / 2, width: P, height: P, fill: 'transparent', 'class': 'go-hit' });
        (function (x, y) { hit.addEventListener('click', function () { play(x, y); }); })(x, y);
        svg.appendChild(hit);
      }
    }
    turnEl.textContent = (turn === 1 ? 'Black' : 'White') + ' to play';
    capEl.textContent = 'Captures ' + caps[1] + ' : ' + caps[2];
  }
  function reset() {
    board = []; for (var y = 0; y < N; y++) { board.push([]); for (var x = 0; x < N; x++) board[y].push(0); }
    turn = 1; caps = { 1: 0, 2: 0 }; last = null; draw();
  }
  document.getElementById('go-reset').addEventListener('click', reset);
  reset();
})();
</script>
