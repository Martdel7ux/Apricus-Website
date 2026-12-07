# Apricus Online School — Website

Five static pages. Vanilla HTML and CSS, a little JavaScript, no build step and no dependencies. Drop the folder on any host and it works.

---

## Files

```
apricus-site/
├── index.html        Homepage
├── about.html        Story, values, timeline
├── programmes.html   Nine programmes + pricing + payment terms
├── team.html         Five teachers + hiring section
├── career.html       Open positions, who we want, how to apply
├── faq.html          20 questions in four categories
├── contact.html      Booking form + contact methods
└── images/           Photos go here (currently empty)
```

Each page carries its own CSS in a `<style>` block. That's deliberate — it keeps every page self-contained, so editing one can't break another. If a developer later rebuilds this, the shared tokens are at the top of each file under `:root`.

---

## Photos needed

Placeholders show the filename and size in the page itself. Three are needed for launch:

| File | Where | Size |
|---|---|---|
| `hero.jpg` | Homepage hero | 800×1000 (4:5) |
| `teacher.jpg` | Homepage, "Meet your teacher" | 600×750 (4:5) |
| `about.jpg` | About page story | 600×750 (4:5) |
| `team-elyor.jpg` | Team page, founder card | 800×900 |
| `team-jana.jpg` | Team page | 600×600 (square) |
| `team-thomas.jpg` | Team page | 600×600 (square) |
| `team-khumoyor.jpg` | Team page | 600×600 (square) |
| `team-shukriya.jpg` | Team page | 600×600 (square) |

Six more for the news ticker on the homepage, `vlog-1.jpg` to `vlog-6.jpg`, at 600×340 (16:9). The ticker will show dashed placeholders until these exist.

Compress everything to 150–250KB. [TinyPNG](https://tinypng.com) does this in the browser for free.

---

## Before this goes live

**The five testimonial photos on the homepage load from Tilda's servers.** They're hotlinked to `thb.tildacdn.net` and will break the moment you leave Tilda. Download them, put them in `images/`, and change the five `src` attributes in `index.html`.

**The booking form doesn't submit anywhere.** It fakes success in JavaScript. On Netlify the fix is to add `netlify` to the `<form>` tag in `contact.html`; submissions then appear in the Netlify dashboard and can forward to your email. Until that's done, enquiries through the form are lost.

**The news ticker headlines link nowhere.** Ten `href="#"` links on the homepage. They need either external sources, article pages, or to become non-clickable.

**No Open Graph tags, sitemap, or robots.txt.** Titles and meta descriptions exist; social sharing previews don't.

---

## Facts to verify

Several numbers and dates on the site came from the old Tilda site or were inferred. Check these:

- **200+ students** — carried over from the old site, never confirmed
- **2016 as the year you started teaching** — calculated as 2026 minus ten
- **"six years of teaching one student at a time"** before founding — same arithmetic
- **2025 described as a quieter year** on the About timeline — chosen because Portuguese and Semester Assistant looked like the smallest additions
- **Programming & IT: €30, "Python and web basics", "complete beginners"** — all three are placeholders
- **Sibling and referral discounts** — from the old FAQ; the referral reward needs rewording since the first lesson is now free
- **5.0 average rating** — appears in the homepage hero

---

## Deployment

GitHub repository → Netlify continuous deployment. No build command, no publish directory.

To update: replace the files in the repo, commit, and Netlify rebuilds within about thirty seconds.

To point `apricusonline.com` here: Netlify → Domain management → Add custom domain, then update DNS at your registrar. SSL is issued automatically once DNS propagates.

---

## Design system

```
Navy          #1e3a5f      headings, dark sections, ridge
Navy dark     #142943      footer
Navy light    #2d5085      ridge on dark backgrounds
Amber         #d97706      CTAs, accents
Amber light   #f59e0b      accents on navy
Warm white    #faf7f2      alternating sections
Border        #e6e1d9
Body text     #334155
Muted text    #64748b
```

Typeface is Inter throughout, weights 400–800, loaded from Google Fonts. No second typeface, and no italic serif — an earlier version used one and it was hard to read for the non-native English speakers who make up much of the audience.

Amber is used sparingly and only for emphasis: primary buttons, eyebrow labels, checkmarks, the sun in the mark. It should never dominate a screen.

---

## The mark

An open arc, a rising sun, and a two-summit ridge. Drawn as inline SVG in a `200×131` viewBox — cropped so the ridge ends on the same line as the arc's open ends, with no empty space in the file.

Three sizes are in use:

- **Large** (band on homepage and About) — full mark, eleven rays, shown as a faint watermark behind the type
- **Navigation** (34px) — rays removed, strokes thickened, ridge simplified to three peaks
- **Footer** — same as navigation, amber on navy

On light backgrounds the ridge is navy and the sun and arc are amber. On navy, the ridge is `#2d5085` and everything else amber.

---

## Editing content

Everything is hard-coded in the HTML — no CMS.

- Prices, plans and payment terms → `programmes.html`
- Programme descriptions → the nine cards in `programmes.html`, and the same nine repeated on `index.html`
- Testimonials → `index.html`, in `.testimonial-slide` blocks. **The wording is deliberately unedited**, typos included, and the section says so. Don't clean them up.
- News ticker → `index.html`, in `.vcard` blocks. The set is duplicated so the marquee loops seamlessly — **edit both copies**.
- FAQ → `faq.html`
- Contact details appear in the footer of all five pages

---

**Ad astra per aspera**
