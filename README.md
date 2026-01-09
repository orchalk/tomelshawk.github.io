<!doctype html>
<html lang="en-GB" data-theme="dark">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="robots" content="index,follow" />
  <meta name="description" content="Tom El-Shawk — Senior Operations & Delivery Leader. Delivery you can sponsor with confidence." />
  <title>Tom El-Shawk | Senior Operations & Delivery Leader</title>

  <style>
    :root{
      --bg:#0b1220; --bg2:#0e1830; --card:#0f1b33;
      --text:#e8eefc; --muted:#b9c6e6; --line:rgba(255,255,255,.12);
      --accent:#7aa2ff; --shadow:0 12px 30px rgba(0,0,0,.30);
      --radius:14px; --max:1120px;
      --danger:#ff6b6b;
    }
    [data-theme="light"]{
      --bg:#f5f7fb; --bg2:#eef2fb; --card:#ffffff;
      --text:#0d1b2a; --muted:#4a5a73; --line:rgba(13,27,42,.14);
      --shadow:0 12px 24px rgba(13,27,42,.12);
      --danger:#c91919;
    }

    *{ box-sizing:border-box; }
    body{
      margin:0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      color:var(--text);
      background:
        radial-gradient(1100px 520px at 12% -10%, rgba(122,162,255,.18), transparent 60%),
        radial-gradient(900px 520px at 110% 8%, rgba(102,217,184,.12), transparent 55%),
        linear-gradient(180deg,var(--bg),var(--bg2));
      line-height:1.55;
      letter-spacing:.15px;
    }

    a{ color:var(--accent); text-decoration:none; }
    a:hover{ text-decoration:underline; }

    header{
      position:sticky; top:0; z-index:10;
      background:rgba(10,16,30,.82);
      backdrop-filter:blur(10px);
      border-bottom:1px solid var(--line);
    }
    [data-theme="light"] header{ background:rgba(245,247,251,.9); }

    .nav{
      max-width:var(--max);
      margin:0 auto;
      padding:12px 18px;
      display:flex;
      justify-content:space-between;
      align-items:center;
      gap:12px;
      flex-wrap:wrap;
    }
    .brand{ min-width: 220px; }
    .brand strong{ display:block; font-size:1rem; letter-spacing:.2px; }
    .brand span{ display:block; font-size:.85rem; color:var(--muted); }

    nav{ display:flex; flex-wrap:wrap; gap: 6px; justify-content:center; }
    nav a{
      font-size:.9rem;
      color:var(--muted);
      padding:.45rem .6rem;
      border-radius:10px;
      border:1px solid transparent;
    }
    nav a:hover{ color:var(--text); border-color:var(--line); text-decoration:none; }

    .controls{
      display:flex; gap:10px; align-items:center; justify-content:flex-end;
      min-width: 220px;
    }
    .btn{
      border:1px solid var(--line);
      background: linear-gradient(180deg, rgba(255,255,255,.08), rgba(255,255,255,.02));
      color:var(--text);
      padding:.52rem .75rem;
      border-radius:10px;
      cursor:pointer;
      font-size:.9rem;
      text-decoration:none;
      white-space:nowrap;
    }
    .btn:hover{ border-color: rgba(122,162,255,.55); text-decoration:none; }
    .btn.primary{ border-color: var(--accent); }

    .wrap{ max-width:var(--max); margin:0 auto; padding:28px 18px 80px; }

    .card{
      background:var(--card);
      border:1px solid var(--line);
      border-radius:var(--radius);
      box-shadow:var(--shadow);
      padding:18px;
    }

    .hero{
      display:grid;
      grid-template-columns: 1.2fr .8fr;
      gap:18px;
      align-items:stretch;
    }
    @media (max-width: 900px){
      .hero{ grid-template-columns:1fr; }
      .brand, .controls{ min-width: unset; width: 100%; justify-content: space-between; }
      nav{ justify-content:flex-start; width: 100%; }
    }

    h1{
      font-size: clamp(2rem, 3.5vw, 3rem);
      margin:0 0 12px;
      line-height:1.12;
      letter-spacing:.2px;
    }
    h2{ margin:0 0 10px; font-size: clamp(1.25rem, 2vw, 1.6rem); }
    h3{ margin:0 0 6px; font-size:1.05rem; }
    h4{ margin:14px 0 6px; font-size: .98rem; }

    .subtitle{ color:var(--muted); max-width:68ch; margin:0; }

    .profile{ display:flex; gap:14px; align-items:center; }
    .avatar{
      width:72px;height:72px;border-radius:18px;
      border:1px solid var(--line); overflow:hidden;
      background: rgba(255,255,255,.02);
      box-shadow:0 12px 26px rgba(0,0,0,.18);
      flex: 0 0 auto;
    }
    [data-theme="light"] .avatar{ box-shadow:0 10px 22px rgba(13,27,42,.12); }
    .avatar img{
      width:100%; height:100%;
      object-fit:cover;
      object-position:50% 22%;
      display:block;
    }

    .identity .name{ font-weight:700; font-size:1.05rem; letter-spacing:.2px; }
    .identity .role{ font-size:.95rem; color:var(--muted); margin:2px 0 4px; }

    .tags{ display:flex; flex-wrap:wrap; gap:8px; margin-top:12px; }
    .tag{
      border:1px solid var(--line);
      border-radius:999px;
      padding:.3rem .6rem;
      font-size:.85rem;
      color:var(--muted);
      background: rgba(255,255,255,.02);
    }

    section{ margin-top:18px; }
    .muted{ color:var(--muted); font-size:.92rem; }

    ul{ padding-left:18px; margin: 10px 0 0; }
    li{ margin: 6px 0; }

    /* Contact form */
    form{ display:grid; gap: 10px; margin-top: 10px; }
    label{ font-size:.9rem; color: var(--muted); }
    input, textarea{
      width:100%;
      padding:.7rem .75rem;
      border-radius:12px;
      border:1px solid var(--line);
      background: rgba(255,255,255,.03);
      color: var(--text);
      font-size: .98rem;
      outline:none;
    }
    input:focus, textarea:focus{
      border-color: rgba(122,162,255,.65);
      box-shadow: 0 0 0 4px rgba(122,162,255,.10);
    }
    textarea{ min-height: 140px; resize: vertical; }
    .form-row{ display:grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    @media (max-width: 640px){ .form-row{ grid-template-columns: 1fr; } }

    footer{
      margin-top:24px;
      padding-top:16px;
      border-top:1px solid var(--line);
      display:flex;
      justify-content:space-between;
      flex-wrap:wrap;
      gap: 10px;
      color:var(--muted);
      font-size:.9rem;
    }

    @media print{
      header, .controls, nav{ display:none !important; }
      body{ background:#fff; color:#111; }
      .card{ box-shadow:none; }
      a{ color:#111; text-decoration:underline; }
    }
  </style>
</head>

<body>
<header>
  <div class="nav">
    <div class="brand">
      <strong>Tom El-Shawk</strong>
      <span>Senior Operations & Delivery Leader</span>
    </div>

    <nav aria-label="Primary navigation">
      <a href="#about">About</a>
      <a href="#value">Value</a>
      <a href="#experience">Relevant experience</a>
      <a href="#projects">Projects</a>
      <a href="#case-studies">Case study</a>
      <a href="#writing">Writing</a>
      <a href="#contact">Sponsor a conversation</a>
    </nav>

    <div class="controls">
      <!-- Put Tom-El-Shawk-CV.pdf in the same folder as this HTML (or change the filename). -->
      <a class="btn primary" href="Tom-El-Shawk-CV.pdf" download>Download CV</a>
      <button class="btn" type="button" onclick="toggleTheme()">Theme</button>
    </div>
  </div>
</header>

<div class="wrap">

  <!-- HERO -->
  <section class="hero" aria-label="Intro">
    <div class="card">
      <h1>Delivery you can sponsor with confidence.</h1>
      <p class="subtitle">
        If you’re a CEO, COO, or exec sponsor trying to get momentum back, I help turn complex, stakeholder-heavy environments into reliable outcomes.
        Clear ownership, practical operating discipline, and delivery that holds when attention moves elsewhere.
      </p>

      <div style="display:flex; gap:10px; flex-wrap:wrap; margin-top:14px;">
        <a class="btn primary" href="#contact">Sponsor a conversation</a>
        <a class="btn" href="https://uk.linkedin.com/in/tom-el-shawk-9360a687" target="_blank" rel="noreferrer">LinkedIn</a>
        <a class="btn" href="#case-studies">View case study</a>
      </div>

      <p class="muted" style="margin-top:12px;">
        I’m most useful where outcomes matter, stakeholder incentives are mixed, and “good intentions” aren’t enough.
      </p>
    </div>

    <div class="card">
      <div class="profile">
        <div class="avatar">
          <!-- Save your headshot as tom-headshot.jpg in the same folder as this HTML -->
          <img src="tom-headshot.jpg" alt="Tom El-Shawk" />
        </div>
        <div class="identity">
          <div class="name">Tom El-Shawk</div>
          <div class="role">Senior Operations & Delivery Leader</div>
          <small class="muted">Bristol, UK · Open to hybrid / remote</small>
        </div>
      </div>

      <div class="tags" aria-label="Focus areas">
        <span class="tag">Operational leadership</span>
        <span class="tag">Programme delivery</span>
        <span class="tag">Stakeholder alignment</span>
        <span class="tag">Complex systems</span>
        <span class="tag">Service credibility</span>
        <span class="tag">Team development</span>
      </div>
    </div>
  </section>

  <!-- ABOUT -->
  <section id="about" class="card" aria-label="About">
    <h2>About</h2>
    <p>
      I’m an operations and delivery leader who specialises in environments where work stalls for structural reasons:
      unclear ownership, competing incentives, inconsistent standards, or too many stakeholders.
      I make delivery legible for senior sponsors, translate constraints into decisions, and build operating disciplines teams can actually sustain.
    </p>
  </section>

  <!-- VALUE -->
  <section id="value" class="card" aria-label="Value">
    <h2>What I’m hired to do</h2>
    <ul>
      <li><strong>Stabilise:</strong> reset standards, cadence, and accountability without adding bureaucracy.</li>
      <li><strong>Align:</strong> turn competing priorities into a plan your stakeholders will actually commit to.</li>
      <li><strong>Deliver:</strong> unblock decisions, keep momentum through ambiguity, and land outcomes to deadline.</li>
      <li><strong>Improve:</strong> fix the system so performance remains stable after the immediate pressure has passed.</li>
    </ul>
  </section>

  <!-- EXPERIENCE -->
  <section id="experience" class="card" aria-label="Relevant experience">
    <h2>Relevant experience</h2>
    <p class="muted" style="margin-top:0;">
      A track record of running high-visibility operations, delivering complex change, and protecting service credibility while work is underway.
    </p>

    <ul style="list-style:none; padding-left:0; margin:0;">
      <li style="margin-top:6px;">
        <strong>Centre Manager — Future Space (Oxford Innovation Space)</strong><br>
        <small class="muted">2022–Present · Bristol · Innovation centre operations and delivery</small>
        <ul>
          <li>Held end-to-end responsibility for operational, commercial, and community performance of a high-growth innovation centre supporting 60+ STEM businesses.</li>
          <li>Led delivery of a 10,000 sq ft expansion (labs and offices), navigating complex constraints across university stakeholders, external contractors, and operators.</li>
          <li>Improved occupancy, retention, and member experience through clearer operating standards, tighter delivery discipline, and targeted community programming.</li>
          <li>Built and managed senior stakeholder relationships across a large university, private operator, founders, and regional partners without erosion of trust.</li>
          <li>Recruited, developed, and retained a front-line operations team, balancing autonomy with accountability in a high-visibility environment.</li>
        </ul>
      </li>

      <li style="margin-top:14px;">
        <strong>Growth Hub Manager / Business Navigator</strong><br>
        <small class="muted">2021–2022 · SME growth, innovation support, stakeholder coordination</small>
        <ul>
          <li>Supported SMEs with growth planning, funding navigation, and access to innovation support across a fragmented regional ecosystem.</li>
          <li>Worked across public and private partners to align incentives, reduce duplication, and improve outcomes for businesses entering scale-up phases.</li>
          <li>Acted as a trusted intermediary between founders, delivery partners, and public-sector stakeholders.</li>
        </ul>
      </li>

      <li style="margin-top:14px;">
        <strong>Operations Manager — Hospitality</strong><br>
        <small class="muted">2019–2021 · Multi-site operations, compliance, revenue delivery</small>
        <ul>
          <li>Owned day-to-day operational delivery, safety, and customer experience in high-pressure, revenue-critical environments.</li>
          <li>Led teams through periods of significant disruption, maintaining standards while adapting operating models at pace.</li>
          <li>Delivered cost control, service consistency, and people leadership under sustained operational pressure.</li>
        </ul>
      </li>

      <li style="margin-top:14px;">
        <strong>Marketing Coordinator (B2B)</strong><br>
        <small class="muted">2017–2019 · Content, campaigns, and commercial support</small>
        <ul>
          <li>Delivered B2B marketing activity supporting lead generation, brand positioning, and commercial priorities.</li>
          <li>Worked closely with leadership teams to align messaging with revenue and customer acquisition goals.</li>
        </ul>
      </li>
    </ul>
  </section>

  <!-- PROJECTS -->
  <section id="projects" class="card" aria-label="Projects">
    <h2>Projects</h2>
    <ul>
      <li><strong>Innovation centre expansion delivery:</strong> planning, stakeholder management, operational readiness.</li>
      <li><strong>Community and engagement programming:</strong> events, partner activation, founder experience improvements.</li>
      <li><strong>Partnership and sponsorship development:</strong> value propositions, delivery, relationship management.</li>
      <li><strong>Operating cadence and standards:</strong> practical governance, accountability, and service consistency.</li>
    </ul>
  </section>

  <!-- CASE STUDY -->
  <section id="case-studies" class="card" aria-label="Case study">
    <h2>Case studies</h2>

    <article style="margin-top:10px;">
      <h3>Case study: Delivering a 10,000 sq ft expansion in a complex stakeholder environment</h3>
      <p class="muted" style="margin-top:0;">
        Scope: lab and office expansion · Multi-party delivery (university, operator, contractors, end users) · Operational readiness under real constraints
      </p>

      <p>
        <strong>For exec sponsors:</strong> a practical example of delivery in a multi-stakeholder environment,
        where operational readiness and credibility mattered as much as build completion.
      </p>

      <h4>Context</h4>
      <p>
        A significant expansion programme was required to increase capacity and support growth for a community of high-growth STEM businesses.
        The delivery environment was complex: multiple stakeholders, varying incentives, technical requirements, and high expectations for operational readiness.
      </p>

      <h4>The problem</h4>
      <ul>
        <li>Delivery risk was elevated by competing priorities, imperfect information, and shifting constraints typical of a live estate environment.</li>
        <li>Operational details mattered: power, access control, lab fit-out requirements, user readiness, and the credibility of the centre’s promise to customers.</li>
        <li>Stakeholder alignment required constant attention: decisions needed to land without damaging relationships or creating rework later.</li>
      </ul>

      <h4>My approach</h4>
      <ul>
        <li><strong>Defined “done” in operational terms:</strong> not just build completion, but readiness to support real businesses from day one.</li>
        <li><strong>Introduced practical delivery discipline:</strong> clear owners, decision points, risks/issues logged, and a cadence that forced progress.</li>
        <li><strong>Protected the customer experience:</strong> proactive comms with impacted businesses and a focus on continuity while works progressed.</li>
        <li><strong>Kept stakeholders aligned:</strong> translated technical and operational constraints into clear choices and consequences, so decisions were made.</li>
      </ul>

      <h4>Results</h4>
      <ul>
        <li>Expansion delivered and brought into operational use, enabling increased capacity for growing businesses.</li>
        <li>Key operational risks surfaced and addressed earlier than they otherwise would have been (fit-out details, access, usability constraints).</li>
        <li>Stakeholder relationships maintained through delivery pressure by using clarity, transparency, and a consistent operating cadence.</li>
      </ul>

      <p class="muted" style="margin-top:12px;">
        I can share a quantified version (occupancy impact, revenue contribution, time saved, customer outcomes) if useful.
      </p>
    </article>
  </section>

  <!-- WRITING -->
  <section id="writing" class="card" aria-label="Writing">
    <h2>Writing</h2>
    <p class="muted">Selected pieces (swap in your preferred links if you like).</p>
    <ul>
      <li><a href="https://www.linkedin.com/pulse/real-innovation-isnt-tech-its-network-tom-el-shawk-xmv7e" target="_blank" rel="noreferrer">The Real Innovation Isn’t in the Tech. It’s in the Network.</a></li>
      <li><a href="https://www.linkedin.com/pulse/when-life-happens-same-time-everything-else-tom-el-shawk-ojcne" target="_blank" rel="noreferrer">When Life Happens at the Same Time as Everything Else</a></li>
      <li><a href="https://www.linkedin.com/pulse/removing-distractions-tom-el-shawk-b8c1e" target="_blank" rel="noreferrer">Removing Distractions</a></li>
    </ul>
  </section>

  <!-- CONTACT -->
  <section id="contact" class="card" aria-label="Sponsor a conversation">
    <h2>Sponsor a conversation</h2>
    <p>
      If you’re sponsoring delivery in a complex environment and want a clear, outcome-led conversation, get in touch.
      I’m happy to share quantified results and a fuller case study pack.
    </p>

    <p class="muted" style="margin-top:6px;">
      Email: <a id="emailLink" href="mailto:orchalk@gmail.com">orchalk@gmail.com</a><br />
      LinkedIn: <a href="https://uk.linkedin.com/in/tom-el-shawk-9360a687" target="_blank" rel="noreferrer">uk.linkedin.com/in/tom-el-shawk</a>
    </p>

    <p class="muted" style="margin-top:12px;">This form opens your email client (no backend required).</p>

    <form id="contactForm" novalidate>
      <div class="form-row">
        <div>
          <label for="name">Name</label>
          <input id="name" name="name" autocomplete="name" placeholder="Your name" required />
        </div>
        <div>
          <label for="company">Company</label>
          <input id="company" name="company" autocomplete="organization" placeholder="Company" />
        </div>
      </div>

      <div class="form-row">
        <div>
          <label for="email">Email</label>
          <input id="email" name="email" type="email" autocomplete="email" placeholder="name@company.com" required />
        </div>
        <div>
          <label for="role">Subject</label>
          <input id="role" name="role" placeholder="Role / enquiry" />
        </div>
      </div>

      <div>
        <label for="message">Message</label>
        <textarea id="message" name="message" placeholder="What would you like to discuss?" required></textarea>
      </div>

      <button class="btn primary" type="submit">Send message</button>
      <div class="muted" id="formHint" role="status" aria-live="polite" style="margin-top:4px;"></div>
    </form>
  </section>

  <footer>
    <div>© <span id="year"></span> Tom El-Shawk</div>
    <div>Single-file site · Sponsor-focused · Built for executive scanning</div>
  </footer>

</div>

<script>
  document.getElementById("year").textContent = new Date().getFullYear();

  function toggleTheme(){
    const root = document.documentElement;
    const next = (root.dataset.theme === "light") ? "dark" : "light";
    root.dataset.theme = next;
    try { localStorage.setItem("tom_site_theme", next); } catch(e) {}
  }

  // Persist theme
  (function(){
    try {
      const saved = localStorage.getItem("tom_site_theme");
      if(saved) document.documentElement.dataset.theme = saved;
    } catch(e) {}
  })();

  // Contact form -> mailto
  (function(){
    const DEST_EMAIL = "orchalk@gmail.com";
    const emailLink = document.getElementById("emailLink");
    emailLink.textContent = DEST_EMAIL;
    emailLink.href = "mailto:" + DEST_EMAIL;

    const form = document.getElementById("contactForm");
    const hint = document.getElementById("formHint");

    const enc = (s) => encodeURIComponent((s || "").trim());

    form.addEventListener("submit", (e) => {
      e.preventDefault();

      const name = form.name.value.trim();
      const company = form.company.value.trim();
      const email = form.email.value.trim();
      const role = form.role.value.trim();
      const message = form.message.value.trim();

      if(!name || !email || !message){
        hint.textContent = "Please complete Name, Email, and Message.";
        hint.style.color = "var(--danger)";
        return;
      }

      const subject = role ? role : "Website enquiry";
      const body = [
        `Name: ${name}`,
        company ? `Company: ${company}` : null,
        `Email: ${email}`,
        "",
        message
      ].filter(Boolean).join("\n");

      window.location.href = `mailto:${enc(DEST_EMAIL)}?subject=${enc(subject)}&body=${enc(body)}`;
      hint.textContent = "Opening your email client…";
      hint.style.color = "var(--muted)";
    });
  })();
</script>

</body>
</html>
