# 🚀 June CRM Dashboard

> Ek clean, production-ready Customer Intelligence Dashboard — inspired by June.so

![Preview](preview.png)

## ✨ Features

- **Company List** with activation % bars — click any row to see full detail panel
- **Filter chips** — High / Medium / Low / Active last 7 days
- **Slide-in Detail Panel** with full company KPIs + activation funnel per company
- **Live Activity Feed** with animated green dot
- **AI Enrichment** card (GPT-powered profile)
- **CRM Sync** status (Salesforce, HubSpot, Amie)
- **Milestone cards** — celebrate customer wins
- **Activation Funnel** chart
- **Stat cards** with trend indicators
- Fully responsive (mobile + desktop)
- Zero dependencies — pure HTML/CSS/JS

---

## 📁 Project Structure

```
crm-dashboard/
├── index.html      ← Pura dashboard ek hi file mein
└── README.md       ← Yahi file
```

---

## 🖥️ Local mein kaise chalayein

```bash
# Option 1: seedha browser mein kholo
open index.html       # Mac
start index.html      # Windows

# Option 2: local server
npx serve .
# ya
python3 -m http.server 8080
```

---

## 🐙 GitHub pe upload karne ke steps

### Step 1 — Git install karo (agar nahi hai)
```bash
git --version   # check karo
# nahi hai toh: https://git-scm.com/downloads
```

### Step 2 — GitHub pe naya repo banao
1. github.com pe jao → **New repository**
2. Name do: `june-crm-dashboard`
3. Public/Private choose karo
4. **README initialize mat karo** (humara apna hai)
5. Click **Create repository**

### Step 3 — Local mein git setup karo
```bash
cd crm-dashboard          # apne folder mein jao

git init                  # git shuru karo
git add .                 # sab files stage karo
git commit -m "feat: initial CRM dashboard"
```

### Step 4 — Remote connect karo aur push karo
```bash
# GitHub wala URL apne repo ka dalna
git remote add origin https://github.com/TERA_USERNAME/june-crm-dashboard.git

git branch -M main        # branch ka naam main karo
git push -u origin main   # push!
```

### Step 5 — GitHub Pages se live karo (FREE hosting!)
1. GitHub repo mein jao → **Settings** tab
2. Left sidebar → **Pages**
3. Source: `Deploy from a branch`
4. Branch: `main` → folder: `/ (root)`
5. Save karo
6. 2-3 minute baad tera site live hoga:
   `https://TERA_USERNAME.github.io/june-crm-dashboard/`

---

## 🔧 Customization

| Cheez | Kahan hai |
|-------|-----------|
| Companies data | `<script>` ke andar `const companies = {...}` |
| Colors | CSS `:root` variables |
| Nav links | `<nav>` tag mein |
| Stats cards | `.stats-row` div |
| Activity feed | `.activity-list` div |

---

## 📝 License

MIT — Free hai, use karo, modify karo!

---

Made with ❤️ by Vanshiv
