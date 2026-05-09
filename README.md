<!DOCTYPE html>

<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PAD — Book Your Dyno Session</title>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=IBM+Plex+Mono:wght@400;500;700&family=IBM+Plex+Sans:wght@300;400;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --red: #e8271a;
      --orange: #ff6b1a;
      --black: #0a0a0a;
      --dark: #111111;
      --mid: #1c1c1c;
      --border: #2a2a2a;
      --text: #f0ece4;
      --muted: #888;
      --accent: #ffcc00;
    }

```
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; }

body {
  background: var(--black);
  color: var(--text);
  font-family: 'IBM Plex Sans', sans-serif;
  min-height: 100vh;
  overflow-x: hidden;
}

/* NOISE OVERLAY */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none;
  z-index: 1000;
  opacity: 0.4;
}

/* HEADER */
header {
  position: relative;
  padding: 0;
  overflow: hidden;
  background: var(--dark);
  border-bottom: 2px solid var(--red);
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.2rem 2rem;
  position: relative;
  z-index: 2;
}

.logo {
  font-family: 'Bebas Neue', sans-serif;
  font-size: 2.8rem;
  letter-spacing: 0.08em;
  line-height: 1;
}

.logo span { color: var(--red); }

.header-contact {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.25rem;
}

.contact-link {
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.65rem;
  font-weight: 500;
  color: var(--muted);
  text-decoration: none;
  letter-spacing: 0.08em;
  transition: color 0.2s;
}

.contact-link:hover { color: var(--accent); }

@media (max-width: 500px) {
  .header-contact { display: none; }
}

/* HERO */
.hero {
  position: relative;
  padding: 5rem 2rem 4rem;
  overflow: hidden;
  text-align: center;
}

.hero-bg-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-family: 'Bebas Neue', sans-serif;
  font-size: clamp(8rem, 25vw, 22rem);
  color: rgba(232,39,26,0.04);
  letter-spacing: -0.02em;
  white-space: nowrap;
  pointer-events: none;
  user-select: none;
}

.hero h1 {
  font-family: 'Bebas Neue', sans-serif;
  font-size: clamp(3rem, 9vw, 7rem);
  line-height: 0.9;
  letter-spacing: 0.04em;
  position: relative;
  z-index: 2;
}

.hero h1 .line-red { color: var(--red); display: block; }

.hero-sub {
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.8rem;
  color: var(--muted);
  letter-spacing: 0.2em;
  text-transform: uppercase;
  margin-top: 1.5rem;
  position: relative;
  z-index: 2;
}

.hero-divider {
  display: flex;
  align-items: center;
  gap: 1rem;
  justify-content: center;
  margin: 2rem auto 0;
  max-width: 400px;
  position: relative;
  z-index: 2;
}

.hero-divider::before,
.hero-divider::after {
  content: '';
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--border));
}

.hero-divider::after {
  background: linear-gradient(90deg, var(--border), transparent);
}

.hero-divider span {
  font-family: 'Bebas Neue', sans-serif;
  font-size: 0.75rem;
  letter-spacing: 0.3em;
  color: var(--red);
}

/* SCROLL INDICATOR */
.scroll-down {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.4rem;
  margin-top: 2rem;
  position: relative;
  z-index: 2;
  animation: bounce 2s infinite;
}

.scroll-down span {
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.6rem;
  letter-spacing: 0.25em;
  color: var(--muted);
  text-transform: uppercase;
}

.scroll-arrow {
  width: 20px;
  height: 20px;
  border-right: 2px solid var(--red);
  border-bottom: 2px solid var(--red);
  transform: rotate(45deg);
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(6px); }
}

/* FORM SECTION */
.form-section {
  max-width: 780px;
  margin: 0 auto;
  padding: 2rem 1.5rem 5rem;
}

.section-label {
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.65rem;
  letter-spacing: 0.3em;
  color: var(--red);
  text-transform: uppercase;
  margin-bottom: 0.5rem;
}

/* STEP GROUPS */
.form-group-block {
  background: var(--dark);
  border: 1px solid var(--border);
  border-left: 3px solid var(--red);
  margin-bottom: 1.5rem;
  position: relative;
  animation: fadeUp 0.5s ease both;
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.form-group-block:nth-child(1) { animation-delay: 0.1s; }
.form-group-block:nth-child(2) { animation-delay: 0.2s; }
.form-group-block:nth-child(3) { animation-delay: 0.3s; }
.form-group-block:nth-child(4) { animation-delay: 0.4s; }
.form-group-block:nth-child(5) { animation-delay: 0.5s; }
.form-group-block:nth-child(6) { animation-delay: 0.6s; }

.block-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.2rem 0.8rem;
  border-bottom: 1px solid var(--border);
}

.step-num {
  font-family: 'Bebas Neue', sans-serif;
  font-size: 1.6rem;
  color: var(--red);
  line-height: 1;
  min-width: 30px;
}

.block-title {
  font-family: 'Bebas Neue', sans-serif;
  font-size: 1.1rem;
  letter-spacing: 0.1em;
  color: var(--text);
}

.block-body {
  padding: 1.2rem;
  display: grid;
  gap: 1rem;
}

.row-2 { grid-template-columns: 1fr 1fr; }
.row-3 { grid-template-columns: 1fr 1fr 1fr; }

@media (max-width: 600px) {
  .row-2, .row-3 { grid-template-columns: 1fr; }
}

/* FIELD */
.field { display: flex; flex-direction: column; gap: 0.4rem; }

.field label {
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.65rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--muted);
}

.field input,
.field select,
.field textarea {
  background: var(--mid);
  border: 1px solid var(--border);
  color: var(--text);
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 0.95rem;
  padding: 0.75rem 1rem;
  outline: none;
  transition: border-color 0.2s, background 0.2s;
  appearance: none;
  -webkit-appearance: none;
  width: 100%;
}

.field select {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6' viewBox='0 0 10 6'%3E%3Cpath d='M0 0l5 6 5-6z' fill='%23888'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 1rem center;
  padding-right: 2.5rem;
}

.field textarea {
  resize: vertical;
  min-height: 110px;
  line-height: 1.5;
}

.field input:focus,
.field select:focus,
.field textarea:focus {
  border-color: var(--red);
  background: #1a1010;
}

.field input::placeholder,
.field textarea::placeholder { color: #444; }

/* CHECKBOX GROUP */
.check-group {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 0.6rem;
}

.check-item {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  cursor: pointer;
  padding: 0.7rem 0.9rem;
  background: var(--mid);
  border: 1px solid var(--border);
  transition: border-color 0.15s, background 0.15s;
}

.check-item:hover { border-color: var(--red); background: #1a1010; }

.check-item input[type="checkbox"] { display: none; }

.check-box {
  width: 16px;
  height: 16px;
  border: 2px solid var(--border);
  flex-shrink: 0;
  position: relative;
  transition: border-color 0.15s, background 0.15s;
}

.check-item input[type="checkbox"]:checked ~ .check-box {
  border-color: var(--red);
  background: var(--red);
}

.check-item input[type="checkbox"]:checked ~ .check-box::after {
  content: '';
  position: absolute;
  left: 3px;
  top: 0px;
  width: 5px;
  height: 9px;
  border-right: 2px solid white;
  border-bottom: 2px solid white;
  transform: rotate(45deg);
}

.check-item input[type="checkbox"]:checked ~ .check-label { color: var(--text); }

.check-label {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 0.82rem;
  color: var(--muted);
  transition: color 0.15s;
}

/* RADIO GROUP */
.radio-group {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap: 0.6rem;
}

.radio-item {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  cursor: pointer;
  padding: 0.7rem 0.9rem;
  background: var(--mid);
  border: 1px solid var(--border);
  transition: border-color 0.15s, background 0.15s;
}

.radio-item:hover { border-color: var(--orange); background: #181510; }

.radio-item input[type="radio"] { display: none; }

.radio-dot {
  width: 16px;
  height: 16px;
  border: 2px solid var(--border);
  border-radius: 50%;
  flex-shrink: 0;
  position: relative;
  transition: border-color 0.15s;
}

.radio-item input[type="radio"]:checked ~ .radio-dot {
  border-color: var(--orange);
}

.radio-item input[type="radio"]:checked ~ .radio-dot::after {
  content: '';
  position: absolute;
  inset: 2px;
  background: var(--orange);
  border-radius: 50%;
}

.radio-item input[type="radio"]:checked ~ .radio-label { color: var(--text); }

.radio-label {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 0.82rem;
  color: var(--muted);
  transition: color 0.15s;
}

/* DATE/TIME PICKER */
.datetime-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

@media (max-width: 500px) { .datetime-row { grid-template-columns: 1fr; } }

input[type="date"],
input[type="time"] { color-scheme: dark; }

/* SUBMIT */
.submit-wrap {
  margin-top: 2rem;
  animation: fadeUp 0.5s 0.7s ease both;
}

.btn-submit {
  width: 100%;
  background: var(--red);
  color: white;
  border: none;
  font-family: 'Bebas Neue', sans-serif;
  font-size: 1.5rem;
  letter-spacing: 0.12em;
  padding: 1.2rem 2rem;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  transition: background 0.2s, transform 0.1s;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.8rem;
}

.btn-submit:hover { background: #c41e13; }
.btn-submit:active { transform: scale(0.99); }

.btn-submit .btn-icon {
  width: 22px;
  height: 22px;
  border: 2px solid rgba(255,255,255,0.6);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.9rem;
}

/* SUCCESS STATE */
.success-screen {
  display: none;
  text-align: center;
  padding: 4rem 2rem;
  animation: fadeUp 0.5s ease both;
}

.success-screen.active { display: block; }

.success-icon {
  width: 80px;
  height: 80px;
  border: 3px solid var(--red);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 2rem;
  font-size: 2rem;
}

.success-screen h2 {
  font-family: 'Bebas Neue', sans-serif;
  font-size: 3rem;
  letter-spacing: 0.06em;
  margin-bottom: 0.8rem;
}

.success-screen h2 span { color: var(--red); }

.success-screen p {
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.75rem;
  color: var(--muted);
  letter-spacing: 0.1em;
  line-height: 1.8;
}

.booking-ref {
  display: inline-block;
  margin-top: 1.5rem;
  background: var(--mid);
  border: 1px solid var(--red);
  padding: 0.8rem 1.5rem;
  font-family: 'IBM Plex Mono', monospace;
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 0.2em;
  color: var(--accent);
}

/* FOOTER */
footer {
  border-top: 1px solid var(--border);
  padding: 1.5rem 2rem;
  text-align: center;
}

footer p {
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.6rem;
  color: #444;
  letter-spacing: 0.15em;
  text-transform: uppercase;
}

/* REQUIRED STAR */
.req { color: var(--red); margin-left: 2px; }

/* HIGHLIGHT BORDER ON INVALID */
.field input:invalid:not(:placeholder-shown),
.field select:invalid:not([value=""]) {
  border-color: #553;
}

/* PROGRESS BAR */
.progress-bar {
  position: fixed;
  top: 0;
  left: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--red), var(--orange));
  width: 0%;
  transition: width 0.3s ease;
  z-index: 9999;
}

/* TACHOMETER ACCENT */
.tacho-accent {
  display: flex;
  gap: 3px;
  justify-content: center;
  margin: 0.5rem 0 2rem;
}

.tacho-bar {
  width: 4px;
  background: var(--border);
  border-radius: 2px;
  transition: background 0.2s, height 0.2s;
}

.tacho-bar.active { background: var(--red); }

.field-hint {
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.6rem;
  color: #555;
  letter-spacing: 0.05em;
}
```

  </style>
</head>
<body>

<div class="progress-bar" id="progressBar"></div>

<header>
  <div class="header-inner">
    <div class="logo">PA<span>D</span></div>
    <div class="header-contact">
      <a href="tel:6267660164" class="contact-link">&#128222; (626) 766-0164</a>
      <a href="mailto:PADEVELOPMENT@gmail.com" class="contact-link">&#9993; PADEVELOPMENT@gmail.com</a>
    </div>
  </div>
</header>

<section class="hero">
  <div class="hero-bg-text">PAD</div>
  <h1>
    BOOK YOUR
    <span class="line-red">DYNO SESSION</span>
  </h1>
  <p class="hero-sub">Precision Automotive Development &mdash; ECU Tuning &amp; Performance Mapping</p>
  <div class="hero-divider"><span>&#9632;</span></div>
  <div class="tacho-accent" id="tachoAnim"></div>
  <div class="scroll-down">
    <span>Fill in details</span>
    <div class="scroll-arrow"></div>
  </div>
</section>

<!-- BOOKING FORM -->

<section class="form-section" id="formSection">

  <form id="bookingForm" action="https://formspree.io/f/PADEVELOPMENT@gmail.com" method="POST" novalidate>

```
<!-- BLOCK 1: YOUR DETAILS -->
<div class="form-group-block">
  <div class="block-header">
    <div class="step-num">01</div>
    <div class="block-title">Your Details</div>
  </div>
  <div class="block-body row-2">
    <div class="field">
      <label>Full Name <span class="req">*</span></label>
      <input type="text" name="name" placeholder="John Smith" required />
    </div>
    <div class="field">
      <label>Phone Number <span class="req">*</span></label>
      <input type="tel" name="phone" placeholder="+44 7700 000000" required />
    </div>
    <div class="field">
      <label>Email Address <span class="req">*</span></label>
      <input type="email" name="email" placeholder="you@email.com" required />
    </div>
    <div class="field">
      <label>How did you find us?</label>
      <select name="referral">
        <option value="">— Select —</option>
        <option>QR Code / Flyer</option>
        <option>Instagram</option>
        <option>Facebook</option>
        <option>Word of Mouth</option>
        <option>Google Search</option>
        <option>Other</option>
      </select>
    </div>
  </div>
</div>

<!-- BLOCK 2: VEHICLE INFO -->
<div class="form-group-block">
  <div class="block-header">
    <div class="step-num">02</div>
    <div class="block-title">Vehicle Information</div>
  </div>
  <div class="block-body row-3">
    <div class="field">
      <label>Make <span class="req">*</span></label>
      <input type="text" name="make" placeholder="e.g. Subaru" required />
    </div>
    <div class="field">
      <label>Model <span class="req">*</span></label>
      <input type="text" name="model" placeholder="e.g. Impreza WRX" required />
    </div>
    <div class="field">
      <label>Year <span class="req">*</span></label>
      <input type="number" name="year" placeholder="e.g. 2003" min="1960" max="2026" required />
    </div>
    <div class="field">
      <label>Engine</label>
      <input type="text" name="engine" placeholder="e.g. EJ207 2.0T" />
    </div>
    <div class="field">
      <label>Transmission</label>
      <select name="transmission">
        <option value="">— Select —</option>
        <option>Manual</option>
        <option>Automatic</option>
        <option>DSG / DCT</option>
        <option>Sequential</option>
        <option>CVT</option>
      </select>
    </div>
    <div class="field">
      <label>Drive Type</label>
      <select name="drive">
        <option value="">— Select —</option>
        <option>FWD</option>
        <option>RWD</option>
        <option>AWD / 4WD</option>
      </select>
    </div>
    <div class="field" style="grid-column: 1 / -1;">
      <label>Number Plate / VIN (optional)</label>
      <input type="text" name="plate" placeholder="e.g. AB12 CDE" />
      <span class="field-hint">Helps us pull up your car quickly on the day</span>
    </div>
  </div>
</div>

<!-- BLOCK 3: ECU INFO -->
<div class="form-group-block">
  <div class="block-header">
    <div class="step-num">03</div>
    <div class="block-title">ECU &amp; Fuelling</div>
  </div>
  <div class="block-body">
    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem;">
      <div class="field">
        <label>ECU Type / Brand <span class="req">*</span></label>
        <select name="ecu" required>
          <option value="">— Select ECU —</option>
          <optgroup label="OEM / Factory">
            <option>OEM (Stock ECU)</option>
          </optgroup>
          <optgroup label="Aftermarket Standalone">
            <option>Haltech Elite</option>
            <option>Haltech Nexus</option>
            <option>MoTeC M1</option>
            <option>MoTeC M130 / M150</option>
            <option>Link ECU (G4X / G4+)</option>
            <option>AEM Infinity</option>
            <option>Syvecs</option>
            <option>EcuMaster EMU</option>
            <option>ECUTEK (Subaru / Nissan)</option>
            <option>Cobb Accessport</option>
            <option>Alientech KESS / K-TAG</option>
            <option>OMEX</option>
            <option>Emerald K6</option>
            <option>Megasquirt / MS3Pro</option>
            <option>Other (specify below)</option>
          </optgroup>
          <optgroup label="OBD Flash / Piggyback">
            <option>JB4</option>
            <option>Burger Motorsports</option>
            <option>BEF Flash</option>
            <option>Tunit / Diesel Flash</option>
          </optgroup>
        </select>
      </div>
      <div class="field">
        <label>Fuel Type <span class="req">*</span></label>
        <select name="fuel" required>
          <option value="">— Select —</option>
          <option>Petrol (RON 95)</option>
          <option>Petrol (RON 98)</option>
          <option>Petrol (RON 100+)</option>
          <option>Diesel</option>
          <option>E85 Ethanol</option>
          <option>Flex Fuel (E85 capable)</option>
          <option>LPG</option>
        </select>
      </div>
    </div>
    <div class="field">
      <label>ECU Notes / Software Version</label>
      <input type="text" name="ecuNotes" placeholder="e.g. Link G4X v6.21, current base map unknown" />
    </div>
    <div class="field">
      <label>Estimated Current Power (if known)</label>
      <input type="text" name="currentPower" placeholder="e.g. ~280whp / stock unknown" />
    </div>
  </div>
</div>

<!-- BLOCK 4: MODIFICATIONS -->
<div class="form-group-block">
  <div class="block-header">
    <div class="step-num">04</div>
    <div class="block-title">Modifications</div>
  </div>
  <div class="block-body">
    <div class="section-label">Tick all that apply</div>
    <div class="check-group">
      <label class="check-item">
        <input type="checkbox" name="mods" value="Turbo Upgrade" />
        <div class="check-box"></div>
        <span class="check-label">Turbo Upgrade</span>
      </label>
      <label class="check-item">
        <input type="checkbox" name="mods" value="Supercharger" />
        <div class="check-box"></div>
        <span class="check-label">Supercharger</span>
      </label>
      <label class="check-item">
        <input type="checkbox" name="mods" value="Intercooler" />
        <div class="check-box"></div>
        <span class="check-label">Intercooler</span>
      </label>
      <label class="check-item">
        <input type="checkbox" name="mods" value="Exhaust" />
        <div class="check-box"></div>
        <span class="check-label">Exhaust</span>
      </label>
      <label class="check-item">
        <input type="checkbox" name="mods" value="Intake / Induction" />
        <div class="check-box"></div>
        <span class="check-label">Intake / Induction</span>
      </label>
      <label class="check-item">
        <input type="checkbox" name="mods" value="Injector Upgrade" />
        <div class="check-box"></div>
        <span class="check-label">Injector Upgrade</span>
      </label>
      <label class="check-item">
        <input type="checkbox" name="mods" value="Fuel Pump" />
        <div class="check-box"></div>
        <span class="check-label">Fuel Pump Upgrade</span>
      </label>
      <label class="check-item">
        <input type="checkbox" name="mods" value="Camshafts" />
        <div class="check-box"></div>
        <span class="check-label">Camshafts</span>
      </label>
      <label class="check-item">
        <input type="checkbox" name="mods" value="Heads / Ports" />
        <div class="check-box"></div>
        <span class="check-label">Heads / Porting</span>
      </label>
      <label class="check-item">
        <input type="checkbox" name="mods" value="Flex Fuel Kit" />
        <div class="check-box"></div>
        <span class="check-label">Flex Fuel Kit</span>
      </label>
      <label class="check-item">
        <input type="checkbox" name="mods" value="Launch Control" />
        <div class="check-box"></div>
        <span class="check-label">Launch Control</span>
      </label>
      <label class="check-item">
        <input type="checkbox" name="mods" value="Flat Shift / Anti-Lag" />
        <div class="check-box"></div>
        <span class="check-label">Anti-Lag / Flat Shift</span>
      </label>
    </div>
    <div class="field" style="margin-top: 0.5rem;">
      <label>Other Modifications</label>
      <input type="text" name="otherMods" placeholder="List any other relevant mods..." />
    </div>
  </div>
</div>

<!-- BLOCK 5: WHAT YOU WANT -->
<div class="form-group-block">
  <div class="block-header">
    <div class="step-num">05</div>
    <div class="block-title">What Do You Want From This Session?</div>
  </div>
  <div class="block-body">
    <div class="section-label">Service Type <span class="req">*</span></div>
    <div class="radio-group">
      <label class="radio-item">
        <input type="radio" name="service" value="Full Power Tune" required />
        <div class="radio-dot"></div>
        <span class="radio-label">Full Power Tune</span>
      </label>
      <label class="radio-item">
        <input type="radio" name="service" value="Economy / Efficiency Tune" />
        <div class="radio-dot"></div>
        <span class="radio-label">Economy Tune</span>
      </label>
      <label class="radio-item">
        <input type="radio" name="service" value="Base Map Only" />
        <div class="radio-dot"></div>
        <span class="radio-label">Base Map Only</span>
      </label>
      <label class="radio-item">
        <input type="radio" name="service" value="Remap / Reflash" />
        <div class="radio-dot"></div>
        <span class="radio-label">Remap / Reflash</span>
      </label>
      <label class="radio-item">
        <input type="radio" name="service" value="Dyno Power Run" />
        <div class="radio-dot"></div>
        <span class="radio-label">Dyno Power Run</span>
      </label>
      <label class="radio-item">
        <input type="radio" name="service" value="Diagnostics" />
        <div class="radio-dot"></div>
        <span class="radio-label">Diagnostics</span>
      </label>
      <label class="radio-item">
        <input type="radio" name="service" value="Rolling Road Day" />
        <div class="radio-dot"></div>
        <span class="radio-label">Rolling Road Day</span>
      </label>
      <label class="radio-item">
        <input type="radio" name="service" value="Not Sure — Advice Needed" />
        <div class="radio-dot"></div>
        <span class="radio-label">Not Sure — Advise Me</span>
      </label>
    </div>
    <div class="field" style="margin-top: 0.8rem;">
      <label>Power / Goal Target (optional)</label>
      <input type="text" name="target" placeholder="e.g. Aiming for 400whp on E85, safe daily driver" />
    </div>
    <div class="field">
      <label>Additional Notes / Special Requests</label>
      <textarea name="notes" placeholder="Tell us anything else about your car, known issues, what you want to achieve, budget etc."></textarea>
    </div>
  </div>
</div>

<!-- BLOCK 6: DATE & TIME -->
<div class="form-group-block">
  <div class="block-header">
    <div class="step-num">06</div>
    <div class="block-title">Preferred Date &amp; Time</div>
  </div>
  <div class="block-body">
    <div class="datetime-row">
      <div class="field">
        <label>Preferred Date <span class="req">*</span></label>
        <input type="date" name="date" required />
      </div>
      <div class="field">
        <label>Preferred Time Slot <span class="req">*</span></label>
        <select name="timeslot" required>
          <option value="">— Select Slot —</option>
          <option>08:00 – 10:00</option>
          <option>10:00 – 12:00</option>
          <option>12:00 – 14:00</option>
          <option>14:00 – 16:00</option>
          <option>16:00 – 18:00</option>
        </select>
      </div>
    </div>
    <div class="field">
      <label>Alternative Date (if first choice unavailable)</label>
      <input type="date" name="altDate" />
    </div>
    <div class="field">
      <label>Estimated Session Duration Needed</label>
      <select name="duration">
        <option value="">— Not Sure —</option>
        <option>Half Day (~3–4 hrs)</option>
        <option>Full Day (~6–8 hrs)</option>
        <option>Quick Run (1–2 hrs)</option>
      </select>
    </div>
  </div>
</div>

<!-- SUBMIT -->
<div class="submit-wrap">
  <button type="submit" class="btn-submit">
    <span>CONFIRM BOOKING REQUEST</span>
    <div class="btn-icon">&#9654;</div>
  </button>
</div>
```

  </form>

  <!-- SUCCESS -->

  <div class="success-screen" id="successScreen">
    <div class="success-icon">&#10003;</div>
    <h2>BOOKING <span>CONFIRMED</span></h2>
    <p>
      YOUR REQUEST HAS BEEN RECEIVED<br />
      WE'LL BE IN TOUCH WITHIN 24 HOURS TO CONFIRM YOUR SLOT<br />
      PLEASE HAVE YOUR CAR READY &amp; FUELLED ON THE DAY
    </p>
    <div class="booking-ref" id="bookingRef">REF: —</div>
    <p style="margin-top: 2rem; font-size: 0.6rem;">Questions? Call us at <strong style="color:var(--text)">(626) 766-0164</strong> or email <strong style="color:var(--text)">PADEVELOPMENT@gmail.com</strong></p>
  </div>

</section>

<footer>
  <p>PRECISION AUTOMOTIVE DEVELOPMENT &mdash; (626) 766-0164 &mdash; PADEVELOPMENT@gmail.com &mdash; &copy; 2026</p>
</footer>

<script>
  // Tacho animation
  const tacho = document.getElementById('tachoAnim');
  const heights = [8,12,18,24,30,26,34,40,36,44,50,44,36,30,24,18,12,8];
  heights.forEach((h, i) => {
    const bar = document.createElement('div');
    bar.className = 'tacho-bar';
    bar.style.height = h + 'px';
    tacho.appendChild(bar);
  });

  // Animate tacho bars on load
  const bars = tacho.querySelectorAll('.tacho-bar');
  let idx = 0;
  function animateTacho() {
    bars.forEach((b, i) => b.classList.remove('active'));
    bars[idx].classList.add('active');
    idx = (idx + 1) % bars.length;
  }
  setInterval(animateTacho, 100);

  // Progress bar on scroll
  window.addEventListener('scroll', () => {
    const scrollTop = window.scrollY;
    const docHeight = document.body.scrollHeight - window.innerHeight;
    const pct = (scrollTop / docHeight) * 100;
    document.getElementById('progressBar').style.width = pct + '%';
  });

  // Set min date to today
  const today = new Date().toISOString().split('T')[0];
  document.querySelectorAll('input[type="date"]').forEach(d => d.min = today);

  // Generate booking ref
  function genRef() {
    const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
    let ref = 'PAD-';
    for (let i = 0; i < 8; i++) ref += chars[Math.floor(Math.random() * chars.length)];
    return ref;
  }

  // Form submit with Formspree
  document.getElementById('bookingForm').addEventListener('submit', async function(e) {
    e.preventDefault();

    // Basic validation
    const required = this.querySelectorAll('[required]');
    let valid = true;
    required.forEach(field => {
      if (!field.value.trim()) {
        field.style.borderColor = 'var(--red)';
        valid = false;
        field.addEventListener('input', () => field.style.borderColor = '', {once: true});
      }
    });

    // Check service radio
    const serviceVal = document.querySelector('input[name="service"]:checked');
    if (!serviceVal) {
      valid = false;
      document.querySelectorAll('.radio-item').forEach(r => {
        r.style.borderColor = 'var(--red)';
        setTimeout(() => r.style.borderColor = '', 2000);
      });
    }

    if (!valid) {
      const firstErr = this.querySelector('[style*="red"]');
      if (firstErr) firstErr.scrollIntoView({behavior: 'smooth', block: 'center'});
      return;
    }

    // Collect checked mods
    const checkedMods = [...document.querySelectorAll('input[name="mods"]:checked')].map(c => c.value).join(', ');

    // Build form data for Formspree
    const formData = new FormData(this);
    if (checkedMods) formData.set('modifications', checkedMods);

    // Update button state
    const btn = this.querySelector('.btn-submit');
    btn.innerHTML = '<span>SENDING...</span>';
    btn.disabled = true;

    try {
      const response = await fetch('https://formspree.io/f/xvzlwbwl', {
        method: 'POST',
        body: formData,
        headers: { 'Accept': 'application/json' }
      });

      if (response.ok) {
        // Show success
        document.getElementById('bookingForm').style.display = 'none';
        const suc = document.getElementById('successScreen');
        suc.classList.add('active');
        document.getElementById('bookingRef').textContent = genRef();
        suc.scrollIntoView({behavior: 'smooth', block: 'start'});
        document.getElementById('progressBar').style.width = '100%';
      } else {
        btn.innerHTML = '<span>SUBMISSION FAILED — TRY AGAIN</span>';
        btn.disabled = false;
        btn.style.background = '#333';
      }
    } catch (err) {
      btn.innerHTML = '<span>NETWORK ERROR — TRY AGAIN</span>';
      btn.disabled = false;
      btn.style.background = '#333';
    }
  });
</script>

</body>
</html>
