<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Science 10 — Review Package</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Mono:wght@400;500&family=Outfit:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0d0f14;
    --surface: #13161e;
    --surface2: #1a1e28;
    --border: rgba(255,255,255,0.07);
    --text: #e8eaf0;
    --muted: #7a7f94;
    --bio-b: #4ade80;
    --bio-a: #38bdf8;
    --thermal: #fb923c;
    --nuclear: #f87171;
    --chem-b: #c084fc;
    --chem-a: #2dd4bf;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Outfit', sans-serif;
    font-weight: 300;
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* ── NOISE OVERLAY ── */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none; z-index: 0;
  }

  /* ── HEADER ── */
  header {
    position: relative;
    padding: 80px 40px 60px;
    text-align: center;
    border-bottom: 1px solid var(--border);
    overflow: hidden;
  }

  .header-glow {
    position: absolute;
    width: 600px; height: 600px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(56,189,248,0.08) 0%, transparent 70%);
    top: -200px; left: 50%; transform: translateX(-50%);
    pointer-events: none;
  }

  .badge {
    display: inline-block;
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--muted);
    border: 1px solid var(--border);
    padding: 6px 16px;
    border-radius: 100px;
    margin-bottom: 24px;
    animation: fadeUp 0.6s ease both;
  }

  h1 {
    font-family: 'DM Serif Display', serif;
    font-size: clamp(36px, 6vw, 72px);
    font-weight: 400;
    line-height: 1.1;
    letter-spacing: -1px;
    animation: fadeUp 0.6s 0.1s ease both;
  }

  h1 em {
    font-style: italic;
    background: linear-gradient(90deg, var(--bio-a), var(--chem-a));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .subtitle {
    color: var(--muted);
    font-size: 16px;
    margin-top: 16px;
    animation: fadeUp 0.6s 0.2s ease both;
  }

  /* ── NAV ── */
  nav {
    position: sticky; top: 0; z-index: 100;
    background: rgba(13,15,20,0.85);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
    padding: 0 40px;
    display: flex;
    gap: 4px;
    overflow-x: auto;
    scrollbar-width: none;
  }
  nav::-webkit-scrollbar { display: none; }

  .nav-btn {
    background: none; border: none; cursor: pointer;
    font-family: 'Outfit', sans-serif;
    font-size: 13px;
    font-weight: 500;
    color: var(--muted);
    padding: 16px 18px;
    white-space: nowrap;
    border-bottom: 2px solid transparent;
    transition: color 0.2s, border-color 0.2s;
    letter-spacing: 0.3px;
  }

  .nav-btn:hover { color: var(--text); }
  .nav-btn.active { color: var(--text); border-bottom-color: var(--accent, #38bdf8); }

  /* ── MAIN CONTENT ── */
  main {
    max-width: 1100px;
    margin: 0 auto;
    padding: 60px 40px;
  }

  /* ── SUBJECT SECTION ── */
  .subject {
    display: none;
    animation: fadeIn 0.4s ease;
  }
  .subject.active { display: block; }

  @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
  @keyframes fadeUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

  .subject-header {
    display: flex;
    align-items: flex-start;
    gap: 24px;
    margin-bottom: 48px;
    padding-bottom: 32px;
    border-bottom: 1px solid var(--border);
  }

  .subject-icon {
    width: 56px; height: 56px;
    border-radius: 14px;
    display: flex; align-items: center; justify-content: center;
    font-size: 24px;
    flex-shrink: 0;
  }

  .subject-title { font-family: 'DM Serif Display', serif; font-size: 38px; font-weight: 400; line-height: 1.1; }
  .subject-desc { color: var(--muted); font-size: 15px; margin-top: 6px; }

  /* ── CARDS ── */
  .card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 20px;
    margin-bottom: 32px;
  }

  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 28px;
    transition: border-color 0.2s, transform 0.2s;
    cursor: pointer;
  }

  .card:hover {
    border-color: rgba(255,255,255,0.15);
    transform: translateY(-2px);
  }

  .card-tag {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    padding: 4px 10px;
    border-radius: 100px;
    display: inline-block;
    margin-bottom: 14px;
  }

  .card h3 {
    font-size: 17px;
    font-weight: 600;
    margin-bottom: 10px;
    line-height: 1.3;
  }

  .card p {
    font-size: 14px;
    color: var(--muted);
    line-height: 1.6;
  }

  /* ── TOPIC SECTIONS ── */
  .topic {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 16px;
    margin-bottom: 16px;
    overflow: hidden;
  }

  .topic-header {
    padding: 20px 28px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    cursor: pointer;
    transition: background 0.15s;
    user-select: none;
  }

  .topic-header:hover { background: var(--surface2); }

  .topic-header h3 {
    font-size: 16px;
    font-weight: 600;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .topic-dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    flex-shrink: 0;
  }

  .topic-chevron {
    color: var(--muted);
    font-size: 18px;
    transition: transform 0.25s;
    line-height: 1;
  }

  .topic.open .topic-chevron { transform: rotate(180deg); }

  .topic-body {
    display: none;
    padding: 0 28px 28px;
    border-top: 1px solid var(--border);
  }

  .topic.open .topic-body { display: block; }

  /* ── CONTENT ELEMENTS ── */
  .def-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin: 20px 0;
  }

  @media (max-width: 600px) { .def-grid { grid-template-columns: 1fr; } }

  .def-item {
    background: var(--surface2);
    border-radius: 10px;
    padding: 16px;
  }

  .def-term {
    font-family: 'DM Mono', monospace;
    font-size: 12px;
    font-weight: 500;
    margin-bottom: 6px;
  }

  .def-desc {
    font-size: 13px;
    color: var(--muted);
    line-height: 1.5;
  }

  .info-box {
    background: var(--surface2);
    border-left: 3px solid var(--accent, #38bdf8);
    border-radius: 0 10px 10px 0;
    padding: 16px 20px;
    margin: 16px 0;
    font-size: 14px;
  }

  .info-box strong { color: var(--text); }

  .formula-box {
    background: #0d0f14;
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 16px 20px;
    margin: 16px 0;
    font-family: 'DM Mono', monospace;
    font-size: 14px;
    color: var(--accent, #38bdf8);
  }

  table {
    width: 100%;
    border-collapse: collapse;
    margin: 16px 0;
    font-size: 14px;
  }

  th {
    background: var(--surface2);
    padding: 12px 16px;
    text-align: left;
    font-weight: 600;
    font-size: 13px;
    color: var(--muted);
    letter-spacing: 0.5px;
  }

  td {
    padding: 12px 16px;
    border-bottom: 1px solid var(--border);
    color: var(--muted);
  }

  td:first-child { color: var(--text); font-weight: 500; }

  ul {
    padding-left: 20px;
    margin: 12px 0;
    color: var(--muted);
    font-size: 14px;
  }

  ul li { margin-bottom: 6px; }

  .tag-row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 16px 0;
  }

  .tag {
    font-size: 13px;
    padding: 6px 14px;
    border-radius: 100px;
    border: 1px solid var(--border);
    background: var(--surface2);
    color: var(--muted);
  }

  h4 {
    font-size: 14px;
    font-weight: 600;
    color: var(--text);
    margin: 20px 0 8px;
    text-transform: uppercase;
    letter-spacing: 0.8px;
    font-family: 'DM Mono', monospace;
  }

  /* ── COLOR UTILITIES ── */
  .c-bio-b  { color: var(--bio-b); }
  .c-bio-a  { color: var(--bio-a); }
  .c-thermal{ color: var(--thermal); }
  .c-nuclear{ color: var(--nuclear); }
  .c-chem-b { color: var(--chem-b); }
  .c-chem-a { color: var(--chem-a); }

  .bg-bio-b  { background: rgba(74,222,128,0.12); color: var(--bio-b); }
  .bg-bio-a  { background: rgba(56,189,248,0.12); color: var(--bio-a); }
  .bg-thermal{ background: rgba(251,146,60,0.12);  color: var(--thermal); }
  .bg-nuclear{ background: rgba(248,113,113,0.12); color: var(--nuclear); }
  .bg-chem-b { background: rgba(192,132,252,0.12); color: var(--chem-b); }
  .bg-chem-a { background: rgba(45,212,191,0.12);  color: var(--chem-a); }

  .dot-bio-b  { background: var(--bio-b); }
  .dot-bio-a  { background: var(--bio-a); }
  .dot-thermal{ background: var(--thermal); }
  .dot-nuclear{ background: var(--nuclear); }
  .dot-chem-b { background: var(--chem-b); }
  .dot-chem-a { background: var(--chem-a); }

  /* ── HOME ── */
  .home-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 20px;
  }

  .home-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 18px;
    padding: 32px;
    cursor: pointer;
    transition: border-color 0.2s, transform 0.2s, box-shadow 0.2s;
    position: relative;
    overflow: hidden;
    animation: fadeUp 0.5s ease both;
  }

  .home-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    opacity: 0;
    transition: opacity 0.2s;
  }

  .home-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 20px 40px rgba(0,0,0,0.3);
  }

  .home-card:hover::before { opacity: 1; }

  .card-bio-b::before  { background: var(--bio-b);  border-color: rgba(74,222,128,0.3); }
  .card-bio-a::before  { background: var(--bio-a);  }
  .card-thermal::before{ background: var(--thermal);}
  .card-nuclear::before{ background: var(--nuclear);}
  .card-chem-b::before { background: var(--chem-b); }
  .card-chem-a::before { background: var(--chem-a); }

  .home-card:hover { border-color: rgba(255,255,255,0.15); }

  .home-card .icon { font-size: 32px; margin-bottom: 16px; display: block; }
  .home-card h3 { font-size: 19px; font-weight: 600; margin-bottom: 8px; }
  .home-card p { font-size: 13px; color: var(--muted); line-height: 1.5; }
  .home-card .topics-count {
    margin-top: 20px;
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    opacity: 0.5;
  }

  /* ── MUTATION TABLE ── */
  .mutation-card {
    background: var(--surface2);
    border-radius: 12px;
    padding: 20px;
    margin-bottom: 12px;
  }

  .mutation-card h4 { margin: 0 0 8px; font-size: 15px; text-transform: none; letter-spacing: 0; }

  /* ── REACTION TYPES ── */
  .reaction-item {
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 20px;
    margin-bottom: 12px;
  }

  .reaction-formula {
    font-family: 'DM Mono', monospace;
    font-size: 15px;
    color: var(--chem-b);
    margin: 8px 0;
  }

  /* ── HOME ANIMATION DELAYS ── */
  .home-card:nth-child(1) { animation-delay: 0.05s; }
  .home-card:nth-child(2) { animation-delay: 0.1s; }
  .home-card:nth-child(3) { animation-delay: 0.15s; }
  .home-card:nth-child(4) { animation-delay: 0.2s; }
  .home-card:nth-child(5) { animation-delay: 0.25s; }
  .home-card:nth-child(6) { animation-delay: 0.3s; }
  .home-card:nth-child(7) { animation-delay: 0.35s; }

  /* ── FOOTER ── */
  footer {
    text-align: center;
    padding: 40px;
    color: var(--muted);
    font-size: 13px;
    border-top: 1px solid var(--border);
    margin-top: 80px;
    font-family: 'DM Mono', monospace;
  }
</style>
</head>
<body>

<header>
  <div class="header-glow"></div>
  <div class="badge">Science 10 · Review Package</div>
  <h1>Your Complete<br><em>Science 10</em> Guide</h1>
  <p class="subtitle">Biology · Chemistry · Physics · Thermal · Nuclear</p>
</header>

<nav id="mainNav">
  <button class="nav-btn active" data-section="home" style="--accent:#38bdf8">🏠 Home</button>
  <button class="nav-btn" data-section="bio-b" style="--accent:var(--bio-b)">🧬 Biology B&C</button>
  <button class="nav-btn" data-section="bio-a" style="--accent:var(--bio-a)">🔬 Biology A — DNA</button>
  <button class="nav-btn" data-section="thermal" style="--accent:var(--thermal)">🌡️ Thermal Physics</button>
  <button class="nav-btn" data-section="nuclear" style="--accent:var(--nuclear)">☢️ Physics — Nuclear</button>
  <button class="nav-btn" data-section="chem-b" style="--accent:var(--chem-b)">⚗️ Chemistry B</button>
  <button class="nav-btn" data-section="chem-a" style="--accent:var(--chem-a)">🧪 Chemistry A</button>
</nav>

<main>

<!-- ══════════════════════════════════════════ HOME ══════════════════════════════════════════ -->
<div class="subject active" id="home">
  <div class="subject-header">
    <div>
      <div class="subject-title">Welcome 👋</div>
      <div class="subject-desc">Select a subject below to start reviewing. More units will be added over time.</div>
    </div>
  </div>
  <div class="home-grid">
    <div class="home-card card-bio-b" onclick="showSection('bio-b')" style="animation-delay:0.05s">
      <span class="icon">🧬</span>
      <div class="c-bio-b" style="font-size:11px;font-family:'DM Mono',monospace;letter-spacing:2px;text-transform:uppercase;margin-bottom:8px">Biology B & C</div>
      <h3>Mendelian Genetics</h3>
      <p>Inheritance patterns, alleles, dominance, sex linkage, and more.</p>
      <div class="topics-count">5 topics</div>
    </div>
    <div class="home-card card-bio-a" onclick="showSection('bio-a')" style="animation-delay:0.1s">
      <span class="icon">🔬</span>
      <div class="c-bio-a" style="font-size:11px;font-family:'DM Mono',monospace;letter-spacing:2px;text-transform:uppercase;margin-bottom:8px">Biology A</div>
      <h3>DNA & Protein Synthesis</h3>
      <p>DNA structure, replication, transcription, translation, and mutations.</p>
      <div class="topics-count">4 topics</div>
    </div>
    <div class="home-card card-thermal" onclick="showSection('thermal')" style="animation-delay:0.15s">
      <span class="icon">🌡️</span>
      <div class="c-thermal" style="font-size:11px;font-family:'DM Mono',monospace;letter-spacing:2px;text-transform:uppercase;margin-bottom:8px">Thermal Physics</div>
      <h3>Heat & Energy</h3>
      <p>Internal energy, temperature, heat transfer, specific heat capacity.</p>
      <div class="topics-count">2 topics</div>
    </div>
    <div class="home-card card-nuclear" onclick="showSection('nuclear')" style="animation-delay:0.2s">
      <span class="icon">☢️</span>
      <div class="c-nuclear" style="font-size:11px;font-family:'DM Mono',monospace;letter-spacing:2px;text-transform:uppercase;margin-bottom:8px">Physics — Nuclear</div>
      <h3>Nuclear & Energy</h3>
      <p>Scientific notation, fission, fusion, radioactive decay, half-life.</p>
      <div class="topics-count">4 topics</div>
    </div>
    <div class="home-card card-chem-b" onclick="showSection('chem-b')" style="animation-delay:0.25s">
      <span class="icon">⚗️</span>
      <div class="c-chem-b" style="font-size:11px;font-family:'DM Mono',monospace;letter-spacing:2px;text-transform:uppercase;margin-bottom:8px">Chemistry B</div>
      <h3>Chemical Reactions</h3>
      <p>Reaction types, predicting products, endo/exothermic, acids & bases.</p>
      <div class="topics-count">5 topics</div>
    </div>
    <div class="home-card card-chem-a" onclick="showSection('chem-a')" style="animation-delay:0.3s">
      <span class="icon">🧪</span>
      <div class="c-chem-a" style="font-size:11px;font-family:'DM Mono',monospace;letter-spacing:2px;text-transform:uppercase;margin-bottom:8px">Chemistry A</div>
      <h3>Atomic Structure & Bonding</h3>
      <p>Atomic models, isotopes, ionic & covalent bonds, Lewis diagrams.</p>
      <div class="topics-count">5 topics</div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════ BIOLOGY B&C ══════════════════════════════════════════ -->
<div class="subject" id="bio-b" style="--accent:var(--bio-b)">
  <div class="subject-header">
    <div class="subject-icon bg-bio-b">🧬</div>
    <div>
      <div class="subject-title">Biology B & C</div>
      <div class="subject-desc">Mendelian Genetics — Inheritance Patterns</div>
    </div>
  </div>

  <div class="topic open">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-bio-b"></span>Key Terminology</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-bio-b">Genetic Trait</div><div class="def-desc">Feature an individual has as a result of its genes. Inherited from parents via chromosomes.</div></div>
        <div class="def-item"><div class="def-term c-bio-b">Allele</div><div class="def-desc">Variations of the same characteristic (e.g. blood types A, B, i).</div></div>
        <div class="def-item"><div class="def-term c-bio-b">Dominant Allele</div><div class="def-desc">Always expressed; overrides a recessive allele. Written in capital letters.</div></div>
        <div class="def-item"><div class="def-term c-bio-b">Recessive Allele</div><div class="def-desc">Only expressed if both alleles are recessive. Written in lowercase letters.</div></div>
        <div class="def-item"><div class="def-term c-bio-b">Genotype</div><div class="def-desc">An individual's genetic makeup — the two alleles carried (e.g. Rr).</div></div>
        <div class="def-item"><div class="def-term c-bio-b">Phenotype</div><div class="def-desc">The expressed or visible trait (e.g. Round seeds because R is dominant).</div></div>
        <div class="def-item"><div class="def-term c-bio-b">Homozygous</div><div class="def-desc">2 of the same alleles (e.g. RR or rr).</div></div>
        <div class="def-item"><div class="def-term c-bio-b">Heterozygous</div><div class="def-desc">Different alleles (e.g. Rr).</div></div>
      </div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-bio-b"></span>Mendel's 3 Laws</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-bio-b">Law of Dominance</div><div class="def-desc">Only the dominant allele is expressed in a heterozygous individual.</div></div>
        <div class="def-item"><div class="def-term c-bio-b">Law of Segregation</div><div class="def-desc">Only one allele per gene is passed down to offspring.</div></div>
        <div class="def-item"><div class="def-term c-bio-b">Law of Independent Assortment</div><div class="def-desc">All traits have equal opportunities to be inherited — genes sort independently.</div></div>
      </div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-bio-b"></span>4 Inheritance Patterns</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <table>
        <tr><th>Pattern</th><th>Description</th><th>Example</th></tr>
        <tr><td>Incomplete Dominance</td><td>Neither allele is completely dominant — results in a <em>blend</em>. Only in heterozygous.</td><td>Red + White flowers = Pink</td></tr>
        <tr><td>Codominance</td><td>Both dominant alleles are expressed <em>distinctly</em> at the same time. Only in heterozygous.</td><td>Red + White cow hair = Spotted</td></tr>
        <tr><td>Multiple Alleles</td><td>More than two alleles exist for a trait.</td><td>Blood types: I<sup>A</sup>, I<sup>B</sup>, i — I<sup>A</sup> & I<sup>B</sup> dominant, i recessive</td></tr>
        <tr><td>Sex Linkage</td><td>Gene located on sex chromosomes (gonosomes). X is larger, more mutations possible.</td><td>Colour blindness, haemophilia</td></tr>
      </table>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-bio-b"></span>Sex Linkage In Depth</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-bio-b">Female</div><div class="def-desc">XX — has two X chromosomes. Can carry a recessive allele hidden by a dominant one.</div></div>
        <div class="def-item"><div class="def-term c-bio-b">Male</div><div class="def-desc">XY — only one X chromosome. Cannot hide a recessive X-linked allele.</div></div>
        <div class="def-item"><div class="def-term c-bio-b">Carrier</div><div class="def-desc">Heterozygous females (X<sup>D</sup>X<sup>d</sup>) who carry a defective allele without expressing it.</div></div>
      </div>
      <div class="info-box"><strong>Key point:</strong> Males are more susceptible to X-linked recessive disorders because they only have one X chromosome — there's no second dominant allele to mask it.</div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════ BIOLOGY A ══════════════════════════════════════════ -->
<div class="subject" id="bio-a" style="--accent:var(--bio-a)">
  <div class="subject-header">
    <div class="subject-icon bg-bio-a">🔬</div>
    <div>
      <div class="subject-title">Biology A — DNA</div>
      <div class="subject-desc">DNA Structure, Replication, Protein Synthesis & Mutations</div>
    </div>
  </div>

  <div class="topic open">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-bio-a"></span>DNA Structure & Nucleotides</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <ul>
        <li>DNA = <strong>Deoxyribonucleic Acid</strong> — holds the genetic blueprint for protein synthesis</li>
        <li>Present in the <strong>nucleus only</strong>; chromosomes are compact DNA</li>
        <li>Two long chains of nucleotides twisted into a <strong>double helix</strong></li>
        <li>Backbone made of <strong>sugar + phosphate</strong>; held together by <strong>hydrogen bonds</strong></li>
      </ul>
      <h4>Base Pairing Rules</h4>
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-bio-a">A — T (Adenine–Thymine)</div><div class="def-desc">Joined by <strong>TWO</strong> hydrogen bonds. Both are purines/pyrimidines.</div></div>
        <div class="def-item"><div class="def-term c-bio-a">G — C (Guanine–Cytosine)</div><div class="def-desc">Joined by <strong>THREE</strong> hydrogen bonds — stronger pair.</div></div>
        <div class="def-item"><div class="def-term c-bio-a">Purines (2 rings)</div><div class="def-desc">Adenine and Guanine</div></div>
        <div class="def-item"><div class="def-term c-bio-a">Pyrimidines (1 ring)</div><div class="def-desc">Thymine, Cytosine, and Uracil</div></div>
      </div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-bio-a"></span>DNA Replication</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <table>
        <tr><th>Enzyme / Molecule</th><th>Role</th></tr>
        <tr><td>Helicase</td><td>Splits apart the double helix</td></tr>
        <tr><td>Primase</td><td>Adds RNA primers at the beginning to start replication</td></tr>
        <tr><td>DNA Polymerase III</td><td>Brings in nucleotides to build the daughter strand</td></tr>
        <tr><td>DNA Polymerase I</td><td>Removes RNA primers and fills the gaps</td></tr>
        <tr><td>Ligase</td><td>Connects (seals) each nucleotide together</td></tr>
        <tr><td>Single-Strand Binding Proteins</td><td>Prevents DNA from rewinding during replication</td></tr>
      </table>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-bio-a"></span>Protein Synthesis (Transcription & Translation)</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <h4>DNA vs RNA</h4>
      <table>
        <tr><th>DNA</th><th>RNA</th></tr>
        <tr><td>Double helix, two strands</td><td>Single, shorter strand</td></tr>
        <tr><td>Deoxyribose sugar</td><td>Ribose sugar</td></tr>
        <tr><td>Contains Thymine (T)</td><td>Contains Uracil (U) instead</td></tr>
      </table>
      <h4>3 Types of RNA</h4>
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-bio-a">mRNA</div><div class="def-desc">Transports info from DNA (nucleus) to ribosomes (cytoplasm). Exists in both.</div></div>
        <div class="def-item"><div class="def-term c-bio-a">tRNA</div><div class="def-desc">Transfers amino acids to the growing polypeptide chain. Only in cytoplasm.</div></div>
        <div class="def-item"><div class="def-term c-bio-a">rRNA</div><div class="def-desc">Structural component of ribosomes. Found in ribosomes.</div></div>
      </div>
      <h4>Transcription (DNA → mRNA)</h4>
      <ul>
        <li><strong>Initiation:</strong> RNA polymerase binds to the promoter region and unwinds the DNA</li>
        <li><strong>Elongation:</strong> RNA polymerase reads the template strand and copies the coding strand, replacing T with U</li>
        <li><strong>Termination:</strong> RNA polymerase reaches a terminator sequence and releases the mRNA</li>
      </ul>
      <div class="info-box"><strong>Example:</strong> Coding strand ATCG → mRNA UAGC</div>
      <h4>Translation (mRNA → Protein)</h4>
      <ul>
        <li><strong>Initiation:</strong> Small ribosome binds mRNA; initiator tRNA enters P site and binds to AUG (start codon)</li>
        <li><strong>Elongation:</strong> Matching tRNA connects to the codon at A site, donates its amino acid, then slides to exit (E site)</li>
        <li><strong>Termination:</strong> Stop codon (UAA, UAG, UGA) reached; polypeptide released; ribosome disengages</li>
      </ul>
      <div class="info-box"><strong>Codon vs Anti-codon:</strong> The 3-letter code on mRNA is a <strong>codon</strong>; the matching code on tRNA is the <strong>anti-codon</strong>.</div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-bio-a"></span>Mutations</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="mutation-card">
        <h4 class="c-bio-a">1. Substitution</h4>
        <p style="font-size:14px;color:var(--muted)">One singular base changes. Three possible outcomes:</p>
        <div class="tag-row" style="margin-top:10px">
          <span class="tag">Silent — amino acid unchanged</span>
          <span class="tag">Missense — different amino acid</span>
          <span class="tag">Nonsense — premature stop codon</span>
        </div>
      </div>
      <div class="mutation-card">
        <h4 class="c-bio-a">2. Frameshift</h4>
        <p style="font-size:14px;color:var(--muted)">Adding or deleting a base — shifts the entire reading frame. <strong style="color:var(--nuclear)">Always harmful.</strong></p>
        <div class="tag-row" style="margin-top:10px">
          <span class="tag">Deletion → frame shifts left</span>
          <span class="tag">Insertion → frame shifts right</span>
        </div>
      </div>
      <div class="mutation-card">
        <h4 class="c-bio-a">3. Chromosomal</h4>
        <p style="font-size:14px;color:var(--muted)">Whole segments of DNA are changed. <strong style="color:var(--nuclear)">Always harmful.</strong> Types: Duplication, Inversion, Deletion, Insertion, Translocation (e.g. CML).</p>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════ THERMAL PHYSICS ══════════════════════════════════════════ -->
<div class="subject" id="thermal" style="--accent:var(--thermal)">
  <div class="subject-header">
    <div class="subject-icon bg-thermal">🌡️</div>
    <div>
      <div class="subject-title">Thermal Physics</div>
      <div class="subject-desc">Internal Energy, Heat Transfer & Specific Heat Capacity</div>
    </div>
  </div>

  <div class="topic open">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-thermal"></span>Energy & Temperature Concepts</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-thermal">Internal Energy</div><div class="def-desc">Sum of all kinetic energy (movement) and potential energy (stored) of particles in a substance. Measured in J.</div></div>
        <div class="def-item"><div class="def-term c-thermal">Temperature</div><div class="def-desc">Measure of average kinetic energy. Measured in Kelvin, Celsius, or Fahrenheit.</div></div>
        <div class="def-item"><div class="def-term c-thermal">Heat (Q)</div><div class="def-desc">The transfer of energy from one object to another.</div></div>
        <div class="def-item"><div class="def-term c-thermal">Absolute Zero</div><div class="def-desc">0 K = −273°C. The point at which particles have no kinetic energy.</div></div>
      </div>
      <div class="formula-box">K = °C + 273 &nbsp;&nbsp;|&nbsp;&nbsp; Absolute zero: K = 0 or °C = −273</div>
      <h4>Temperature Scale Intuition</h4>
      <div class="tag-row">
        <span class="tag">Fahrenheit — how humans experience temperature</span>
        <span class="tag">Celsius — how water experiences temperature</span>
        <span class="tag">Kelvin — how atoms experience temperature</span>
      </div>
      <h4>Heat Transfer Methods</h4>
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-thermal">Conduction</div><div class="def-desc">Direct contact — collisions between particles transfer energy.</div></div>
        <div class="def-item"><div class="def-term c-thermal">Convection</div><div class="def-desc">Transfer through current flow. Heat must be at the bottom to flow upward.</div></div>
        <div class="def-item"><div class="def-term c-thermal">Radiation</div><div class="def-desc">Thermal energy in electromagnetic waves — can travel sideways/through space.</div></div>
      </div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-thermal"></span>Specific Heat Capacity</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="info-box"><strong>Specific Heat Capacity (C)</strong> — the amount of energy required to increase 1 kg of a substance by 1°C. Water = <strong>4180 J/kg/°C</strong>.</div>
      <div class="formula-box">Q = m × c × ΔT &nbsp;&nbsp;|&nbsp;&nbsp; ΔT = T_final − T_initial</div>
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-thermal">Q</div><div class="def-desc">Heat transferred, in Joules (J)</div></div>
        <div class="def-item"><div class="def-term c-thermal">m</div><div class="def-desc">Mass of the substance</div></div>
        <div class="def-item"><div class="def-term c-thermal">c</div><div class="def-desc">Specific heat capacity (J/kg/°C)</div></div>
        <div class="def-item"><div class="def-term c-thermal">ΔT</div><div class="def-desc">Change in temperature (T_final − T_initial)</div></div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════ NUCLEAR PHYSICS ══════════════════════════════════════════ -->
<div class="subject" id="nuclear" style="--accent:var(--nuclear)">
  <div class="subject-header">
    <div class="subject-icon bg-nuclear">☢️</div>
    <div>
      <div class="subject-title">Physics — Nuclear</div>
      <div class="subject-desc">Scientific Notation, Work/Energy, Fission, Fusion & Radioactive Decay</div>
    </div>
  </div>

  <div class="topic open">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-nuclear"></span>Scientific Notation & Unit Conversions</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <ul>
        <li>Base is always 10; only ONE non-zero digit before the decimal</li>
        <li>Positive exponent → large number (move decimal right)</li>
        <li>Negative exponent → small number (move decimal left)</li>
      </ul>
      <div class="formula-box">3.25 × 10⁹ = 3,250,000,000 &nbsp;&nbsp;|&nbsp;&nbsp; 4 × 10⁻⁷ = 0.0000004</div>
      <h4>Common Prefixes</h4>
      <table>
        <tr><th>Prefix</th><th>Symbol</th><th>Power</th></tr>
        <tr><td>Micro</td><td>μ</td><td>10⁻⁶</td></tr>
        <tr><td>Milli</td><td>m</td><td>10⁻³</td></tr>
        <tr><td>Centi</td><td>c</td><td>10⁻²</td></tr>
        <tr><td>Kilo</td><td>k</td><td>10³</td></tr>
        <tr><td>Mega</td><td>M</td><td>10⁶</td></tr>
      </table>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-nuclear"></span>Work, Energy, Power & Efficiency</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="info-box"><strong>Law of Conservation of Energy:</strong> Energy cannot be created or destroyed — only transferred.</div>
      <div class="formula-box">
        Energy (J) = Power × Time<br>
        Power (W) = Energy / Time<br>
        Work (J) = Force × Distance = Mass × Acceleration × Distance<br>
        Efficiency (%) = (Work Done / Total Energy) × 100
      </div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-nuclear"></span>Nuclear Fission & Fusion</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="def-grid">
        <div class="def-item">
          <div class="def-term c-nuclear">Fission</div>
          <div class="def-desc">Heavy nucleus splits into two or more smaller nuclei. Produces daughter nuclei + excess neutrons → chain reaction. Can be self-sustaining. Regulated by uranium rod exposure.</div>
        </div>
        <div class="def-item">
          <div class="def-term c-nuclear">Fusion</div>
          <div class="def-desc">Two light nuclei combine into one larger nucleus. Source of energy in the Sun. Releases vast energy but requires enormous heat and pressure.</div>
        </div>
      </div>
      <div class="info-box"><strong>CANDU Reactor Chain:</strong> Nuclear energy → Thermal energy (coolant) → Potential energy (steam) → Kinetic energy (turbine) → Electrical energy</div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-nuclear"></span>Radioactive Decay & Half-Life</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <table>
        <tr><th>Type</th><th>Charge</th><th>Properties</th><th>Stopped By</th></tr>
        <tr><td>Alpha (α)</td><td>+2</td><td>2 protons + 2 neutrons. Large, heavy, slow.</td><td>Sheet of paper</td></tr>
        <tr><td>Beta (β)</td><td>−1</td><td>Electron emitted when neutron → proton + electron.</td><td>Aluminium foil</td></tr>
        <tr><td>Gamma (γ)</td><td>0</td><td>High-energy electromagnetic wave. No mass.</td><td>Thick lead or concrete</td></tr>
      </table>
      <div class="info-box"><strong>Half-Life:</strong> The time it takes for a parent radioisotope to decay into a daughter isotope. Parent = original; Daughter = new stable form.</div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════ CHEMISTRY B ══════════════════════════════════════════ -->
<div class="subject" id="chem-b" style="--accent:var(--chem-b)">
  <div class="subject-header">
    <div class="subject-icon bg-chem-b">⚗️</div>
    <div>
      <div class="subject-title">Chemistry B</div>
      <div class="subject-desc">Chemical Equations, Reaction Types, Energy & Acids/Bases</div>
    </div>
  </div>

  <div class="topic open">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-chem-b"></span>6 Types of Chemical Reactions</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="reaction-item"><div class="c-chem-b" style="font-weight:600">Synthesis</div><div class="reaction-formula">A + B → AB</div><p style="font-size:13px;color:var(--muted)">Two elements combine into one. Predict by joining them (metal first).</p></div>
      <div class="reaction-item"><div class="c-chem-b" style="font-weight:600">Decomposition</div><div class="reaction-formula">AB → A + B</div><p style="font-size:13px;color:var(--muted)">One reactant splits into two individual elements.</p></div>
      <div class="reaction-item"><div class="c-chem-b" style="font-weight:600">Single Replacement</div><div class="reaction-formula">AX + B → A + BX</div><p style="font-size:13px;color:var(--muted)">One element switches with another of the same charge in a compound.</p></div>
      <div class="reaction-item"><div class="c-chem-b" style="font-weight:600">Double Replacement</div><div class="reaction-formula">AX + BY → AY + BX</div><p style="font-size:13px;color:var(--muted)">Both cations/anions swap. Swapped ions must both be positive or both negative.</p></div>
      <div class="reaction-item"><div class="c-chem-b" style="font-weight:600">Combustion</div><div class="reaction-formula">CₓHₓOₓ + O₂ → CO₂ + H₂O</div><p style="font-size:13px;color:var(--muted)">Only C, H, O on left. Always produces CO₂ and H₂O only.</p></div>
      <div class="reaction-item"><div class="c-chem-b" style="font-weight:600">Neutralization (Acid-Base)</div><div class="reaction-formula">AOH + HB → H₂O + Salt</div><p style="font-size:13px;color:var(--muted)">Left always has H and OH. Right always has H₂O + a salt (cation + anion).</p></div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-chem-b"></span>Endo vs Exothermic Reactions</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-chem-b">Endothermic</div><div class="def-desc">Heat is <strong>absorbed</strong> from surroundings. Products have MORE energy than reactants. ΔH is <strong>positive</strong>. Graph rises right.</div></div>
        <div class="def-item"><div class="def-term c-chem-b">Exothermic</div><div class="def-desc">Heat is <strong>released</strong>. Surroundings become warmer. Products have LESS energy. ΔH is <strong>negative</strong>. Graph falls right.</div></div>
        <div class="def-item"><div class="def-term c-chem-b">Activation Energy (Eₐ)</div><div class="def-desc">Energy needed to start the reaction. Eₐ = Activation Complex − E(Reactants).</div></div>
        <div class="def-item"><div class="def-term c-chem-b">Catalyst</div><div class="def-desc">Increases reaction speed by <strong>lowering</strong> activation energy. Does NOT affect ΔH. Enzymes are biological catalysts.</div></div>
      </div>
      <div class="formula-box">
        ΔH = E(Products) − E(Reactants)<br>
        Activation Complex = E(Reactants) + Eₐ<br>
        Reversible: if forward = endothermic → reverse = exothermic
      </div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-chem-b"></span>Acids & Bases</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-chem-b">Acid</div><div class="def-desc">Sour, corrosive to metals, produces H⁺ in water. pH &lt; 7. Turns blue litmus red.</div></div>
        <div class="def-item"><div class="def-term c-chem-b">Base</div><div class="def-desc">Bitter, slippery, produces OH⁻ in water. pH &gt; 7. Turns red litmus blue.</div></div>
        <div class="def-item"><div class="def-term c-chem-b">pH Scale</div><div class="def-desc">0–14. Each level is 10× more/less than adjacent levels. pH = −log₁₀[H⁺].</div></div>
        <div class="def-item"><div class="def-term c-chem-b">Dissociation</div><div class="def-desc">Ability of an acid to break apart into H⁺ ions. More dissociation = stronger acid = lower pH.</div></div>
      </div>
      <h4>Naming Acids</h4>
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-chem-b">Ion ends in "-ate"</div><div class="def-desc">Acid name ends in "-ic Acid" (e.g. Carbonate → Carbonic Acid)</div></div>
        <div class="def-item"><div class="def-term c-chem-b">Ion ends in "-ite"</div><div class="def-desc">Acid name ends in "-ous Acid" (e.g. Sulphite → Sulphurous Acid)</div></div>
        <div class="def-item"><div class="def-term c-chem-b">Ion ends in "-ide"</div><div class="def-desc">Acid starts with "Hydro-" ends in "-ic Acid" (e.g. Bromide → Hydrobromic Acid)</div></div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════ CHEMISTRY A ══════════════════════════════════════════ -->
<div class="subject" id="chem-a" style="--accent:var(--chem-a)">
  <div class="subject-header">
    <div class="subject-icon bg-chem-a">🧪</div>
    <div>
      <div class="subject-title">Chemistry A</div>
      <div class="subject-desc">Atomic Structure, Isotopes, Bonding & Diagrams</div>
    </div>
  </div>

  <div class="topic open">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-chem-a"></span>Atomic Models & Structure</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <table>
        <tr><th>Scientist</th><th>Model</th></tr>
        <tr><td>John Dalton</td><td>Solid sphere</td></tr>
        <tr><td>J.J. Thomson</td><td>Plum pudding (electrons in a positive cloud)</td></tr>
        <tr><td>Rutherford</td><td>Nuclear model (dense nucleus + orbiting electrons)</td></tr>
        <tr><td>Niels Bohr</td><td>Planetary model (electrons in fixed shells)</td></tr>
      </table>
      <div class="formula-box">
        AMU = Protons + Neutrons<br>
        Neutrons = AMU − Protons<br>
        Neutral atom: Protons = Electrons
      </div>
      <div class="info-box"><strong>Ions</strong> are charged atoms that have gained (anion, −) or lost (cation, +) electrons.</div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-chem-a"></span>Periodic Table & Valence Electrons</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-chem-a">Groups (columns)</div><div class="def-desc">Represent number of valence electrons. Further right = more valence electrons.</div></div>
        <div class="def-item"><div class="def-term c-chem-a">Periods (rows)</div><div class="def-desc">Represent the number of electron shells. Further down = more shells.</div></div>
      </div>
      <div class="tag-row">
        <span class="tag">Groups 1,2,3 → Lose electrons</span>
        <span class="tag">Groups 5,6,7 → Gain electrons</span>
        <span class="tag">Group 8 → Noble gases (full shells)</span>
        <span class="tag">Group 4 → Depends on partner element</span>
      </div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-chem-a"></span>Isotopes & Relative Atomic Mass</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="info-box"><strong>Isotopes:</strong> Atoms of the same element with a different number of neutrons (same protons, different mass number).</div>
      <div class="formula-box">
        Relative Atomic Mass = (% isotope A × mass A) + (% isotope B × mass B) + ...<br><br>
        Example: Carbon = 75% C-12 + 25% C-13<br>
        = (0.75 × 12) + (0.25 × 13) = 12.25 amu
      </div>
      <div class="info-box"><strong>Estimating abundance:</strong> Round the relative atomic mass to the nearest whole number — the closest isotope mass is the most abundant. Use algebra to find exact percentages: let one abundance = x, the other = 1 − x.</div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-chem-a"></span>Ionic & Covalent Bonds</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-chem-a">Ionic Bond</div><div class="def-desc">Metal + Non-metal. Electrons are transferred. No prefixes. Total charge must = 0.</div></div>
        <div class="def-item"><div class="def-term c-chem-a">Covalent Bond</div><div class="def-desc">Non-metal + Non-metal. Electrons are shared. Uses prefixes (mono, di, tri…).</div></div>
      </div>
      <h4>Naming Ionic Compounds</h4>
      <ul>
        <li>Metal first, then non-metal ending in "-ide"</li>
        <li>Multivalent metals: show charge in Roman numerals (e.g. Copper (I))</li>
        <li>Total charge must equal zero</li>
      </ul>
      <h4>Naming Covalent Compounds</h4>
      <ul>
        <li>Element further left on periodic table is named first</li>
        <li>Last element ends in "-ide"</li>
        <li>Use prefixes to indicate count (first element never starts with "mono")</li>
      </ul>
      <div class="formula-box">
        CO₂ → Carbon Dioxide (not "Monocarbon Dioxide")<br>
        Diatomic 7: N₂ O₂ F₂ Cl₂ Br₂ I₂ H₂
      </div>
    </div>
  </div>

  <div class="topic">
    <div class="topic-header" onclick="toggleTopic(this)">
      <h3><span class="topic-dot dot-chem-a"></span>Bohr & Lewis Diagrams + Polyatomic Ions</h3>
      <span class="topic-chevron">▾</span>
    </div>
    <div class="topic-body">
      <div class="def-grid">
        <div class="def-item"><div class="def-term c-chem-a">Bohr Diagram</div><div class="def-desc">Shows ALL electrons in shells (fill order: 2, 8, 8, 18…). Include proton & neutron count. Ions: add brackets + make outer shell full.</div></div>
        <div class="def-item"><div class="def-term c-chem-a">Lewis Diagram</div><div class="def-desc">Shows only VALENCE electrons. Ionic: square brackets around both ions with charges. Covalent: each bar = 2 shared electrons; dots = lone pairs.</div></div>
        <div class="def-item"><div class="def-term c-chem-a">Polyatomic Ions</div><div class="def-desc">Covalently bonded molecules (mostly non-metals). Mostly negative. When bonded with opposite charge → form IONIC bonds. Use brackets if you need more than one: (NO₃)₂ not NO₆.</div></div>
      </div>
      <div class="info-box"><strong>Common mistake:</strong> Watch naming endings carefully — Phosphide ≠ Phosphate; Nitrite ≠ Nitride.</div>
    </div>
  </div>
</div>

</main>

<footer>Science 10 Review Package · More units coming soon</footer>

<script>
  function showSection(id) {
    document.querySelectorAll('.subject').forEach(s => s.classList.remove('active'));
    document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
    document.getElementById(id).classList.add('active');
    const btn = document.querySelector(`[data-section="${id}"]`);
    if (btn) btn.classList.add('active');
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  document.querySelectorAll('.nav-btn').forEach(btn => {
    btn.addEventListener('click', () => showSection(btn.dataset.section));
  });

  function toggleTopic(header) {
    const topic = header.parentElement;
    topic.classList.toggle('open');
  }
</script>
</body>
</html>
