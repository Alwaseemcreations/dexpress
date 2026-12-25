# Official Website — Sheik Ebunoluwapo Al-Hareery

A fast, static website (plain HTML, CSS and JavaScript). No build step, no database, nothing to install. Hosted free on GitHub Pages.

---

## 1. Preview the site on your computer

- **Easiest:** double-click `index.html`. It opens in your browser.
- **Better (auto-refresh):** open the folder in VS Code, install the **Live Server** extension, right-click `index.html` → **Open with Live Server**.

Fonts load from Google Fonts, so you need internet for the final look.

---

## 2. Update content — edit ONE file: `js/content.js`

Everything that changes (books, lectures, mosque, Madrasah, links, email) lives in `js/content.js`.

Golden rules:
- Text goes between quotes: `"like this"`.
- Each item in a list ends with a comma `,`.
- Leave a field empty `""` and that part of the website **hides itself**. Never type "coming soon".
- After saving, refresh the browser to check before publishing.

### Add a book
Inside `books: [ ... ]`, paste a new block before the closing `]`:

```js
{ titleArabic: "عنوان الكتاب", titleEnglish: "", description: "One line about the book.", category: "Education",
  cover: "assets/images/covers/my-book.jpg", year: "", publisher: "", pages: "", isbn: "", download: "" },
```
- `cover: ""` → the site draws an elegant blue-and-gold cover automatically.
- `download: ""` → no download button (default). To allow download, put the PDF in `assets/files/` and write its path, e.g. `"assets/files/my-book.pdf"`.
- A new `category` creates a new filter button by itself.

### Feature a single lecture
The YouTube and Spotify players already show the latest uploads automatically. To also list a specific lecture, add to `lectures.items`:

```js
{ title: "Tafsir session, part 1", category: "Tafsir", youtubeId: "VIDEO_ID", audioUrl: "", date: "2026-12-01" },
```
`youtubeId` is the code after `watch?v=` in a YouTube link (e.g. `youtube.com/watch?v=ABC123xyz` → `"ABC123xyz"`).

### Hasbiy Robby Global Family (`hasbiyRobby`)
- `description` — 1–3 sentences about the group.
- `headerImage` — a mosque photo for the top banner, e.g. `"assets/images/mosque/front.jpg"`.
- `mosque.name`, `mosque.address`, `mosque.mapsUrl` (Google Maps → Share → Copy link).
- Programme times:
  ```js
  times: [
    { day: "Every Thursday", time: "After Isha", what: "Dhikr and Du'a" },
  ]
  ```
- Activities:
  ```js
  activities: [
    { title: "Weekly Du'a gathering", when: "Thursdays after Isha", description: "One line.", image: "" },
  ]
  ```
- `prayerBook` — put the PDF in `assets/files/` and write `"assets/files/prayer-book.pdf"`. The download buttons appear by themselves.
- `joinText`, `whatsapp` (optional group link).
- Gallery:
  ```js
  gallery: [
    { src: "assets/images/mosque/photo-1.jpg", alt: "Worshippers after Jumu'ah prayer" },
  ]
  ```

### The Madrasah (`madrasah`)
Same idea: `description`, `headerImage`, `address`, `mapsUrl`, `admissions`, `gallery`, and programmes:
```js
programmes: [
  { name: "Qur'an memorisation (Hifz)", schedule: "Saturdays, 9am–1pm", description: "" },
]
```

### HRIGF
`hrigf.description` — shown on the About page.

### Social links
In `social`, change a `url`, or add a platform by copying a line. TikTok is hidden until you fill its `url`.

### Email address
`email: { user: "iyushau17", domain: "gmail.com" }` — kept in two parts so spam robots can't read it from the code. All email buttons update together.

### Homepage extras (hidden while empty)
- `home.stats` — e.g. `{ value: "5", label: "Books" }` (use exact, confirmed numbers only).
- `home.quote` — Arabic text, English rendering and source.

---

## 3. Photos and files

| What | Where | Size |
|---|---|---|
| Portrait | `assets/images/portrait.jpg` | Keep the same file name |
| Mosque photos | `assets/images/mosque/` | Max 1600px wide, under 400 KB |
| Madrasah photos | `assets/images/madrasah/` | Max 1600px wide, under 400 KB |
| Book covers | `assets/images/covers/` | About 600 × 800px |
| Prayer book PDF | `assets/files/prayer-book.pdf` | Under 10 MB |
| Social share image | `assets/images/og-image.jpg` | 1200 × 630px (already made) |

Resize photos before adding them (free: squoosh.app). Big photos make the site slow on mobile data.

### Adjusting the portrait crop
The arch frame is pure CSS; the photo is never edited. If you replace the portrait and the face isn't centred, open `css/style.css` and change these three lines at the top:

```css
--portrait-zoom: 194%;  /* bigger = closer to the face */
--portrait-x: -34%;     /* more negative = photo moves left */
--portrait-y: -72%;     /* more negative = photo moves up */
```

---

## 4. Publish on GitHub Pages (free)

1. Sign in to GitHub → **New repository** → name it (e.g. `al-hareery-website`) → **Public** → Create.
2. Click **uploading an existing file**, drag in **everything inside this folder** (not the folder itself), then **Commit changes**.
3. Go to **Settings → Pages**. Under *Source*, choose **Deploy from a branch**, branch **main**, folder **/ (root)** → Save.
4. Wait 1–2 minutes. Your site is live at `https://YOUR-USERNAME.github.io/al-hareery-website/`.

**To update later:** open the file on GitHub → pencil icon → edit → Commit. Or upload the changed file again. The site updates in 1–2 minutes.

### Connect the custom domain (after buying it)
1. In the repository: **Settings → Pages → Custom domain** → type the domain (e.g. `alhareery.com`) → Save. GitHub creates a `CNAME` file.
2. At your domain registrar, add these DNS records:
   - Four **A** records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One **CNAME** record for `www` pointing to `YOUR-USERNAME.github.io`
3. Wait for DNS (can take up to 24h), then tick **Enforce HTTPS**.
4. Replace `YOUR-DOMAIN` in `sitemap.xml` and `robots.txt` with the real domain.
5. Optional: in each page's `<head>`, uncomment the canonical line and set the real domain.

(Check GitHub's current guide, "Managing a custom domain for your GitHub Pages site", in case the IP addresses change.)

---

## 5. Content still to collect

- [ ] Hasbiy Robby: description, mosque name, address, map link, programme times, activities, how to join, photos
- [ ] Prayer book PDF (and confirmation it may be freely downloaded)
- [ ] Madrasah: description, address, programmes and class times, admissions, photos
- [ ] HRIGF description
- [ ] Book covers and details (year, publisher, pages, ISBN, download permission)
- [ ] Individual YouTube lectures to feature (optional)
- [ ] TikTok link (when available)
- [ ] Domain name

---

## File map

```
index.html · about.html · books.html · lectures.html
hasbiy-robby.html · madrasah.html · counselling.html · contact.html
privacy.html · 404.html
css/style.css     ← colours, fonts, spacing, portrait crop
js/content.js     ← ALL editable content
js/main.js        ← behaviour (menu, theme, books, players) — no need to edit
assets/           ← images and files
```
