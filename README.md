<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Sai Ram Chamakuri — AI &amp; Data Science</title>
<style>
  :root {
    --bg: #030712;
    --card: rgba(9, 18, 42, 0.72);
    --border: rgba(56, 189, 248, 0.28);
    --cyan: #38bdf8;
    --indigo: #818cf8;
    --violet: #c084fc;
    --emerald: #34d399;
    --amber: #f59e0b;
    --text: #f1f5f9;
    --muted: #94a3b8;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: radial-gradient(circle at 20% 10%, #0b1636 0%, #050918 42%, #020510 100%);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
    line-height: 1.55;
    overflow-x: hidden;
    min-height: 100vh;
  }

  /* Full-page subtle animated space & neural canvas */
  #spaceCanvas {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    z-index: 0;
    pointer-events: none;
  }

  .container {
    position: relative;
    z-index: 1;
    max-width: 1060px;
    margin: 0 auto;
    padding: 36px 20px 64px;
    display: flex;
    flex-direction: column;
    gap: 28px;
  }

  /* Hero Section */
  .hero {
    position: relative;
    border-radius: 24px;
    padding: 58px 28px 46px;
    text-align: center;
    background: linear-gradient(135deg, rgba(4, 10, 28, 0.62), rgba(17, 22, 59, 0.52));
    border: 1px solid rgba(125, 211, 252, 0.34);
    box-shadow: 0 0 60px rgba(56, 189, 248, 0.14), inset 0 0 50px rgba(99, 102, 241, 0.12);
    backdrop-filter: blur(8px);
    overflow: hidden;
  }

  .hero-canvas {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    z-index: 0;
  }

  .hero-content {
    position: relative;
    z-index: 2;
  }

  .eyebrow {
    display: inline-block;
    padding: 6px 18px;
    border-radius: 999px;
    font-size: 11.5px;
    font-weight: 700;
    letter-spacing: 2.2px;
    color: #bae6fd;
    background: linear-gradient(90deg, rgba(14,165,233,0.18), rgba(99,102,241,0.22), rgba(168,85,247,0.18));
    border: 1px solid rgba(125, 211, 252, 0.42);
    margin-bottom: 20px;
    animation: pulseBorder 3.8s ease-in-out infinite;
  }

  .name {
    font-size: clamp(2rem, 5.4vw, 3.6rem);
    font-weight: 900;
    letter-spacing: 4px;
    background: linear-gradient(100deg, #e0f2fe 0%, #ffffff 25%, #7dd3fc 45%, #f0abfc 62%, #c4b5fd 80%, #e0f2fe 100%);
    background-size: 240% auto;
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    filter: drop-shadow(0 0 22px rgba(56, 189, 248, 0.42));
    animation: shimmer 6s linear infinite;
  }

  .beam {
    position: relative;
    width: min(560px, 84%);
    height: 2px;
    margin: 16px auto 18px;
    background: linear-gradient(90deg, transparent, #38bdf8, #e0e7ff, #c084fc, transparent);
    border-radius: 2px;
    overflow: visible;
  }

  .beam::after {
    content: "";
    position: absolute;
    top: -3px;
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #fff;
    box-shadow: 0 0 12px #38bdf8, 0 0 22px #a78bfa;
    animation: comet 4.6s ease-in-out infinite;
  }

  .subtitle {
    font-family: "Cascadia Code", "JetBrains Mono", "Fira Code", Consolas, monospace;
    font-size: 14.5px;
    color: #cbd5e1;
    letter-spacing: 0.6px;
    margin-bottom: 18px;
  }

  .location {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
    color: var(--muted);
    margin-bottom: 24px;
  }

  .dot-live {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: var(--emerald);
    box-shadow: 0 0 10px var(--emerald);
    animation: ping 2s infinite;
  }

  .contact-row {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    justify-content: center;
  }

  .btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 10px 20px;
    border-radius: 10px;
    text-decoration: none;
    color: #f8fafc;
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 0.4px;
    background: rgba(15, 23, 42, 0.85);
    border: 1px solid rgba(56, 189, 248, 0.4);
    transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
  }

  .btn:hover {
    transform: translateY(-2px);
    border-color: #7dd3fc;
    box-shadow: 0 6px 24px rgba(56, 189, 248, 0.28);
  }

  /* Animated KPI Strip */
  .stats-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 16px;
  }

  .stat-card {
    position: relative;
    text-align: center;
    padding: 22px 14px 18px;
    border-radius: 18px;
    background: var(--card);
    border: 1px solid var(--c, rgba(56, 189, 248, 0.45));
    backdrop-filter: blur(8px);
    overflow: hidden;
    animation: pulseCard 4s ease-in-out infinite;
    animation-delay: var(--d, 0s);
  }

  .stat-card::before {
    content: "";
    position: absolute;
    top: 0; left: 16px; right: 16px;
    height: 2.5px;
    background: var(--c, var(--cyan));
    border-radius: 2px;
    box-shadow: 0 0 14px var(--c, var(--cyan));
  }

  .stat-num {
    font-size: 32px;
    font-weight: 900;
    color: var(--c, var(--cyan));
    text-shadow: 0 0 22px var(--c-glow, rgba(56, 189, 248, 0.35));
    letter-spacing: 0.4px;
  }

  .stat-title {
    font-size: 11px;
    font-weight: 800;
    letter-spacing: 1.5px;
    color: #e2e8f0;
    margin-top: 4px;
  }

  .stat-sub {
    font-family: "Cascadia Code", Consolas, monospace;
    font-size: 11px;
    color: var(--muted);
    margin-top: 4px;
  }

  /* Divider */
  .divider {
    position: relative;
    height: 2px;
    background: linear-gradient(90deg, transparent, rgba(56,189,248,0.55), rgba(129,140,248,0.9), rgba(192,132,252,0.55), transparent);
    overflow: visible;
  }

  .divider::after {
    content: "";
    position: absolute;
    top: -3px;
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #fff;
    box-shadow: 0 0 12px #38bdf8, 0 0 20px #c084fc;
    animation: slideDot 5s linear infinite;
  }

  /* Section Titles */
  .sec-title {
    font-size: 20px;
    font-weight: 800;
    letter-spacing: 0.4px;
    margin-bottom: 14px;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  /* Motto & Approach Flow */
  .panel {
    border-radius: 20px;
    padding: 26px;
    background: var(--card);
    border: 1px solid rgba(129, 140, 248, 0.34);
    backdrop-filter: blur(8px);
  }

  .motto-quote {
    text-align: center;
    font-size: 15px;
    font-style: italic;
    color: #e2e8f0;
    margin-bottom: 22px;
  }

  .flow {
    display: grid;
    grid-template-columns: 1fr auto 1fr auto 1fr auto 1fr;
    align-items: stretch;
    gap: 10px;
  }

  .flow-node {
    padding: 18px 16px;
    border-radius: 14px;
    background: rgba(6, 13, 32, 0.85);
    border: 1px solid var(--c, var(--cyan));
    animation: pulseCard 4s ease-in-out infinite;
    animation-delay: var(--d, 0s);
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .flow-step {
    font-family: "Cascadia Code", Consolas, monospace;
    font-size: 11px;
    font-weight: 800;
    letter-spacing: 1.4px;
    color: var(--c, var(--cyan));
    margin-bottom: 6px;
  }

  .flow-node h4 { font-size: 14.5px; color: #f8fafc; margin-bottom: 4px; }
  .flow-node p { font-size: 11.5px; color: var(--muted); }

  .arrow {
    width: 34px;
    height: 2px;
    align-self: center;
    position: relative;
    background: repeating-linear-gradient(90deg, var(--cyan) 0 6px, transparent 6px 11px);
    animation: dashMove 1.1s linear infinite;
  }

  .arrow::after {
    content: "";
    position: absolute;
    right: -1px; top: -4px;
    border-left: 7px solid var(--indigo);
    border-top: 5px solid transparent;
    border-bottom: 5px solid transparent;
  }

  /* Tech Table */
  table.tech {
    width: 100%;
    border-collapse: collapse;
    border-radius: 16px;
    overflow: hidden;
    background: var(--card);
    border: 1px solid rgba(56, 189, 248, 0.28);
    backdrop-filter: blur(8px);
  }

  table.tech th, table.tech td {
    padding: 13px 16px;
    text-align: left;
    border-bottom: 1px solid rgba(148, 163, 184, 0.14);
    vertical-align: middle;
  }

  table.tech tr:last-child td { border-bottom: none; }
  table.tech td.cat {
    width: 190px;
    font-weight: 700;
    font-size: 13px;
    color: #bae6fd;
    white-space: nowrap;
  }

  .chips { display: flex; flex-wrap: wrap; gap: 7px; }
  .chip {
    padding: 5px 11px;
    border-radius: 8px;
    font-size: 11.5px;
    font-weight: 700;
    letter-spacing: 0.3px;
    color: #f8fafc;
    background: rgba(15, 23, 42, 0.86);
    border: 1px solid var(--c, rgba(56, 189, 248, 0.42));
  }

  /* Project Architecture Cards */
  .project-card {
    border-radius: 20px;
    padding: 24px 26px;
    background: var(--card);
    border: 1px solid rgba(129, 140, 248, 0.34);
    border-top: 3px solid var(--c, var(--cyan));
    backdrop-filter: blur(8px);
    display: flex;
    flex-direction: column;
    gap: 14px;
    transition: transform 0.22s ease, box-shadow 0.22s ease;
  }

  .project-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 12px 36px rgba(56, 189, 248, 0.14);
  }

  .proj-head {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
  }

  .proj-head h3 { font-size: 20px; font-weight: 800; color: #f8fafc; }

  .proj-badge {
    font-family: "Cascadia Code", Consolas, monospace;
    font-size: 10.5px;
    font-weight: 700;
    letter-spacing: 0.8px;
    color: var(--c, var(--cyan));
    padding: 5px 12px;
    border-radius: 999px;
    border: 1px solid var(--c, var(--cyan));
    background: rgba(14, 165, 233, 0.12);
  }

  .proj-problem {
    font-size: 13px;
    color: #cbd5e1;
  }
  .proj-problem strong {
    font-family: "Cascadia Code", Consolas, monospace;
    font-size: 11px;
    color: var(--c, var(--cyan));
    letter-spacing: 0.6px;
  }

  .proj-ribbon {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    padding: 10px 14px;
    border-radius: 10px;
    background: rgba(4, 9, 24, 0.82);
    border: 1px solid rgba(30, 41, 59, 0.9);
    font-family: "Cascadia Code", Consolas, monospace;
    font-size: 11.2px;
    color: var(--muted);
  }

  .proj-ribbon a {
    color: var(--c, var(--cyan));
    text-decoration: none;
    font-weight: 700;
  }
  .proj-ribbon a:hover { text-decoration: underline; }

  /* GitHub Stats Footer */
  .gh-stats {
    display: flex;
    flex-wrap: wrap;
    gap: 14px;
    justify-content: center;
    align-items: center;
  }

  .gh-stats img { border-radius: 12px; max-width: 100%; }

  /* Animations */
  @keyframes shimmer {
    0% { background-position: 0% center; }
    100% { background-position: 240% center; }
  }
  @keyframes comet {
    0%, 100% { left: 4%; opacity: 0.25; }
    50% { left: 95%; opacity: 1; }
  }
  @keyframes slideDot {
    0% { left: 4%; opacity: 0; }
    12%, 88% { opacity: 1; }
    100% { left: 96%; opacity: 0; }
  }
  @keyframes ping {
    0%, 100% { opacity: 1; box-shadow: 0 0 8px var(--emerald); }
    50% { opacity: 0.4; box-shadow: 0 0 18px var(--emerald); }
  }
  @keyframes pulseBorder {
    0%, 100% { border-color: rgba(125, 211, 252, 0.34); }
    50% { border-color: rgba(192, 132, 252, 0.72); }
  }
  @keyframes pulseCard {
    0%, 100% { box-shadow: 0 0 0 rgba(56, 189, 248, 0); }
    50% { box-shadow: 0 0 22px rgba(56, 189, 248, 0.16); }
  }
  @keyframes dashMove {
    from { background-position: 0 0; }
    to { background-position: 22px 0; }
  }

  @media (max-width: 820px) {
    .stats-grid { grid-template-columns: repeat(2, 1fr); }
    .flow { grid-template-columns: 1fr; }
    .arrow { display: none; }
    table.tech td.cat { width: 130px; }
  }
</style>
</head>
<body>

<!-- Full-Page Animated Starfield + Shooting Stars -->
<canvas id="spaceCanvas"></canvas>

<div class="container">

  <!-- HERO WITH LIVE NEURAL NETWORK CANVAS -->
  <header class="hero">
    <canvas id="neuralCanvas" class="hero-canvas"></canvas>
    <div class="hero-content">
      <div class="eyebrow">✦ &nbsp;AI &amp; DATA SCIENCE &nbsp;•&nbsp; GCP</div>
      <h1 class="name">SAI RAM CHAMAKURI</h1>
      <div class="beam"></div>
      <p class="subtitle">AI &amp; Data Science &nbsp;·&nbsp; Machine Learning &nbsp;·&nbsp; GenAI &nbsp;·&nbsp; Google Cloud</p>
      <div class="location"><span class="dot-live"></span> Bhimavaram, Andhra Pradesh, India</div>
      <div class="contact-row">
        <a class="btn" href="mailto:sairamchamakuri04@gmail.com">✉ sairamchamakuri04@gmail.com</a>
        <a class="btn" href="https://github.com/sairamchamakuri" target="_blank" rel="noopener">⌥ github.com/sairamchamakuri</a>
      </div>
    </div>
  </header>

  <!-- ANIMATED KEY NUMBERS STRIP -->
  <section class="stats-grid">
    <div class="stat-card" style="--c:#c4b5fd; --c-glow:rgba(196,181,253,.4); --d:0s;">
      <div class="stat-num">10,000+</div>
      <div class="stat-title">EXAMPLES FINE-TUNED</div>
      <div class="stat-sub">Qwen2.5-1.5B · 4-bit QLoRA</div>
    </div>
    <div class="stat-card" style="--c:#7dd3fc; --c-glow:rgba(125,211,252,.4); --d:.6s;">
      <div class="stat-num">3</div>
      <div class="stat-title">AI PROJECTS BUILT</div>
      <div class="stat-sub">PayAssure · PromptGen · Sakthi</div>
    </div>
    <div class="stat-card" style="--c:#93c5fd; --c-glow:rgba(147,197,253,.4); --d:1.2s;">
      <div class="stat-num">GCP</div>
      <div class="stat-title">GOOGLE CLOUD TRAINED</div>
      <div class="stat-sub">Cloud &amp; Data Foundations</div>
    </div>
    <div class="stat-card" style="--c:#5eead4; --c-glow:rgba(94,234,212,.4); --d:1.8s;">
      <div class="stat-num">2027</div>
      <div class="stat-title">B.TECH AI &amp; DS</div>
      <div class="stat-sub">DNR College · India</div>
    </div>
  </section>

  <div class="divider"></div>

  <!-- MOTTO & APPROACH -->
  <section>
    <h2 class="sec-title">🧭 My Motto &amp; Approach</h2>
    <div class="panel">
      <p class="motto-quote">“I examine real-world problems, explore multiple paths, and build the optimal approach into a real solution.”</p>
      <div class="flow">
        <div class="flow-node" style="--c:#38bdf8; --d:0s;">
          <div class="flow-step">01 · OBSERVE</div>
          <h4>Real-World Problems</h4>
          <p>Dissect actual needs &amp; constraints</p>
        </div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#818cf8; --d:.7s;">
          <div class="flow-step">02 · EXPLORE</div>
          <h4>New &amp; Diverse Paths</h4>
          <p>Research multiple creative angles</p>
        </div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#c084fc; --d:1.4s;">
          <div class="flow-step">03 · OPTIMIZE</div>
          <h4>Optimal Approach</h4>
          <p>Compare trade-offs &amp; pick the best</p>
        </div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#34d399; --d:2.1s;">
          <div class="flow-step">04 · BUILD</div>
          <h4>Practical Solutions</h4>
          <p>Ship working AI &amp; ML systems</p>
        </div>
      </div>
    </div>
  </section>

  <div class="divider"></div>

  <!-- TECHNOLOGIES TABLE -->
  <section>
    <h2 class="sec-title">🛠️ Technologies I Work With</h2>
    <table class="tech">
      <tr>
        <td class="cat">Languages</td>
        <td><div class="chips">
          <span class="chip" style="--c:#3b82f6">Python</span>
          <span class="chip" style="--c:#60a5fa">C</span>
          <span class="chip" style="--c:#3178c6">TypeScript</span>
          <span class="chip" style="--c:#facc15">JavaScript</span>
        </div></td>
      </tr>
      <tr>
        <td class="cat">AI / ML &amp; GenAI</td>
        <td><div class="chips">
          <span class="chip" style="--c:#ee4c2c">PyTorch</span>
          <span class="chip" style="--c:#f59e0b">Scikit-learn</span>
          <span class="chip" style="--c:#eab308">Transformers</span>
          <span class="chip" style="--c:#818cf8">Qwen2.5</span>
          <span class="chip" style="--c:#c084fc">LoRA / QLoRA</span>
          <span class="chip" style="--c:#38bdf8">Digital Twins</span>
        </div></td>
      </tr>
      <tr>
        <td class="cat">Data Science</td>
        <td><div class="chips">
          <span class="chip" style="--c:#38bdf8">NumPy</span>
          <span class="chip" style="--c:#818cf8">Pandas</span>
          <span class="chip" style="--c:#60a5fa">Matplotlib</span>
          <span class="chip" style="--c:#2dd4bf">Seaborn</span>
          <span class="chip" style="--c:#94a3b8">Training &amp; Evaluation</span>
        </div></td>
      </tr>
      <tr>
        <td class="cat">Cloud &amp; Backend</td>
        <td><div class="chips">
          <span class="chip" style="--c:#4285f4">Google Cloud Platform (GCP)</span>
          <span class="chip" style="--c:#14b8a6">FastAPI</span>
          <span class="chip" style="--c:#64748b">SQLite</span>
          <span class="chip" style="--c:#0ea5e9">Docker</span>
        </div></td>
      </tr>
      <tr>
        <td class="cat">Web Frontend</td>
        <td><div class="chips">
          <span class="chip" style="--c:#38bdf8">React</span>
          <span class="chip" style="--c:#f97316">HTML5</span>
          <span class="chip" style="--c:#2563eb">CSS3</span>
          <span class="chip" style="--c:#06b6d4">Tailwind CSS</span>
        </div></td>
      </tr>
      <tr>
        <td class="cat">Tools &amp; Core CS</td>
        <td><div class="chips">
          <span class="chip" style="--c:#f97316">Jupyter</span>
          <span class="chip" style="--c:#facc15">Google Colab</span>
          <span class="chip" style="--c:#ef4444">Git</span>
          <span class="chip" style="--c:#94a3b8">GitHub</span>
          <span class="chip" style="--c:#818cf8">OOP in Python</span>
          <span class="chip" style="--c:#34d399">DSA (Basics)</span>
        </div></td>
      </tr>
    </table>
  </section>

  <div class="divider"></div>

  <!-- FEATURED PROJECTS -->
  <section style="display:flex;flex-direction:column;gap:18px;">
    <h2 class="sec-title">🚀 Featured Projects — Problem → Solution</h2>

    <!-- Razorpay PayAssure AI -->
    <article class="project-card" style="--c:#38bdf8;">
      <div class="proj-head">
        <h3>Razorpay PayAssure AI — Deferred Payment Risk Manager</h3>
        <span class="proj-badge">RAZORPAY BUILDATHON 2026</span>
      </div>
      <p class="proj-problem"><strong>CORE PROBLEM:</strong> Peak-hour UPI/bank outages kill physical counter checkouts — merchants lose genuine sales or risk bad debt by trusting blindly.</p>
      <div class="flow">
        <div class="flow-node" style="--c:#f59e0b; --d:0s;"><div class="flow-step">TRIGGER</div><h4>Payment Outage</h4><p>UPI timeout / switch issue</p></div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#38bdf8; --d:.5s;"><div class="flow-step">AI RISK</div><h4>Trust Scoring ML</h4><p>Gradient Boosting · 94% score</p></div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#818cf8; --d:1s;"><div class="flow-step">APPROVAL</div><h4>PIN / Dynamic QR</h4><p>24h deferral + 15m reminders</p></div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#34d399; --d:1.5s;"><div class="flow-step">SETTLE</div><h4>Multi-Channel Pay</h4><p>Auto-capture / UTR / Cash</p></div>
      </div>
      <div class="proj-ribbon">
        <span>FastAPI · React TypeScript · Scikit-learn · SQLite · Docker · pytest 10/10</span>
        <a href="https://github.com/sairamchamakuri/Razorpay-Buildathon" target="_blank" rel="noopener">View Repo →</a>
      </div>
    </article>

    <!-- PromptGenerator -->
    <article class="project-card" style="--c:#c084fc;">
      <div class="proj-head">
        <h3>PromptGenerator — AI-Powered Prompt Engineering</h3>
        <span class="proj-badge">QWEN2.5 + 4-BIT QLORA</span>
      </div>
      <p class="proj-problem"><strong>CORE PROBLEM:</strong> Brief user instructions lack role framing, constraints, format, and placeholders needed for consistently strong AI responses.</p>
      <div class="flow">
        <div class="flow-node" style="--c:#38bdf8; --d:0s;"><div class="flow-step">INPUT</div><h4>Brief User Idea</h4><p>"Explain OOP in Python"</p></div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#818cf8; --d:.5s;"><div class="flow-step">DATASET</div><h4>Clean &amp; Split</h4><p>10,000+ raw → 1,270 curated</p></div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#c084fc; --d:1s;"><div class="flow-step">MODEL</div><h4>Qwen2.5-1.5B + v4</h4><p>4-bit QLoRA · 4 GB VRAM local</p></div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#34d399; --d:1.5s;"><div class="flow-step">SERVE</div><h4>Structured Prompt</h4><p>FastAPI + SSE + SQLite UI</p></div>
      </div>
      <div class="proj-ribbon">
        <span>Gemini Offline Gen · Jaccard Dedup · QLoRA (RTX 2050) · FastAPI Streaming</span>
        <a href="https://github.com/sairamchamakuri/PromptGenerator" target="_blank" rel="noopener">View Repo →</a>
      </div>
    </article>

    <!-- Project Sakthi -->
    <article class="project-card" style="--c:#2dd4bf;">
      <div class="proj-head">
        <h3>Project Sakthi — Flood Prediction Digital Twin</h3>
        <span class="proj-badge">DIGITAL TWIN + ML</span>
      </div>
      <p class="proj-problem"><strong>CORE PROBLEM:</strong> Flood events demand proactive simulation and forecasting rather than reacting after water levels turn critical.</p>
      <div class="flow">
        <div class="flow-node" style="--c:#38bdf8; --d:0s;"><div class="flow-step">DATA</div><h4>Rainfall Datasets</h4><p>District-wise daily records</p></div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#60a5fa; --d:.5s;"><div class="flow-step">PREP</div><h4>Data Engineering</h4><p>Pandas &amp; NumPy EDA pipelines</p></div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#818cf8; --d:1s;"><div class="flow-step">MODEL</div><h4>Risk Forecasting</h4><p>Scikit-learn ML evaluation</p></div>
        <div class="arrow"></div>
        <div class="flow-node" style="--c:#2dd4bf; --d:1.5s;"><div class="flow-step">TWIN</div><h4>Scenario Simulator</h4><p>React + TypeScript + Tailwind</p></div>
      </div>
      <div class="proj-ribbon">
        <span>Python · Pandas · NumPy · Scikit-learn · Vite + React + Tailwind · SQLite</span>
        <a href="https://github.com/sairamchamakuri/Sakthi" target="_blank" rel="noopener">View Repo →</a>
      </div>
    </article>
  </section>

  <div class="divider"></div>

  <!-- LIVE GITHUB PROFILE & STATS -->
  <section style="text-align:center;">
    <h2 class="sec-title" style="justify-content:center;">📊 GitHub Profile &amp; Stats</h2>
    <div class="gh-stats" style="margin-bottom:16px;">
      <img height="165" src="https://github-readme-stats.vercel.app/api?username=sairamchamakuri&show_icons=true&theme=tokyonight&hide_border=true&bg_color=071026&title_color=38bdf8&icon_color=a78bfa&text_color=cbd5e1" alt="GitHub Stats" />
      <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sairamchamakuri&layout=compact&theme=tokyonight&hide_border=true&bg_color=071026&title_color=38bdf8&text_color=cbd5e1" alt="Top Languages" />
    </div>
    <div class="gh-stats" style="margin-bottom:20px;">
      <img src="https://streak-stats.demolab.com/?user=sairamchamakuri&theme=tokyonight&hide_border=true&background=071026&stroke=38bdf8&ring=818cf8&fire=38bdf8&currStreakLabel=cbd5e1" alt="GitHub Streak" />
    </div>
    <a class="btn" href="https://github.com/sairamchamakuri" target="_blank" rel="noopener">Explore All Repositories on GitHub →</a>
  </section>

</div>

<!-- INLINE ANIMATION ENGINE: STARFIELD, SHOOTING STARS & INTERACTIVE NEURAL NETWORK -->
<script>
(() => {
  // 1. Full-page cosmic starfield + anime shooting meteors
  const sCanvas = document.getElementById("spaceCanvas");
  const sCtx = sCanvas.getContext("2d");
  let sW = 0, sH = 0;

  const stars = Array.from({ length: 130 }, () => ({
    x: Math.random(),
    y: Math.random(),
    r: 0.6 + Math.random() * 1.8,
    phase: Math.random() * Math.PI * 2,
    speed: 0.008 + Math.random() * 0.022,
    color: ["#ffffff", "#e0f2fe", "#c4b5fd", "#fef08a", "#7dd3fc"][Math.floor(Math.random() * 5)],
    sparkle: Math.random() < 0.14
  }));

  const meteors = [];
  function spawnMeteor() {
    meteors.push({
      x: Math.random() * sW * 0.85,
      y: Math.random() * sH * 0.35,
      vx: 6 + Math.random() * 5,
      vy: 2.5 + Math.random() * 2.5,
      life: 1,
      len: 90 + Math.random() * 70,
      color: Math.random() < 0.5 ? "#7dd3fc" : "#f0abfc"
    });
  }
  setInterval(() => { if (meteors.length < 3) spawnMeteor(); }, 2200);

  function resizeSpace() {
    sW = sCanvas.width = window.innerWidth;
    sH = sCanvas.height = window.innerHeight;
  }
  resizeSpace();
  window.addEventListener("resize", resizeSpace);

  function drawSparkle(ctx, x, y, size, color, alpha) {
    ctx.save();
    ctx.translate(x, y);
    ctx.globalAlpha = alpha;
    ctx.fillStyle = color;
    ctx.beginPath();
    ctx.moveTo(0, -size);
    ctx.quadraticCurveTo(0, 0, size, 0);
    ctx.quadraticCurveTo(0, 0, 0, size);
    ctx.quadraticCurveTo(0, 0, -size, 0);
    ctx.quadraticCurveTo(0, 0, 0, -size);
    ctx.fill();
    ctx.restore();
  }

  function animateSpace() {
    sCtx.clearRect(0, 0, sW, sH);
    for (const s of stars) {
      s.phase += s.speed;
      const alpha = 0.2 + 0.78 * (0.5 + 0.5 * Math.sin(s.phase));
      const x = s.x * sW, y = s.y * sH;
      if (s.sparkle) {
        drawSparkle(sCtx, x, y, s.r * 3.8, s.color, alpha);
      } else {
        sCtx.globalAlpha = alpha;
        sCtx.fillStyle = s.color;
        sCtx.beginPath();
        sCtx.arc(x, y, s.r, 0, Math.PI * 2);
        sCtx.fill();
      }
    }
    sCtx.globalAlpha = 1;
    for (let i = meteors.length - 1; i >= 0; i--) {
      const m = meteors[i];
      m.x += m.vx;
      m.y += m.vy;
      m.life -= 0.018;
      if (m.life <= 0) { meteors.splice(i, 1); continue; }
      const g = sCtx.createLinearGradient(m.x, m.y, m.x - m.len, m.y - m.len * (m.vy / m.vx));
      g.addColorStop(0, `rgba(255,255,255,${m.life})`);
      g.addColorStop(1, "rgba(125,211,252,0)");
      sCtx.strokeStyle = g;
      sCtx.lineWidth = 2;
      sCtx.beginPath();
      sCtx.moveTo(m.x, m.y);
      sCtx.lineTo(m.x - m.len, m.y - m.len * (m.vy / m.vx));
      sCtx.stroke();
    }
    requestAnimationFrame(animateSpace);
  }
  animateSpace();

  // 2. Hero Interactive Neural Network Canvas (drifting nodes, glowing synapses & pulses)
  const nCanvas = document.getElementById("neuralCanvas");
  const nCtx = nCanvas.getContext("2d");
  const hero = nCanvas.parentElement;
  let nW = 0, nH = 0;
  const mouse = { x: -999, y: -999 };

  function resizeNeural() {
    nW = nCanvas.width = hero.clientWidth;
    nH = nCanvas.height = hero.clientHeight;
  }
  resizeNeural();
  window.addEventListener("resize", resizeNeural);
  hero.addEventListener("mousemove", (e) => {
    const r = hero.getBoundingClientRect();
    mouse.x = e.clientX - r.left;
    mouse.y = e.clientY - r.top;
  });
  hero.addEventListener("mouseleave", () => { mouse.x = mouse.y = -999; });

  const nodeColors = ["#38bdf8", "#818cf8", "#c084fc", "#7dd3fc"];
  const nodes = Array.from({ length: 44 }, (_, i) => ({
    x: Math.random() * nW,
    y: Math.random() * nH,
    vx: (Math.random() - 0.5) * 0.45,
    vy: (Math.random() - 0.5) * 0.45,
    r: 1.8 + Math.random() * 2.4,
    color: nodeColors[i % nodeColors.length],
    pulse: Math.random() * Math.PI * 2
  }));

  const signals = [];
  function animateNeural() {
    nCtx.clearRect(0, 0, nW, nH);

    for (const n of nodes) {
      n.x += n.vx;
      n.y += n.vy;
      n.pulse += 0.04;
      if (n.x < 10 || n.x > nW - 10) n.vx *= -1;
      if (n.y < 10 || n.y > nH - 10) n.vy *= -1;

      const dxm = mouse.x - n.x, dym = mouse.y - n.y;
      const dm = Math.hypot(dxm, dym);
      if (dm < 140 && dm > 1) {
        n.x -= (dxm / dm) * 0.25;
        n.y -= (dym / dm) * 0.25;
      }
    }

    // Synaptic edges
    for (let i = 0; i < nodes.length; i++) {
      for (let j = i + 1; j < nodes.length; j++) {
        const a = nodes[i], b = nodes[j];
        const d = Math.hypot(a.x - b.x, a.y - b.y);
        if (d < 150) {
          const alpha = (1 - d / 150) * 0.42;
          nCtx.strokeStyle = `rgba(125,211,252,${alpha})`;
          nCtx.lineWidth = 1;
          nCtx.beginPath();
          nCtx.moveTo(a.x, a.y);
          nCtx.lineTo(b.x, b.y);
          nCtx.stroke();
          if (Math.random() < 0.0005 && signals.length < 18) {
            signals.push({ a, b, t: 0, speed: 0.015 + Math.random() * 0.02, color: a.color });
          }
        }
      }
    }

    // Traveling neural signal pulses
    for (let i = signals.length - 1; i >= 0; i--) {
      const s = signals[i];
      s.t += s.speed;
      if (s.t >= 1) { signals.splice(i, 1); continue; }
      const x = s.a.x + (s.b.x - s.a.x) * s.t;
      const y = s.a.y + (s.b.y - s.a.y) * s.t;
      nCtx.fillStyle = "#ffffff";
      nCtx.shadowColor = s.color;
      nCtx.shadowBlur = 10;
      nCtx.beginPath();
      nCtx.arc(x, y, 2.3, 0, Math.PI * 2);
      nCtx.fill();
      nCtx.shadowBlur = 0;
    }

    // Glowing neural nodes
    for (const n of nodes) {
      const halo = n.r * (2.6 + 0.9 * Math.sin(n.pulse));
      const g = nCtx.createRadialGradient(n.x, n.y, 0, n.x, n.y, halo);
      g.addColorStop(0, n.color);
      g.addColorStop(1, "rgba(56,189,248,0)");
      nCtx.fillStyle = g;
      nCtx.globalAlpha = 0.35;
      nCtx.beginPath();
      nCtx.arc(n.x, n.y, halo, 0, Math.PI * 2);
      nCtx.fill();

      nCtx.globalAlpha = 0.95;
      nCtx.fillStyle = "#ffffff";
      nCtx.beginPath();
      nCtx.arc(n.x, n.y, n.r * 0.55, 0, Math.PI * 2);
      nCtx.fill();
      nCtx.globalAlpha = 1;
    }

    requestAnimationFrame(animateNeural);
  }
  animateNeural();
})();
</script>
</body>
</html>
