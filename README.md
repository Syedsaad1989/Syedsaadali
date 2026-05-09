<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Syed Saad Ali — Data Science & IT</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<style>
:root{
  --lime:#C8F135;
  --coral:#FF5C3A;
  --sky:#38BDF8;
  --violet:#A78BFA;
  --bg:#0C0C0E;
  --card:#141416;
  --border:#222226;
  --text:#F0EDE8;
  --muted:#888;
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:'DM Sans',sans-serif;font-size:16px;overflow-x:hidden}

/* Noise overlay */
body::before{content:'';position:fixed;inset:0;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");pointer-events:none;z-index:999;opacity:.4}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:100;padding:1.2rem 2.5rem;display:flex;justify-content:space-between;align-items:center;backdrop-filter:blur(20px);background:rgba(12,12,14,.7);border-bottom:1px solid var(--border)}
.nav-logo{font-family:'Syne',sans-serif;font-weight:800;font-size:1.1rem;letter-spacing:-.02em}
.nav-logo span{color:var(--lime)}
.nav-links{display:flex;gap:2rem;list-style:none}
.nav-links a{color:var(--muted);text-decoration:none;font-size:.9rem;transition:color .2s}
.nav-links a:hover{color:var(--lime)}
.nav-cta{background:var(--lime);color:#0C0C0E;padding:.5rem 1.2rem;border-radius:100px;font-size:.85rem;font-weight:500;text-decoration:none;transition:transform .2s,opacity .2s}
.nav-cta:hover{transform:scale(1.05)}

/* HERO */
.hero{min-height:100vh;display:flex;flex-direction:column;justify-content:center;padding:8rem 2.5rem 4rem;position:relative;overflow:hidden}
.hero-blob{position:absolute;width:600px;height:600px;border-radius:50%;background:radial-gradient(circle,rgba(200,241,53,.12) 0%,transparent 70%);top:-100px;right:-100px;pointer-events:none}
.hero-blob2{position:absolute;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(56,189,248,.1) 0%,transparent 70%);bottom:0;left:-80px;pointer-events:none}
.hero-tag{display:inline-flex;align-items:center;gap:.5rem;background:rgba(200,241,53,.1);border:1px solid rgba(200,241,53,.25);border-radius:100px;padding:.35rem .9rem;font-size:.8rem;color:var(--lime);margin-bottom:2rem;animation:fadeUp .8s ease both}
.hero-tag::before{content:'';width:7px;height:7px;border-radius:50%;background:var(--lime);animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.3}}
.hero h1{font-family:'Syne',sans-serif;font-size:clamp(3rem,8vw,6.5rem);font-weight:800;line-height:.95;letter-spacing:-.03em;margin-bottom:1.5rem;animation:fadeUp .8s .1s ease both}
.hero h1 .line2{color:var(--lime)}
.hero h1 .line3{-webkit-text-stroke:1px var(--text);color:transparent}
.hero-sub{max-width:480px;color:var(--muted);line-height:1.7;margin-bottom:2.5rem;animation:fadeUp .8s .2s ease both;font-size:1.05rem}
.hero-btns{display:flex;gap:1rem;flex-wrap:wrap;animation:fadeUp .8s .3s ease both}
.btn-primary{background:var(--lime);color:#0C0C0E;padding:.8rem 1.8rem;border-radius:100px;text-decoration:none;font-weight:500;font-size:.95rem;transition:transform .2s}
.btn-primary:hover{transform:translateY(-2px)}
.btn-outline{border:1px solid var(--border);color:var(--text);padding:.8rem 1.8rem;border-radius:100px;text-decoration:none;font-size:.95rem;transition:border-color .2s,color .2s}
.btn-outline:hover{border-color:var(--lime);color:var(--lime)}
.hero-stats{display:flex;gap:3rem;margin-top:4rem;animation:fadeUp .8s .4s ease both}
.stat-num{font-family:'Syne',sans-serif;font-size:2.2rem;font-weight:800;color:var(--lime)}
.stat-label{font-size:.8rem;color:var(--muted);margin-top:.1rem}
@keyframes fadeUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:translateY(0)}}

/* MARQUEE */
.marquee-wrap{border-top:1px solid var(--border);border-bottom:1px solid var(--border);padding:.9rem 0;overflow:hidden;background:rgba(200,241,53,.03)}
.marquee-track{display:flex;gap:2rem;width:max-content;animation:marquee 25s linear infinite}
.marquee-track:hover{animation-play-state:paused}
@keyframes marquee{from{transform:translateX(0)}to{transform:translateX(-50%)}}
.marquee-item{font-family:'Syne',sans-serif;font-size:.85rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);white-space:nowrap;display:flex;align-items:center;gap:.75rem}
.marquee-dot{width:5px;height:5px;border-radius:50%;background:var(--lime)}

/* SECTION COMMON */
section{padding:6rem 2.5rem}
.section-label{font-size:.75rem;font-weight:500;letter-spacing:.14em;text-transform:uppercase;color:var(--lime);margin-bottom:1rem}
.section-title{font-family:'Syne',sans-serif;font-size:clamp(2rem,4vw,3rem);font-weight:800;letter-spacing:-.02em;margin-bottom:.75rem}

/* ABOUT */
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:start;max-width:1100px;margin:0 auto}
.about-text p{color:var(--muted);line-height:1.8;margin-bottom:1rem}
.about-text p strong{color:var(--text)}
.about-cards{display:flex;flex-direction:column;gap:1rem}
.about-card{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:1.25rem 1.5rem;display:flex;align-items:center;gap:1rem;transition:border-color .2s}
.about-card:hover{border-color:var(--lime)}
.about-card-icon{width:42px;height:42px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:1.2rem;flex-shrink:0}
.about-card h4{font-family:'Syne',sans-serif;font-size:.95rem;font-weight:700;margin-bottom:.2rem}
.about-card p{font-size:.82rem;color:var(--muted)}

/* SKILLS */
.skills-section{background:var(--card);border-top:1px solid var(--border);border-bottom:1px solid var(--border)}
.skills-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:1.5rem;max-width:1100px;margin:2.5rem auto 0}
.skill-group h3{font-family:'Syne',sans-serif;font-size:.85rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;margin-bottom:1rem;padding-bottom:.5rem;border-bottom:1px solid var(--border)}
.skill-tags{display:flex;flex-wrap:wrap;gap:.5rem}
.skill-tag{font-size:.78rem;padding:.3rem .75rem;border-radius:100px;border:1px solid;font-weight:500}

/* EXPERIENCE */
.exp-list{max-width:800px;margin:2.5rem auto 0}
.exp-item{position:relative;padding-left:2rem;padding-bottom:3rem}
.exp-item::before{content:'';position:absolute;left:0;top:8px;bottom:0;width:1px;background:var(--border)}
.exp-item::after{content:'';position:absolute;left:-5px;top:6px;width:11px;height:11px;border-radius:50%;background:var(--lime);border:2px solid var(--bg)}
.exp-date{font-size:.78rem;color:var(--muted);margin-bottom:.5rem;letter-spacing:.05em}
.exp-title{font-family:'Syne',sans-serif;font-size:1.2rem;font-weight:700;margin-bottom:.2rem}
.exp-company{font-size:.9rem;color:var(--coral);margin-bottom:.75rem;font-weight:500}
.exp-desc{color:var(--muted);line-height:1.7;font-size:.9rem}
.exp-desc li{margin-bottom:.35rem;list-style:none;padding-left:1rem;position:relative}
.exp-desc li::before{content:'→';position:absolute;left:0;color:var(--lime);font-size:.8rem}

/* EDUCATION */
.edu-grid{display:grid;grid-template-columns:1fr 1fr;gap:1.5rem;max-width:900px;margin:2.5rem auto 0}
.edu-card{background:var(--card);border:1px solid var(--border);border-radius:20px;padding:2rem;transition:border-color .2s,transform .2s}
.edu-card:hover{border-color:var(--sky);transform:translateY(-4px)}
.edu-degree{font-family:'Syne',sans-serif;font-size:1.05rem;font-weight:800;margin-bottom:.4rem}
.edu-uni{font-size:.9rem;color:var(--sky);margin-bottom:.5rem;font-weight:500}
.edu-year{font-size:.78rem;color:var(--muted)}
.edu-badge{display:inline-block;background:rgba(200,241,53,.1);border:1px solid rgba(200,241,53,.2);color:var(--lime);border-radius:100px;font-size:.72rem;font-weight:500;padding:.25rem .7rem;margin-top:.75rem}

/* PROJECTS */
.projects-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.5rem;max-width:1100px;margin:2.5rem auto 0}
.project-card{background:var(--card);border:1px solid var(--border);border-radius:20px;padding:1.75rem;transition:border-color .2s,transform .2s;position:relative;overflow:hidden}
.project-card::before{content:'';position:absolute;inset:0;opacity:0;transition:opacity .3s}
.project-card:hover{transform:translateY(-4px)}
.project-card:hover::before{opacity:1}
.p1::before{background:radial-gradient(circle at 0 0,rgba(200,241,53,.06),transparent 60%)}
.p2::before{background:radial-gradient(circle at 0 0,rgba(255,92,58,.06),transparent 60%)}
.p3::before{background:radial-gradient(circle at 0 0,rgba(56,189,248,.06),transparent 60%)}
.project-num{font-family:'Syne',sans-serif;font-size:3rem;font-weight:800;opacity:.07;position:absolute;top:1rem;right:1.5rem}
.project-icon{width:44px;height:44px;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1.3rem;margin-bottom:1rem}
.project-title{font-family:'Syne',sans-serif;font-size:1.05rem;font-weight:700;margin-bottom:.5rem}
.project-desc{font-size:.85rem;color:var(--muted);line-height:1.65;margin-bottom:1rem}
.project-tags{display:flex;gap:.4rem;flex-wrap:wrap}
.project-tag{font-size:.72rem;padding:.25rem .65rem;border-radius:100px;background:rgba(255,255,255,.05);color:var(--muted)}

/* CONTACT */
.contact-section{background:var(--card);border-top:1px solid var(--border)}
.contact-inner{max-width:700px;margin:0 auto;text-align:center}
.contact-inner .section-title{font-size:clamp(2.5rem,6vw,4rem);margin-bottom:1rem}
.contact-inner p{color:var(--muted);margin-bottom:2.5rem;font-size:1.05rem}
.contact-links{display:flex;justify-content:center;gap:1rem;flex-wrap:wrap;margin-bottom:3rem}
.contact-link{display:flex;align-items:center;gap:.6rem;padding:.75rem 1.5rem;border-radius:100px;border:1px solid var(--border);text-decoration:none;color:var(--text);font-size:.9rem;transition:border-color .2s,color .2s,background .2s}
.contact-link:hover{border-color:var(--lime);color:var(--lime)}
.contact-email{display:block;font-family:'Syne',sans-serif;font-size:1.3rem;font-weight:700;color:var(--lime);text-decoration:none;word-break:break-all}
.contact-email:hover{text-decoration:underline}

/* FOOTER */
footer{padding:2rem 2.5rem;display:flex;justify-content:space-between;align-items:center;border-top:1px solid var(--border);font-size:.8rem;color:var(--muted);flex-wrap:wrap;gap:1rem}
.footer-logo{font-family:'Syne',sans-serif;font-weight:800;color:var(--text)}
.footer-logo span{color:var(--lime)}

/* RESPONSIVE */
@media(max-width:768px){
  nav{padding:1rem 1.25rem}
  .nav-links{display:none}
  .hero{padding:7rem 1.25rem 3rem}
  .hero-stats{gap:1.5rem}
  section{padding:4rem 1.25rem}
  .about-grid{grid-template-columns:1fr}
  .edu-grid{grid-template-columns:1fr}
  footer{flex-direction:column;text-align:center}
}
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">S<span>.</span>Saad Ali</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="mailto:syedsaadali2050@gmail.com" class="nav-cta">Hire Me</a>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-blob"></div>
  <div class="hero-blob2"></div>
  <div class="hero-tag">🟢 Open to work in the UK</div>
  <h1>
    Syed<br>
    <span class="line2">Saad</span><br>
    <span class="line3">Ali</span>
  </h1>
  <p class="hero-sub">IT Engineer turned Data Scientist. 9+ years making technology work for people — now making data work for organisations.</p>
  <div class="hero-btns">
    <a href="#contact" class="btn-primary">Get in Touch</a>
    <a href="#experience" class="btn-outline">View My Work →</a>
  </div>
  <div class="hero-stats">
    <div>
      <div class="stat-num">9+</div>
      <div class="stat-label">Years in IT</div>
    </div>
    <div>
      <div class="stat-num">200+</div>
      <div class="stat-label">Systems Managed</div>
    </div>
    <div>
      <div class="stat-num">MSc</div>
      <div class="stat-label">Data Science</div>
    </div>
  </div>
</section>

<!-- MARQUEE -->
<div class="marquee-wrap">
  <div class="marquee-track">
    <span class="marquee-item"><span class="marquee-dot"></span>Python</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Machine Learning</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Systems Administration</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Data Analytics</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Windows Server</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Active Directory</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Statistical Modelling</span>
    <span class="marquee-item"><span class="marquee-dot"></span>IT Support</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Network Engineering</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Data Visualisation</span>
    <!-- repeat for infinite scroll -->
    <span class="marquee-item"><span class="marquee-dot"></span>Python</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Machine Learning</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Systems Administration</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Data Analytics</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Windows Server</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Active Directory</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Statistical Modelling</span>
    <span class="marquee-item"><span class="marquee-dot"></span>IT Support</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Network Engineering</span>
    <span class="marquee-item"><span class="marquee-dot"></span>Data Visualisation</span>
  </div>
</div>

<!-- ABOUT -->
<section id="about">
  <div class="about-grid">
    <div>
      <p class="section-label">About Me</p>
      <h2 class="section-title">IT roots.<br>Data future.</h2>
      <div class="about-text">
        <p>I'm a <strong>Computer Science engineer</strong> with over 9 years of hands-on IT experience — managing infrastructure for 200+ systems in Saudi Arabia and running a full university IT department in India.</p>
        <p>Now I'm channelling that technical depth into <strong>data science</strong>, studying an MSc in Data Science and Analytics at the <strong>University of Hertfordshire</strong> (currently 3rd semester).</p>
        <p>I'm based in <strong>London, UK</strong> and actively seeking IT support or junior data roles where I can bring both worlds together.</p>
      </div>
    </div>
    <div class="about-cards">
      <div class="about-card">
        <div class="about-card-icon" style="background:rgba(200,241,53,.1)">🎓</div>
        <div>
          <h4>MSc Data Science & Analytics</h4>
          <p>University of Hertfordshire · 2025–Present</p>
        </div>
      </div>
      <div class="about-card">
        <div class="about-card-icon" style="background:rgba(255,92,58,.1)">💻</div>
        <div>
          <h4>B.Tech Computer Science</h4>
          <p>JNTU India · Graduated 2012</p>
        </div>
      </div>
      <div class="about-card">
        <div class="about-card-icon" style="background:rgba(56,189,248,.1)">📍</div>
        <div>
          <h4>Based in London, UK</h4>
          <p>East London · E7 8LD · Open to hybrid & remote</p>
        </div>
      </div>
      <div class="about-card">
        <div class="about-card-icon" style="background:rgba(167,139,250,.1)">✉️</div>
        <div>
          <h4>syedsaadali2050@gmail.com</h4>
          <p>+44 7880 534097</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills" class="skills-section">
  <p class="section-label" style="text-align:center">What I Work With</p>
  <h2 class="section-title" style="text-align:center">Skills & Technologies</h2>
  <div class="skills-grid">
    <div class="skill-group">
      <h3 style="color:var(--lime)">Data Science</h3>
      <div class="skill-tags">
        <span class="skill-tag" style="color:var(--lime);border-color:rgba(200,241,53,.25);background:rgba(200,241,53,.07)">Python</span>
        <span class="skill-tag" style="color:var(--lime);border-color:rgba(200,241,53,.25);background:rgba(200,241,53,.07)">Machine Learning</span>
        <span class="skill-tag" style="color:var(--lime);border-color:rgba(200,241,53,.25);background:rgba(200,241,53,.07)">Statistical Modelling</span>
        <span class="skill-tag" style="color:var(--lime);border-color:rgba(200,241,53,.25);background:rgba(200,241,53,.07)">Data Visualisation</span>
        <span class="skill-tag" style="color:var(--lime);border-color:rgba(200,241,53,.25);background:rgba(200,241,53,.07)">Big Data</span>
      </div>
    </div>
    <div class="skill-group">
      <h3 style="color:var(--coral)">IT & Infrastructure</h3>
      <div class="skill-tags">
        <span class="skill-tag" style="color:var(--coral);border-color:rgba(255,92,58,.25);background:rgba(255,92,58,.07)">Windows Server</span>
        <span class="skill-tag" style="color:var(--coral);border-color:rgba(255,92,58,.25);background:rgba(255,92,58,.07)">Active Directory</span>
        <span class="skill-tag" style="color:var(--coral);border-color:rgba(255,92,58,.25);background:rgba(255,92,58,.07)">Network Troubleshooting</span>
        <span class="skill-tag" style="color:var(--coral);border-color:rgba(255,92,58,.25);background:rgba(255,92,58,.07)">Hardware Maintenance</span>
        <span class="skill-tag" style="color:var(--coral);border-color:rgba(255,92,58,.25);background:rgba(255,92,58,.07)">IT Support</span>
      </div>
    </div>
    <div class="skill-group">
      <h3 style="color:var(--sky)">Programming</h3>
      <div class="skill-tags">
        <span class="skill-tag" style="color:var(--sky);border-color:rgba(56,189,248,.25);background:rgba(56,189,248,.07)">C Programming</span>
        <span class="skill-tag" style="color:var(--sky);border-color:rgba(56,189,248,.25);background:rgba(56,189,248,.07)">Python</span>
        <span class="skill-tag" style="color:var(--sky);border-color:rgba(56,189,248,.25);background:rgba(56,189,248,.07)">SQL</span>
        <span class="skill-tag" style="color:var(--sky);border-color:rgba(56,189,248,.25);background:rgba(56,189,248,.07)">MS Office Suite</span>
      </div>
    </div>
    <div class="skill-group">
      <h3 style="color:var(--violet)">Professional</h3>
      <div class="skill-tags">
        <span class="skill-tag" style="color:var(--violet);border-color:rgba(167,139,250,.25);background:rgba(167,139,250,.07)">Asset Management</span>
        <span class="skill-tag" style="color:var(--violet);border-color:rgba(167,139,250,.25);background:rgba(167,139,250,.07)">Team Leadership</span>
        <span class="skill-tag" style="color:var(--violet);border-color:rgba(167,139,250,.25);background:rgba(167,139,250,.07)">Training Delivery</span>
        <span class="skill-tag" style="color:var(--violet);border-color:rgba(167,139,250,.25);background:rgba(167,139,250,.07)">Problem Solving</span>
        <span class="skill-tag" style="color:var(--violet);border-color:rgba(167,139,250,.25);background:rgba(167,139,250,.07)">Communication</span>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <p class="section-label">Where I've Worked</p>
  <h2 class="section-title">Experience</h2>
  <div class="exp-list">
    <div class="exp-item">
      <div class="exp-date">SEP 2021 — DEC 2024</div>
      <div class="exp-title">IT Engineer</div>
      <div class="exp-company">Masah Specialized Construction · Saudi Arabia</div>
      <ul class="exp-desc">
        <li>Administered 200+ systems — servers, workstations, networking across a large construction company</li>
        <li>Managed Active Directory, IP addressing, and network troubleshooting organisation-wide</li>
        <li>Led hardware & software asset management programme with full audit trails</li>
        <li>Delivered 1st and 2nd line IT support, minimising downtime across departments</li>
      </ul>
    </div>
    <div class="exp-item">
      <div class="exp-date">JUN 2012 — JUN 2021</div>
      <div class="exp-title">Computer Incharge (IT Manager)</div>
      <div class="exp-company">Gauthami Degree College · India</div>
      <ul class="exp-desc">
        <li>Managed all IT operations for a higher education institution for 9 years</li>
        <li>Delivered IT training to students and staff, improving digital literacy across the institution</li>
        <li>Maintained 100% uptime of lab systems to support uninterrupted academic activities</li>
        <li>Handled scheduling, asset records, and IT resource allocation</li>
      </ul>
    </div>
    <div class="exp-item">
      <div class="exp-date">NOV 2025 — DEC 2025</div>
      <div class="exp-title">Festive Colleague</div>
      <div class="exp-company">Tesco · Barkingside, London UK</div>
      <ul class="exp-desc">
        <li>Customer-facing retail role during peak Christmas trading at a major UK supermarket</li>
        <li>Delivered high-quality service and maintained store standards throughout</li>
      </ul>
    </div>
  </div>
</section>

<!-- EDUCATION -->
<section id="education" style="background:var(--card);border-top:1px solid var(--border)">
  <p class="section-label" style="text-align:center">Academic Background</p>
  <h2 class="section-title" style="text-align:center">Education</h2>
  <div class="edu-grid">
    <div class="edu-card">
      <div class="edu-degree">MSc Data Science & Analytics</div>
      <div class="edu-uni">University of Hertfordshire</div>
      <div class="edu-year">September 2025 — Present · 3rd Semester</div>
      <div style="color:var(--muted);font-size:.82rem;margin-top:.75rem;line-height:1.6">Python · Machine Learning · Statistical Modelling · Big Data Analytics · Data Visualisation</div>
      <span class="edu-badge">Currently Enrolled</span>
    </div>
    <div class="edu-card">
      <div class="edu-degree">B.Tech Computer Science Engineering</div>
      <div class="edu-uni">Jawaharlal Nehru Technological University</div>
      <div class="edu-year">Graduated 2012</div>
      <div style="color:var(--muted);font-size:.82rem;margin-top:.75rem;line-height:1.6">Algorithms · Data Structures · Computer Networks · Database Management · C Programming</div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <p class="section-label">Portfolio</p>
  <h2 class="section-title">Projects</h2>
  <div class="projects-grid">
    <div class="project-card p1">
      <div class="project-num">01</div>
      <div class="project-icon" style="background:rgba(200,241,53,.1)">📊</div>
      <div class="project-title">MSc Data Analysis Project</div>
      <div class="project-desc">Applied Python and statistical modelling techniques to real-world datasets as part of my postgraduate studies at UH.</div>
      <div class="project-tags">
        <span class="project-tag">Python</span>
        <span class="project-tag">Statistics</span>
        <span class="project-tag">Machine Learning</span>
      </div>
    </div>
    <div class="project-card p2">
      <div class="project-num">02</div>
      <div class="project-icon" style="background:rgba(255,92,58,.1)">🖥️</div>
      <div class="project-title">IT Infrastructure Overhaul</div>
      <div class="project-desc">Led end-to-end migration and management of 200+ systems including server configuration, AD setup, and network redesign.</div>
      <div class="project-tags">
        <span class="project-tag">Windows Server</span>
        <span class="project-tag">Active Directory</span>
        <span class="project-tag">Networking</span>
      </div>
    </div>
    <div class="project-card p3">
      <div class="project-num">03</div>
      <div class="project-icon" style="background:rgba(56,189,248,.1)">🎓</div>
      <div class="project-title">University IT Programme</div>
      <div class="project-desc">Built and ran a full IT training programme for students and faculty at Gauthami College across a 9-year tenure.</div>
      <div class="project-tags">
        <span class="project-tag">Training</span>
        <span class="project-tag">IT Management</span>
        <span class="project-tag">Education</span>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact" class="contact-section">
  <div class="contact-inner">
    <p class="section-label">Get In Touch</p>
    <h2 class="section-title">Let's work<br>together.</h2>
    <p>Open to IT support, data analyst, and junior data science roles in the UK. Available for full-time, part-time, and contract work.</p>
    <div class="contact-links">
      <a href="mailto:syedsaadali2050@gmail.com" class="contact-link">✉️ Email Me</a>
      <a href="https://linkedin.com/in/syed-saad-ali-a04b98194" target="_blank" class="contact-link">💼 LinkedIn</a>
      <a href="https://github.com/syedsaadali" target="_blank" class="contact-link">🐙 GitHub</a>
      <a href="tel:+447880534097" class="contact-link">📞 Call</a>
    </div>
    <a href="mailto:syedsaadali2050@gmail.com" class="contact-email">syedsaadali2050@gmail.com</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">S<span>.</span>Saad Ali</div>
  <div>MSc Data Science · University of Hertfordshire · London, UK</div>
  <div>Built with 💚 — 2025</div>
</footer>

</body>
</html>
