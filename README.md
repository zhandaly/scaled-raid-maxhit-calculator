# Chambers of Xeric Max Hit Calculator

A standalone calculator for floored max hits on common scaled Chambers of Xeric monsters:

- Skeletal Mystic
- Lizardman Shaman
- Deathly Ranger
- Deathly Mage
- Great Olm

Enter the highest party Hitpoints level and party size to apply raid scaling. Optional toggles cover Challenge Mode, Staff of the Dead Special, Dinh's Bulwark, Protect from Magic, and Protect from Ranged.

**Great Olm** uses Party Size as raid Scale (1–100) and looks up verified Normal, Enrage, and Head max hits from the supplied chart. Highest Party HP, Challenge Mode, and Staff of the Dead do not change those chart values. Olm Magic and Ranged basic attacks deal the same damage. Matching Protection Prayer, Protect from Magic, or Protect from Ranged applies 25% prayer penetration (`× 0.25`) before flooring. Dinh's Bulwark still multiplies each Olm hit by `0.8` before flooring. When both are on, the calculator uses `floor(chartHit × 0.25 × 0.8)`.

**Dinh's Bulwark** (Block style) reduces incoming PvM damage by 20%. For every monster and attack, the calculator multiplies the pre-floor hit by `0.8`, then floors. Protection prayers that already reduce damage stack multiplicatively with that `0.8`. Dinh's Bulwark is a two-handed shield, so the Staff of the Dead toggle is mutually exclusive with it, and Rondache / Elysian outputs show `—` while Dinh's is on. Justiciar is not modeled. The 8-tick delay after switching to Block is not simulated; the calculator shows the reduction after that delay.

Each attack also shows automatic shield outputs from the floored max hit: **Rondache Max Hit** (`max(0, max hit − 2)`), **Ely Reduce Max Hit** (Elysian Spirit Shield proc: remaining damage is `floor(max hit × 0.75)` when the hit is greater than 0), and **Ely Avg Max Hit** (70% Elysian proc / 30% unreduced, shown to 2 decimal places).

The page is a single self-contained `index.html` file with embedded CSS, JavaScript, and images, so it can be hosted directly with GitHub Pages.

## Live calculator

[https://zhandaly.github.io/scaled-raid-maxhit-calculator/](https://zhandaly.github.io/scaled-raid-maxhit-calculator/)

After merging to `main`, enable GitHub Pages from the repository **Settings → Pages**, using the `main` branch and `/ (root)` folder.
