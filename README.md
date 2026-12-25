<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#080d18">
  <meta name="description" content="Muhammad Yazim — Linux System Administrator and AWS Cloud Infrastructure Engineer in Abu Dhabi, UAE. RHCSA and RHCE certified.">
  <meta name="keywords" content="Muhammad Yazim, Linux Administrator, AWS Cloud Engineer, RHCSA, RHCE, Ansible, Ubuntu, Zabbix, Abu Dhabi">
  <meta name="author" content="Muhammad Yazim">
  <meta property="og:type" content="website">
  <meta property="og:title" content="Muhammad Yazim | Linux & Cloud Engineer">
  <meta property="og:description" content="Explore my experience in Linux administration, AWS infrastructure, automation and IT operations.">
  <title>Muhammad Yazim | Linux & Cloud Infrastructure Engineer</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg:#080d18; --bg2:#0d1524; --panel:#111d30; --panel2:#142238;
      --text:#edf4ff; --muted:#9aabc2; --line:rgba(166,190,222,.14);
      --cyan:#57d5ff; --violet:#9b8cff; --green:#73e2ad;
      --grad:linear-gradient(115deg,var(--cyan),var(--violet));
      --max:1160px; --radius:20px;
    }
    *{box-sizing:border-box;margin:0;padding:0}
    html{scroll-behavior:smooth;scroll-padding-top:90px}
    body{font-family:Manrope,system-ui,sans-serif;background:var(--bg);color:var(--text);line-height:1.7;overflow-x:hidden}
    body::before{content:"";position:fixed;inset:0;z-index:-2;pointer-events:none;background:
      radial-gradient(ellipse at 82% 12%,rgba(87,213,255,.10),transparent 32%),
      radial-gradient(ellipse at 8% 48%,rgba(155,140,255,.09),transparent 34%),
      linear-gradient(180deg,#080d18,#0a1220 55%,#080d18)}
    a{color:inherit;text-decoration:none}
    button{font:inherit}
    .container{width:min(var(--max),calc(100% - 44px));margin:auto}
    .section{padding:104px 0}
    .section-alt{background:rgba(13,21,36,.72);border-top:1px solid var(--line);border-bottom:1px solid var(--line)}
    .eyebrow{font:500 12px "DM Mono",monospace;letter-spacing:2.5px;text-transform:uppercase;color:var(--cyan)}
    .section-head{max-width:680px;margin:0 auto 52px;text-align:center}
    .section-head h2{font-size:clamp(30px,4vw,43px);letter-spacing:-1.7px;line-height:1.2;margin:12px 0}
    .section-head h2 span,.gradient-text{background:var(--grad);background-clip:text;-webkit-background-clip:text;color:transparent}
    .section-head p{color:var(--muted);font-size:15px}
    .muted{color:var(--muted)}
    .topbar{position:fixed;z-index:1000;top:0;left:0;right:0;background:rgba(8,13,24,.82);backdrop-filter:blur(18px);border-bottom:1px solid var(--line)}
    .nav{height:76px;display:flex;align-items:center;justify-content:space-between}
    .brand{font-size:20px;font-weight:800;letter-spacing:-.8px}
    .brand b{color:var(--cyan)}
    .nav-links{display:flex;align-items:center;gap:27px;list-style:none}
    .nav-links a{font-size:13px;color:var(--muted);transition:.2s}
    .nav-links a:hover{color:var(--cyan)}
    .nav-cta{padding:10px 16px;border:1px solid rgba(87,213,255,.55);border-radius:10px;color:var(--cyan)!important}
    .menu-btn{display:none;background:none;border:0;color:var(--text);font-size:27px;cursor:pointer}
    .hero {
    position: relative;
    isolation: isolate;
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding: 140px 0 80px;

    background:
        linear-gradient(
            90deg,
            rgba(8, 13, 24, 0.94) 0%,
            rgba(8, 13, 24, 0.82) 45%,
            rgba(8, 13, 24, 0.65) 100%
        ),
        url('./profile-background.webp');

    background-size: cover;
    background-position: center 32%;
    background-repeat: no-repeat;
}
    .hero-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:70px;align-items:center}
    .availability{display:inline-flex;align-items:center;gap:9px;padding:8px 13px;border:1px solid rgba(115,226,173,.25);background:rgba(115,226,173,.06);border-radius:99px;color:#a4f0c9;font:12px "DM Mono",monospace;margin-bottom:26px}
    .pulse{width:7px;height:7px;background:var(--green);border-radius:50%;box-shadow:0 0 0 5px rgba(115,226,173,.1)}
    .hero h1{font-size:clamp(43px,6.5vw,76px);line-height:1.06;letter-spacing:-4px;margin:15px 0 20px}
    .hero h2{font-size:clamp(18px,2.2vw,24px);font-weight:600;color:#c4d4e9;line-height:1.5;margin-bottom:20px}
    .hero-copy{max-width:650px;color:var(--muted);font-size:15px;margin-bottom:30px}
    .actions{display:flex;gap:13px;flex-wrap:wrap}
    .btn{display:inline-flex;align-items:center;justify-content:center;gap:10px;padding:13px 19px;border-radius:11px;font-size:13px;font-weight:800;transition:.25s;border:1px solid transparent}
    .btn-primary{background:var(--grad);color:#07111c;box-shadow:0 10px 30px rgba(87,213,255,.12)}
    .btn-primary:hover{transform:translateY(-3px);box-shadow:0 14px 35px rgba(87,213,255,.2)}
    .btn-ghost{border-color:var(--line);background:rgba(255,255,255,.025);color:var(--text)}
    .btn-ghost:hover{border-color:var(--cyan);color:var(--cyan);transform:translateY(-3px)}
    .hero-meta{display:flex;gap:22px;flex-wrap:wrap;margin-top:28px;color:var(--muted);font-size:12px}
    .hero-meta a:hover{color:var(--cyan)}
    .terminal-wrap{position:relative}
    .terminal-wrap:before{content:"";position:absolute;inset:-22px;background:linear-gradient(135deg,rgba(87,213,255,.13),rgba(155,140,255,.08));filter:blur(38px);z-index:-1}
    .terminal{border:1px solid rgba(87,213,255,.24);border-radius:17px;background:#091321;overflow:hidden;box-shadow:0 28px 80px rgba(0,0,0,.35);transform:rotate(1deg)}
    .terminal-head{height:46px;display:flex;align-items:center;gap:7px;padding:0 16px;background:#111f32;border-bottom:1px solid var(--line)}
    .dot{width:9px;height:9px;border-radius:50%}.dot:nth-child(1){background:#ff6d70}.dot:nth-child(2){background:#ffca65}.dot:nth-child(3){background:#6fe0a1}
    .terminal-name{margin-left:auto;color:#8194ad;font:11px "DM Mono",monospace}
    .terminal-body{padding:25px 25px 28px;font:12px/2 "DM Mono",monospace;color:#b7c7dc}
    .terminal-line{margin:0 0 8px;overflow-wrap:anywhere}
    .prompt{color:var(--green)}.command{color:#f1f6ff}.output{color:var(--cyan)}.comment{color:#73869f}
    .cursor{display:inline-block;width:7px;height:14px;background:var(--cyan);vertical-align:middle;animation:blink 1s steps(2,start) infinite}
    @keyframes blink{to{visibility:hidden}}
    .terminal-foot{display:flex;justify-content:space-between;padding:12px 18px;border-top:1px solid var(--line);color:#7f93ad;font:10px "DM Mono",monospace}
    .trust-row{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-top:75px}
    .trust-item{padding:18px;border:1px solid var(--line);border-radius:14px;background:rgba(17,29,48,.55)}
    .trust-item strong{display:block;font-size:23px;color:var(--cyan);letter-spacing:-1px}
    .trust-item span{font-size:11px;color:var(--muted)}
    .about-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:55px;align-items:start}
    .about-copy h3{font-size:25px;line-height:1.35;margin:0 0 20px;letter-spacing:-.8px}
    .about-copy p{color:var(--muted);font-size:14px;margin-bottom:16px}
    .about-note{margin-top:25px;padding:18px 20px;border-left:3px solid var(--cyan);background:rgba(87,213,255,.055);border-radius:0 12px 12px 0;color:#c5d5e8;font-size:13px}
    .quick-grid{display:grid;grid-template-columns:1fr 1fr;gap:13px}
    .quick-card,.skill-card,.project-card,.cert-card,.info-card,.experience-card{background:linear-gradient(145deg,rgba(20,34,56,.92),rgba(14,25,42,.92));border:1px solid var(--line);border-radius:var(--radius)}
    .quick-card{padding:20px}.quick-card .icon{font-size:21px}.quick-card strong{display:block;margin:9px 0 3px;font-size:14px}.quick-card span{font-size:11px;color:var(--muted)}
    .skills-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:17px}
    .skill-card{padding:23px;transition:.25s}
    .skill-card:hover,.project-card:hover,.cert-card:hover,.experience-card:hover{transform:translateY(-5px);border-color:rgba(87,213,255,.4)}
    .skill-icon{font-size:23px;margin-bottom:13px}
    .skill-card h3{font-size:15px;margin-bottom:9px}
    .skill-card p{font-size:12px;color:var(--muted);line-height:1.9}
    .timeline{max-width:900px;margin:auto;position:relative}
    .timeline:before{content:"";position:absolute;left:12px;top:10px;bottom:10px;width:1px;background:linear-gradient(var(--cyan),rgba(155,140,255,.1))}
    .timeline-item{position:relative;padding-left:48px;margin-bottom:22px}
    .timeline-item:before{content:"";position:absolute;left:5px;top:25px;width:15px;height:15px;border-radius:50%;background:var(--cyan);box-shadow:0 0 0 6px rgba(87,213,255,.1)}
    .experience-card{padding:25px 28px;transition:.25s}
    .experience-top{display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap;margin-bottom:15px}
    .experience-card h3{font-size:18px}
    .company{color:var(--cyan);font-size:13px;margin-top:4px}
    .date{font:11px "DM Mono",monospace;color:#9baec5;padding:6px 10px;border:1px solid var(--line);border-radius:8px;height:max-content}
    .experience-card ul{padding-left:18px;color:var(--muted);font-size:12px}
    .experience-card li{margin:7px 0}
    .projects-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:17px}
    .project-card{padding:24px;transition:.25s;display:flex;flex-direction:column}
    .project-num{font:12px "DM Mono",monospace;color:var(--cyan);margin-bottom:20px}
    .project-card h3{font-size:17px;line-height:1.4;margin-bottom:11px}
    .project-card p{font-size:12px;color:var(--muted);margin-bottom:20px;flex:1}
    .tags{display:flex;flex-wrap:wrap;gap:7px}
    .tags span{font:10px "DM Mono",monospace;color:#a8dfff;padding:5px 8px;background:rgba(87,213,255,.07);border:1px solid rgba(87,213,255,.14);border-radius:6px}
    .cert-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:16px}
    .cert-card{display:flex;align-items:center;gap:17px;padding:21px;transition:.25s}
    .cert-icon{width:48px;height:48px;display:grid;place-items:center;flex:none;border-radius:13px;background:rgba(87,213,255,.09);font-size:22px}
    .cert-card h3{font-size:14px}.cert-card p{font-size:11px;color:var(--muted);margin-top:4px}
    .education-grid{display:grid;grid-template-columns:1fr 1fr;gap:17px}
    .info-card{padding:25px}.info-card h3{font-size:16px;margin-bottom:13px}.info-card p{font-size:13px;color:var(--muted);margin:5px 0}
    .contact-panel{max-width:850px;margin:auto;padding:clamp(25px,5vw,52px);border:1px solid rgba(87,213,255,.22);border-radius:25px;background:radial-gradient(circle at 100% 0,rgba(155,140,255,.12),transparent 35%),linear-gradient(145deg,#122239,#0d1728);text-align:center}
    .contact-panel h2{font-size:clamp(29px,4vw,43px);letter-spacing:-1.5px;margin:12px 0}
    .contact-panel>p{max-width:600px;margin:0 auto 26px;color:var(--muted);font-size:14px}
    .contact-links{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin:28px 0}
    .contact-link{padding:15px;border:1px solid var(--line);border-radius:12px;background:rgba(255,255,255,.025);font-size:12px;overflow-wrap:anywhere}
    .contact-link b{display:block;color:var(--cyan);font-size:11px;margin-bottom:4px}
    footer{padding:25px 0;border-top:1px solid var(--line);color:#8192a9;font-size:11px}
    .footer-inner{display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap}
    .footer-inner strong{color:var(--text)}
    .back-top{position:fixed;right:22px;bottom:22px;width:43px;height:43px;border:1px solid rgba(87,213,255,.3);border-radius:12px;background:#13243a;color:var(--cyan);display:grid;place-items:center;opacity:0;pointer-events:none;transform:translateY(10px);transition:.25s;z-index:900}
    .back-top.visible{opacity:1;pointer-events:auto;transform:none}
    .reveal{opacity:0;transform:translateY(18px);transition:opacity .65s ease,transform .65s ease}
    .reveal.visible{opacity:1;transform:none}
    @media(max-width:950px){.hero-grid,.about-grid{grid-template-columns:1fr;gap:42px}.terminal-wrap{max-width:650px}.skills-grid,.projects-grid{grid-template-columns:repeat(2,1fr)}.trust-row{margin-top:48px}}
    @media(max-width:700px){
      .container{width:min(100% - 32px,var(--max))}.section{padding:78px 0}
      .menu-btn{display:block}.nav-links{display:none;position:absolute;top:76px;left:0;right:0;padding:14px 22px 22px;background:#0b1423;border-bottom:1px solid var(--line);flex-direction:column;align-items:stretch;gap:0}
      .nav-links.open{display:flex}.nav-links a{display:block;padding:11px 4px}.nav-cta{text-align:center;margin-top:8px}
      .hero{padding-top:125px;min-height:auto}.hero h1{letter-spacing:-2.5px}.hero-grid{gap:36px}
      .trust-row{grid-template-columns:repeat(2,1fr)}.skills-grid,.projects-grid,.cert-grid,.education-grid{grid-template-columns:1fr}
      .experience-card{padding:21px}.contact-links{grid-template-columns:1fr}.hero-meta{gap:12px;flex-direction:column}
    }
    @media(prefers-reduced-motion:reduce){*,*::before,*::after{scroll-behavior:auto!important;animation:none!important;transition:none!important}.reveal{opacity:1;transform:none}}
  </style>
</head>
<body>
  <header class="topbar">
    <nav class="nav container" aria-label="Main navigation">
      <a class="brand" href="#home">YAZI<b>.</b></a>
      <button class="menu-btn" id="menuBtn" aria-label="Open navigation" aria-expanded="false">☰</button>
      <ul class="nav-links" id="navLinks">
        <li><a href="#home">Home</a></li><li><a href="#about">About</a></li><li><a href="#skills">Skills</a></li>
        <li><a href="#experience">Experience</a></li><li><a href="#projects">Projects</a></li><li><a href="#certifications">Certifications</a></li>
        <li><a class="nav-cta" href="#contact">Let's Connect ↗</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container">
        <div class="hero-grid">
          <div class="reveal">
            <div class="availability"><span class="pulse"></span> LINUX · CLOUD · INFRASTRUCTURE</div>
            <p class="eyebrow">Hello, I'm</p>
            <h1>Muhammad<br><span class="gradient-text">Yazim.</span></h1>
            <h2>Linux System Administrator<br>&amp; AWS Cloud Infrastructure Engineer</h2>
            <p class="hero-copy">RHCSA and RHCE certified IT professional with 3+ years of experience across Linux server operations, AWS infrastructure, monitoring, troubleshooting and automation. Currently supporting Linux infrastructure and backup operations at Etihad Rail, Abu Dhabi, UAE.</p>
            <div class="actions">
              <a class="btn btn-primary" href="#contact">Get in touch <span>↗</span></a>
              <a class="btn btn-ghost" href="#experience">Explore my experience ↓</a>
            </div>
            <div class="hero-meta">
              <span>⌖ Abu Dhabi, UAE</span>
              <a href="mailto:yazimuhammed98@gmail.com">✉ yazimuhammed98@gmail.com</a>
              <a href="https://linkedin.com/in/yazi2021" target="_blank" rel="noopener noreferrer">in LinkedIn profile ↗</a>
            </div>
          </div>
          <div class="terminal-wrap reveal">
            <div class="terminal" aria-label="Decorative Linux terminal">
              <div class="terminal-head"><i class="dot"></i><i class="dot"></i><i class="dot"></i><span class="terminal-name">yazim@linux: ~</span></div>
              <div class="terminal-body">
                <p class="terminal-line"><span class="prompt">yazi@linux:~$</span> <span class="command">whoami</span></p>
                <p class="terminal-line output">Muhammad Yazim</p>
                <p class="terminal-line"><span class="prompt">yazi@linux:~$</span> <span class="command">cat role.txt</span></p>
                <p class="terminal-line output">Linux &amp; AWS Infrastructure Engineer</p>
                <p class="terminal-line"><span class="prompt">yazi@linux:~$</span> <span class="command">ls skills/</span></p>
                <p class="terminal-line output">linux/ aws/ ansible/ zabbix/ networking/</p>
                <p class="terminal-line"><span class="prompt">yazi@linux:~$</span> <span class="command">cat certifications.txt</span></p>
                <p class="terminal-line output">RHCSA · RHCE · AWS Partner Accreditations</p>
                <p class="terminal-line"><span class="prompt">yazi@linux:~$</span> <span class="command">echo $MINDSET</span></p>
                <p class="terminal-line output">Learn. Troubleshoot. Improve. <span class="cursor"></span></p>
              </div>
              <div class="terminal-foot"><span>SESSION: ACTIVE</span><span>UAE / +04:00</span></div>
            </div>
          </div>
        </div>
        <div class="trust-row reveal">
          <div class="trust-item"><strong>3+</strong><span>Years in IT &amp; infrastructure</span></div>
          <div class="trust-item"><strong>100+</strong><span>Linux servers monitored</span></div>
          <div class="trust-item"><strong>RHCSA</strong><span>Red Hat certification</span></div>
          <div class="trust-item"><strong>RHCE</strong><span>Red Hat certification</span></div>
        </div>
      </div>
    </section>

    <section class="section section-alt" id="about">
      <div class="container">
        <div class="section-head reveal"><span class="eyebrow">A little introduction</span><h2>About <span>Me</span></h2><p>Practical infrastructure experience, a troubleshooting mindset and a commitment to continuous learning.</p></div>
        <div class="about-grid">
          <div class="about-copy reveal">
            <h3>Building reliable systems through <span class="gradient-text">Linux, cloud and automation.</span></h3>
            <p>I am a Linux System Administrator and AWS Cloud Infrastructure Engineer with experience supporting enterprise and production environments. My background includes Linux server administration, AWS services, infrastructure monitoring, incident handling and application support.</p>
            <p>In my current work supporting Etihad Rail infrastructure in Abu Dhabi, I am involved in Linux operations, Ansible-based automation, storage administration, backup validation and IT service-management activities.</p>
            <p>Previously, I supported AWS-hosted SMS platforms and telecom integrations, and monitored more than 100 client Linux servers using Zabbix. These roles strengthened my ability to investigate alerts, troubleshoot services and communicate technical findings clearly.</p>
            <div class="about-note">My approach: understand the issue, verify the impact, make controlled changes and document the outcome.</div>
          </div>
          <div class="quick-grid reveal">
            <div class="quick-card"><div class="icon">🐧</div><strong>Linux Operations</strong><span>Server administration &amp; troubleshooting</span></div>
            <div class="quick-card"><div class="icon">☁️</div><strong>AWS Infrastructure</strong><span>EC2, S3, VPC, IAM &amp; monitoring</span></div>
            <div class="quick-card"><div class="icon">⚙️</div><strong>Automation</strong><span>Ansible playbooks &amp; shell basics</span></div>
            <div class="quick-card"><div class="icon">📈</div><strong>Monitoring</strong><span>Zabbix, alerts &amp; incident response</span></div>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="skills">
      <div class="container">
        <div class="section-head reveal"><span class="eyebrow">What I work with</span><h2>Technical <span>Expertise</span></h2><p>Core technologies and tools across infrastructure, cloud and operations.</p></div>
        <div class="skills-grid">
          <article class="skill-card reveal"><div class="skill-icon">🐧</div><h3>Linux &amp; Operating Systems</h3><p>RHEL, Ubuntu, CentOS, Amazon Linux, user and group management, permissions, systemd, SSH, logs, services and shell commands.</p></article>
          <article class="skill-card reveal"><div class="skill-icon">☁️</div><h3>AWS Cloud</h3><p>EC2, S3, VPC, IAM, EBS, CloudWatch, Security Groups, Elastic Load Balancing and Auto Scaling concepts.</p></article>
          <article class="skill-card reveal"><div class="skill-icon">⚙️</div><h3>Automation &amp; DevOps</h3><p>Ansible, inventories, playbooks, SSH automation, Bash, Git, Docker, Jenkins and basic Python.</p></article>
          <article class="skill-card reveal"><div class="skill-icon">📊</div><h3>Monitoring &amp; Troubleshooting</h3><p>Zabbix, CloudWatch, CPU, memory, disk and service monitoring, alert investigation, log analysis and incident response.</p></article>
          <article class="skill-card reveal"><div class="skill-icon">🛡️</div><h3>Security &amp; System Operations</h3><p>Linux hardening concepts, CVE/CVSS awareness, access control, firewall checks, package management and maintenance planning.</p></article>
          <article class="skill-card reveal"><div class="skill-icon">🌐</div><h3>Networking &amp; Services</h3><p>TCP/IP, DNS, DHCP, SSH, HTTP/HTTPS, routing, reverse proxy, load balancing, Apache, Nginx and MySQL.</p></article>
          <article class="skill-card reveal"><div class="skill-icon">💾</div><h3>Storage &amp; Backup</h3><p>Disk and filesystem checks, partitioning, LVM concepts, mount management, backup validation and recovery procedures.</p></article>
          <article class="skill-card reveal"><div class="skill-icon">🎫</div><h3>ITSM &amp; Documentation</h3><p>Incident, service and change requests, Jira, ServiceNow workflows, SLA awareness, operational notes and handovers.</p></article>
          <article class="skill-card reveal"><div class="skill-icon">📨</div><h3>Application Infrastructure</h3><p>SMPP, Kannel, SMS gateway troubleshooting, delivery-receipt logs, Apache, MySQL and production service checks.</p></article>
        </div>
      </div>
    </section>

    <section class="section section-alt" id="experience">
      <div class="container">
        <div class="section-head reveal"><span class="eyebrow">Career journey</span><h2>Professional <span>Experience</span></h2><p>Roles and responsibilities across Linux administration, cloud infrastructure and monitoring.</p></div>
        <div class="timeline">
          <article class="timeline-item reveal"><div class="experience-card">
            <div class="experience-top"><div><h3>Linux Infrastructure / Backup Operations</h3><p class="company">Etihad Rail · Abu Dhabi, UAE</p></div><span class="date">Nov 2026 – Present</span></div>
            <ul>
              <li>Support Linux infrastructure operations, server health checks and routine administration.</li>
              <li>Work with Ansible inventories and playbooks for controlled operational and patching workflows.</li>
              <li>Assist with storage administration, filesystem checks, backup validation and recovery readiness.</li>
              <li>Support access requests, service troubleshooting, change activities and technical documentation.</li>
              <li>Coordinate with infrastructure and security teams to follow approved operational procedures.</li>
            </ul>
          </div></article>
          <article class="timeline-item reveal"><div class="experience-card">
            <div class="experience-top"><div><h3>AWS &amp; Linux Server Engineer</h3><p class="company">Refined IT Solutions and Marketing Pvt. Ltd. · Trivandrum, India</p></div><span class="date">Apr 2025 – May 2026</span></div>
            <ul>
              <li>Administered CentOS and Ubuntu servers supporting SMS platform operations using SMPP and Kannel.</li>
              <li>Supported AWS production infrastructure involving EC2, S3, VPC and IAM.</li>
              <li>Troubleshot SMPP gateway connectivity, bind issues and delivery receipt (DLR) logs.</li>
              <li>Monitored CPU, memory, disk, logs, services and application availability.</li>
              <li>Investigated DNS, firewall, routing, reverse-proxy and load-balancing issues.</li>
              <li>Supported Apache and MySQL services and routine Linux maintenance activities.</li>
            </ul>
          </div></article>
          <article class="timeline-item reveal"><div class="experience-card">
            <div class="experience-top"><div><h3>Junior System Engineer</h3><p class="company">Iridium Cloud Systems Pvt. Ltd. · Delhi, India (Remote)</p></div><span class="date">Feb 2024 – Mar 2025</span></div>
            <ul>
              <li>Monitored 100+ client Linux servers using Zabbix for infrastructure and application health.</li>
              <li>Responded to high CPU/load, Apache worker, MySQL and Postfix alerts.</li>
              <li>Troubleshot servers over SSH and restored affected services within SLA expectations.</li>
              <li>Performed log analysis, filesystem checks, user-access tasks and routine support activities.</li>
              <li>Recorded incident details and resolution updates in Jira.</li>
            </ul>
          </div></article>
          <article class="timeline-item reveal"><div class="experience-card">
            <div class="experience-top"><div><h3>Linux &amp; Cloud Trainee</h3><p class="company">IPSR Solutions · Kochi, India</p></div><span class="date">2023 – 2024</span></div>
            <ul>
              <li>Developed practical knowledge of Linux administration, AWS cloud services and Ansible automation.</li>
              <li>Practised user management, permissions, services, storage, networking and shell scripting.</li>
              <li>Worked through guided server monitoring and troubleshooting exercises.</li>
            </ul>
          </div></article>
        </div>
      </div>
    </section>

    <section class="section" id="projects">
      <div class="container">
        <div class="section-head reveal"><span class="eyebrow">Practical work</span><h2>Selected <span>Projects</span></h2><p>Technical projects and hands-on work that demonstrate my infrastructure interests.</p></div>
        <div class="projects-grid">
          <article class="project-card reveal"><div class="project-num">PROJECT / 01</div><h3>Linux Server Administration &amp; Automation</h3><p>Built repeatable Linux administration workflows using Ansible inventories and playbooks, with a focus on configuration consistency, operational checks and clear reporting.</p><div class="tags"><span>Linux</span><span>Ansible</span><span>Bash</span><span>SSH</span></div></article>
          <article class="project-card reveal"><div class="project-num">PROJECT / 02</div><h3>AWS-Based Helmet Detection System</h3><p>Academic project concept using cloud services and image analysis to identify helmet usage and trigger automated notifications.</p><div class="tags"><span>AWS</span><span>Rekognition</span><span>Lambda</span><span>S3</span><span>SNS</span></div></article>
          <article class="project-card reveal"><div class="project-num">PROJECT / 03</div><h3>Linux Monitoring &amp; Alert Investigation</h3><p>Monitored client Linux systems with Zabbix and investigated resource, web-service, database and mail-service alerts through SSH and log analysis.</p><div class="tags"><span>Zabbix</span><span>Linux</span><span>Monitoring</span><span>Troubleshooting</span></div></article>
        </div>
      </div>
    </section>

    <section class="section section-alt" id="certifications">
      <div class="container">
        <div class="section-head reveal"><span class="eyebrow">Professional learning</span><h2>Certifications &amp; <span>Education</span></h2><p>Professional credentials and academic background.</p></div>
        <div class="cert-grid">
          <article class="cert-card reveal"><div class="cert-icon">🏅</div><div><h3>Red Hat Certified Engineer (RHCE)</h3><p>Red Hat · December 2023</p></div></article>
          <article class="cert-card reveal"><div class="cert-icon">🐧</div><div><h3>Red Hat Certified System Administrator (RHCSA)</h3><p>Red Hat · August 2023</p></div></article>
          <article class="cert-card reveal"><div class="cert-icon">☁️</div><div><h3>AWS Partner: Technical Accredited</h3><p>Amazon Web Services · August 2024</p></div></article>
          <article class="cert-card reveal"><div class="cert-icon">📘</div><div><h3>AWS Partner: Cloud Economics Essentials</h3><p>Amazon Web Services · August 2024</p></div></article>
        </div>
        <div class="education-grid" style="margin-top:18px">
          <article class="info-card reveal"><h3>🎓 Education</h3><p><strong>Bachelor's Degree</strong></p><p>Baby John Memorial College · Kerala, India</p></article>
          <article class="info-card reveal"><h3>🏆 Achievement</h3><p><strong>Two-time Hackathon Winner</strong></p><p>Recognised for technical problem-solving and teamwork during training.</p></article>
        </div>
      </div>
    </section>

    <section class="section" id="contact">
      <div class="container">
        <div class="contact-panel reveal">
          <span class="eyebrow">Have an opportunity?</span>
          <h2>Let's build something <span class="gradient-text">reliable.</span></h2>
          <p>I am interested in Linux Administration, Cloud Infrastructure, System Engineering and IT Operations opportunities. Feel free to reach out for professional discussions and collaboration.</p>
          <div class="contact-links">
            <a class="contact-link" href="mailto:yazimuhammed98@gmail.com"><b>EMAIL</b>yazimuhammed98@gmail.com</a>
            <a class="contact-link" href="tel:+971542498939"><b>PHONE</b>+971 54 249 8939</a>
            <a class="contact-link" href="https://linkedin.com/in/yazi2021" target="_blank" rel="noopener noreferrer"><b>LINKEDIN</b>linkedin.com/in/yazi2021 ↗</a>
            <div class="contact-link"><b>LOCATION</b>Abu Dhabi, United Arab Emirates</div>
          </div>
          <a class="btn btn-primary" href="mailto:yazimuhammed98@gmail.com?subject=Professional%20Opportunity">Send me an email ↗</a>
        </div>
      </div>
    </section>
  </main>

  <footer><div class="container footer-inner"><span>© <span id="year"></span> <strong>Muhammad Yazim</strong>. All rights reserved.</span><span>Designed with HTML, CSS &amp; JavaScript · Linux / Cloud / Infrastructure</span></div></footer>
  <a class="back-top" id="backTop" href="#home" aria-label="Back to top">↑</a>

  <script>
    const menuBtn = document.getElementById('menuBtn');
    const navLinks = document.getElementById('navLinks');
    menuBtn.addEventListener('click', () => {
      const opened = navLinks.classList.toggle('open');
      menuBtn.setAttribute('aria-expanded', String(opened));
      menuBtn.setAttribute('aria-label', opened ? 'Close navigation' : 'Open navigation');
      menuBtn.textContent = opened ? '×' : '☰';
    });
    document.querySelectorAll('.nav-links a').forEach(link => link.addEventListener('click', () => {
      navLinks.classList.remove('open');
      menuBtn.setAttribute('aria-expanded', 'false');
      menuBtn.setAttribute('aria-label', 'Open navigation');
      menuBtn.textContent = '☰';
    }));
    document.getElementById('year').textContent = new Date().getFullYear();
    const backTop = document.getElementById('backTop');
    window.addEventListener('scroll', () => backTop.classList.toggle('visible', window.scrollY > 450), {passive:true});
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
          observer.unobserve(entry.target);
        }
      });
    }, {threshold:0.12});
    document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
  </script>
</body>
</html>
