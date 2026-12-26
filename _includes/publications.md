<h2 id="publications" style="margin: 2px 0px -15px;">Publications</h2>

<div class="publications">
<ol class="bibliography">

{% for link in site.data.publications.main %}

<li>
<div class="pub-entry">
  <div class="pub-heading">
    <div class="title">
      {% if link.pdf %}
      <a href="{{ link.pdf }}" target="_blank">{{ link.title }}</a>
      {% else %}
      {{ link.title }}
      {% endif %}
    </div>
    {% if link.conference_short %}
    <abbr class="badge">{{ link.conference_short }}</abbr>
    {% endif %}
  </div>
  <div class="author">{{ link.authors }}</div>
  <div class="periodical"><em>{{ link.conference }}</em></div>
    <div class="links">
      {% if link.pdf %} 
      <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Article</a>
      {% endif %}
      {% if link.code %} 
      <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Code</a>
      {% endif %}
      {% if link.page %} 
      <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">{{ link.page_label | default: "Project" }}</a>
      {% endif %}
      {% if link.bibtex %} 
      <a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">BibTex</a>
      {% endif %}
      {% if link.notes %} 
      <strong> <i style="color:#e74d3c">{{ link.notes }}</i></strong>
      {% endif %}
      {% if link.others %} 
      {{ link.others }}
      {% endif %}
    </div>
</div>
</li>

{% endfor %}

</ol>
</div>

<nav class="pub-pager" id="pub-pager" aria-label="Publication pages" hidden></nav>

<style>
@media screen { .publications ol.bibliography li.pub-off { display: none; } }
.pub-pager { display: flex; justify-content: center; flex-wrap: wrap; gap: 0.4rem; margin: 1.2rem 0 0.5rem; }
.pub-pager[hidden] { display: none; }
.pub-pager button { min-width: 2.2rem; height: 2.2rem; padding: 0 0.7rem; font: inherit; font-size: 0.9rem; color: var(--global-theme-color); background: transparent; border: 1px solid rgba(4, 51, 97, 0.2); border-radius: 8px; cursor: pointer; }
.pub-pager button:hover:not(:disabled) { background: rgba(4, 51, 97, 0.08); }
.pub-pager button[aria-current] { color: #ffffff; background: #043361; border-color: #043361; }
.pub-pager button:disabled { opacity: 0.4; cursor: default; }
@media (prefers-color-scheme: dark) {
  .pub-pager button { border-color: rgba(62, 183, 240, 0.3); }
  .pub-pager button:hover:not(:disabled) { background: rgba(62, 183, 240, 0.14); }
}
@media print { .pub-pager { display: none; } }
</style>

<script>
(function () {
  var PER_PAGE = 8; // publications shown on each page
  var list = document.querySelector('.publications ol.bibliography');
  var pager = document.getElementById('pub-pager');
  var items = Array.prototype.slice.call(list.children);
  var pages = Math.ceil(items.length / PER_PAGE);
  if (pages < 2) return;
  var buttons = [];
  function add(label, name, onClick) {
    var b = document.createElement('button');
    b.type = 'button';
    b.textContent = label;
    b.setAttribute('aria-label', name);
    b.addEventListener('click', onClick);
    pager.appendChild(b);
    return b;
  }
  var current = 1;
  function show(page) {
    current = page;
    var start = (page - 1) * PER_PAGE;
    items.forEach(function (li, i) {
      li.classList.toggle('pub-off', i < start || i >= start + PER_PAGE);
    });
    list.style.counterReset = 'publication ' + start; // keep numbering continuous
    buttons.forEach(function (b, i) {
      if (i + 1 === page) b.setAttribute('aria-current', 'page');
      else b.removeAttribute('aria-current');
    });
    prev.disabled = page === 1;
    next.disabled = page === pages;
  }
  function go(page) {
    show(page);
    document.getElementById('publications').scrollIntoView();
  }
  var prev = add('‹', 'Previous page', function () { go(current - 1); });
  for (var p = 1; p <= pages; p++) {
    (function (n) { buttons.push(add(String(n), 'Page ' + n, function () { go(n); })); })(p);
  }
  var next = add('›', 'Next page', function () { go(current + 1); });
  pager.hidden = false;
  show(1);
})();
</script>
