# වටvillas Post

A Christmas postcard maker for Watawala Tea's වටvillas campaign. The visitor picks a picture, writes a message in Sinhala, Tamil or English, presses the seal, then shares or downloads the card. It is a short-term campaign page, so it must go live fast and stay simple.

`index.html` is already designed and working. **The job is to make a few fixes and deploy it to Vercel. Do not rebuild it.**

## Rules

- Keep it one static HTML file. No React, Next.js, Tailwind, npm packages, build step, backend or database.
- Do not change the design, layout, colours, fonts, photos, logo artwork, card size (1600 x 2000) or existing Sinhala copy, except where a step below says so.
- Never send, log or store what a visitor types. The footer promises that nothing is saved, and that must stay true.
- Save all files as UTF-8. Never retype, normalise or "clean up" Sinhala or Tamil text.
- Work one phase at a time. After each phase, say in a few lines what changed, then ask whether to continue.
- Ask before deploying to production.

### Reading index.html safely

The file is about 840 KB, nearly all of it base64 and logo paths. **Never read the whole file.**

- Lines 9-15: embedded fonts. Do not open or edit.
- Line 128: `ART` (logo paths) and `PICS` (5 photos). Do not open or edit.
- Everything else is short, readable code. Read lines 16-127 and 129-288.
- When searching, trim the output: `grep -n "text" public/index.html | cut -c1-200`
- Make small targeted edits. Never rewrite the whole file. Line numbers shift as you edit, so find code by its text.

### How the code works

- `s` is the state: `pic, to, from, text, date, sealed`
- `draw()` schedules `paint()`, which redraws the canvases and shows either the form or the download section
- `card(c)` draws the postcard and `seal(c)` draws the postmark
- `ready()` builds the three files after sealing, into `files.card`, `files.status` and `files.pdf`
- `say(text)` shows a status message in `#msgbox`

## Phase 1: Project setup

Target structure:

```
.
├── CLAUDE.md
├── vercel.json
├── .gitignore
└── public/
    ├── index.html
    ├── og.jpg          (phase 3)
    ├── favicon.svg     (phase 3)
    └── apple-touch-icon.png (phase 3)
```

1. Move `index.html` into `public/`.
2. Run `git init` if this is not a repo yet. Commit the untouched original first, so every fix can be compared with it.
3. `.gitignore`: `.vercel`, `node_modules`, `.DS_Store`, `.env*`
4. `vercel.json`:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "framework": null,
  "buildCommand": null,
  "installCommand": null,
  "outputDirectory": "public",
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" }
      ]
    }
  ]
}
```

5. Run it locally with `npx serve public` and confirm the page loads with no console errors.

## Phase 2: Fixes in index.html

### 2.1 Old picture can be downloaded (bug)

If the visitor changes the picture after sealing, the download links keep the old card until the new files are built. Clear the files on every redraw. Replace the start of `draw()`:

```js
function draw(){if(s.sealed){run++;for(const k in files)delete files[k]}cancelAnimationFrame(raf);raf=requestAnimationFrame(paint)}
```

### 2.2 Remove the Claude preview code

This code only does something inside Claude's preview.

- Change `<meta name="claude:search"` to `<meta name="description"`. Keep its content.
- Delete the `const saver=...` line.
- Replace the last two lines, `const hot=...` and `hot?.ready?...`, with `start();`
- Change `async function start(d){` to `async function start(){` and delete the `const o=d?.s;...` line inside it.
- The `$('dl').onclick` handler is replaced in 2.3.

`grep -c claude public/index.html` must then return 0.

### 2.3 Share button, and saving inside Facebook/Instagram

Most visitors will come from social media links. Those apps open pages in their own browser, where file downloads often fail. Add a native share button where the phone supports it, and a "press and hold to save" picture inside those apps.

HTML, directly before `<div class="dl" id="dl">`:

```html
<button class="main" id="share" type="button" hidden>Share කරන්න</button>
```

HTML, directly after `<p id="msgbox" role="status"></p>`:

```html
<dialog id="hold"><p>Picture එක ඔබාගෙන ඉඳලා save කරන්න.</p><img id="holdimg" alt="ඔයාගේ postcard එක"><button class="alt" id="holdx" type="button">හරි</button></dialog>
```

CSS, directly after the `.hint{font-size:16px}` rule:

```css
#hold{border:0;border-radius:12px;padding:16px;max-width:min(92vw,460px);background:var(--paper);color:var(--ink);text-align:center}
#hold::backdrop{background:#1b1512cc}
#hold img{display:block;max-width:100%;max-height:65vh;margin:12px auto;-webkit-touch-callout:default}
```

JS, replacing the whole `$('dl').onclick=...` handler (it ends just before `$('pics').onchange`):

```js
const inApp=/FBAN|FBAV|FB_IAB|Instagram|TikTok|musical_ly|BytedanceWebview/i.test(navigator.userAgent);
const cardFile=b=>new File([b],nameOf('card'),{type:'image/jpeg'});
try{$('share').hidden=!navigator.canShare?.({files:[cardFile(new Blob(['x']))]})}catch{}
$('share').onclick=async()=>{
  if(!files.card){say('තත්පරයක් ඉන්න, card එක හැදෙනවා...');return}
  try{await navigator.share({files:[cardFile(files.card)]})}
  catch(x){if(x?.name!=='AbortError')say('Share කරන්න බැරි වුණා. Download කරලා යවන්න.')}};
const hold=b=>{const f=new FileReader();f.onload=()=>{$('holdimg').src=f.result;$('hold').showModal()};f.readAsDataURL(b)};
$('holdx').onclick=()=>$('hold').close();
$('dl').onclick=async e=>{const a=e.target.closest('a');if(!a)return;const k=a.dataset.k;
  if(!files[k]){e.preventDefault();say('තත්පරයක් ඉන්න, card එක හැදෙනවා...');return}
  if(inApp){e.preventDefault();if(k==='pdf')say('PDF එක ගන්න මේ page එක Chrome හෝ Safari එකෙන් open කරන්න.');else hold(files[k]);return}
  say('Download වෙනවා!')};
```

Call `navigator.share` directly in the click handler, with no awaited work before it. Otherwise iPhones block it.

### 2.4 Brand spelling

The footer says `වටVillas Post`. Change it to `වටvillas Post`, as used everywhere else.

## Phase 3: Link preview and icons

When the link is pasted into WhatsApp or Facebook it must show a picture and a title.

1. `public/og.jpg`: 1200 x 630, under 300 KB. Use the campaign yellow glow background, with one finished sealed card from the app and the වටvillas logo beside it. Render it from the app's own artwork in a browser (Playwright through a temporary folder outside the project is fine). Do not redraw or approximate the logos, and do not add new slogans.
2. `public/favicon.svg` and `public/apple-touch-icon.png` (180 x 180, solid `#ffb800` background), using the existing heart logo artwork.
3. Add to `<head>`, replacing `SITE_URL` with the final production URL. Ask for it if it is not known yet. The image URL must be absolute.

```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<meta name="theme-color" content="#ffb800">
<meta property="og:type" content="website">
<meta property="og:title" content="වටvillas Post">
<meta property="og:description" content="Christmas postcard එකක් යවමු">
<meta property="og:url" content="SITE_URL/">
<meta property="og:image" content="SITE_URL/og.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta name="twitter:card" content="summary_large_image">
```

## Phase 4: Check, then deploy

Check locally at 390 px and 1280 px wide:

- [ ] No console errors and no sideways scrolling
- [ ] An empty message is blocked with a prompt
- [ ] A message mixing Sinhala (include `ශ්‍රී`), Tamil, English and an emoji displays correctly on the card
- [ ] A full 320-character message stays inside the card
- [ ] All 5 pictures work, and changing the picture after sealing downloads the new one
- [ ] Postcard, status and PDF all download and open
- [ ] "Message එක වෙනස් කරන්න" returns to the form with the text still there
- [ ] With a Facebook user agent (containing `FBAV`), the postcard and status buttons open the press-and-hold picture

Deploy:

1. `npx vercel login` (the user completes this step)
2. `npx vercel` for a preview. Check that it loads.
3. Ask for approval, then run `npx vercel --prod`
4. If a custom domain is used: `npx vercel domains add <domain>`, then show the user the DNS record to add. Update `SITE_URL` and deploy again.
5. Confirm that the production URL and `/og.jpg` open in a private window without a Vercel login.

Then give the user this list to test on real phones, because it cannot be tested from here:

- [ ] Android Chrome: share to WhatsApp, and download
- [ ] iPhone Safari: share to WhatsApp, and download
- [ ] Link opened from inside Facebook and Instagram: press and hold saves the picture
- [ ] Link pasted into WhatsApp shows the preview picture

## Not in scope

Accounts, card storage, shareable card links, a gallery, photo uploads, language switching or analytics. Do not add these unless asked.
