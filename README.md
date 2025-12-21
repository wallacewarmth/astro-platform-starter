<!-- WALLACE WARMTH & SAFETY FOUNDATION – WEBSITE PACK (FREE HOSTING READY)

WHAT YOU GET
- 4 pages: Home, About, Get Involved, Contact
- 1 shared stylesheet: styles.css
- 1 shared script: script.js (copy-email + mailto form)

HOW TO PUBLISH ON NETLIFY
1) Create a folder on your computer named: wallace-warmth-site
2) Create these files inside that folder:
   - index.html
   - about.html
   - get-involved.html
   - contact.html
   - styles.css
   - script.js
3) Copy each section below into the matching file.
4) Netlify → Add new site → Deploy manually → drag the entire folder.

CONTACT EMAIL (already set)
wallacewarmth@gmail.com
PICKUP ONLY (already set)

--> 

<!-- ========================= index.html (HOME) ========================= -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Wallace Warmth & Safety Foundation | Fresno, CA</title>
  <meta name="description" content="Keeping Fresno warm and safe through winter outreach, supplies, and education. 501(c)(3) pending." />
  <meta property="og:title" content="Wallace Warmth & Safety Foundation" />
  <meta property="og:description" content="No one should die trying to stay warm. Donate supplies, volunteer, or request pickup." />
  <meta property="og:type" content="website" />
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="index.html" aria-label="Home">
        <div class="logo" aria-hidden="true">W</div>
        <div class="brand-text">
          <div class="brand-name">Wallace Warmth &amp; Safety Foundation</div>
          <div class="brand-sub">Fresno, California • 501(c)(3) pending</div>
        </div>
      </a>

      <nav class="nav">
        <a class="nav-link" href="about.html">About</a>
        <a class="nav-link" href="get-involved.html">Get Involved</a>
        <a class="nav-link" href="contact.html">Contact</a>
      </nav>

      <a class="btn btn-primary" href="get-involved.html#donate">Donate supplies</a>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-grid">
        <div class="hero-card">
          <span class="pill">🧡 No one should die trying to stay warm.</span>
          <h1>Warmth. Safety. Dignity.</h1>
          <p class="lead">
            We support Fresno’s unhoused neighbors with cold‑weather supplies and safety education to help prevent winter tragedies.
          </p>
          <div class="actions">
            <a class="btn btn-primary" href="get-involved.html#donate">Donate supplies</a>
            <a class="btn" href="get-involved.html#volunteer">Volunteer</a>
            <a class="btn" href="contact.html">Request pickup</a>
          </div>
          <p class="note">Pickup only for now. Email us to coordinate: <a href="mailto:wallacewarmth@gmail.com">wallacewarmth@gmail.com</a></p>
        </div>

        <aside class="hero-card alt">
          <h2 class="h2">Quick ways to help</h2>
          <ul class="checklist">
            <li><b>Donate supplies</b> (blankets, jackets, socks, gloves, sleeping bags, tents)</li>
            <li><b>Volunteer</b> (sorting, outreach support, pickups)</li>
            <li><b>Partner</b> (churches, businesses, community groups)</li>
          </ul>

          <div class="mini-card">
            <div class="mini-title">Most needed items</div>
            <div class="chips">
              <span class="chip">Blankets</span>
              <span class="chip">Jackets</span>
              <span class="chip">Socks (new)</span>
              <span class="chip">Gloves</span>
              <span class="chip">Sleeping bags</span>
              <span class="chip">Tents</span>
            </div>
            <div class="mini-actions">
              <a class="btn btn-small" href="mailto:wallacewarmth@gmail.com?subject=Supply%20Donation%20Pickup%20Request&body=Hi%20Wallace%20Warmth%20%26%20Safety%20Foundation%2C%0A%0AI%20would%20like%20to%20donate%3A%20%0A-%20%0A%0AMy%20general%20area%20in%20Fresno%3A%20%0APreferred%20pickup%20times%3A%20%0A%0AThank%20you!">Email pickup request</a>
              <button class="btn btn-small" id="copyEmail" type="button">Copy email</button>
            </div>
            <div class="hint" id="copied" aria-live="polite" hidden>Copied: wallacewarmth@gmail.com</div>
          </div>
        </aside>
      </div>
    </section>

    <section class="section">
      <div class="container">
        <div class="section-head">
          <h2 class="h2">What we do</h2>
          <p class="muted">Direct outreach + essential items + safety education for cold weather.</p>
        </div>

        <div class="grid3">
          <div class="card">
            <h3>Winter survival kits</h3>
            <p>We assemble and distribute practical cold‑weather supplies for immediate relief.</p>
          </div>
          <div class="card">
            <h3>Street outreach</h3>
            <p>We meet people where they are, with dignity, compassion, and consistency.</p>
          </div>
          <div class="card">
            <h3>Safety education</h3>
            <p>We share safe‑warming tips to reduce risks like carbon monoxide exposure.</p>
          </div>
        </div>

        <div class="banner">
          <div>
            <div class="banner-title">In loving memory</div>
            <div class="muted">Ronald Wallace and Denise Celis</div>
          </div>
          <a class="btn" href="about.html">Read our story</a>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-inner">
      <div>
        <div class="footer-brand">Wallace Warmth &amp; Safety Foundation</div>
        <div class="muted">Fresno, CA • 501(c)(3) pending</div>
      </div>
      <div class="footer-links">
        <a href="get-involved.html#donate">Donate supplies</a>
        <a href="get-involved.html#volunteer">Volunteer</a>
        <a href="contact.html">Contact</a>
      </div>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>

<!-- ========================= about.html (ABOUT) ========================= -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>About | Wallace Warmth & Safety Foundation</title>
  <meta name="description" content="Our story and mission to prevent cold-weather deaths among people experiencing homelessness in Fresno." />
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="index.html">
        <div class="logo" aria-hidden="true">W</div>
        <div class="brand-text">
          <div class="brand-name">Wallace Warmth &amp; Safety Foundation</div>
          <div class="brand-sub">Fresno, California • 501(c)(3) pending</div>
        </div>
      </a>
      <nav class="nav">
        <a class="nav-link" href="about.html" aria-current="page">About</a>
        <a class="nav-link" href="get-involved.html">Get Involved</a>
        <a class="nav-link" href="contact.html">Contact</a>
      </nav>
      <a class="btn btn-primary" href="get-involved.html#donate">Donate supplies</a>
    </div>
  </header>

  <main>
    <section class="page-hero">
      <div class="container">
        <h1 class="page-title">About</h1>
        <p class="lead">A Fresno-based community initiative created to protect life during cold weather and bring awareness to homelessness.</p>
      </div>
    </section>

    <section class="section">
      <div class="container grid2">
        <div class="card">
          <h2 class="h2">Our mission</h2>
          <p class="muted">We provide essential warmth supplies and safety education to people experiencing homelessness in Fresno, CA—especially during winter conditions.</p>
          <ul class="checklist">
            <li>Blankets, jackets, socks, gloves</li>
            <li>Sleeping bags and tents</li>
            <li>Outreach + safe warming information</li>
          </ul>
        </div>

        <div class="card">
          <h2 class="h2">In loving memory</h2>
          <p class="muted">
            This foundation honors <b>Ronald Wallace</b> and <b>Denise Celis</b>. Their lives mattered.
            We are committed to doing the work that helps prevent future loss.
          </p>
          <p class="note">If you would like to share resources, partner, or donate supplies, email: <a href="mailto:wallacewarmth@gmail.com">wallacewarmth@gmail.com</a></p>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="container">
        <div class="banner">
          <div>
            <div class="banner-title">Want to help right now?</div>
            <div class="muted">We can coordinate pickup-only donations.</div>
          </div>
          <a class="btn btn-primary" href="get-involved.html#donate">Donate supplies</a>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-inner">
      <div>
        <div class="footer-brand">Wallace Warmth &amp; Safety Foundation</div>
        <div class="muted">Fresno, CA • 501(c)(3) pending</div>
      </div>
      <div class="footer-links">
        <a href="index.html">Home</a>
        <a href="get-involved.html">Get involved</a>
        <a href="contact.html">Contact</a>
      </div>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>

<!-- ========================= get-involved.html (DONATE + VOLUNTEER) ========================= -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Get Involved | Wallace Warmth & Safety Foundation</title>
  <meta name="description" content="Donate supplies, volunteer, or partner with Wallace Warmth & Safety Foundation in Fresno." />
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="index.html">
        <div class="logo" aria-hidden="true">W</div>
        <div class="brand-text">
          <div class="brand-name">Wallace Warmth &amp; Safety Foundation</div>
          <div class="brand-sub">Fresno, California • 501(c)(3) pending</div>
        </div>
      </a>
      <nav class="nav">
        <a class="nav-link" href="about.html">About</a>
        <a class="nav-link" href="get-involved.html" aria-current="page">Get Involved</a>
        <a class="nav-link" href="contact.html">Contact</a>
      </nav>
      <a class="btn btn-primary" href="#donate">Donate supplies</a>
    </div>
  </header>

  <main>
    <section class="page-hero">
      <div class="container">
        <h1 class="page-title">Get Involved</h1>
        <p class="lead">Donate supplies, volunteer, or partner with us to keep Fresno warm and safe.</p>
      </div>
    </section>

    <section class="section" id="donate">
      <div class="container">
        <div class="section-head">
          <h2 class="h2">Donate supplies (Pickup only)</h2>
          <p class="muted">We coordinate pickup times and locations. Email us with what you have and your general area.</p>
        </div>

        <div class="chips big">
          <span class="chip">🧣 Blankets</span>
          <span class="chip">🧥 Jackets (all sizes)</span>
          <span class="chip">🧦 Socks (new preferred)</span>
          <span class="chip">🧤 Gloves</span>
          <span class="chip">🛏️ Sleeping bags</span>
          <span class="chip">⛺ Tents</span>
        </div>

        <div class="actions" style="margin-top:16px">
          <a class="btn btn-primary" href="mailto:wallacewarmth@gmail.com?subject=Supply%20Donation%20Pickup%20Request&body=Hi%20Wallace%20Warmth%20%26%20Safety%20Foundation%2C%0A%0AI%20would%20like%20to%20donate%3A%20%0A-%20%0A%0AMy%20general%20area%20in%20Fresno%3A%20%0APreferred%20pickup%20times%3A%20%0A%0AThank%20you!">Email pickup request</a>
          <button class="btn" id="copyEmail2" type="button">Copy email</button>
        </div>
        <div class="hint" id="copied2" aria-live="polite" hidden>Copied: wallacewarmth@gmail.com</div>

        <div class="divider"></div>

        <h3 class="h3">Donating tips</h3>
        <ul class="checklist">
          <li>If possible, place items in a bag/box and label them (e.g., “socks,” “blankets”).</li>
          <li>New socks/gloves are preferred for hygiene and comfort.</li>
          <li>Gently used jackets and sleeping bags are welcome if clean and in good condition.</li>
        </ul>
      </div>
    </section>

    <section class="section" id="volunteer">
      <div class="container">
        <div class="section-head">
          <h2 class="h2">Volunteer</h2>
          <p class="muted">Even a few hours helps. Tell us how you’d like to support.</p>
        </div>

        <div class="grid3">
          <div class="card">
            <h3>Supply sorting</h3>
            <p class="muted">Help organize donations into winter kits.</p>
          </div>
          <div class="card">
            <h3>Outreach support</h3>
            <p class="muted">Assist with distribution alongside a small team.</p>
          </div>
          <div class="card">
            <h3>Pickups & coordination</h3>
            <p class="muted">Help schedule and collect donated items.</p>
          </div>
        </div>

        <div class="actions" style="margin-top:16px">
          <a class="btn btn-primary" href="mailto:wallacewarmth@gmail.com?subject=Volunteer%20Interest&body=Hi%2C%0A%0AMy%20name%20is%3A%20%0AAvailability%3A%20%0AI%20can%20help%20with%3A%20(sorting%2Foutreach%2Fpickups%2Fsocial%20media%2Fother)%0A%0AThank%20you!">Email to volunteer</a>
          <a class="btn" href="contact.html">Contact form</a>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="container">
        <div class="banner">
          <div>
            <div class="banner-title">Business or church partner?</div>
            <div class="muted">We can organize a donation drive with your group.</div>
          </div>
          <a class="btn" href="mailto:wallacewarmth@gmail.com?subject=Partnership%20Inquiry">Email partnerships</a>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-inner">
      <div>
        <div class="footer-brand">Wallace Warmth &amp; Safety Foundation</div>
        <div class="muted">Fresno, CA • 501(c)(3) pending</div>
      </div>
      <div class="footer-links">
        <a href="index.html">Home</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
      </div>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>

<!-- ========================= contact.html (CONTACT) ========================= -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Contact | Wallace Warmth & Safety Foundation</title>
  <meta name="description" content="Contact Wallace Warmth & Safety Foundation for supply donations, volunteer opportunities, or partnerships." />
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="index.html">
        <div class="logo" aria-hidden="true">W</div>
        <div class="brand-text">
          <div class="brand-name">Wallace Warmth &amp; Safety Foundation</div>
          <div class="brand-sub">Fresno, California • 501(c)(3) pending</div>
        </div>
      </a>
      <nav class="nav">
        <a class="nav-link" href="about.html">About</a>
        <a class="nav-link" href="get-involved.html">Get Involved</a>
        <a class="nav-link" href="contact.html" aria-current="page">Contact</a>
      </nav>
      <a class="btn btn-primary" href="get-involved.html#donate">Donate supplies</a>
    </div>
  </header>

  <main>
    <section class="page-hero">
      <div class="container">
        <h1 class="page-title">Contact</h1>
        <p class="lead">Email is the fastest way to reach us while we’re in the early stages.</p>
      </div>
    </section>

    <section class="section">
      <div class="container grid2">
        <div class="card">
          <h2 class="h2">Email</h2>
          <p class="muted">For donation pickups, volunteering, or partnerships:</p>
          <p class="big-link"><a href="mailto:wallacewarmth@gmail.com">wallacewarmth@gmail.com</a></p>
          <div class="actions">
            <a class="btn btn-primary" href="mailto:wallacewarmth@gmail.com?subject=Donation%20Pickup%20Request">Request pickup</a>
            <button class="btn" id="copyEmail3" type="button">Copy email</button>
          </div>
          <div class="hint" id="copied3" aria-live="polite" hidden>Copied: wallacewarmth@gmail.com</div>
          <p class="note">Pickup only for now.</p>
        </div>

        <div class="card">
          <h2 class="h2">Message form</h2>
          <p class="muted">This opens your email app (no website database needed).</p>

          <form id="contactForm">
            <label class="label" for="name">Your name</label>
            <input class="input" id="name" name="name" placeholder="Your name" />

            <label class="label" for="phone">Phone (optional)</label>
            <input class="input" id="phone" name="phone" placeholder="(559) 555-1234" />

            <label class="label" for="subject">Subject</label>
            <input class="input" id="subject" name="subject" placeholder="Donation pickup / Volunteer / Partnership" />

            <label class="label" for="message">Message</label>
            <textarea class="textarea" id="message" name="message" placeholder="Tell us what you have to donate or how you’d like to help..."></textarea>

            <div class="actions" style="margin-top:12px">
              <button class="btn btn-primary" type="submit">Send email</button>
              <a class="btn" href="get-involved.html">Get involved</a>
            </div>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-inner">
      <div>
        <div class="footer-brand">Wallace Warmth &amp; Safety Foundation</div>
        <div class="muted">Fresno, CA • 501(c)(3) pending</div>
      </div>
      <div class="footer-links">
        <a href="index.html">Home</a>
        <a href="about.html">About</a>
        <a href="get-involved.html">Get involved</a>
      </div>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>

<!-- ========================= styles.css (SHARED STYLES) ========================= */ -->
:root{
  --bg:#0b0f14;
  --panel: rgba(16, 24, 38, .68);
  --panel2: rgba(16, 24, 38, .52);
  --border: rgba(255,255,255,.10);
  --text:#e9eef6;
  --muted:#b7c3d6;
  --accent:#ff6b6b;
  --shadow: 0 16px 44px rgba(0,0,0,.38);
  --radius:18px;
  --max: 1100px;
}
*{box-sizing:border-box}
html,body{height:100%}
body{
  margin:0;
  font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji","Segoe UI Emoji";
  color: var(--text);
  background:
    radial-gradient(1000px 600px at 10% 10%, rgba(110,231,255,.14), transparent 60%),
    radial-gradient(900px 500px at 90% 20%, rgba(255,107,107,.16), transparent 60%),
    var(--bg);
  line-height:1.55;
}
a{color:inherit}
.container{max-width:var(--max); margin:0 auto; padding:0 18px}

.site-header{
  position:sticky; top:0; z-index:50;
  backdrop-filter: blur(12px);
  background: rgba(11,15,20,.68);
  border-bottom: 1px solid var(--border);
}
.header-inner{
  display:flex; align-items:center; justify-content:space-between; gap:14px;
  padding:12px 0;
}
.brand{display:flex; gap:12px; align-items:center; text-decoration:none; min-width: 260px}
.logo{
  width:40px; height:40px; border-radius:14px;
  display:grid; place-items:center; font-weight:900;
  background: linear-gradient(135deg, rgba(255,107,107,.98), rgba(110,231,255,.86));
  color:#111;
  box-shadow: 0 10px 28px rgba(0,0,0,.35);
}
.brand-name{font-weight:800; font-size:14px; letter-spacing:.2px}
.brand-sub{font-size:12px; color:var(--muted)}

.nav{display:flex; gap:10px; flex-wrap:wrap; justify-content:flex-end}
.nav-link{
  text-decoration:none; font-size:13px; color:var(--muted);
  padding:8px 10px; border-radius:12px; border:1px solid transparent;
}
.nav-link:hover{color:var(--text); border-color:var(--border); background: rgba(255,255,255,.04)}
.nav-link[aria-current="page"]{color:var(--text); border-color:var(--border); background: rgba(255,255,255,.05)}

.btn{
  display:inline-flex; align-items:center; justify-content:center; gap:10px;
  padding:12px 14px;
  border-radius: 14px;
  border: 1px solid var(--border);
  background: rgba(255,255,255,.05);
  color: var(--text);
  text-decoration:none;
  font-weight: 700;
  cursor:pointer;
}
.btn:hover{background: rgba(255,255,255,.08)}
.btn-primary{
  background: linear-gradient(135deg, rgba(255,107,107,.98), rgba(255,107,107,.68));
  border-color: rgba(255,107,107,.45);
  color:#111;
}
.btn-primary:hover{filter: brightness(1.05)}
.btn-small{padding:10px 12px; border-radius:12px; font-size:13px}

.hero{padding:24px 0 10px}
.hero-grid{
  display:grid; grid-template-columns: 1.2fr .8fr; gap:14px;
}
@media (max-width: 900px){
  .hero-grid{grid-template-columns: 1fr}
  .brand{min-width: unset}
}
.hero-card{
  border:1px solid var(--border);
  background: var(--panel);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding:20px;
}
.hero-card.alt{background: var(--panel2)}

.pill{
  display:inline-flex; align-items:center; gap:8px;
  border:1px solid var(--border);
  background: rgba(255,255,255,.04);
  padding:6px 10px;
  border-radius: 999px;
  color: var(--muted);
  font-size:12px;
}

h1{margin:10px 0 8px; font-size:42px; line-height:1.06}
@media (max-width: 520px){h1{font-size:34px}}

.h2{margin:0; font-size:22px}
.h3{margin:0; font-size:16px}
.lead{margin:0; color: var(--muted); font-size:16px; max-width: 720px}
.muted{color: var(--muted)}
.note{margin-top:12px; color: var(--muted); font-size:13px}

.section{padding:18px 0}
.section-head{display:flex; flex-direction:column; gap:6px; margin-bottom: 12px}

.grid3{display:grid; grid-template-columns: repeat(3, 1fr); gap:12px}
.grid2{display:grid; grid-template-columns: 1fr 1fr; gap:12px}
@media (max-width: 900px){.grid3{grid-template-columns:1fr} .grid2{grid-template-columns:1fr}}

.card{
  border:1px solid var(--border);
  background: var(--panel);
  border-radius: var(--radius);
  padding:16px;
}
.card p{margin:8px 0 0}

.actions{display:flex; gap:10px; flex-wrap:wrap; margin-top: 14px}

.checklist{margin:12px 0 0 18px; padding:0; color: var(--muted)}
.checklist li{margin:8px 0}

.mini-card{
  margin-top:14px;
  padding:14px;
  border-radius: 16px;
  border:1px solid var(--border);
  background: rgba(255,255,255,.03);
}
.mini-title{font-weight:800; font-size:13px}

.chips{display:flex; flex-wrap:wrap; gap:10px; margin-top:10px}
.chips.big{margin-top: 12px}
.chip{
  padding:10px 12px;
  border-radius:999px;
  border:1px solid var(--border);
  background: rgba(255,255,255,.03);
  font-size:13px;
}

.mini-actions{display:flex; gap:10px; flex-wrap:wrap; margin-top: 12px}

.banner{
  margin-top:14px;
  border:1px solid var(--border);
  background: rgba(255,255,255,.03);
  border-radius: var(--radius);
  padding:16px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:12px;
}
@media (max-width: 640px){.banner{flex-direction:column; align-items:flex-start}}
.banner-title{font-weight:900}

.page-hero{padding:22px 0 6px}
.page-title{margin:0; font-size:34px}

.divider{height:1px; background: var(--border); margin:18px 0}

.label{display:block; font-size:13px; color: var(--muted); margin:10px 0 6px}
.input,.textarea{
  width:100%;
  padding:12px 12px;
  border-radius: 14px;
  border:1px solid var(--border);
  background: rgba(255,255,255,.03);
  color: var(--text);
  outline:none;
  font-size: 14px;
}
.textarea{min-height:120px; resize:vertical}

.big-link{font-size:18px; font-weight:900; margin:10px 0 0}
.hint{margin-top:10px; font-size:12px; color: var(--muted)}

.footer{padding:22px 0; border-top:1px solid var(--border); margin-top: 18px}
.footer-inner{display:flex; align-items:center; justify-content:space-between; gap:12px; flex-wrap:wrap}
.footer-brand{font-weight:900}
.footer-links{display:flex; gap:12px; flex-wrap:wrap}
.footer-links a{color:var(--muted); text-decoration:none; font-size:13px}
.footer-links a:hover{color:var(--text)}

/* ========================= script.js (SHARED JS) ========================= */

<!-- ========================= script.js (SHARED JS) ========================= -->
// Copy email buttons
function wireCopy(btnId, hintId){
  const btn = document.getElementById(btnId);
  const hint = document.getElementById(hintId);
  if(!btn) return;
  btn.addEventListener('click', async () => {
    try{
      await navigator.clipboard.writeText('wallacewarmth@gmail.com');
      if(hint){ hint.hidden = false; setTimeout(() => hint.hidden = true, 2200); }
    }catch(e){
      alert('Email: wallacewarmth@gmail.com');
    }
  });
}
wireCopy('copyEmail','copied');
wireCopy('copyEmail2','copied2');
wireCopy('copyEmail3','copied3');

// Mailto contact form (on contact.html)
const form = document.getElementById('contactForm');
if(form){
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    const name = document.getElementById('name')?.value?.trim() || '';
    const phone = document.getElementById('phone')?.value?.trim() || '';
    const subject = document.getElementById('subject')?.value?.trim() || 'Message from website';
    const message = document.getElementById('message')?.value?.trim() || '';

    const bodyLines = [];
    if(name) bodyLines.push(`Name: ${name}`);
    if(phone) bodyLines.push(`Phone: ${phone}`);
    bodyLines.push('');
    bodyLines.push(message);

    const mailto = `mailto:wallacewarmth@gmail.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyLines.join('\n'))}`;
    window.location.href = mailto;
  });
}
