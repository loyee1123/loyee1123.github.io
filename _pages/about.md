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
      <p>Away from the keyboard I play <strong>Go</strong> at 5 dan, and it has taught me more about patience and reading ahead than any course did. I also play <strong>soccer</strong> and <strong>basketball</strong>, <strong>ski</strong>, and love playing the <strong>guitar</strong> and the <strong>piano</strong>.</p>
      <ul class="hobbies">
        <li>{% include icon.html name="go" %}Go</li>
        <li>{% include icon.html name="soccer" %}Soccer</li>
        <li>{% include icon.html name="basketball" %}Basketball</li>
        <li>{% include icon.html name="ski" %}Skiing</li>
        <li>{% include icon.html name="guitar" %}Guitar</li>
        <li>{% include icon.html name="piano" %}Piano</li>
      </ul>
      <p>You are welcome to play a game with me any time. Until then, the board is yours: black moves first, and every stone carries its move number, like a game record.</p>
      <p class="beyond__status"><span id="go-turn">Black to play</span> · <span id="go-caps">Captures 0 : 0</span> · <button type="button" id="go-reset">Clear board</button></p>
    </div>
    <div class="beyond__board">
      <svg id="go" viewBox="0 0 200 200" role="img" aria-label="A 19 by 19 Go board you can play on"></svg>
    </div>
  </div>

  <div class="music">
    <div class="music__guitar">
      <p class="music__label">{% include icon.html name="guitar" %}Six strings, twelve frets. Press a fret to play that note.</p>
      <div class="strings" id="strings">
        <div class="frets" id="frets" aria-hidden="true"></div>
        {% assign names = "E,B,G,D,A,E" | split: "," %}
        {% for n in names %}<div class="string string--{{ forloop.index }}" data-string="{{ forloop.index0 }}"><span class="string__name">{{ n }}</span><span class="string__wire"></span></div>{% endfor %}
      </div>
    </div>
    <div class="music__piano">
      <p class="music__label">{% include icon.html name="piano" %}Two octaves. Play something.</p>
      <div class="keys" id="keys"></div>
    </div>
  </div>
</section>

<script>
(function () {
  // A small playable guitar and piano. Sound starts only after the visitor interacts.
  var ctx = null;
  function audio() {
    if (!ctx) { var AC = window.AudioContext || window.webkitAudioContext; if (!AC) return null; ctx = new AC(); }
    if (ctx.state === 'suspended') ctx.resume();
    return ctx.state === 'running' ? ctx : null;
  }
  ['pointerdown', 'keydown'].forEach(function (e) { window.addEventListener(e, audio, { passive: true }); });

  // Guitar: Karplus-Strong plucked string
  var cache = {}, order = [];
  function pluck(freq) {
    var ac = audio(); if (!ac) return;
    var key = freq.toFixed(2), buf = cache[key];
    if (!buf) {
      var sr = ac.sampleRate, len = Math.floor(sr * 1.8), N = Math.round(sr / freq);
      buf = ac.createBuffer(1, len, sr);
      var d = buf.getChannelData(0), i;
      for (i = 0; i < N; i++) d[i] = Math.random() * 2 - 1;
      for (i = N + 1; i < len; i++) d[i] = 0.4975 * (d[i - N] + d[i - N - 1]);
      cache[key] = buf; order.push(key);
      if (order.length > 30) delete cache[order.shift()];
    }
    var src = ac.createBufferSource(), g = ac.createGain();
    src.buffer = buf; g.gain.value = 0.32; src.connect(g); g.connect(ac.destination); src.start();
  }
  var open = [329.63, 246.94, 196.00, 146.83, 110.00, 82.41]; // E4 B3 G3 D3 A2 E2, top to bottom
  var FRETS = 12, NUT = 20; // NUT: width in px of the label column, left of it is the open string
  function fretPos(n) { return (1 - Math.pow(2, -n / 12)) / 0.5; } // 0..1 across twelve frets, real spacing
  var fretsEl = document.getElementById('frets');
  for (var n = 0; n <= FRETS; n++) {
    var line = document.createElement('span');
    line.className = 'fret' + (n === 0 ? ' fret--nut' : ''); line.style.left = (fretPos(n) * 100) + '%';
    fretsEl.appendChild(line);
    if (n > 0) {
      var mid = (fretPos(n - 1) + fretPos(n)) / 2 * 100;
      var num = document.createElement('span'); num.className = 'fret__num'; num.style.left = mid + '%'; num.textContent = n; fretsEl.appendChild(num);
      if (n === 3 || n === 5 || n === 7 || n === 9 || n === 12) {
        var dot = document.createElement('span'); dot.className = 'fret__dot' + (n === 12 ? ' fret__dot--double' : ''); dot.style.left = mid + '%'; fretsEl.appendChild(dot);
      }
    }
  }
  function fretAt(el, clientX) {
    var r = el.getBoundingClientRect(), rel = (clientX - r.left - NUT) / (r.width - NUT);
    if (!(rel > 0)) return 0;
    return Math.max(1, Math.min(FRETS, Math.ceil(-12 * Math.log(1 - Math.min(rel, 1) * 0.5) / Math.LN2 - 1e-9)));
  }
  [].forEach.call(document.querySelectorAll('.string'), function (el) {
    function go(e) {
      var f = fretAt(el, e.clientX);
      pluck(open[+el.getAttribute('data-string')] * Math.pow(2, f / 12));
      el.classList.remove('is-plucked'); void el.offsetWidth; el.classList.add('is-plucked');
      var old = el.querySelector('.finger'); if (old) old.remove();
      if (f > 0) {
        var fg = document.createElement('span'); fg.className = 'finger';
        fg.style.left = 'calc(' + NUT + 'px + (100% - ' + NUT + 'px) * ' + ((fretPos(f - 1) + fretPos(f)) / 2) + ')';
        el.appendChild(fg); setTimeout(function () { fg.remove(); }, 700);
      }
    }
    el.addEventListener('pointerenter', go);
    el.addEventListener('pointerdown', go);
  });

  // Piano: C4 to B5
  function note(midi) {
    var ac = audio(); if (!ac) return;
    var f = 440 * Math.pow(2, (midi - 69) / 12), t = ac.currentTime, g = ac.createGain();
    g.gain.setValueAtTime(0.0001, t);
    g.gain.exponentialRampToValueAtTime(0.28, t + 0.008);
    g.gain.exponentialRampToValueAtTime(0.0001, t + 1.4);
    g.connect(ac.destination);
    [[1, 'triangle', 1], [2, 'sine', 0.25], [3, 'sine', 0.08]].forEach(function (h) {
      var o = ac.createOscillator(), hg = ac.createGain();
      o.type = h[1]; o.frequency.value = f * h[0]; hg.gain.value = h[2];
      o.connect(hg); hg.connect(g); o.start(t); o.stop(t + 1.45);
    });
  }
  var keys = document.getElementById('keys'), whites = [0, 2, 4, 5, 7, 9, 11], blackAfter = { 0: 1, 1: 3, 3: 6, 4: 8, 5: 10 };
  for (var oct = 0; oct < 2; oct++) whites.forEach(function (semi, i) {
    var w = document.createElement('button');
    w.type = 'button'; w.className = 'key'; w.setAttribute('data-midi', 60 + oct * 12 + semi); w.setAttribute('aria-label', 'Piano key');
    keys.appendChild(w);
    if (blackAfter[i] !== undefined) {
      var b = document.createElement('button');
      b.type = 'button'; b.className = 'key key--black'; b.setAttribute('data-midi', 60 + oct * 12 + blackAfter[i]); b.setAttribute('aria-label', 'Piano key');
      b.style.left = ((oct * 7 + i + 1) / 14 * 100) + '%';
      keys.appendChild(b);
    }
  });
  keys.addEventListener('pointerdown', function (e) {
    var k = e.target.closest('.key'); if (!k) return;
    note(+k.getAttribute('data-midi'));
    k.classList.add('is-down'); setTimeout(function () { k.classList.remove('is-down'); }, 160);
  });
})();
</script>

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
  var board, nums, move, turn, caps, last;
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
    board[y][x] = turn; nums[y][x] = move + 1;
    var other = 3 - turn, taken = 0;
    [[1,0],[-1,0],[0,1],[0,-1]].forEach(function (d) {
      var nx = x + d[0], ny = y + d[1];
      if (nx < 0 || ny < 0 || nx >= N || ny >= N || board[ny][nx] !== other) return;
      var g = group(nx, ny);
      if (g.libs === 0) g.stones.forEach(function (s) { board[s[1]][s[0]] = 0; nums[s[1]][s[0]] = 0; taken++; });
    });
    if (!taken && group(x, y).libs === 0) { board[y][x] = 0; nums[y][x] = 0; return; } // no suicide
    move++; caps[turn] += taken; last = [x, y]; turn = other; draw();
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
        var isLast = last && last[0] === x && last[1] === y, n = nums[y][x];
        if (isLast) svg.appendChild(el('circle', { cx: at(x), cy: at(y), r: 5.4, fill: 'none', stroke: '#68ACE5', 'stroke-width': .9 }));
        var t = el('text', { x: at(x), y: at(y) + (n > 99 ? 1.25 : 1.55), 'text-anchor': 'middle', 'font-size': n > 99 ? 3.5 : 4.4, 'font-weight': 600, 'font-family': 'Inter, Arial, sans-serif', fill: board[y][x] === 1 ? '#fff' : '#002D72', 'pointer-events': 'none' });
        t.textContent = n; svg.appendChild(t);
      } else {
        var hit = el('rect', { x: at(x) - P / 2, y: at(y) - P / 2, width: P, height: P, fill: 'transparent', 'class': 'go-hit' });
        (function (x, y) { hit.addEventListener('click', function () { play(x, y); }); })(x, y);
        svg.appendChild(hit);
      }
    }
    turnEl.textContent = 'Move ' + (move + 1) + ' · ' + (turn === 1 ? 'Black' : 'White') + ' to play';
    capEl.textContent = 'Captures ' + caps[1] + ' : ' + caps[2];
  }
  function reset() {
    board = []; nums = []; move = 0;
    for (var y = 0; y < N; y++) { board.push([]); nums.push([]); for (var x = 0; x < N; x++) { board[y].push(0); nums[y].push(0); } }
    turn = 1; caps = { 1: 0, 2: 0 }; last = null; draw();
  }
  document.getElementById('go-reset').addEventListener('click', reset);
  reset();
})();
</script>
