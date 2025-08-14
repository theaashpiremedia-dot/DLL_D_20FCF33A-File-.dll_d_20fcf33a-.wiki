Welcome to the DLL_D_20FCF33A-File-.dll_d_20fcf33a- wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>The Aashpire Media — Portfolio</title>
  <meta name="description" content="The Aashpire Media — 360° creative & digital growth partner. Social media marketing, content, performance, SEO, web design, production, celebrity shoots & PR." />
  <style>
    :root {
      --blue: #1F3B5B;
      --cream: #F5F2E6;
      --ink: #101317;
      --muted: #5C6B7A;
      --card: #ffffff;
      --accent: #E8DCC2;
      --radius: 18px;
      --shadow: 0 10px 30px rgba(0,0,0,.08);
      --transition: 0.5s cubic-bezier(.4,0,.2,1);
    }

    html, body {
      margin: 0;
      font-family: "Segoe UI", Arial, Helvetica, sans-serif;
      color: var(--ink);
      background: var(--cream);
      scroll-behavior: smooth;
    }

    /* Animations */
    .fade-in {
      opacity: 0;
      transform: translateY(30px);
      animation: fadeInUp .9s var(--transition) forwards;
    }
    @keyframes fadeInUp {
      to { opacity: 1; transform: translateY(0);}
    }
    .slide-in {
      opacity: 0;
      transform: translateX(-40px);
      animation: slideIn .7s var(--transition) forwards;
    }
    @keyframes slideIn {
      to { opacity: 1; transform: translateX(0);}
    }
    .cta, .contact-btn {
      transition: box-shadow .2s, transform .2s;
    }
    .cta:hover, .contact-btn:hover {
      box-shadow: 0 6px 18px #1f3b5b33;
      transform: scale(1.05);
      background: var(--accent);
      color: var(--blue);
    }

    .nav {
      position: sticky; top: 0; z-index: 1000;
      display: flex; align-items: center; justify-content: space-between;
      padding: 16px 28px; background: rgba(31,59,91,.92); backdrop-filter: blur(6px);
      border-bottom: 1px solid rgba(255,255,255,.08);
    }
    .brand { display:flex; align-items:center; gap:12px; color:#fff; text-decoration:none; }
    .brand img { width:40px; height:40px; border-radius:10px; }
    .brand span { font-weight:700; letter-spacing:.4px; }
    .nav a.link { color:#fff; text-decoration:none; margin:0 10px; opacity:.9 }
    .nav a.link:hover { opacity:1; }
    .cta {
      background:#fff; color: var(--blue); padding:10px 14px; border-radius: 999px; font-weight:600; text-decoration:none;
      box-shadow: var(--shadow);
    }
    .contact-btn {
      display: inline-block;
      margin: 7px 7px 0 0;
      padding: 10px 20px;
      border-radius: 999px;
      font-weight: 600;
      background: var(--blue);
      color: #fff;
      border: none;
      cursor: pointer;
      box-shadow: var(--shadow);
      font-size: 17px;
      text-decoration: none;
    }

    .hero {
      background: linear-gradient(120deg, var(--blue), #243f66 65%);
      color:#fff; padding: 80px 28px;
    }
    .hero-inner { max-width:1100px; margin:0 auto; display:grid; grid-template-columns: 1.15fr .85fr; gap:36px; align-items:center; }
    .hero-card {
      background: rgba(255,255,255,.06);
      border: 1px solid rgba(255,255,255,.12);
      padding: 26px; border-radius: var(--radius);
    }
    .hero h1 { font-size:42px; line-height:1.14; margin:0 0 10px }
    .hero p { font-size:18px; opacity:.95 }
    .badge { display:inline-block; background: #ffffff; color: var(--blue); font-weight:700; padding:6px 12px; border-radius: 999px; margin-bottom:12px; }

    section { padding: 70px 28px; }
    .container { max-width:1100px; margin:0 auto; }

    .grid {
      display:grid; grid-template-columns: repeat(3,1fr); gap:20px;
    }
    @media (max-width: 960px) { .hero-inner { grid-template-columns:1fr; } .grid { grid-template-columns:1fr 1fr; } }
    @media (max-width: 640px) { .grid { grid-template-columns:1fr; } }

    .card {
      background: var(--card);
      border-radius: var(--radius);
      border: 1px solid rgba(16,19,23,.06);
      box-shadow: var(--shadow);
      padding: 18px;
      transition: box-shadow .2s, transform .2s;
      opacity: 0;
      transform: translateY(40px);
      animation: fadeInUp .8s var(--transition) forwards;
    }
    .card h3 { margin:10px 0 8px; }
    .card p { color: var(--muted); margin:0; }

    .section-title { font-size:28px; margin:0 0 18px; color: var(--blue); }
    .subtle { color: var(--muted); }
  </style>
  <script>
    // Animate cards and sections on scroll
    document.addEventListener("DOMContentLoaded", function () {
      function animateOnView(selector, className) {
        const els = document.querySelectorAll(selector);
        const observer = new IntersectionObserver(entries => {
          entries.forEach(entry => {
            if (entry.isIntersecting) entry.target.classList.add(className);
          });
        }, { threshold: 0.2 });
        els.forEach(el => observer.observe(el));
      }
      animateOnView('.fade-in', 'fade-in');
      animateOnView('.slide-in', 'slide-in');
      animateOnView('.card', 'fade-in');
    });
    // WhatsApp click
    function openWhatsApp() {
      window.open('https://wa.me/919594566395', '_blank');
    }
    // Email click
    function openEmail() {
      window.location.href = 'mailto:theaashpiremedia@gmail.com';
    }
  </script>
</head>
<body>

  <nav class="nav">
    <a class="brand" href="#top">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAABDgAAAQ4CAYAAADsEGyPAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAExmlUWHRYTUw6Y29tLmFkb2JlLnhtcAAAAAAAPD94cGFja2V0IGJlZ2luPSfvu78nIGlkPSdXNU0wTXBDZWhpSHpyZVN6TlRjemtjOWQnPz4KPHg6eG1wbWV0YSB4bWxuczp4PSdhZG9iZTpuczptZXRhLyc+CjxyZGY6UkRGIHhtbG5zOnJkZj0naHR0cDovL3d3dy53My5vcmcvMTk5OS8wMi8yMi1yZGYtc3ludGF4LW5zIyc+CgogPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9JycKICB4bWxuczpBdHRyaWI9J2h0dHA6Ly9ucy5hdHRyaWJ1dGlvbi5jb20vYWRzLzEuMC8nPgogIDxBdHRyaWI6QWRzPgogICA8cmRmOlNlcT4KICAgIDxyZGY6bGkgcmRmOnBhcnNlVHlwZT0nUmVzb3VyY2UnPgogICAgIDxBdHRyaWI6Q3JlYXRlZD4yMDI1LTA0LTE1PC9BdHRyaWI6Q3JlYXRlZD4KICAgICA8QXR0cmliOkV4dElkPjNmYTA0ZmEyLTUzNmItNDliMy04ZWZhLTA1MTk3MjQxMDg2MzwvQXR0cmliOkV4dElkPgogICAgIDxBdHRyaWI6RmJJZD41MjUyNjU5MTQxNzk1ODA8L0F0dHJpYjpGYklkPgogICAgIDxBdHRyaWI6VG91Y2hUeXBlPjI8L0F0dHJpYjpUb3VjaFR5cGU+CiAgICA8L3JkZjpsaT4KICAgPC9yZGY6U2VxPgogIDwvQXR0cmliOkFkcz4KIDwvcmRmOkRlc2NyaXB0aW9uPgoKIDxyZGY6RGVzY3JpcHRpb24gcmRmOmFib3V0PScnCiAgeG1sbnM6ZGM9J2h0dHA6Ly9wdXJsLm9yZy9kYy9lbGVtZW50cy8xLjEvJz4KICA8ZGM6dGl0bGU+CiAgIDxyZGY6QWx0PgogICAgPHJkZjpsaSB4bWw6bGFuZz0neC1kZWZhdWx0Jz5BZGQgYSBoZWFkaW5nIC0gMjwvcmRmOmxpPgogICA8L3JkZjpBbHQ+CiAgPC9kYzp0aXRsZT4KIDwvcmRmOkRlc2NyaXB0aW9uPgoKIDxyZGY6RGVzY3JpcHRpb24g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" alt="The Aashpire Media logo" />
      <span>The Aashpire Media</span>
    </a>
    <div>
      <a class="link" href="#services">Services</a>
      <a class="link" href="#about">About</a>
      <a class="link" href="#portfolio">Portfolio</a>
      <a class="link" href="#contact">Contact</a>
      <a class="cta" href="https://www.instagram.com/theaashpiremedia?igsh=MTM1M3JqeTgxbWlmOA==" target="_blank" rel="noopener">Instagram</a>
      <a class="contact-btn" href="javascript:void(0);" onclick="openWhatsApp()" title="Chat on WhatsApp">WhatsApp</a>
      <a class="contact-btn" href="javascript:void(0);" onclick="openEmail()" title="Send Email">Email</a>
    </div>
  </nav>

  <header id="top" class="hero fade-in">
    <div class="hero-inner">
      <div>
        <span class="badge">Since 2023 • 2+ Years</span>
        <h1>Your 360° Creative & Digital Growth Partner</h1>
        <p>We build brands that stick, click, and sell — through strategy, storytelling, and full-funnel performance.</p>
        <div class="hero-card">
          <strong>Quick Highlights</strong>
          <ul>
            <li>Social-first creative that converts</li>
            <li>Performance marketing with ROI focus</li>
            <li>Celebrity shoots & PR amplification</li>
            <li>Websites, content, production & more</li>
          </ul>
        </div>
      </div>
      <div class="card">
        <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAABDgAAAQ4CAYAAADsEGyPAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAExmlUWHRYTUw6Y29tLmFkb2JlLnhtcAAAAAAAPD94cGFja2V0IGJlZ2luPSfvu78nIGlkPSdXNU0wTXBDZWhpSHpyZVN6TlRjemtjOWQnPz4KPHg6eG1wbWV0YSB4bWxuczp4PSdhZG9iZTpuczptZXRhLyc+CjxyZGY6UkRGIHhtbG5zOnJkZj0naHR0cDovL3d3dy53My5vcmcvMTk5OS8wMi8yMi1yZGYtc3ludGF4LW5zIyc+CgogPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9JycKICB4bWxuczpBdHRyaWI9J2h0dHA6Ly9ucy5hdHRyaWJ1dGlvbi5jb20vYWRzLzEuMC8nPgogIDxBdHRyaWI6QWRzPgogICA8cmRmOlNlcT4KICAgIDxyZGY6bGkgcmRmOnBhcnNlVHlwZT0nUmVzb3VyY2UnPgogICAgIDxBdHRyaWI6Q3JlYXRlZD4yMDI1LTA0LTE1PC9BdHRyaWI6Q3JlYXRlZD4KICAgICA8QXR0cmliOkV4dElkPjNmYTA0ZmEyLTUzNmItNDliMy04ZWZhLTA1MTk3MjQxMDg2MzwvQXR0cmliOkV4dElkPgogICAgIDxBdHRyaWI6RmJJZD41MjUyNjU5MTQxNzk1ODA8L0F0dHJpYjpGYklkPgogICAgIDxBdHRyaWI6VG91Y2hUeXBlPjI8L0F0dHJpYjpUb3VjaFR5cGU+CiAgICA8L3JkZjpsaT4KICAgPC9yZGY6U2VxPgogIDwvQXR0cmliOkFkcz4KIDwvcmRmOkRlc2NyaXB0aW9uPgoKIDxyZGY6RGVzY3JpcHRpb24gcmRmOmFib3V0PScnCiAgeG1sbnM6ZGM9J2h0dHA6Ly9wdXJsLm9yZy9kYy9lbGVtZW50cy8xLjEvJz4KICA8ZGM6dGl0bGU+CiAgIDxyZGY6QWx0PgogICAgPHJkZjpsaSB4bWw6bGFuZz0neC1kZWZhdWx0Jz5BZGQgYSBoZWFkaW5nIC0gMjwvcmRmOmxpPgogICA8L3JkZjpBbHQ+CiAgPC9kYzp0aXRsZT4KIDwvcmRmOkRlc2NyaXB0aW9uPgoKIDxyZGY6RGVzY3JpcHRpb24gcmRmOmFib3V0PScnCiAgeG1sbnM6cGRmPSdodHRwOi8vbnMuYWRvYmUuY29tL3BkZi8xLjMvJz4KICA8cGRmOkF1dGhvcj5OSUtISUwgR0FKUkE8L3BkZjpBdXRob3I+CiA8L3JkZjpEZXNjcmlwdGlvbj4KCiA8cmRmOkRlc2NyaXB0aW9uIHJkZjphYm91dD0nJwogIHhtbG5zOnhtcD0naHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wLyc+CiAgPHhtcDpDcmVhdG9yVG9vbD5DYW52YSAoUmVuZGVyZXIpIGRvYz1EQUdrdE9yWEl6NCB1c2VyPVVBRUhmSE9sYUZJIGJyYW5kPU5JS0hJTCBHQUpSQSYjMzk7cyBDbGFzcyB0ZW1wbGF0ZT08L3htcDpDcmVhdG9yVG9vbD4KIDwvcmRmOkRlc2NyaXB0aW9uPgo8L3JkZjpSREY+CjwveDp4bXBtZXRhPgo8P3hwYWNrZXQgZW5kPSdyJz8+EyRkhgAAndRJREFUeJzs2EENwCAAwMAxH3hBDf4dMBF7kCZ3CvrumGufBwAAACDsvR0AAAAA8JfBAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOR9AAAA//..." alt="Logo" style="width:100%; border-radius:14px;" />
      </div>
    </div>
  </header>

  <section id="services" class="fade-in">
    <div class="container">
      <h2 class="section-title">Our 360° Services</h2>
      <p class="subtle">End-to-end growth under one roof — creative, media, and production.</p>
      <div class="grid">
        <!-- Service cards are animated on scroll -->
        <div class="card"><h3>Social Media Marketing</h3><p>Strategy, calendars, community, and ad campaigns across Instagram, Facebook, LinkedIn, and YouTube.</p></div>
        <div class="card"><h3>Content Creation</h3><p>Scroll-stopping photos, reels, and brand videos that spark attention and trust.</p></div>
        <div class="card"><h3>Performance Marketing</h3><p>ROI-focused campaigns on Google, Meta & more — targeting, testing, and scaling.</p></div>
        <div class="card"><h3>Google SEO & Ads</h3><p>Technical + on-page SEO and PPC to rank higher and capture high-intent traffic.</p></div>
        <div class="card"><h3>Web Design & Development</h3><p>Modern, responsive sites built to convert — fast, secure, and easy to manage.</p></div>
        <div class="card"><h3>Product & Brand Shoots</h3><p>Studio and lifestyle shoots for catalogs, e‑commerce, and campaigns.</p></div>
        <div class="card"><h3>Podcast Production</h3><p>Concept, scripting, recording, editing, and publishing to major platforms.</p></div>
        <div class="card"><h3>Influencer Marketing</h3><p>Right creators, right audience — authentic collabs that drive results.</p></div>
        <div class="card"><h3>Celebrity Shoots & PR</h3><p>Exclusive shoots and media coverage to elevate brand presence and credibility.</p></div>
        <div class="card"><h3>Full‑Scale Production</h3><p>From storyboard to screen — TVCs, brand films, and social assets delivered end‑to‑end.</p></div>
      </div>
    </div>
  </section>

  <section id="about" class="fade-in">
    <div class="container">
      <h2 class="section-title">About The Aashpire Media</h2>
      <p><strong>Founder:</strong> Nikhil Gajra • <strong>Experience:</strong> 2+ years building high‑impact brand ecosystems.</p>
      <p class="subtle">We partner closely with clients to craft strategy, produce standout creative, and drive measurable growth across the funnel.</p>
      <div class="card">
        <strong>Why Choose Us</strong>
        <ul>
          <li>360° services under one roof</li>
          <li>Creative + data-driven execution</li>
          <li>Transparent communication & support</li>
        </ul>
      </div>
    </div>
  </section>

  <section id="portfolio" class="fade-in">
    <div class="container">
      <h2 class="section-title">Work Highlights</h2>
      <p class="subtle">Share your links and assets — we’ll attach them here (case studies, shoots, and campaigns).</p>
      <div class="grid">
        <div class="card"><h3>Celebrity Shoot</h3><p>High‑gloss production with press coverage.</p></div>
        <div class="card"><h3>Brand Launch</h3><p>Full funnel: strategy, content, performance, and PR.</p></div>
        <div class="card"><h3>E‑commerce Growth</h3><p>SEO + ads + CRO for measurable revenue lift.</p></div>
      </div>
    </div>
  </section>

  <section id="contact" class="fade-in">
    <div class="container">
      <h2 class="section-title">Contact</h2>
      <div class="card">
        <p><strong>Phone:</strong> <a href="tel:+919594566395">+91 95945 66395</a></p>
        <p><strong>Email:</strong> <a href="mailto:theaashpiremedia@gmail.com">theaashpiremedia@gmail.com</a></p>
        <p><strong>Instagram:</strong> <a href="https://www.instagram.com/theaashpiremedia?igsh=MTM1M3JqeTgxbWlmOA==" target="_blank" rel="noopener">@theaashpiremedia</a></p>
        <a class="contact-btn" href="javascript:void(0);" onclick="openWhatsApp()" title="Chat on WhatsApp">WhatsApp</a>
        <a class="contact-btn" href="javascript:void(0);" onclick="openEmail()" title="Send Email">Email</a>
      </div>
    </div>
  </section>

  <footer style="background:#1F3B5B; color:#fff; padding:36px 28px;">
    <div style="max-width:1100px; margin:0 auto; display:flex; align-items:center; justify-content:space-between;">
      <div style="display:flex; align-items:center; gap:12px;">
        <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAABDgAAAQ4CAYAAADsEGyPAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAExmlUWHRYTUw6Y29tLmFkb2JlLnhtcAAAAAAAPD94cGFja2V0IGJlZ2luPSfvu78nIGlkPSdXNU0wTXBDZWhpSHpyZVN6TlRjemtjOWQnPz4KPHg6eG1wbWV0YSB4bWxuczp4PSdhZG9iZTpuczptZXRhLyc+CjxyZGY6UkRGIHhtbG5zOnJkZj0naHR0cDovL3d3dy53My5vcmcvMTk5OS8wMi8yMi1yZGYtc3ludGF4LW5zIyc+CgogPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9JycKICB4bWxuczpBdHRyaWI9J2h0dHA6Ly9ucy5hdHRyaWJ1dGlvbi5jb20vYWRzLzEuMC8nPgogIDxBdHRyaWI6QWRzPgogICA8cmRmOlNlcT4KICAgIDxyZGY6bGkgcmRmOnBhcnNlVHlwZT0nUmVzb3VyY2UnPgogICAgIDxBdHRyaWI6Q3JlYXRlZD4yMDI1LTA0LTE1PC9BdHRyaWI6Q3JlYXRlZD4KICAgICA8QXR0cmliOkV4dElkPjNmYTA0ZmEyLTUzNmItNDliMy04ZWZhLTA1MTk3MjQxMDg2MzwvQXR0cmliOkV4dElkPgogICAgIDxBdHRyaWI6RmJJZD41MjUyNjU5MTQxNzk1ODA8L0F0dHJpYjpGYklkPgogICAgIDxBdHRyaWI6VG91Y2hUeXBlPjI8L0F0dHJpYjpUb3VjaFR5cGU+CiAgICA8L3JkZjpsaT4KICAgPC9yZGY6U2VxPgogIDwvQXR0cmliOkFkcz4KIDwvcmRmOkRlc2NyaXB0aW9uPgoKIDxyZGY6RGVzY3JpcHRpb24gcmRmOmFib3V0PScnCiAgeG1sbnM6ZGM9J2h0dHA6Ly9wdXJsLm9yZy9kYy9lbGVtZW50cy8xLjEvJz4KICA8ZGM6dGl0bGU+CiAgIDxyZGY6QWx0PgogICAgPHJkZjpsaSB4bWw6bGFuZz0neC1kZWZhdWx0Jz5BZGQgYSBoZWFkaW5nIC0gMjwvcmRmOmxpPgogICA8L3JkZjpBbHQ+CiAgPC9kYzp0aXRsZT4KIDwvcmRmOkRlc2NyaXB0aW9uPgoKIDxyZGY6RGVzY3JpcHRpb24gcmRmOmFib3V0PScnCiAgeG1sbnM6cGRmPSdodHRwOi8vbnMuYWRvYmUuY29tL3BkZi8xLjMvJz4KICA8cGRmOkF1dGhvcj5OSUtISUwgR0FKUkE8L3BkZjpBdXRob3I+CiA8L3JkZjpEZXNjcmlwdGlvbj4KCiA8cmRmOkRlc2NyaXB0aW9uIHJkZjphYm91dD0nJwogIHhtbG5zOnhtcD0naHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wLyc+CiAgPHhtcDpDcmVhdG9yVG9vbD5DYW52YSAoUmVuZGVyZXIpIGRvYz1EQUdrdE9yWEl6NCB1c2VyPVVBRUhmSE9sYUZJIGJyYW5kPU5JS0hJTCBHQUpSQSYjMzk7cyBDbGFzcyB0ZW1wbGF0ZT08L3htcDpDcmVhdG9yVG9vbD4KIDwvcmRmOkRlc2NyaXB0aW9uPgo8L3JkZjpSREY+CjwveDp4bXBtZXRhPgo8P3hwYWNrZXQgZW5kPSdyJz8+EyRkhgAAndRJREFUeJzs2EENwCAAwMAxH3hBDf4dMBF7kCZ3CvrumGufBwAAACDsvR0AAAAA8JfBAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOQZHAAAAECewQEAAADkGRwAAABAnsEBAAAA5BkcAAAAQJ7BAQAAAOR9AAAA//..." alt="Logo" style="width:40px; height:40px; border-radius:10px;" />
        <strong>The Aashpire Media</strong>
      </div>
      <div>© 2025 The Aashpire Media • All rights reserved</div>
    </div>
  </footer>

</body>
</html>