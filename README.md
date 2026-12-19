# Chambers of Xeric Max Hit Calculator

A standalone calculator for floored max hits on common scaled Chambers of Xeric monsters:

- Skeletal Mystic
- Lizardman Shaman
- Deathly Ranger
- Deathly Mage

Enter the highest party Hitpoints level and party size to apply raid scaling. Optional toggles cover Challenge Mode, Staff of the Dead Special, Protect from Magic, and Protect from Ranged.

Each attack also shows automatic shield outputs from the floored max hit: **Rondache Max Hit** (`max(0, max hit − 2)`), **Ely Reduce Max Hit** (Elysian Spirit Shield proc: remaining damage is `floor(max hit × 0.75)` when the hit is greater than 0), and **Ely Average Max Hit** (70% Elysian proc / 30% unreduced, shown to 2 decimal places).

The page is a single self-contained `index.html` file with embedded CSS, JavaScript, and images, so it can be hosted directly with GitHub Pages.

## Live calculator

[https://zhandaly.github.io/scaled-raid-maxhit-calculator/](https://zhandaly.github.io/scaled-raid-maxhit-calculator/)

After merging to `main`, enable GitHub Pages from the repository **Settings → Pages**, using the `main` branch and `/ (root)` folder.
