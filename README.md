<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Khudadad Schooling System</title>
  <meta name="description" content="Khudadad Schooling System — caring, creative, and curious students."/>
  <style>
    /* ====== Basic Reset ====== */
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html,body { height: 100%; font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; color: #1f2937; }

    /* ====== Color Palette (bright & friendly) ====== */
    :root{
      --primary:#ff7a59;   /* coral */
      --accent:#ffd166;    /* warm yellow */
      --muted:#60a5fa;     /* sky blue */
      --card:#ffffff;
      --bg:#f7fbff;
      --glass: rgba(255,255,255,0.7);
      --radius: 14px;
      --shadow: 0 8px 24px rgba(15,23,42,0.08);
    }

    body { background: linear-gradient(180deg, #f0fbff 0%, #ffffff 100%); padding-bottom: 60px; }

    /* ====== Navigation ====== */
    header {
      position: sticky; top: 0; z-index: 50;
      backdrop-filter: blur(6px);
      background: linear-gradient(180deg, rgba(255,255,255,0.85), rgba(255,255,255,0.65));
      border-bottom: 1px solid rgba(0,0,0,0.04);
    }
    .nav {
      max-width: 1100px; margin: 10px auto; display:flex; align-items:center; gap:16px; padding:10px;
    }
    .brand { display:flex; align-items:center; gap:12px; text-decoration:none; color:inherit; }
    .logo {
      width:52px; height:52px; border-radius:12px; display:grid; place-items:center;
      background: linear-gradient(135deg,var(--primary),var(--muted));
      color:white; font-weight:700; font-size:18px; box-shadow: var(--shadow);
    }
    nav { margin-left:auto; }
    nav a { margin-left:14px; text-decoration:none; color: #334155; font-weight:600; padding:8px 10px; border-radius:10px; }
    nav a:hover { background: rgba(96,165,250,0.12); }

    /* ====== Hero ====== */
    .hero {
      max-width:1100px; margin:28px auto; display:grid; grid-template-columns: 1fr 420px; gap:26px; align-items:center;
      padding:22px;
    }
    .hero-card {
      background: linear-gradient(180deg, rgba(255,255,255,0.9), rgba(255,255,255,0.85));
      padding:28px; border-radius:18px; box-shadow:var(--shadow);
    }
    .hero h1 { font-size:28px; color: #0f172a; margin-bottom:10px; }
    .motto { font-size:16px; color:#475569; margin-bottom:16px; }
    .cta-row { display:flex; gap:12px; margin-top:10px; flex-wrap:wrap; }
    .btn {
      display:inline-block; padding:10px 16px; border-radius:12px; cursor:pointer; text-decoration:none; font-weight:700;
    }
    .btn-primary { background:var(--primary); color:white; box-shadow: 0 6px 18px rgba(255,122,89,0.18); }
    .btn-ghost { border:2px solid var(--accent); color: #0f172a; background:transparent; }

    /* hero right */
    .hero-visual {
      border-radius:18px; overflow:hidden; box-shadow: var(--shadow);
      background: linear-gradient(135deg,var(--accent),#ffecd1);
      padding:18px;
      min-height:220px; display:flex; flex-direction:column; gap:12px; justify-content:center;
    }
    .stats { display:flex; gap:12px; justify-content:center; }
    .stat { background: rgba(255,255,255,0.6); padding:10px 14px; border-radius:12px; min-width:110px; text-align:center; }
    .stat strong { display:block; font-size:20px; color:#0f172a; }
    .stat span { font-size:12px; color:#334155; }

    /* ====== Sections ====== */
    main { max-width:1100px; margin:16px auto; padding: 0 14px; display: grid; gap:22px; }
    section { background: var(--card); border-radius:12px; padding:18px; box-shadow: var(--shadow); }

    /* About */
    .about { display:grid; grid-template-columns: 1fr 320px; gap:20px; align-items:center; }
    .about p { color:#475569; line-height:1.6; }

    /* Admissions */
    .admissions { display:grid; grid-template-columns: 1fr 300px; gap:18px; align-items:start; }
    .admissions h3 { color: #0f172a; margin-bottom:8px; }
    .ad-card { border-radius:12px; padding:14px; background: linear-gradient(180deg, rgba(255,255,255,0.95), rgba(255,249,236,0.95)); }

    /* Gallery */
    .gallery-grid { display:grid; grid-template-columns: repeat(3,1fr); gap:10px; }
    .gallery-grid img { width:100%; height:140px; object-fit:cover; border-radius:10px; display:block; }

    /* Contact */
    .contact-grid { display:grid; grid-template-columns: 1fr 360px; gap:18px; align-items:start; }
    form { display:flex; flex-direction:column; gap:10px; }
    input, textarea {
      padding:10px 12px; border-radius:10px; border:1px solid rgba(15,23,42,0.08); font-size:14px;
    }
    textarea { min-height:120px; resize:vertical; }
    .small { font-size:13px; color:#475569; }

    /* Footer */
    footer { max-width:1100px; margin:20px auto; text-align:center; color:#475569; }

    /* ====== Responsive ====== */
    @media (max-width: 880px){
      .hero { grid-template-columns: 1fr; padding:12px; }
      .about, .admissions, .contact-grid { grid-template-columns: 1fr; }
      .gallery-grid { grid-template-columns: repeat(2,1fr); }
      nav { display:none; }
      .nav { padding:10px 14px; gap:8px; }
      .logo { width:46px; height:46px; font-size:16px; }
    }
    @media (max-width:420px){
      .gallery-grid img { height:100px; }
    }

    /* small helpers */
    .section-title { display:flex; align-items:center; gap:12px; margin-bottom:12px; }
    .badge { background:var(--muted); color:white; padding:6px 10px; border-radius:10px; font-weight:700; }
    .muted { color:#64748b; }
    .center { text-align:center; }
    .success { background: #ecfdf5; color:#065f46; padding:10px 12px; border-radius:10px; border:1px solid #bbf7d0; }
  </style>
</head>
<body>

  <!-- Header / Nav -->
  <header>
    <div class="nav">
      <a class="brand" href="#home">
        <div class="logo" aria-hidden="true">KDS</div>
        <div>
          <div style="font-weight:800; font-size:15px;">Khudadad Schooling System</div>
          <div style="font-size:12px; color:#6b7280;">Caring • Creative • Curious</div>
        </div>
      </a>

      <nav aria-label="Main navigation">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#admissions">Admissions</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <!-- HERO -->
  <section class="hero" id="home" aria-labelledby="hero-title">
    <div class="hero-card">
      <div style="display:flex; align-items:center; gap:12px;">
        <div class="badge">Enroll 2025</div>
        <div style="color:#ef4444; font-weight:700;">Open Admissions — Limited Seats</div>
      </div>

      <h1 id="hero-title">Welcome to Khudadad Schooling System</h1>
      <div class="motto">
        A joyful place where every child is encouraged to learn, explore, and grow. We focus on academic excellence, character-building, and creative expression.
      </div>

      <div class="cta-row">
        <a class="btn btn-primary" href="#admissions">Apply Now</a>
        <a class="btn btn-ghost" href="#contact">Contact Us</a>
        <a class="btn" style="background:transparent; font-weight:700;" onclick="scrollToSection('gallery')">See Gallery</a>
      </div>

      <div style="margin-top:18px; display:flex; gap:12px; flex-wrap:wrap;">
        <div style="padding:10px 12px; border-radius:10px; background: linear-gradient(90deg,#fff7ed,#fff); box-shadow: 0 6px 12px rgba(255,122,89,0.06);">
          <strong style="display:block;">Grades</strong><span class="muted">Pre-K — Grade 10</span>
        </div>
        <div style="padding:10px 12px; border-radius:10px; background: linear-gradient(90deg,#f0f9ff,#fff); box-shadow: 0 6px 12px rgba(96,165,250,0.06);">
          <strong style="display:block;">Medium</strong><span class="muted">English & Urdu</span>
        </div>
      </div>
    </div>

    <div class="hero-visual" aria-hidden="true">
      <div style="font-weight:800; font-size:18px;">Why students love KDS</div>
      <p style="color:#0f172a; line-height:1.4; margin-top:4px;">Friendly teachers • Safe campus • Creative art & sports • Regular events & competitions</p>

      <div class="stats" role="list">
        <div class="stat" role="listitem"><strong>750+</strong><span>Students</span></div>
        <div class="stat" role="listitem"><strong>35</strong><span>Qualified Staff</span></div>
        <div class="stat" role="listitem"><strong>20+</strong><span>Activities</span></div>
      </div>
    </div>
  </section>

  <main>
    <!-- ABOUT -->
    <section id="about" aria-labelledby="about-title">
      <div class="section-title">
        <div class="badge">About</div>
        <h2 id="about-title" style="font-size:18px;">About Khudadad Schooling System</h2>
      </div>

      <div class="about">
        <div>
          <p><strong>Khudadad Schooling System</strong> is a community-focused school where children are guided to grow academically and personally. Founded with the mission to provide affordable, high-quality education, KDS offers a nurturing environment, experienced teachers, and a balanced curriculum that combines academics, arts, and sports.</p>

          <p style="margin-top:10px;">Our vision is to empower every child to reach their full potential — academically, socially, and emotionally. We celebrate curiosity, kindness, and creativity.</p>

          <ul style="margin-top:12px; color:#475569; list-style: none; padding-left:0;">
            <li>• Child-centered learning</li>
            <li>• Extracurricular clubs & sports</li>
            <li>• Regular parent-teacher communication</li>
            <li>• Safe and clean campus</li>
          </ul>
        </div>

        <div style="display:flex; flex-direction:column; gap:10px;">
          <div class="ad-card">
            <strong>School Hours</strong>
            <div class="muted" style="margin-top:6px;">Mon — Fri: 8:00 AM — 2:30 PM</div>
          </div>
          <div class="ad-card">
            <strong>Location</strong>
            <div class="muted" style="margin-top:6px;">Your town, District — Add full address here</div>
          </div>
        </div>
      </div>
    </section>

    <!-- ADMISSIONS -->
    <section id="admissions" aria-labelledby="admissions-title">
      <div class="section-title">
        <div class="badge">Admissions</div>
        <h2 id="admissions-title" style="font-size:18px;">Admissions & How to Apply</h2>
      </div>

      <div class="admissions">
        <div>
          <h3>Admission Steps</h3>
          <ol style="margin-top:8px; color:#475569; line-height:1.6;">
            <li>Visit the school office to collect the admission form or download the form (if uploaded).</li>
            <li>Submit the completed form with the child's birth certificate and two passport photos.</li>
            <li>Pay the admission processing fee at the office.</li>
            <li>Attend a short introduction/orientation session (if required).</li>
          </ol>

          <p style="margin-top:10px;" class="small">Note: Admission requirements vary by grade. Please contact the school for exact documentation and fee structure.</p>

          <div style="margin-top:12px;">
            <a class="btn btn-primary" href="#contact">Ask About Admission</a>
            <a class="btn" style="background:transparent; font-weight:700; margin-left:8px;" onclick="alert('For now, use the contact form to request the downloadable prospectus.');">Request Prospectus</a>
          </div>
        </div>

        <div>
          <div class="ad-card">
            <strong style="display:block; margin-bottom:8px;">Quick Info</strong>
            <div><span style="font-weight:700;">Admission open:</span> Yes</div>
            <div style="margin-top:6px;"><span style="font-weight:700;">Next intake:</span> September 2025</div>
            <div style="margin-top:6px;"><span style="font-weight:700;">Contact:</span> +92 300 0000000</div>
          </div>
        </div>
      </div>
    </section>

    <!-- GALLERY -->
    <section id="gallery" aria-labelledby="gallery-title">
      <div class="section-title">
        <div class="badge">Gallery</div>
        <h2 id="gallery-title" style="font-size:18px;">School Moments</h2>
      </div>

      <div class="gallery-grid" role="list">
        <!-- Placeholder images: replace src with real images when available -->
        <img src="https://via.placeholder.com/640x480?text=Play+Time" alt="Students playing" />
        <img src="https://via.placeholder.com/640x480?text=Art+Class" alt="Art class" />
        <img src="https://via.placeholder.com/640x480?text=Science+Activity" alt="Science activity" />
        <img src="https://via.placeholder.com/640x480?text=Sports+Day" alt="Sports day" />
        <img src="https://via.placeholder.com/640x480?text=School+Assembly" alt="School assembly" />
        <img src="https://via.placeholder.com/640x480?text=Classroom" alt="Classroom scene" />
      </div>
      <div style="margin-top:12px; text-align:center;">
        <small class="muted">Tip: Replace the placeholder images with real photos of your school for the best effect.</small>
      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" aria-labelledby="contact-title">
      <div class="section-title">
        <div class="badge">Contact</div>
        <h2 id="contact-title" style="font-size:18px;">Get in Touch</h2>
      </div>

      <div class="contact-grid">
        <div>
          <form id="contactForm" onsubmit="return handleContact(event)" novalidate>
            <label class="small">Full name</label>
            <input id="name" name="name" required placeholder="e.g. Ali Khan" />

            <label class="small">Email</label>
            <input id="email" name="email" type="email" required placeholder="you@example.com" />

            <label class="small">Message</label>
            <textarea id="message" name="message" required placeholder="Write your message (admission enquiry, visit request, etc.)"></textarea>

            <div style="display:flex; gap:10px; align-items:center;">
              <button type="submit" class="btn btn-primary">Send Message</button>
              <button type="button" class="btn" style="background:transparent;" onclick="fillExample()">Fill Example</button>
            </div>

            <div id="formResult" style="margin-top:10px; display:none;"></div>
            <p class="small" style="margin-top:8px;">Or call us at <strong>+92 300 0000000</strong> or visit the school office.</p>
          </form>
        </div>

        <div style="padding:12px; border-radius:10px; background: linear-gradient(180deg,#fff,#fbffef);">
          <h3 style="margin-bottom:8px;">School Details</h3>
          <p class="muted">Khudadad Schooling System<br/>
          Address: Your street, City, District<br/>
          Phone: +92 300 0000000<br/>
          Email: <a href="mailto:info@khudadad.edu.pk">info@khudadad.edu.pk</a></p>

          <div style="margin-top:12px;">
            <strong>Office Hours</strong>
            <div class="muted">Mon — Fri: 8:00 AM — 3:00 PM</div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <footer>
    <div style="padding:12px; border-radius:10px; display:inline-block; background:rgba(255,255,255,0.85); box-shadow:var(--shadow);">
      © <strong>Khudadad Schooling System</strong> • All rights reserved
    </div>
  </footer>

  <script>
    // Smooth scroll helper
    function scrollToSection(id){
      const el = document.getElementById(id);
      if(!el) return;
      el.scrollIntoView({behavior:'smooth', block:'start'});
    }

    // contact form handler (client-side only)
    function handleContact(e){
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const msg = document.getElementById('message').value.trim();
      const result = document.getElementById('formResult');

      if(!name || !email || !msg){
        result.style.display = 'block';
        result.className = '';
        result.classList.add('small');
        result.style.color = '#b91c1c';
        result.textContent = 'Please fill all fields before sending.';
        return false;
      }

      // Since there's no backend in this HTML-only version, we show a friendly message.
      result.style.display = 'block';
      result.className = '';
      result.classList.add('success');
      result.textContent = 'Thanks, ' + name.split(' ')[0] + '! Your message is noted. For real deployment, link this form to an email or server endpoint.';

      // Clear form after a short while
      setTimeout(() => {
        document.getElementById('contactForm').reset();
      }, 1200);

      return false;
    }

    // quick demo filler
    function fillExample(){
      document.getElementById('name').value = 'Aisha Khan';
      document.getElementById('email').value = 'aisha@example.com';
      document.getElementById('message').value = 'I would like information about admission for Grade 2. Please call me with details.';
    }

    // Reduce motion for some users
    (function(){
      const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
      if(prefersReduced){
        document.documentElement.style.scrollBehavior = 'auto';
      }
    })();
  </script>

</body>
</html># -
