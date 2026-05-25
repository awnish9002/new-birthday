# Happy Birthday — Cinematic Surprise Website

A beautiful, interactive birthday surprise page with animations, music, balloons, and a memory gallery.

**Credit:** This project was created by **[Code with Aavi](https://www.instagram.com/code_with_aavi/)**.  
Please keep this credit when you share or customize the project.

---

## Quick start

1. Open `index.html` in your browser (or use Live Server in VS Code).
2. Personalize names and messages in `index.html`.
3. Add your own photos using the steps below.

---

## How to add your own photos

### Step 1 — Create a photos folder

Inside this project folder, create a folder named `photos`:

```
Happy Birthday Project/
├── index.html
├── README.md
└── photos/
    ├── memory1.jpg
    ├── memory2.jpg
    └── ...
```

Use `.jpg`, `.png`, or `.webp`. Keep file names simple (no spaces works best).

### Step 2 — Add your images

Copy your personal photos into the `photos` folder, for example:

- `photos/memory1.jpg`
- `photos/memory2.jpg`
- `photos/memory3.jpg`

### Step 3 — Update the gallery in `index.html`

Find the **UPDATED GALLERY SECTION** (search for `gallery-grid`).

Replace each placeholder block:

```html
<div class="photo-placeholder">Your Photo</div>
```

With an image tag:

```html
<img src="photos/memory1.jpg" alt="Memory" class="memory-image">
```

**Example — full memory card:**

```html
<div class="memory-card">
    <img src="photos/memory1.jpg" alt="Memory" class="memory-image">
    <div class="memory-hover-overlay">
        <p class="hover-message">You make my world beautiful ❤️</p>
    </div>
</div>
```

Change `memory1.jpg` to match your file name for each card.

### Step 4 — Customize hover messages

Edit the text inside each `<p class="hover-message">...</p>` to your own captions.

### Add or remove cards

- **Add more:** Copy an entire `<div class="memory-card">...</div>` block and paste it inside `gallery-grid`.
- **Remove:** Delete any memory card block you do not need.

---

## Other customizations

| What to change | Where in `index.html` |
|----------------|------------------------|
| Birthday name | `Happy Birthday, Riddhi` (hero title) |
| Letter message | `My Dearest Riddhi` section (curtain page) |
| Slider steps | `message-slider-page` section |
| Background music | `<audio>` tag — put your `.mp3` in a `song` folder and update the `src` path |

---

## Project structure

```
Happy Birthday Project/
├── index.html      ← Main website (edit this)
├── README.md       ← This guide
├── photos/         ← Your images (you create this)
└── song/           ← Optional: birthday music (.mp3)
```

---

## Credits

- **Original project:** [Code with Aavi](https://www.instagram.com/code_with_aavi/)
- **Instagram:** [@code_with_aavi](https://www.instagram.com/code_with_aavi/)

If you enjoyed this project, follow and credit **Code with Aavi** when sharing your version.
