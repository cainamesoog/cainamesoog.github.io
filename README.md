<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jay Wu's Portfolio</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg: #f9f9f7;
      --surface: #ffffff;
      --border: #e5e5e0;
      --text: #1a1a1a;
      --muted: #6b6b6b;
      --accent: #268a07;
      --accent-light: #eff6ff;
      --tag-bg: #f0f0ec;
      --radius: 10px;
      --shadow: 0 2px 12px rgba(0,0,0,0.06);
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    /* NAV */
    nav {
      position: sticky;
      top: 0;
      background: rgba(249,249,247,0.92);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
      z-index: 100;
    }
    .nav-inner {
      max-width: 960px;
      margin: 0 auto;
      padding: 0 24px;
      height: 56px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .nav-logo {
      font-weight: 700;
      font-size: 1rem;
      color: var(--text);
      text-decoration: none;
    }
    .nav-links {
      display: flex;
      gap: 28px;
      list-style: none;
    }
    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.9rem;
      transition: color 0.15s;
    }
    .nav-links a:hover { color: var(--text); }

    /* SECTIONS */
    section { padding: 80px 24px; }
    .container { max-width: 960px; margin: 0 auto; }

    /* HERO */
    #hero {
      min-height: calc(100vh - 56px);
      display: flex;
      align-items: center;
      padding: 60px 24px;
    }
    .hero-content { max-width: 640px; }
    .hero-eyebrow {
      font-size: 0.85rem;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 16px;
    }
    h1 {
      font-size: clamp(2.2rem, 5vw, 3.4rem);
      font-weight: 800;
      line-height: 1.15;
      margin-bottom: 20px;
      letter-spacing: -0.02em;
    }
    .hero-sub {
      font-size: 1.1rem;
      color: var(--muted);
      max-width: 500px;
      margin-bottom: 36px;
    }
    .hero-links {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
    }
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 10px 20px;
      border-radius: 8px;
      font-size: 0.9rem;
      font-weight: 600;
      text-decoration: none;
      transition: all 0.15s;
      cursor: pointer;
      border: none;
    }
    .btn-primary {
      background: var(--accent);
      color: #fff;
    }
    .btn-primary:hover { background: #1a6b05; }
    .btn-outline {
      background: transparent;
      color: var(--text);
      border: 1.5px solid var(--border);
    }
    .btn-outline:hover { border-color: #aaa; background: var(--surface); }

    /* SECTION HEADERS */
    .section-label {
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 8px;
    }
    h2 {
      font-size: 1.8rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 8px;
    }
    .section-sub {
      color: var(--muted);
      margin-bottom: 40px;
      font-size: 0.95rem;
    }

    /* PROJECTS */
    .project-tabs {
      display: flex;
      gap: 8px;
      margin-bottom: 32px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 0;
    }
    .tab-btn {
      padding: 10px 18px;
      border: none;
      background: none;
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--muted);
      cursor: pointer;
      border-bottom: 2.5px solid transparent;
      margin-bottom: -1px;
      transition: all 0.15s;
    }
    .tab-btn.active {
      color: var(--accent);
      border-bottom-color: var(--accent);
    }
    .tab-panel { display: none; }
    .tab-panel.active { display: block; }

    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 20px;
    }
    .project-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 24px;
      box-shadow: var(--shadow);
      transition: transform 0.15s, box-shadow 0.15s;
      display: flex;
      flex-direction: column;
    }
    .project-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 24px rgba(0,0,0,0.1);
    }
    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 10px;
    }
    .card-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--text);
    }
    .badge {
      font-size: 0.7rem;
      font-weight: 700;
      padding: 3px 8px;
      border-radius: 20px;
      white-space: nowrap;
    }
    .badge-done { background: #dcfce7; color: #15803d; }
    .badge-wip  { background: #fef9c3; color: #854d0e; }
    .badge-brainstorm { background: #f3e8ff; color: #7e22ce; }

    .card-desc {
      font-size: 0.875rem;
      color: var(--muted);
      flex: 1;
      margin-bottom: 16px;
    }
    .card-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: auto;
    }
    .tag {
      font-size: 0.72rem;
      font-weight: 600;
      background: var(--tag-bg);
      color: var(--muted);
      padding: 3px 8px;
      border-radius: 4px;
    }
    .card-date {
      font-size: 0.75rem;
      color: #aaa;
      margin-top: 12px;
    }

    /* ABOUT */
    #about { background: var(--surface); border-top: 1px solid var(--border); border-bottom: 1px solid var(--border); }
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 48px;
    }
    @media (max-width: 640px) { .about-grid { grid-template-columns: 1fr; } }
    .about-block h3 {
      font-size: 0.85rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--muted);
      margin-bottom: 16px;
    }
    .about-block p, .about-block li {
      font-size: 0.9rem;
      color: var(--text);
      margin-bottom: 6px;
    }
    .skills-group { margin-bottom: 14px; }
    .skills-group-label {
      font-size: 0.75rem;
      font-weight: 700;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.06em;
      margin-bottom: 6px;
    }
    .skills-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }
    .skill-pill {
      background: var(--tag-bg);
      color: var(--text);
      font-size: 0.78rem;
      font-weight: 500;
      padding: 4px 10px;
      border-radius: 6px;
    }

    /* EXPERIENCE */
    .exp-item { margin-bottom: 28px; }
    .exp-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      flex-wrap: wrap;
      gap: 4px;
      margin-bottom: 2px;
    }
    .exp-title { font-weight: 700; font-size: 0.95rem; }
    .exp-date { font-size: 0.8rem; color: var(--muted); }
    .exp-org { font-size: 0.85rem; color: var(--muted); margin-bottom: 6px; }
    .exp-bullets { padding-left: 16px; }
    .exp-bullets li { font-size: 0.85rem; color: var(--text); margin-bottom: 4px; }

    /* CONTACT */
    #contact { text-align: center; }
    .contact-links {
      display: flex;
      justify-content: center;
      gap: 16px;
      flex-wrap: wrap;
      margin-top: 28px;
    }

    /* FOOTER */
    footer {
      text-align: center;
      padding: 24px;
      font-size: 0.8rem;
      color: var(--muted);
      border-top: 1px solid var(--border);
    }

    /* SCROLL REVEAL */
    .reveal { opacity: 0; transform: translateY(20px); transition: opacity 0.5s, transform 0.5s; }
    .reveal.visible { opacity: 1; transform: none; }
  </style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-inner">
    <a class="nav-logo" href="#hero">Jia Jie Wu</a>
    <ul class="nav-links">
      <li><a href="#projects">Projects</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#experience">Experience</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </div>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="container">
    <div class="hero-content">
      <div class="hero-eyebrow">Software Developer & Game Designer</div>
      <h1>Hi, I'm Jia Jie (Jay) Wu!</h1>
      <p class="hero-sub">
        Honours CS graduate from Queen's University, specializing in Software Design.
        I build games, web apps, and tools with a focus on clean UX and accessible interfaces.
      </p>
      <div class="hero-links">
        <a class="btn btn-primary" href="#projects">View Projects</a>
        <a class="btn btn-outline" href="mailto:jjw.jaywu@gmail.com">Email Me</a>
        <a class="btn btn-outline" href="https://github.com/cainamesoog" target="_blank">GitHub</a>
        <a class="btn btn-outline" href="www.linkedin.com/in/jay-wu-932a0a24a" target="_blank">LinkedIn</a>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="container reveal">
    <div class="section-label">Work</div>
    <h2>Projects</h2>
    <p class="section-sub">Games I've shipped, apps I've built, and ideas in progress.</p>

    <div class="project-tabs">
      <button class="tab-btn active" onclick="switchTab('games', this)">🎮 Games</button>
      <button class="tab-btn" onclick="switchTab('apps', this)">💻 Apps</button>
    </div>

    <!-- GAMES TAB -->
    <div id="tab-games" class="tab-panel active">
      <div class="projects-grid">

        <div class="project-card">
          <div class="card-header">
            <div class="card-title">Witch Way</div>
            <span class="badge badge-done">Complete</span>
          </div>
          <p class="card-desc">3D maze chase and puzzle adventure game built solo in Unity. Features enemy AI with a Finite State Machine and NavMesh pathfinding, custom level design, and progression pacing.</p>
          <div class="card-tags">
            <span class="tag">Unity</span><span class="tag">C#</span><span class="tag">AI/FSM</span><span class="tag">NavMesh</span><span class="tag">3D</span>
          </div>
          <div class="card-date">Sep 2025 – Dec 2025</div>
        </div>

        <div class="project-card">
          <div class="card-header">
            <div class="card-title">Haunted Hurdles</div>
            <span class="badge badge-done">Complete</span>
          </div>
          <p class="card-desc">2D platformer game built in Unity with a focus on sprite animations, intuitive controls, and visual feedback. Contributed to design and programming as part of a team.</p>
          <div class="card-tags">
            <span class="tag">Unity</span><span class="tag">C#</span><span class="tag">2D</span><span class="tag">Platformer</span>
          </div>
          <div class="card-date">Jan 2024 – Apr 2024</div>
        </div>

        <div class="project-card">
          <div class="card-header">
            <div class="card-title">Mississippi Stud Roguelike</div>
            <span class="badge badge-wip">In Progress</span>
          </div>
          <p class="card-desc">A roguelike card game built around the rules of Mississippi Stud poker. Featuring progression mechanics, risk/reward decision-making, and replayability through procedural elements.</p>
          <div class="card-tags">
            <span class="tag">Roguelike</span><span class="tag">Card Game</span><span class="tag">In Development</span>
          </div>
          <div class="card-date">2025 – Present</div>
        </div>

        <div class="project-card">
          <div class="card-header">
            <div class="card-title">Party Minesweeper</div>
            <span class="badge badge-brainstorm">Concept</span>
          </div>
          <p class="card-desc">Minesweeper meets Exploding Kittens. A multiplayer twist on classic Minesweeper for 2-4 players where players draw and play cards every round until only one player is left standing.</p>
          <div class="card-tags">
            <span class="tag">Multiplayer</span><span class="tag">Game Design</span><span class="tag">Concept</span>
          </div>
          <div class="card-date">2026 – Present</div>
        </div>

      </div>
    </div>

    <!-- APPS TAB -->
    <div id="tab-apps" class="tab-panel">
      <div class="projects-grid">

        <div class="project-card">
          <div class="card-header">
            <div class="card-title">Inclusive Exercise Program Builder</div>
            <span class="badge badge-done">Capstone</span>
          </div>
          <p class="card-desc">Production web app for Queen's University's DIPA program, built with a real kinesiologist and client stakeholders. Led frontend development with full AODA/WCAG 2.0 AA accessibility compliance across four user role views.</p>
          <div class="card-tags">
            <span class="tag">HTML/CSS</span><span class="tag">Accessibility</span><span class="tag">WCAG 2.0</span><span class="tag">Team Project</span>
          </div>
          <div class="card-date">Sep 2025 – Apr 2026</div>
        </div>

        <div class="project-card">
          <div class="card-header">
            <div class="card-title">Homeowner & Rental Client Web App</div>
            <span class="badge badge-done">Complete</span>
          </div>
          <p class="card-desc">Rental listing web application built in an Agile team. Focused on backend services in Python with Firebase integration, responsive design, and streamlined user workflows.</p>
          <div class="card-tags">
            <span class="tag">Python</span><span class="tag">Firebase</span><span class="tag">Agile</span><span class="tag">Responsive Design</span>
          </div>
          <div class="card-date">Jan 2025 – Apr 2025</div>
        </div>

      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="container reveal">
    <div class="section-label">Background</div>
    <h2>About Me</h2>
    <p class="section-sub">Queen's University graduate with a 4.15 GPA and a passion for game design and accessible software.</p>
    <div class="about-grid">
      <div class="about-block">
        <h3>Education</h3>
        <p><strong>Queen's University</strong> — Sep 2022 – Jun 2026</p>
        <p style="margin-bottom:8px;color:var(--muted);font-size:0.85rem;">Honours Bachelor of Computing, Software Design Specialization<br>4.15 GPA · Dean's Honour List · Principal's Scholarship</p>
        <p style="font-size:0.82rem;color:var(--muted);">Relevant courses: Game Design, Game Architecture, Game Development, Operating Systems, Data Structures, Algorithms, HCI</p>
      </div>
      <div class="about-block">
        <h3>Technical Skills</h3>
        <div class="skills-group">
          <div class="skills-group-label">Languages</div>
          <div class="skills-pills">
            <span class="skill-pill">Java</span><span class="skill-pill">Python</span><span class="skill-pill">C#</span><span class="skill-pill">C++</span><span class="skill-pill">C</span><span class="skill-pill">JavaScript</span><span class="skill-pill">HTML/CSS</span><span class="skill-pill">Bash</span><span class="skill-pill">PHP</span><span class="skill-pill">Haskell</span>
          </div>
        </div>
        <div class="skills-group">
          <div class="skills-group-label">Tools & Platforms</div>
          <div class="skills-pills">
            <span class="skill-pill">Unity</span><span class="skill-pill">Blender</span><span class="skill-pill">Figma</span><span class="skill-pill">GitHub</span><span class="skill-pill">Azure</span><span class="skill-pill">Firebase</span><span class="skill-pill">MongoDB</span><span class="skill-pill">SQL</span><span class="skill-pill">Jira</span>
          </div>
        </div>
        <div class="skills-group">
          <div class="skills-group-label">Concepts</div>
          <div class="skills-pills">
            <span class="skill-pill">Game Design</span><span class="skill-pill">UI/UX</span><span class="skill-pill">Accessibility</span><span class="skill-pill">Agile</span><span class="skill-pill">OOP</span><span class="skill-pill">FSM</span><span class="skill-pill">Software Testing</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="container reveal">
    <div class="section-label">Career</div>
    <h2>Experience</h2>
    <p class="section-sub">Where I've worked and what I've done.</p>

    <div class="exp-item">
      <div class="exp-header">
        <span class="exp-title">Teaching Assistant — System Level Programming</span>
        <span class="exp-date">Sep 2024 – Dec 2024</span>
      </div>
      <div class="exp-org">Queen's University</div>
      <ul class="exp-bullets">
        <li>Marked assignments for 100+ students covering memory management, processes, and file I/O in C and Bash.</li>
        <li>Held weekly office hours to support understanding of systems-level programming concepts.</li>
      </ul>
    </div>

    <div class="exp-item">
      <div class="exp-header">
        <span class="exp-title">Delivery & Furniture Assembly Technician</span>
        <span class="exp-date">Summers 2022 – 2025</span>
      </div>
      <div class="exp-org">Aidest (contracted for Canadian Tire)</div>
      <ul class="exp-bullets">
        <li>Performed deliveries and on-site furniture assembly for residential clients over four consecutive summers.</li>
        <li>Managed time-sensitive routes independently with a professional client-facing presence.</li>
      </ul>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="container reveal">
    <div class="section-label">Get in Touch</div>
    <h2>Let's Connect</h2>
    <p class="section-sub" style="margin:0 auto;max-width:440px;">I'm currently looking for full-time CS roles. If you have an opportunity or just want to chat, feel free to reach out.</p>
    <div class="contact-links">
      <a class="btn btn-primary" href="mailto:jjw.jaywu@gmail.com">jjw.jaywu@gmail.com</a>
      <a class="btn btn-outline" href="https://github.com/cainamesoog" target="_blank">GitHub</a>
      <a class="btn btn-outline" href="www.linkedin.com/in/jay-wu-932a0a24a" target="_blank">LinkedIn</a>
    </div>
  </div>
</section>

<footer>
  Built by Jay Wu · 2026
</footer>

<script>
  // Tab switching
  function switchTab(tab, btn) {
    document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById('tab-' + tab).classList.add('active');
    btn.classList.add('active');
  }

  // Scroll reveal
  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
  }, { threshold: 0.1 });
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
</script>

</body>
</html>
