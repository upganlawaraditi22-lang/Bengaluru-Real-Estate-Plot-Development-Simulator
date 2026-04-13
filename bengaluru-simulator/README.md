# Bengaluru Plot Development Simulator

An interactive real estate development simulator built for the ADSA project.

**Team:**
- Aditi Upganlawar — J072
- Shuddhi Sharma — J057
- Aanya Porwal — J045

---

## How to deploy (GitHub Pages — free)

### Step 1 — Create a GitHub repository
1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click the **+** button → **New repository**
3. Name it `bengaluru-simulator` (or anything you like)
4. Set it to **Public**
5. Click **Create repository**

### Step 2 — Upload the files
1. On your new repo page, click **uploading an existing file**
2. Drag and drop all 3 files:
   - `index.html`
   - `style.css`
   - `simulator.js`
3. Scroll down and click **Commit changes**

### Step 3 — Enable GitHub Pages
1. Go to your repo **Settings** tab
2. Scroll down to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Set branch to `main`, folder to `/ (root)`
5. Click **Save**

### Step 4 — Get your URL
- Wait ~1 minute, then your site will be live at:
  `https://<your-username>.github.io/bengaluru-simulator/`

---

## Alternative: Netlify (even faster, no account needed)
1. Go to [netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire folder onto the page
3. Get a live URL instantly

---

## Files
| File | Purpose |
|------|---------|
| `index.html` | Page structure and layout |
| `style.css` | All styles and dark theme |
| `simulator.js` | Greedy allocation, Prim's MST, rendering logic |
| `README.md` | This file |

---

## Algorithms used
- **Greedy allocation** — plots scored by market price, allocated in descending order to maximise revenue
- **Prim's Minimum Spanning Tree** — computes minimum road network connecting all plot centroids using a min-heap
- **IQR outlier removal** — used in the original Python notebook to derive the price-per-sqft benchmarks
