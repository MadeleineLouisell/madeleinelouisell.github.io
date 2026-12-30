# Hi Madeleine! How to update your website

You can change everything on your site right here on the GitHub website. You don't need to download or install anything.

**Your site:** https://madeleinelouisell.github.io

After you save a change, it shows up on your live site in **1–2 minutes**. If you don't see it, wait a minute and refresh. Nothing you do here can permanently break anything: GitHub saves every past version (see [Undo a mistake](#undo-a-mistake) at the bottom).

---

## What's in this folder

| File / folder | What it is | Do you edit it? |
|---|---|---|
| `index.html` | All the **words and links** on your site | **Yes:** captions, bio, articles |
| `photography.html` | Climbing and lifestyle photo galleries | Yes: captions and categories |
| `images/` | All your **photos** | **Yes:** upload photos here |
| `audio/` | Your audio story | Only to swap the audio file |
| `style.css` | Colors, fonts, layout | No |
| `FOR-MADELEINE.md` | This guide | No |

---

## Your to-do list

These are the spots that still show a placeholder in **[square brackets]** on the site:

- [ ] Captions for photos 1, 3, 4 (location), 5, 6, 7 and 8
- [ ] The years for your photos (next to the "Photography" heading)
- [ ] Your intro sentence near the top (there's a draft; make it sound like you)
- [ ] Your bio in the About section
- [ ] Audio story: title, one-line description, and where it aired
- [ ] Film: title and description, plus the video itself (see [Add your film](#add-your-film))
- [ ] Upload your headshot (see [Add your headshot or résumé](#add-your-headshot-or-résumé))
- [ ] Upload your résumé as a PDF
- [ ] Your LinkedIn and Instagram links (or delete the ones you don't want)

---

## Change any words (captions, bio, intro…)

1. Click **`index.html`** in the file list.
2. Click the **pencil icon ✏️** at the top right of the file ("Edit this file").
3. Press **Ctrl+F** (Windows) or **Cmd+F** (Mac) and search for **`EDIT`**. Every spot you can change has a grey note above it starting with "EDIT:" that says what goes there.
4. Change **only the words between the `>` and `<` marks**:

   ```
   <figcaption class="label">[Caption · Location]</figcaption>
   ```
   becomes
   ```
   <figcaption class="label">Morning coffee · Buena Vista, CO</figcaption>
   ```

5. Click the green **Commit changes…** button (top right).
6. In the box that pops up, type a short note like *"Added photo captions"* and click **Commit changes** again.

That's it. Your site updates in a minute or two.

**Do's and don'ts**
- ✅ Do delete the square brackets `[ ]` when you fill something in.
- ❌ Don't delete the `<` `>` tags or the `"` quote marks around links.
- ℹ️ Grey text between `<!--` and `-->` is a note. It never shows on the site, so you can ignore it or delete it.

---

## Swap a photo

You don't need to touch any code. Upload a new photo **with the exact same name** as the one you're replacing, and it takes its place.

1. Click the **`images`** folder.
2. Click **Add file → Upload files** (top right).
3. Drag in your new photo. **Its name must match exactly** (see the list below).
4. Click **Commit changes**.

| Where it shows | File name |
|---|---|
| First photo at the top | `hero-soul-slinger.jpg` |
| Photo 1: camp in the pines | `photo-1-camp.jpg` |
| Photo 2: Sonia on Soul Slinger | `photo-2-sonia.jpg` |
| Photo 3: spotters watching | `photo-3-spotters.jpg` |
| Photo 4: forest climbing crowd | `photo-4-forest.jpg` |
| Photo 5: striped beach towel | `photo-5-beach-towel.jpg` |
| Photo 6: parking lot hangout | `photo-6-parking-lot.jpg` |
| Photo 7: window curtains | `photo-7-window.jpg` |
| Photo 8: polka-dot blanket | `photo-8-beach-blanket.jpg` |

> ⚠️ **Names are picky.** `Photo-1-camp.JPG` is *not* the same as `photo-1-camp.jpg`. Use all lowercase and end the name in `.jpg`. iPhone photos are often `.HEIC`, so convert those first (next tip).

**📏 Make your photos web-sized first** so the site stays fast. On a Mac:
1. Open the photo in **Preview**.
2. **Tools → Adjust Size…** and set the **width to 2000** pixels.
3. **File → Export…**, choose **JPEG** format, quality slider around the middle, then save it with the right name.

Aim for under about 1 MB per photo.

When you swap a photo, update its caption too (see [Change any words](#change-any-words-captions-bio-intro)).

The opening photo has arrow buttons, and you can swipe it left or right on a
phone. It starts with `hero-soul-slinger.jpg`, then cycles through the photos
in the Photography section. Changing a photo or caption there also updates
what appears in the opening slideshow.

The **CLIMBING** and **LIFESTYLE** buttons on the first two photography images
open matching sections on `photography.html`. The buttons stay in the same
browser tab. The homepage keeps those two images; photos 3–14 are in the
gallery. Photos 12 and 13 are in Lifestyle, and the rest are in Climbing.
To update the gallery, edit the matching section and photo captions in
`photography.html`.

---

## Add your headshot or résumé

These are already wired up and only waiting for the files:

- **Headshot:** upload to the **`images`** folder, named exactly **`headshot.jpg`**. It replaces the "Headshot coming soon" box automatically. A vertical (portrait) photo looks best.
- **Résumé:** upload to the **main folder** (the same place as `index.html`), named exactly **`resume.pdf`**. The "Résumé (PDF)" link in the About section starts working.

---

## Add a new article

1. Open `index.html` and click the pencil ✏️.
2. Search for **`START OF STORY`**.
3. Select everything from the first `<!-- ===== START OF STORY ===== -->` down to the next `<!-- ===== END OF STORY ===== -->` and copy it.
4. Click on the empty line right under **`<!-- NEWEST STORIES GO HERE -->`** and paste. Newest stories go at the top.
5. In the pasted copy, change:
   - the **publication, date and section** (each `<br>` starts a new line)
   - the **link**, which appears **twice**, inside `href="..."`
   - the **headline**
   - the **quote** and **who said it**
6. **Commit changes**.

---

## Add your film

Your video file is too big to put on the site directly, so it has to live on YouTube or Vimeo, and your site shows it from there.

1. Upload the film to **YouTube** (you can set it to *Unlisted* so only people with the link find it) or **Vimeo**.
2. On the video's page, click **Share → Embed** and **copy** the code. It starts with `<iframe`.
3. Open `index.html` → pencil ✏️ → search for **`EDIT (video)`**.
4. Delete the line `<span>Video coming soon</span>` and **paste** the embed code in its place.
5. Fill in the film's title and description right below (search `EDIT (film details)`).
6. **Commit changes**.

If any of that is confusing, just send the YouTube/Vimeo link to Isaac.

---

## Undo a mistake

Did something look weird after a change? No stress.

- **Easiest:** open `index.html` and click **History** (top right). You'll see every saved version. Click one from before the problem, then **View file** (⋯ menu) to copy the old text back.
- Or just message Isaac. Every version is saved, so nothing is ever lost.

**Common causes of a broken-looking page:**
- A `<` or `>` got deleted by accident
- A `"` quote mark around a link went missing
- A photo name doesn't exactly match (capital letters, or `.jpeg` instead of `.jpg`)
