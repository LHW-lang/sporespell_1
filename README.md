# SporeSpell: Lexicon Seed Vault (v2.3)

**SporeSpell: Lexicon Seed Vault** is a 2D flowering mushroom tower defense and 3-year HKDSE English spelling game designed for Hong Kong secondary school ESL students (S4–S6, Academic Word List Sublists 1–10).

## Highlights

- **850 AWL Sublists 1–10 words** with bundled studio British English (`en-GB`) voice pronunciation, Replay and Slow (`0.75×`) buttons, English context sentences, and toggleable Traditional Chinese meanings.
- **Autofill-free spelling input** using a custom in-game QWERTY keyboard (plus physical keyboard support) so phone and tablet autocomplete never spoils spelling practice.
- **6 woodland maps** (including the dual-lane Aurora Crown), **8-tier Adaptive Monster Threat Escalation**, and **moving monsters that attack defense towers** while marching (with free spelling-gated **Bloom Heal / Revive Tower** and **Root Shield**).
- **100% static GitHub Pages ready**: large WebAssembly and game pack files are pre-split into `<= 20 MB` chunks under `chunks/` and streamed back together automatically in the browser, so the whole game fits under both GitHub's 100 MB push limit and 25 MB web-upload limit without Git LFS.

---

## How to Publish on GitHub Pages

### Option 1: Using GitHub Desktop or Git CLI (Recommended)

1. Create a new **Public** repository on GitHub (for example, `sporespell`).
2. Extract all files from this package into your local repository folder (make sure `index.html`, `.nojekyll`, and the `chunks/` folder are in the repository root).
3. Commit and push to the `main` branch:
   ```bash
   git init
   git branch -M main
   git add .
   git commit -m "Publish SporeSpell v2.3"
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
4. Open your repository on GitHub, go to **Settings → Pages**:
   - Under **Build and deployment**, select **Deploy from a branch**, choose **`main`** and **`/ (root)`**, and click **Save** (or choose **GitHub Actions** to use `.github/workflows/deploy-pages.yml`).
5. Wait 1–2 minutes. Your live game URL will appear at:
   `https://<your-username>.github.io/<your-repo>/`

### Option 2: Uploading Directly in the Browser (No Git Required)

Because every file in this package is **20 MB or smaller**, you can upload directly on GitHub.com:

1. Create a new **Public** repository on GitHub (check **Add a README file** if you want the web upload button right away, or click **uploading an existing file** on an empty repo).
2. Drag and drop the extracted files (`index.html`, `index.js`, `index.audio.worklet.js`, `index.audio.position.worklet.js`, `index.icon.png`, `index.apple-touch-icon.png`, `index.png`, `og.png`, `.nojekyll`, `THIRD_PARTY_NOTICES.txt`, `open-source-licenses.html`, `README.md`, and the entire `chunks/` folder) onto the upload page and commit to `main`.
3. Go to **Settings → Pages**, set **Branch** to **`main`** / **`/ (root)`**, and click **Save**.

---

## Embedding in Google Sites

1. Open your Google Site in edit mode.
2. Click **Insert → Embed → By URL**.
3. Paste your live GitHub Pages URL (`https://<your-username>.github.io/<your-repo>/`).
4. Choose **Whole page** and resize the embed box to a wide landscape aspect ratio (16:10 recommended).

---

## Student Progress & Offline Notes

- On GitHub Pages, student mastery, streaks, badges, and map progress are saved automatically in the browser (`IndexedDB`) with zero server setup.
- Students switching devices can open the **Lexicon Almanac** in-game to copy a compact **`SPORE1-` Progress Code** or export/import a JSON backup file.
- Open-source license attributions are preserved in `open-source-licenses.html` and `THIRD_PARTY_NOTICES.txt`.

---

## 繁體中文部署步驟（GitHub Pages 及 Google Sites）

1. 在 GitHub 建立一個新的 **公開（Public）** 儲存庫（例如 `sporespell`）。
2. 解壓此檔案包，確保 `index.html`、`.nojekyll` 及整個 `chunks/` 資料夾位於儲存庫根目錄（每個檔案均不超過 20 MB，可直接經網頁上傳或以 Git 推送，無需 Git LFS）。
3. 前往儲存庫的 **Settings → Pages**，將來源設為 **Deploy from a branch** → **`main`** → **`/ (root)`** 並按 **Save**。
4. 等待約 1–2 分鐘，遊戲即會於 `https://<你的帳號>.github.io/<儲存庫名稱>/` 上線。
5. 如要嵌入 **Google Sites**：在編輯頁面點選 **插入 → 嵌入 → 透過網址**，貼上你的 GitHub Pages 網址並拉寬至橫向比例即可。
