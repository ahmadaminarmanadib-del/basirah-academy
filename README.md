# Basirah Academy Website — Phase 1

Static site, ready for GitHub Pages (free hosting). No database, login, search
backend or newsletter backend in Phase 1 (per phase plan).

## Files
- `index.html` — whole site (inline CSS/JS): Home, About, Islamic Studies,
  Fiqh, Philosophy, History, Politics, Research, Articles, Media, Books,
  Contact. Bengali main + Hind Siliguri, English/Arabic headings, dark mode
  toggle, mobile responsive.
- `assets/basirah-logo.jpg` — official logo (copied from
  `~/workspace/goals/basirah-academy/files/basirah-logo.jpg`).

## Content honesty
- One real research article included in full: "বাসিরাহ: কুরআনি অন্তর্দৃষ্টির
  ধারণা ও জ্ঞানচর্চায় এর তাৎপর্য" (source:
  `~/workspace/goals/basirah-academy/files/gobeshona-basirah-dharona.md`).
- Domains/books without published content say "শীঘ্রই আসছে". No invented
  articles, authors, credentials, statistics, email or phone.
- YouTube: https://www.youtube.com/@armanalahi-1 (verified channel).
- Facebook: https://www.facebook.com/61582541071586 (Basirah Academy Page profile ID from connector records).

## Launch (GitHub Pages) — needs Arman's approval
Checked 2026-12-25: `gh` is installed but NOT authenticated
("You are not logged into any GitHub hosts"). Nothing was created or pushed.

Arman must approve: (1) GitHub login, (2) repo name (suggested:
`basirah-academy`), (3) public repo (required for free GitHub Pages).

Then:
```bash
gh auth login
cd ~/workspace/your_files/basirah-academy-website
git init -b main && git add . && git commit -m "Basirah Academy website phase 1"
gh repo create basirah-academy --public --source=. --push
gh api -X POST repos/{owner}/basirah-academy/pages -f 'source[branch]=main' -f 'source[path]=/'
```
Site goes live at `https://<github-username>.github.io/basirah-academy/`.
