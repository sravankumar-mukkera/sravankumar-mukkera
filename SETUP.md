# GitHub Profile Setup Guide (`sravankumar-mukkera`)

Follow these steps to publish your futuristic 3D GitHub profile portfolio in minutes.

---

## 1. Complete Folder Structure

```text
sravankumar-mukkera/
├── .github/
│   └── workflows/
│       └── snake.yml                  # Daily GitHub Actions workflow for the contribution snake
├── assets/
│   ├── hero-banner.gif                # Live animated 3D Christmas hero GIF (default)
│   ├── hero-banner.svg                # Pure-vector animated SVG alternative
│   ├── christmas-lights.svg           # Full-width twinkling C9 Christmas lights garland
│   ├── christmas-tree.svg             # Standalone animated Christmas tree with ornaments & gifts
│   ├── santa-sleigh-divider.svg       # Animated Santa sleigh & Rudolph flying across the moon
│   ├── typing-intro.svg               # Animated holiday typing introduction bar
│   ├── divider.svg                    # Glowing crystalline snowflake divider
│   ├── about-hud.svg                  # Cozy christmas_dev.py card with stockings & fairy lights
│   ├── tech-stack.svg                 # Animated Tech Stack Matrix with Christmas lights
│   ├── project-civictrack.svg         # Animated card — CivicTrack
│   ├── project-airogs.svg             # Animated card — AIROGS (glaucoma_project)
│   ├── project-deepside.svg           # Animated card — Deep Side (Drug-side-effect-prediction)
│   └── connect-banner.svg             # Twin-tree Merry Christmas & Happy New Year 2027 finale
├── README.md                          # Main GitHub profile README
└── SETUP.md                           # This setup guide
```

---

## 2. Create Your Special GitHub Profile Repository

1. Go to [https://github.com/new](https://github.com/new).
2. Under **Repository name**, enter **exactly your GitHub username**: `sravankumar-mukkera`
   - GitHub will display a special green banner confirming: *"You found a secret! sravankumar-mukkera/sravankumar-mukkera is a special repository that you can use to add a README.md to your GitHub profile."*
3. Set visibility to **Public** (required so the profile README is displayed publicly).
4. Leave "Add a README file" **unchecked** if you will push these files via Git CLI (or check it if uploading via the Web UI and replace it).
5. Click **Create repository**.

---

## 3. Upload All Files

### Option A — Git CLI (Recommended)

Open a terminal inside the `sravankumar-mukkera` folder and run:

```bash
git init
git add .
git commit -m "feat: launch futuristic 3D GitHub profile portfolio"
git branch -M main
git remote add origin https://github.com/sravankumar-mukkera/sravankumar-mukkera.git
git push -u origin main
```

### Option B — GitHub Web UI

1. Open your newly created repository on GitHub.
2. Click **Add file → Upload files**.
3. Drag and drop `README.md`, `SETUP.md`, the `assets/` folder, and `.github/workflows/snake.yml` (if your browser skips hidden `.github` folders, create it via **Add file → Create new file** and type `.github/workflows/snake.yml`, then paste the YAML contents).
4. Click **Commit changes**.

---

## 4. Enable the Animated Contribution Snake

1. In your repository, go to **Settings → Actions → General**.
2. Under **Workflow permissions**, select **Read and write permissions**, then click **Save**.
3. Go to the **Actions** tab → click **Generate Contribution Snake** on the left.
4. Click **Run workflow → Run workflow**.
5. Once the run turns green (~30 seconds), GitHub creates the `output` branch containing both light and dark animated snake SVGs, and your profile updates automatically every day at `00:00 UTC`.

---

## 5. Personalize Your Links & Details

Before or after uploading, update these placeholders in `README.md`:

- **LinkedIn:** Replace `YOUR_LINKEDIN_HANDLE` with your LinkedIn username.
- **Email:** Replace `YOUR_EMAIL@example.com` with your real email address.
- **Portfolio:** Replace `YOUR_PORTFOLIO_URL` with your website URL (or remove the badge if you don't have one yet).
- **Project Slugs:** Verify these URLs match your exact repository names on GitHub:
  - `https://github.com/sravankumar-mukkera/CivicTrack`
  - `https://github.com/sravankumar-mukkera/AIROGS`
  - `https://github.com/sravankumar-mukkera/Deep-Side`
- **About Me & Tech Stack:** Feel free to tailor the bullet points and badges to reflect your exact skills and current focus.

---

## 6. Switching Between the 3D GIF & Pure Vector SVG Hero Banner

- **Default:** `./assets/hero-banner.gif` (animated cinematic 3D scene with rotating wireframe globe, orbiting tech logos, live-typing code screens, slow camera zoom, and glowing particles).
- **Ultra-lightweight alternative:** In `README.md`, change `./assets/hero-banner.gif` to `./assets/hero-banner.svg` for an even smaller, infinitely sharp vector banner.

---

## 7. Seasonal Edition (Winter 2026)

This profile is styled with the **Cyber-Winter 2026** seasonal theme:
- Shimmering Aurora Borealis, gentle looping snowfall, twinkling festoon fairy lights, and a glowing holographic pine tree on the desk in `assets/hero-banner.gif`.
- Frosted crystalline snowflake divider (`assets/divider.svg`), rotating snowflake typing bar (`assets/typing-intro.svg`), falling micro-snowflakes on the HUD and project cards, and a winter holiday closing banner (`assets/connect-banner.svg`).
- Matched icy-cyan / emerald / warm-gold theme across GitHub Readme Stats, Streak Stats, Activity Graph, and `.github/workflows/snake.yml`.

Want to swap seasons later (Spring, Summer, Autumn, or Classic Cyberpunk)? Update the color stops and text labels in `README.md`, `.github/workflows/snake.yml`, and the SVG assets, then push to `main`.
