# HaditHi Landing Page Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a simple landing page to validate demand for a Swahili audiobook app — collect waitlist signups and test willingness to pay before writing any app code.

**Architecture:** Single static HTML page deployed to Vercel. No backend — use a free form service (Tally.so or Formspree) to collect emails/phone numbers. Fast to build, zero maintenance, zero cost.

**Tech Stack:** HTML, Tailwind CSS (CDN), Tally.so for form, Vercel for hosting.

---

## Pre-Work: Accounts to Set Up (Do This First)

Before writing any code, create these free accounts:

1. **Tally.so** — free form builder, no backend needed, exports to CSV
   - Create a form with fields: Name, Phone number (or email), "How much would you pay per month?"
   - Copy the embed code after creating the form

2. **Vercel** — free static hosting, deploys from GitHub in seconds
   - Connect your GitHub account at vercel.com

3. **GitHub** — create a new public repo called `hadithi-landing` (sauti = "voice" in Swahili)

---

### Task 1: Project Setup

**Files:**
- Create: `index.html`
- Create: `README.md`

**Step 1: Create the project folder**

```bash
mkdir hadithi-landing && cd hadithi-landing
git init
```

**Step 2: Create README**

```markdown
# HaditHi — Swahili Audiobook App

Landing page for waitlist validation.

## Deploy
Push to main → auto-deploys via Vercel.
```

**Step 3: Commit**

```bash
git add README.md
git commit -m "chore: init project"
```

---

### Task 2: Build the Landing Page

**Files:**
- Modify: `index.html`

**Step 1: Write the full page**

```html
<!DOCTYPE html>
<html lang="sw">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HaditHi — Vitabu vya Sauti kwa Kiswahili</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-amber-50 text-gray-900 font-sans">

  <!-- Hero -->
  <section class="min-h-screen flex flex-col items-center justify-center px-6 text-center">
    <p class="text-amber-600 font-semibold uppercase tracking-widest text-sm mb-4">Inakuja Hivi Karibuni</p>
    <h1 class="text-4xl md:text-6xl font-bold leading-tight mb-6">
      Vitabu vya HaditHi<br/>kwa Kiswahili
    </h1>
    <p class="text-xl text-gray-600 max-w-xl mb-10">
      Sikiliza vitabu vya classics na hadithi za Kiswahili popote ulipo — bila data nyingi, bila gharama kubwa.
    </p>

    <!-- Tally form embed — replace src with your Tally form URL -->
    <iframe
      data-tally-src="https://tally.so/embed/YOUR_FORM_ID?alignLeft=1&hideTitle=1&transparentBackground=1"
      loading="lazy"
      width="100%"
      height="220"
      frameborder="0"
      marginheight="0"
      marginwidth="0"
      style="max-width: 480px;"
      title="Jiunge na orodha ya kusubiri">
    </iframe>
    <script>
      var d=document,w="https://tally.so/widgets/embed.js",
      v=function(){"undefined"!=typeof Tally?Tally.loadEmbeds():d.querySelectorAll("iframe[data-tally-src]:not([src])").forEach((function(e){e.src=e.dataset.tallySrc}))};
      if("undefined"!=typeof Tally)v();
      else if(d.querySelector('script[src="'+w+'"]')==null){var s=d.createElement("script");s.src=w,s.onload=v,s.onerror=v,d.body.appendChild(s);}
    </script>

    <p class="text-sm text-gray-400 mt-4">Hakuna spam. Tutakuarifu tu wakati programu iko tayari.</p>
  </section>

  <!-- Social proof placeholder -->
  <section class="bg-white py-16 px-6 text-center">
    <p class="text-gray-500 text-lg max-w-xl mx-auto">
      "Nimekuwa nikitafuta vitabu vya sauti kwa Kiswahili kwa muda mrefu."
    </p>
    <p class="text-amber-600 font-semibold mt-4">— Replace with a real quote once you have beta users</p>
  </section>

  <!-- How it works -->
  <section class="py-16 px-6 max-w-3xl mx-auto">
    <h2 class="text-2xl font-bold text-center mb-10">Inafanyaje Kazi?</h2>
    <div class="grid md:grid-cols-3 gap-8 text-center">
      <div>
        <div class="text-4xl mb-4">📱</div>
        <h3 class="font-semibold mb-2">Pakua Programu</h3>
        <p class="text-gray-500 text-sm">Inapatikana kwa Android. Bure kuanza.</p>
      </div>
      <div>
        <div class="text-4xl mb-4">📚</div>
        <h3 class="font-semibold mb-2">Chagua Kitabu</h3>
        <p class="text-gray-500 text-sm">Classics za Kiswahili na vitabu vya kimataifa vilivyotafsiriwa.</p>
      </div>
      <div>
        <div class="text-4xl mb-4">🎧</div>
        <h3 class="font-semibold mb-2">Sikiliza Offline</h3>
        <p class="text-gray-500 text-sm">Pakua kabla ya kusafiri. Hakuna data inayohitajika.</p>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="py-8 text-center text-gray-400 text-sm">
    © 2026 HaditHi — Hadithi yako, sauti yako. Nairobi, Kenya.
  </footer>

</body>
</html>
```

**Step 2: Replace `YOUR_FORM_ID` with your actual Tally form embed ID**

Get this from Tally.so → your form → Share → Embed → copy the ID from the URL.

**Step 3: Open in browser and verify it renders correctly**

```bash
open index.html
```

Expected: Hero section with headline, embedded form, how-it-works section visible.

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add landing page with waitlist form"
```

---

### Task 3: Deploy to Vercel

**Step 1: Push to GitHub**

```bash
gh repo create hadithi-landing --public --source=. --push
```

Or manually via GitHub UI — create repo `hadithi-landing`, add remote, push.

**Step 2: Import to Vercel**

- Go to vercel.com → Add New Project → Import from GitHub → select `hadithi-landing`
- Framework preset: Other
- No build command needed (static HTML)
- Deploy

**Step 3: Verify live URL works on mobile**

Open the Vercel URL on your phone. Check:
- Page loads fast on mobile data
- Form is visible without scrolling
- Text is readable without zooming

**Step 4: (Optional) Set custom domain**

If you own a domain (e.g. sautibooks.com), point it to Vercel in the dashboard. Not required for validation.

---

### Task 4: Run the Facebook Ad Test

This is not code — but it's the most important task.

**Step 1: Create a Facebook/Meta Ads account**

Use business.facebook.com

**Step 2: Create one ad campaign**

- Objective: Lead generation or Traffic
- Audience: Kenya, age 18-35, interests: books, reading, education, Swahili
- Budget: KES 5,000 (~$40) total, run for 7 days
- Creative: Simple image or short video — a phone showing "Sikiliza vitabu vya Kiswahili" (Listen to Swahili books)
- Destination: your Vercel landing page URL

**Step 3: Define your pass/fail threshold**

- 200+ waitlist signups in 7 days → demand validated, proceed to build MVP
- Under 50 signups → rethink messaging or target audience before investing more

**Step 4: Check Tally.so dashboard daily**

Export signups to CSV. Look at the "How much would you pay?" responses to validate your KES 300-500 price assumption.

---

## Success Criteria

- Landing page live on Vercel
- Tally form collecting name + phone + price willingness
- Facebook ad running targeting Kenya
- 200+ signups within 7 days = green light to build the app
