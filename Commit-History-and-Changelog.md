# Commit History & Changelog 📜

## Release v2.0.0 (2026-11-07) — *12-Month & 4-Season Organ Chronobiology + 100+ Moroccan & World Species*

### ✨ Major Features Added
- **12-Month & 4-Season Organ Chronobiology Atlas (`src/data/monthlyOrgans.ts` & `src/data/seasonalOrgans.ts`)**:
  - Added interactive **4 Seasons ↔ 12 Months** mode switcher in the Hero Chronobiology Command Deck and `SeasonalHarvestCalendar.tsx`.
  - Mapped all **12 Calendar Months (`1` January through `12` December)** with Moroccan *Fellahi* solar names (*Yennayer / Lyali*, *Saad Bulaa*, *Hassouma*, *Nissan*, *El-Ansra*, *Smayem*, *Hart*), primary & secondary vulnerable organs, and 4-week monthly recovery schedules.
- **100+ Moroccan & World Fruits and Vegetables Catalog (`src/data/produce.ts`, `src/data/worldAndMoroccanProduce.ts`, `src/data/worldProducePart2.ts`)**:
  - Expanded catalog across Moroccan IGP/AOP cultivars and global fruits, vegetables, tubers, berries, tropical/exotic fruits, brassicas, alliums, legumes, nuts/seeds, and culinary herbs.
- **108 Verified Local Species Photos & 3-Photo Galleries (`scripts/fetch-all-produce-images.ts` & `src/data/verifiedProduceImages.ts`)**:
  - Downloaded 108 unique species photos locally (`public/images/produce/<id>-1.jpg`) and generated 3 distinct, non-repetitive gallery photos per species.
- **Nocturnal Moroccan Oasis Dark Mode & Zero-Overlap Arabic Typography (`src/index.css` & `src/components/ProduceCard.tsx`)**:
  - Restored deep chlorophyll dark mode (`#050b07` / `#0a140e`), connected Arabic cursive ligatures (`Cairo` & `Tajawal` with `letter-spacing: 0 !important`), and stacked full-width organ prescription rows in `ProduceCard.tsx`.

---

## 📜 Key Git Commits
- `2886ca1` — `fix(images): add 108 verified local species images and 3-photo non-repetitive galleries`
- `35b1cbc` / `713fe01` — `feat: launch LKHODRA v2.0 Moroccan & World Fruits, Vegetables, 12-Month & 4-Season Organ Chronobiology Atlas`
