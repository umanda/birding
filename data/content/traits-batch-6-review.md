# M8 traits batch 6: ornithologist summary for the owner (approved by the owner, 2026-12-02)

Status: **approved** by the owner on 2026-12-02. Spec: `docs/specs/006-scale-to-all-species.md`. Rows: `traits.csv` (`review_status=proposed`).
This hand-written summary comes before the generated `traits-review/batch-06.md`
(`npm run traits:review-sheet -- --batch 6`), which is the source of truth for row-level review.

Scope: plates `plate-25` to `plate-29` (trogon, roller, bee-eaters, Hoopoe, kingfishers, hornbill, barbets,
woodpeckers, parrots and leafbirds), minus the 4 pilot species already reviewed in batch 0 (White-throated Kingfisher,
Sri Lanka Grey Hornbill, Sri Lanka Crimson-backed Flameback, Rose-ringed Parakeet). That leaves **31 species** and
**523 proposed rows**: 415 trait rows plus 108 commonness rows. Workbook occurrence codes and IUCN values are working
values *pending verification*. Nothing here upgrades or changes them.

Key: zones WL wet_lowland, WM wet_midhill, MO montane, IN intermediate, DL dry_lowland, AR arid_coast_north.
Commonness: C common, u uncommon, s scarce. Sources: `D` species_description, `MF` male_female_identification,
`J` juvenile_immature_plumage, `T` field_spotting_tips, `H` sri_lanka_distribution_and_hotspots, `S`
seasonality_months_seen (all `workbook:`). `X` = `expert:ornithologist`. `E` = `ext:` (cited in the row note with
its URL). Confidence: h, m, l. All 31 species have English prose; none is Sinhala-only. No species has a blank
workbook cell that leaves a question unknown.

---

## 1. Focus areas (read these first)

### 1a. External source (`ext:`): 1 row, 1 species
Every species has a workbook length. One length looks wrong, so I added one cited row beside the workbook rows.

| Species | Class | Cited value | Source | Caveat |
|---|---|---|---|---|
| Streak-throated Woodpecker | XL | Size: 30 cm | `ext:oiseaux.net/streak-throated.woodpecker` (https://oiseaux.net/birds/streak-throated.woodpecker.html) | The wb says "around 20-22 cm" (M, L). I believe the bird is about 30 cm, larger than Lesser Yellownape (wb 26-29 cm). I kept the wb M and L rows at `low` and logged a doubt. **Owner question 2.** |

**Warakagoda et al. 2012 or Rasmussen & Anderton 2012 page numbers would let you upgrade this row** and settle the
M/L rows. I could not read either book in this session.

Workbook sizes that need a look:
- Coppersmith Barbet "around 17 cm" and Crimson-fronted Barbet "about 17 cm" both sit on the S/M edge. Each gets M
  (`high`) plus S (`medium`), because a beginner will often call them sparrow-sized.
- Blue-tailed Bee-eater "23-30 cm including streamers" gives L (`high`) and XL (`medium`, only with full streamers).
- Malabar Pied-Hornbill "65-92 cm" gives XXL and XXXL.

### 1b. Values that conflict with the workbook, or that I doubt
| Species | Issue | What I drafted |
|---|---|---|
| Streak-throated Woodpecker | Length 20-22 cm (see 1a). The wb also says "yellowish throat and crown". The throat is whitish and streaked (hence the name); the yellow is on the rump. | M, L (D l), XL (E m). Colours green, white plus red or black moustache. No yellow. Doubt logged. |
| Sri Lanka Red-backed Flameback | The description says "golden-yellow crown and crest", but the MF text gives a red crown (male) or a black crown with white spots (female). This is the same conflict as the batch-0 Crimson-backed Flameback. | red, black, white (blank key). Yellow not used. Doubt logged. |
| Jerdon's Leafbird | The wb gives it a "yellow-orange forehead". I believe that is the Golden-fronted Leafbird's mark; Jerdon's has only a yellowish border to the mask. | male green, black, blue. Orange not used. Doubt logged. |
| Black-capped Kingfisher | The wb says "lilac-purple back and wings". In life they look deep violet-blue, and beginners will pick blue. | black, white (D h), blue (D m). Doubt logged. **Owner question 4.** |
| Black-backed Dwarf-kingfisher | The wb says "blackish crown and back". I believe the crown is rufous-orange with a lilac gloss and only the back is blue-black. Minor. | orange, blue, black. Doubt logged. |
| White-naped Woodpecker | The wb does not mention the golden-yellow wings shown by both sexes. | male black, white, red (MF h); female black, white, yellow (X m). Doubt logged. |
| Black-rumped Flameback | The wb says this entry covers only the northern golden-backed form (*jaffnense*), with *psarodes* split as Red-backed. That is a taxonomy choice, not an error. | Zones AR (H h) and DL (H m) only. No doubt logged. **Owner question 8.** |
| Blue-tailed Bee-eater | Code `R/M`, but the prose reads mainly as a winter visitor (October to March), with only occasional breeding in the south-east. | `all` (S m), following the vocabulary rule for R/M. **Owner question 3.** |
| IUCN values | Indian Roller NT (Wikipedia's taxobox agrees), Black-capped Kingfisher VU, Black-backed Dwarf-kingfisher NT, Malabar Pied-Hornbill NT. The Trogon is LC; the wb itself notes that the NT label in the CBC archive is not the global category. I did not re-check the factsheets. | No doubt logged. The values are still "working". |

### 1c. Expert-sourced rows (`expert:ornithologist`): 87 of 523
- **Commonness: 71 of 108 rows.** 37 come from the workbook, where its prose states abundance. Examples: Asian Green
  Bee-eater and Coppersmith ("common resident"), Pied Kingfisher ("common in many coastal areas and dry-zone water
  bodies"), Indian Roller ("most frequent in dry lowlands"; "less common/local" in WL), Stork-billed Kingfisher and
  Plum-headed Parakeet ("uncommon"), Blue-eared and Black-capped Kingfisher ("scarce"), Rufous and White-naped
  Woodpecker ("uncommon and local"), Hanging-parrot ("most plentiful in the south-west"; "sparse" in DL), and
  Layard's ("commonest in wet-zone forest").
- **No commonness row is `ext:`**, as in batches 1-5.
- Zone (6): Roller AR; Blue-tailed Bee-eater IN; Pied Kingfisher IN; Coppersmith WM; Pygmy Woodpecker AR; Layard's IN.
- Habitat (3): Black-rumped Flameback forest and town_garden (the wb names no habitat); Red-backed Flameback
  town_garden.
- Colour (4): Malabar Pied-Hornbill yellow (bill and casque); Rufous Woodpecker black (barring); White-naped female
  yellow; Jerdon's female blue.
- Behaviour (3): `aerial` for Alexandrine, Layard's and Plum-headed Parakeets.
- **No `size` or `month` row is expert-sourced.** No expert row is `high`.

### 1d. Low-confidence rows: 55
Mostly edge zones (Trogon MO and IN, Crimson-fronted Barbet IN and DL, Layard's DL, IN and MO, Pygmy Woodpecker WL and
AR), the Streak-throated M/L size rows, ground-feeding woodpeckers, and scarce edge commonness.

### 1e. Endemics (5)
Sri Lanka Yellow-fronted Barbet, Sri Lanka Crimson-fronted Barbet, Sri Lanka Red-backed Flameback, Sri Lanka
Hanging-parrot and Sri Lanka Layard's Parakeet: **photos from Sri Lanka only.**
**Distinct Sri Lankan forms for photos:** Black-rumped Flameback must be the northern golden-backed *jaffnense* (not
*psarodes*, and not hybrid-zone birds). The wb names local races for Common Kingfisher
(*taprobana*) and Blue-eared Kingfisher (*phillipsi*). I am not sure they are visibly distinct, so prefer Sri Lankan
photos and record the subspecies. Malabar Trogon photos should be Sri Lankan if possible.

### 1f. Hard groups in this batch (for scenarios: top-10, with any member in the top 3)
| hard_group | Members | Why it is hard with our six questions |
|---|---|---|
| `bee-eaters` | Blue-tailed, Asian Green, Chestnut-headed | All green, perched_open or aerial. Blue tail with rufous throat (Blue-tailed), blue and black (Green), and rufous with yellow (Chestnut-headed) are the handles, plus size S/M vs M/L vs L/XL. |
| `kingfishers-roller` | White-throated Kingfisher (b0), Stork-billed Kingfisher, Black-capped Kingfisher, Indian Roller | Blue with brown, rufous or white, L to XL, perched_open. The Roller shares blue and brown with White-throated and sits on wires in the open. |
| `small-kingfishers` | Common Kingfisher, Blue-eared Kingfisher, Black-backed Dwarf-kingfisher | Common and Blue-eared have **identical colours** (blue, orange, white) and S/M sizes. Only habitat (forest) and zone separate them. The ear-covert colour is not captured. |
| `hornbills` | Malabar Pied-Hornbill, Sri Lanka Grey Hornbill (b0) | Both XXL, in forest trees. Black versus grey decides. |
| `barbets` | Brown-headed, Yellow-fronted, Coppersmith, Crimson-fronted | All green in trees. Coppersmith and Crimson-fronted have **identical colours** (green, red, yellow) and size (M/S). Only habitat lean and zone separate them. |
| `small-woodpeckers` | Brown-capped Pygmy, Yellow-crowned | Pied S vs M; brown vs yellow. |
| `green-woodpeckers` | Lesser Yellownape, Streak-throated | Green woodpeckers with red or black moustaches. Yellow (Yellownape) versus white (Streak-throated) and zone. |
| `flamebacks` | Black-rumped, Red-backed, White-naped, Crimson-backed (b0) | Red-backed and Crimson-backed share **every colour** (red, black, white) and L/XL. White-naped males are black, white and red too. Zone and commonness decide. |
| `parakeets` | Alexandrine, Layard's, Plum-headed, Rose-ringed (b0) | Green with red bills. Size (Alexandrine XXL) and head colour (grey Layard's, purple or grey Plum-headed) are the handles. |
| `leafbirds` | Golden-fronted, Jerdon's, Sri Lanka Hanging-parrot | Green canopy birds, S to M. Orange (Golden-fronted), blue (Jerdon's) and red (Hanging-parrot) separate them. Common Iora (plate 30, next batch) will join this group. |

Easy targets: Malabar Trogon, Eurasian Hoopoe, Pied Kingfisher, Rufous Woodpecker.

### 1g. Migrant months (M and mixed codes)
| Species | Code | Months drafted | Source |
|---|---|---|---|
| Black-capped Kingfisher | M | 10 (m), 11-2 (h), 3 (m) | S ("treat October-March as a broad expected window"; CBC records in November and February) |
| Blue-tailed Bee-eater | R/M | all (m) | S (resident or breeding component recognised); **owner question 3** |
| Eurasian Hoopoe | R/M | all (m) | S |
| all others | R or E | all | S |

**Migrant plumage rule applied:** no species in this batch needs a non-breeding or eclipse key. Black-capped Kingfisher
uses one blank-key set.

### 1h. Unknowns
**None.** Every species has a reviewed-source row for all six questions plus commonness. Size came from the workbook
for all 31 species, with one extra cited `ext:` row (1a). No species has 2 or more unknown core questions.

### 1i. Cut (plate-29 / plate-30 boundary)
**Cut after plate-29: 31 species**, inside the ~30-35 target.
- Ending at plate 28 would give only 25 species, and the parakeet group would be split from the batch-0 Rose-ringed
  Parakeet.
- Plate 29 keeps the parrots and leafbirds together. The leafbirds and Hanging-parrot form the green-canopy group.
- Plate 30 (woodswallow, cuckooshrikes, minivets, Common Iora) starts the passerines. **The one cross-boundary link
  is Common Iora**, a green and yellow canopy bird with black-winged males. Re-run the `leafbirds` scenarios when batch
  7 lands.

Cross-batch links to re-run when this batch lands:
- **batch 0 (original-25 gate, top-5, watch closely):**
  - **t24** (Crimson-backed Flameback; 7, DL, forest, L, red|black|white, tree_bush). Red-backed Flameback (red,
    black and white, blank key, DL **common**, forest, L/XL, tree_bush) matches every answer and is commoner. The
    White-naped male (black, white and red, DL, forest, L/XL) also matches every answer. Black-rumped male matches 2
    of 3 colours. Crimson-backed is DL uncommon, so it could rank 3rd or 4th. **High risk.**
  - **t23** (Red-vented Bulbul; 9, WM, town_garden, M, no colours, tree_bush). Yellow-fronted Barbet (WM common,
    town_garden, M, tree_bush) and Crimson-fronted Barbet (WM common, town_garden, M/S, tree_bush) match every answer.
    Coppersmith (WM uncommon) and both leafbirds (WM uncommon, town_garden, M) do too. With no colour given, the
    bulbul relies on its own commonness. **Medium-high risk.**
  - **t04** (White-throated Kingfisher, **demo, top 3 needed**; 8, WL, open_country, L, blue|brown|white,
    perched_open). Indian Roller (WL uncommon, open_country, L, blue/brown/purple, perched_open) matches 2 of 3
    colours. White-throated is WL common, so the Roller should sit below it. **Medium risk.**
  - **t05** (Sri Lanka Blue Magpie, **demo, top 3 needed**; 11, WM, forest, XL, blue|rufous|red, tree_bush). Malabar
    Trogon male (WM, forest, XL, black/red/rufous, tree_bush) matches 2 of 3 colours. Stork-billed Kingfisher
    (red/rufous/blue, XL) matches all 3 colours but misses on habitat and behaviour. **Medium risk.**
  - t18 (Paradise-flycatcher; 1, DL, forest, M, black|white, tree_bush). Yellow-crowned Woodpecker (DL, forest, M,
    black/white/yellow, tree_bush) matches every answer. Both are uncommon in my drafts. **Medium risk.**
  - t21 (Little Tern; AR, coast, M, white|grey|black, aerial). Pied Kingfisher (AR common, coast, black/white, aerial)
    differs only in size (L). Low risk.
  - t01 (Common Myna) vs Hoopoe and Brown-headed Barbet; t12 (Koel female) vs Trogon female. Low risk.
- Batches 1-5 scenarios (t26-t269) are not in `id-test-sightings.csv` on `main`; only t01-t25 are. I could not run
  them against this batch. Re-run all batch gates after the sightings land.

If t24 or t23 drop out of their gates, the fix belongs to the conditional slice 9 (weights or commonness tie-breaks),
not to the data. One data option, if you prefer it: Red-backed Flameback DL `common` comes from me (X m) and could be
`uncommon`.

---

## 2. Per-species summary (31)

"Plumages" lists the plumages that matter in Sri Lanka, for the photo batch. "Sexes alike" means one colour set
with a blank key. For sensitive species and candidates, no site finer than a zone is named here or in the CSV notes.

**1. Malabar Trogon · මහගිරි කුරුල්ලා · *Harpactes fasciatus*** — plate-25 · R · LC
- Zone WL, WM (H h), MO, IN (H l) · commonness WL u, WM u (X m), MO s, IN s (X l)
- Habitat forest (D h) · Size XL (D h, 31-32 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour male black, red (MF h), rufous (D m) · female brown (MF h), rufous (MF m) · juvenile brown (J m)
- Plumages: male, female. Easy target, but see t05 (1i).

**2. Indian Roller · ලීලවර්ණ · *Coracias benghalensis*** — plate-25 · R · NT
- Zone DL, IN (H h), WL (H m), AR (X m) · commonness DL C (H h), IN C (X m), WL u (H m), AR C (X m)
- Habitat open_country (D h), town_garden (D l) · Size L (D h, 26-27 cm) · Behaviour perched_open (T h), aerial (T m) · Month all (S h)
- Colour (sexes alike): blue, brown (D h), purple (D m)
- Plumages: adult perched, adult in flight (wing panels). Hard group: `kingfishers-roller`.

**3. Blue-tailed Bee-eater · මහ කුරුමිනි කුරුල්ලා · *Merops philippinus*** — plate-25 · R/M · LC
- Zone AR (H h), WL, DL (H m), IN (X m) · commonness AR, WL, DL C (X m), IN u (X l)
- Habitat freshwater, coast, open_country (D h) · Size L (D h), XL (D m) · Behaviour aerial (T h), perched_open (D h) · Month all (S m)
- Colour (sexes alike): green, blue, rufous (D h)
- Plumages: adult. Hard group: `bee-eaters`.

**4. Asian Green Bee-eater · හීන් කුරුමිනි කුරුල්ලා · *Merops orientalis*** — plate-25 · R · LC
- Zone DL, AR, IN (H h) · commonness DL, AR, IN C (H h)
- Habitat open_country (D h), coast (H m) · Size S, M (D h, 16-18 cm) · Behaviour perched_open (T h), aerial (D h) · Month all (S h)
- Colour (sexes alike): green, blue (D h), black (D m)
- Plumages: adult. Hard group: `bee-eaters`. No expert rows.

**5. Chestnut-headed Bee-eater · කෙතපෙඳ කුරුමිනි කුරුල්ලා · *Merops leschenaulti*** — plate-25 · R · LC
- Zone WL, WM, DL (H h), IN (H m) · commonness DL C, WL, WM, IN u (X m)
- Habitat forest (D h), open_country (D m) · Size M, L (D h, 20-22 cm) · Behaviour perched_open (D h), aerial (D m) · Month all (S h)
- Colour (sexes alike): green, rufous, yellow (D h)
- Plumages: adult. Hard group: `bee-eaters`. Nest colonies in sandy banks (see 6).

**6. Eurasian Hoopoe · පොරෝකුරුල්ලා · *Upupa epops*** — plate-25 · R/M · LC
- Zone AR, DL (H h) · commonness AR u (H m), DL s (H l)
- Habitat open_country (D h), coast (H m) · Size L (D h, 25-29 cm) · Behaviour ground (T h) · Month all (S m)
- Colour (sexes alike): brown, black, white (D h). Cinnamon may be read as orange.
- Plumages: adult, crest raised and lowered. Easy target.

**7. Stork-billed Kingfisher · මානාතුඩු පිළිහුඩුවා · *Pelargopsis capensis*** — plate-26 · R · LC
- Zone DL (H h), WL, IN (H m), WM (H l) · commonness DL, WL, IN u (H), WM s (X l)
- Habitat freshwater (D h), coast (D m) · Size XL (D h, ~35 cm) · Behaviour perched_open (T h) · Month all (S h)
- Colour (sexes alike): red, rufous, blue (D h)
- Plumages: adult. Hard group: `kingfishers-roller`.

**8. Black-capped Kingfisher · දම් පිළිහුඩුවා · *Halcyon pileata*** — plate-26 · M · VU
- Zone WL (H m), AR (H l) · commonness WL s (H h), AR s (H m)
- Habitat coast (D h), freshwater (D m) · Size L, XL (D h, 28-31 cm) · Behaviour perched_open (D m) · Months 10-3 (S)
- Colour (sexes alike): black, white (D h), blue (D m)
- Plumages: adult (first-winter is duller). Hard group: `kingfishers-roller`. Scarce target.

**9. Black-backed Dwarf-kingfisher · රන් පිළිහුඩුවා · *Ceyx erithaca*** — plate-26 · R · NT
- Zone WL (H h), WM (H m) · commonness WL u, WM s (X l)
- Habitat forest, freshwater (D h) · Size S (D h, 13-14 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour (sexes alike): orange, blue (D h), black (D m)
- Plumages: adult. Hard group: `small-kingfishers`. Sensitive candidate (6). Notes name no site.

**10. Common Kingfisher · මල් පිළිහුඩුවා · *Alcedo atthis*** — plate-26 · R · LC
- Zone WL, IN, DL, AR (H m), WM (H l) · commonness WL, IN, DL u (X m), AR u, WM s (X l)
- Habitat freshwater (D h) · Size S, M (D h, 16-17 cm) · Behaviour perched_open (T h), aerial (D m) · Month all (S h)
- Colour (sexes alike apart from the bill): blue, orange (D h), white (D m)
- Plumages: adult. Hard group: `small-kingfishers`. Commonness kept at uncommon because the wb says it is "less
  frequently seen than the White-throated Kingfisher". In my experience it is fairly common at lowland tanks.

**11. Pied Kingfisher · ගෝමර පිළිහුඩුවා · *Ceryle rudis*** — plate-26 · R · LC
- Zone DL, AR (H h), WL (H m), IN (X m) · commonness DL, AR C (H h), WL u (X l), IN C (X m)
- Habitat freshwater, coast (D h) · Size L (D h, ~25 cm) · Behaviour aerial (T h), perched_open (D h) · Month all (S h)
- Colour (sexes alike apart from breast bands): black, white (D h)
- Plumages: male, female (one or two bands; same colours). Easy target.

**12. Blue-eared Kingfisher · නිල්කන් පිළිහුඩුවා · *Alcedo meninting*** — plate-26 · R · LC
- Zone WL, WM (H h) · commonness WL s (H h), WM s (H m)
- Habitat forest, freshwater (D h) · Size S, M (D h, 16-18 cm) · Behaviour perched_open (D m), tree_bush (T m) · Month all (S h)
- Colour (sexes alike): blue, orange (D h), white (D m)
- Plumages: adult. Hard group: `small-kingfishers`. Scarce target. No expert rows.

**13. Malabar Pied-Hornbill · මලබාර් කෑදැත්තා · *Anthracoceros coronatus*** — plate-27 · R · NT
- Zone DL (H h), IN (H m) · commonness DL u (X m), IN s (X l)
- Habitat forest (D h), open_country (H l) · Size XXL, XXXL (D h, 65-92 cm) · Behaviour tree_bush (T h), aerial (T m) · Month all (S h)
- Colour (sexes alike in plumage): black, white (D h), yellow (X m)
- Plumages: adult male, adult female (casque and eye skin differ). Hard group: `hornbills`. Sensitive candidate (6).

**14. Brown-headed Barbet · පොලොස් කොට්ටෝරුවා / පැනි කොට්ටෝරුවා · *Psilopogon zeylanicus*** — plate-27 · R · LC
- Zone WL, IN (H h), DL, WM (H m) · commonness all C (X m)
- Habitat town_garden, forest (D h) · Size L (D h, ~27 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour (sexes alike): green, brown (D h), orange (D m)
- Plumages: adult. Hard group: `barbets`.

**15. Sri Lanka Yellow-fronted Barbet · මුකලන් කොට්ටෝරුවා · *Psilopogon flavifrons*** — plate-27 · E · LC
- Zone WL, WM (H h), MO (H m) · commonness WL, WM C, MO u (X m)
- Habitat forest (D h), town_garden (D m) · Size M (D h, ~21 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour (sexes alike): green, yellow, blue (D h)
- Plumages: adult. Sri Lankan photos only. Hard group: `barbets`.

**16. Coppersmith Barbet · මල් කොට්ටෝරුවා · *Psilopogon haemacephalus*** — plate-27 · R · LC
- Zone WL, IN, DL (H h), AR (H m), WM (X m) · commonness WL, IN, DL C (H h), AR C (H m), WM u (X l)
- Habitat town_garden (D h), forest (D m) · Size M (D h), S (D m) · Behaviour tree_bush (T h) · Month all (S h)
- Colour (sexes alike): green, red, yellow (D h)
- Plumages: adult. Hard group: `barbets`. AR comes from the wb's Tissamaharama record (Tissa counts as AR under
  the vocabulary mapping rule).

**17. Sri Lanka Crimson-fronted Barbet · සිනි කොට්ටෝරුවා · *Psilopogon rubricapillus*** — plate-27 · E · LC
- Zone WL, WM (H h), MO (H m), IN, DL (H l) · commonness WL, WM C (X m), MO, IN u, DL s (X l)
- Habitat forest (D h), town_garden (D m) · Size M (D h), S (D m) · Behaviour tree_bush (T h) · Month all (S h)
- Colour (sexes alike): green, red, yellow (D h)
- Plumages: adult. Sri Lankan photos only. Hard group: `barbets`.

**18. Brown-capped Pygmy Woodpecker · හීන් කෑරලා · *Yungipicus nanus*** — plate-28 · R · LC
- Zone DL, IN (H h), WL (H l), AR (X l) · commonness DL, IN u (X m), WL s, AR u (X l)
- Habitat forest (D h), town_garden, open_country (D m) · Size S (D h, 13-14 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour (sexes alike apart from a tiny red nape patch): brown, black, white (D h)
- Plumages: adult. Hard group: `small-woodpeckers`.

**19. Yellow-crowned Woodpecker · ගෝමර කෑරලා · *Leiopicus mahrattensis*** — plate-28 · R · LC
- Zone DL, AR (H h), IN (H l) · commonness DL, AR u (X m), IN s (X l)
- Habitat forest, open_country (D h) · Size M (D h, 17-18 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour (sexes alike apart from the male's red crown patch): black, white, yellow (D h)
- Plumages: male, female (same colour set). Hard group: `small-woodpeckers`. See t18 (1i).

**20. Rufous Woodpecker · බොර කෑරලා · *Micropternus brachyurus*** — plate-28 · R · LC
- Zone WL, IN (H h), WM (H m) · commonness all u (H)
- Habitat forest (D h) · Size L (D h, 25-27 cm) · Behaviour tree_bush (T h), ground (T m) · Month all (S h)
- Colour (sexes alike apart from the moustache): rufous (D h), black (X m)
- Plumages: adult. Easy target.

**21. Lesser Yellownape · කොළ කෑරලා · *Picus chlorolophus*** — plate-28 · R · LC
- Zone WL, WM (H h), IN (H m), MO (H l) · commonness WL, WM u (X m), IN u, MO s (X l)
- Habitat forest (D h) · Size L (D h, 26-29 cm) · Behaviour tree_bush (D h), ground (T l) · Month all (S h)
- Colour male green, yellow (D h), red (MF h) · female green, yellow (D h), black (MF m)
- Plumages: male, female. Hard group: `green-woodpeckers`.

**22. Black-rumped Flameback · රන් කෑරලා · *Dinopium benghalense*** — plate-28 · R · LC
- Zone AR (H h), DL (H m) · commonness AR C (X m), DL u (X l)
- Habitat forest, town_garden (X m) · Size L, XL (D h, 28-30 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour male yellow, black (D h), red (MF h) · female yellow (D h), black (MF h), white (D m)
- Plumages: male, female (northern *jaffnense* only). Hard group: `flamebacks`.

**23. Sri Lanka Red-backed Flameback · රතු කෑරලා · *Dinopium psarodes*** — plate-28 · E · LC
- Zone WL, IN (H h), WM, DL (H m) · commonness all C (X m)
- Habitat forest (H h), town_garden (X m) · Size L, XL (D h, 28-30 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour (sexes alike apart from the crown): red, black, white (D h)
- Plumages: male, female (crown differs). Sri Lankan photos only; avoid hybrid-zone birds. Hard group: `flamebacks`.
  See t24 (1i).

**24. White-naped Woodpecker · මහ රතු කෑරලා · *Chrysocolaptes festivus*** — plate-28 · R · LC
- Zone DL, AR (H h) · commonness DL u (H h), AR u (H m)
- Habitat forest (D h), open_country (D m) · Size L, XL (D h, 29-31 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour male black, white, red (D/MF h) · female black, white (D h), yellow (X m)
- Plumages: male, female. Hard group: `flamebacks`.

**25. Streak-throated Woodpecker · ලප කෑරලා · *Picus xanthopygaeus*** — plate-28 · R · LC
- Zone DL, IN (H h), WM (H l) · commonness DL, IN u (H m), WM s (X l)
- Habitat forest (D h) · Size M, L (D l), XL (E m) · Behaviour tree_bush (D h), ground (D l) · Month all (S h)
- Colour male green, white (D h), red (MF h) · female green, white (D h), black (MF m)
- Plumages: male, female. Hard group: `green-woodpeckers`. Size doubt (1a).

**26. Sri Lanka Hanging-parrot · ගිරා මලිත්තා · *Loriculus beryllinus*** — plate-29 · E · LC · **sensitive (listed, trade_targeted)**
- Zone WL, WM (H h), MO, IN (H m), DL (H l) · commonness WL C (H h), WM C (H m), MO u (X l), IN u (X m), DL s (H m)
- Habitat forest, town_garden (D h) · Size S (D h, ~13 cm) · Behaviour tree_bush (D h), aerial (T m) · Month all (S h)
- Colour male green, red (D h), blue (MF h) · female green, red (D h) · juvenile green (J h)
- Plumages: male, female. Sri Lankan photos only. Hard group: `leafbirds`. Notes name no site.

**27. Alexandrine Parakeet · ලොකු ගිරවා · *Psittacula eupatria*** — plate-29 · R · LC · **sensitive (listed, trade_targeted)**
- Zone DL (H h), WL (H m), WM (H l) · commonness DL u (H m), WL, WM s (X l)
- Habitat forest, town_garden (D h) · Size XXL (D h, 50-58 cm) · Behaviour tree_bush (T m), aerial (X m) · Month all (S h)
- Colour male green, red (D h), black (MF m) · female green, red (D h), rufous (MF m)
- Plumages: male, female. Hard group: `parakeets`. Notes name no site.

**28. Sri Lanka Layard's Parakeet · අළු ගිරවා · *Psittacula calthrapae*** — plate-29 · E · LC · **sensitive (listed, trade_targeted)**
- Zone WL, WM (H h), DL, MO (H l), IN (X l) · commonness WL C (H m), WM C (X m), DL, IN, MO s (X l)
- Habitat forest (D h) · Size L, XL (D h, 29-31 cm) · Behaviour tree_bush (D h), aerial (X m) · Month all (S h)
- Colour adult green, grey, blue (D h) · juvenile green (J h), red (J m)
- Plumages: adult (male and female differ only in the bill), juvenile. Sri Lankan photos only. Hard group:
  `parakeets`. Notes name no site.

**29. Plum-headed Parakeet · රතු ගිරවා · *Psittacula cyanocephala*** — plate-29 · R · LC · **sensitive (listed, trade_targeted)**
- Zone WM, IN (H h), WL (H m) · commonness all u (H)
- Habitat forest (D h), town_garden (D m) · Size XL (D h, ~33 cm) · Behaviour tree_bush (T m), aerial (X m) · Month all (S h)
- Colour male green (D h), purple (D m), black (MF h) · female green, grey (D h)
- Plumages: male, female (juveniles look like females). Hard group: `parakeets`. Notes name no site.

**30. Golden-fronted Leafbird · රන් නළල් ගිරාමලිත්තා · *Chloropsis aurifrons*** — plate-29 · R · LC
- Zone DL, IN (H h), WL, WM (H m) · commonness DL, IN C (X m), WL, WM u (X l)
- Habitat forest (D h), town_garden (D m) · Size M (D h, 17-19 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour male green, black, orange (h) · female green (MF h), black, orange (MF m)
- Plumages: male, female. Hard group: `leafbirds`.

**31. Jerdon's Leafbird · ගෙලනිල් ගිරාමලිත්තා · *Chloropsis jerdoni*** — plate-29 · R · LC
- Zone DL, IN (H h), WL, WM (H m) · commonness DL, IN u (H m), WL, WM u (X l)
- Habitat forest (D h), town_garden (D m) · Size M (D h, 17-18 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour male green, black, blue (h) · female green (MF h), blue (X m)
- Plumages: male, female. Hard group: `leafbirds`. Doubt: forehead colour.

---

## 3. Proposed ledger lines (add to `traits-batches.csv` only after owner approval)
`reviewed_by` and `reviewed_at` are placeholders. No species has unknown traits.

```csv
slb-harpactes-fasciatus,6,,owner,YYYY-MM-DD,M8 batch 6
slb-coracias-benghalensis,6,,owner,YYYY-MM-DD,M8 batch 6
slb-merops-philippinus,6,,owner,YYYY-MM-DD,M8 batch 6
slb-merops-orientalis,6,,owner,YYYY-MM-DD,M8 batch 6
slb-merops-leschenaulti,6,,owner,YYYY-MM-DD,M8 batch 6
slb-upupa-epops,6,,owner,YYYY-MM-DD,M8 batch 6
slb-pelargopsis-capensis,6,,owner,YYYY-MM-DD,M8 batch 6
slb-halcyon-pileata,6,,owner,YYYY-MM-DD,M8 batch 6
slb-ceyx-erithaca,6,,owner,YYYY-MM-DD,M8 batch 6
slb-alcedo-atthis,6,,owner,YYYY-MM-DD,M8 batch 6
slb-ceryle-rudis,6,,owner,YYYY-MM-DD,M8 batch 6
slb-alcedo-meninting,6,,owner,YYYY-MM-DD,M8 batch 6
slb-anthracoceros-coronatus,6,,owner,YYYY-MM-DD,M8 batch 6
slb-psilopogon-zeylanicus,6,,owner,YYYY-MM-DD,M8 batch 6
slb-psilopogon-flavifrons,6,,owner,YYYY-MM-DD,M8 batch 6
slb-psilopogon-haemacephalus,6,,owner,YYYY-MM-DD,M8 batch 6
slb-psilopogon-rubricapillus,6,,owner,YYYY-MM-DD,M8 batch 6
slb-yungipicus-nanus,6,,owner,YYYY-MM-DD,M8 batch 6
slb-leiopicus-mahrattensis,6,,owner,YYYY-MM-DD,M8 batch 6
slb-micropternus-brachyurus,6,,owner,YYYY-MM-DD,M8 batch 6
slb-picus-chlorolophus,6,,owner,YYYY-MM-DD,M8 batch 6
slb-dinopium-benghalense,6,,owner,YYYY-MM-DD,M8 batch 6
slb-dinopium-psarodes,6,,owner,YYYY-MM-DD,M8 batch 6
slb-chrysocolaptes-festivus,6,,owner,YYYY-MM-DD,M8 batch 6
slb-picus-xanthopygaeus,6,,owner,YYYY-MM-DD,M8 batch 6; XL size from ext source
slb-loriculus-beryllinus,6,,owner,YYYY-MM-DD,M8 batch 6
slb-psittacula-eupatria,6,,owner,YYYY-MM-DD,M8 batch 6
slb-psittacula-calthrapae,6,,owner,YYYY-MM-DD,M8 batch 6
slb-psittacula-cyanocephala,6,,owner,YYYY-MM-DD,M8 batch 6
slb-chloropsis-aurifrons,6,,owner,YYYY-MM-DD,M8 batch 6
slb-chloropsis-jerdoni,6,,owner,YYYY-MM-DD,M8 batch 6
```

---

## 4. Draft test sightings for batch 6 (append to `id-test-sightings.csv` after approval)

There are 55 scenarios (**t270-t324**; t26-t269 are reserved by batches 1-5, whose sightings are not yet in the
file). Every one of the 31 species is a target at least once. Every hard-group member has at least one sighting with
its `hard_group`, including the 4 batch-0 members (t284 White-throated Kingfisher, t292 Grey Hornbill, t308
Crimson-backed Flameback, t313 Rose-ringed Parakeet). 6 are easy (blank `hard_group`) and 49 are hard.

Composition:
- **Common share: 33 of 55 (60%)**, which meets the spec's ~60%. I reached it by adding 7 common-target scenarios
  (t318-t324) after the first pass, which was at 54%. These ratings come from my proposed commonness, so the check is
  partly circular until commonness is reviewed.
- **`scenario_source` gap:** all 55 are `scenario_source=drafter`, so the spec's at-least-20% share from someone else
  is **not met**. The owner or a guide should write about 12 to 14 more, with `scenario_source=other`, or `plates` if
  written from plates or photos **before** reading `traits.csv`. Good common targets: Asian Green Bee-eater,
  Coppersmith, Brown-headed Barbet, Red-backed Flameback, Indian Roller, Pied Kingfisher, Hanging-parrot.

```csv
sighting_id,month,zone,habitat,size,colours,behaviour,expected_species_id,demo,scenario_source,hard_group
t270,5,wet_lowland,forest,XL,black|red|rufous,tree_bush,slb-harpactes-fasciatus,no,drafter,
t271,9,wet_midhill,forest,XL,brown|rufous,tree_bush,slb-harpactes-fasciatus,no,drafter,
t272,2,dry_lowland,open_country,L,blue|brown,perched_open,slb-coracias-benghalensis,no,drafter,kingfishers-roller
t273,7,intermediate,open_country,L,blue|purple,aerial,slb-coracias-benghalensis,no,drafter,kingfishers-roller
t274,12,arid_coast_north,coast,L,green|blue|rufous,aerial,slb-merops-philippinus,no,drafter,bee-eaters
t275,1,wet_lowland,freshwater,XL,green|blue,perched_open,slb-merops-philippinus,no,drafter,bee-eaters
t276,4,dry_lowland,open_country,S,green|blue|black,perched_open,slb-merops-orientalis,no,drafter,bee-eaters
t277,8,arid_coast_north,open_country,M,green|blue,aerial,slb-merops-orientalis,no,drafter,bee-eaters
t278,3,wet_lowland,forest,M,green|rufous|yellow,perched_open,slb-merops-leschenaulti,no,drafter,bee-eaters
t279,10,dry_lowland,forest,L,rufous|green,aerial,slb-merops-leschenaulti,no,drafter,bee-eaters
t280,2,arid_coast_north,open_country,L,brown|black|white,ground,slb-upupa-epops,no,drafter,
t281,6,dry_lowland,freshwater,XL,red|rufous|blue,perched_open,slb-pelargopsis-capensis,no,drafter,kingfishers-roller
t282,11,wet_lowland,freshwater,XL,blue|rufous,perched_open,slb-pelargopsis-capensis,no,drafter,kingfishers-roller
t283,1,wet_lowland,coast,L,black|white|blue,perched_open,slb-halcyon-pileata,no,drafter,kingfishers-roller
t284,5,dry_lowland,freshwater,L,blue|brown|white,perched_open,slb-halcyon-smyrnensis,no,drafter,kingfishers-roller
t285,8,wet_lowland,forest,S,orange|blue,tree_bush,slb-ceyx-erithaca,no,drafter,small-kingfishers
t286,3,dry_lowland,freshwater,S,blue|orange|white,perched_open,slb-alcedo-atthis,no,drafter,small-kingfishers
t287,10,wet_lowland,freshwater,M,blue|orange,aerial,slb-alcedo-atthis,no,drafter,small-kingfishers
t288,12,wet_midhill,forest,S,blue|orange|white,perched_open,slb-alcedo-meninting,no,drafter,small-kingfishers
t289,6,dry_lowland,freshwater,L,black|white,aerial,slb-ceryle-rudis,no,drafter,
t290,9,arid_coast_north,coast,L,black|white,perched_open,slb-ceryle-rudis,no,drafter,
t291,7,dry_lowland,forest,XXXL,black|white|yellow,tree_bush,slb-anthracoceros-coronatus,no,drafter,hornbills
t292,2,intermediate,forest,XXL,grey|white,tree_bush,slb-ocyceros-gingalensis,no,drafter,hornbills
t293,4,wet_lowland,town_garden,L,green|brown,tree_bush,slb-psilopogon-zeylanicus,no,drafter,barbets
t294,11,wet_midhill,forest,M,green|yellow|blue,tree_bush,slb-psilopogon-flavifrons,no,drafter,barbets
t295,1,dry_lowland,town_garden,M,green|red|yellow,tree_bush,slb-psilopogon-haemacephalus,no,drafter,barbets
t296,6,wet_lowland,town_garden,S,green|red,tree_bush,slb-psilopogon-haemacephalus,no,drafter,barbets
t297,3,wet_lowland,forest,M,green|red|yellow,tree_bush,slb-psilopogon-rubricapillus,no,drafter,barbets
t298,8,montane,forest,M,green|yellow|blue,tree_bush,slb-psilopogon-flavifrons,no,drafter,barbets
t299,5,dry_lowland,forest,S,brown|black|white,tree_bush,slb-yungipicus-nanus,no,drafter,small-woodpeckers
t300,12,arid_coast_north,open_country,M,black|white|yellow,tree_bush,slb-leiopicus-mahrattensis,no,drafter,small-woodpeckers
t301,9,wet_lowland,forest,L,rufous|black,tree_bush,slb-micropternus-brachyurus,no,drafter,
t302,2,wet_midhill,forest,L,green|yellow|red,tree_bush,slb-picus-chlorolophus,no,drafter,green-woodpeckers
t303,7,dry_lowland,forest,XL,green|white|red,tree_bush,slb-picus-xanthopygaeus,no,drafter,green-woodpeckers
t304,4,arid_coast_north,town_garden,L,yellow|black|red,tree_bush,slb-dinopium-benghalense,no,drafter,flamebacks
t305,10,wet_lowland,town_garden,L,red|black|white,tree_bush,slb-dinopium-psarodes,no,drafter,flamebacks
t306,1,dry_lowland,forest,XL,red|black,tree_bush,slb-dinopium-psarodes,no,drafter,flamebacks
t307,6,dry_lowland,forest,L,black|white|yellow,tree_bush,slb-chrysocolaptes-festivus,no,drafter,flamebacks
t308,11,wet_midhill,forest,XL,red|black|white,tree_bush,slb-chrysocolaptes-stricklandi,no,drafter,flamebacks
t309,3,wet_lowland,town_garden,S,green|red|blue,tree_bush,slb-loriculus-beryllinus,no,drafter,leafbirds
t310,8,dry_lowland,town_garden,XXL,green|red|black,tree_bush,slb-psittacula-eupatria,no,drafter,parakeets
t311,5,wet_lowland,forest,L,green|grey|blue,aerial,slb-psittacula-calthrapae,no,drafter,parakeets
t312,1,wet_midhill,forest,XL,green|purple|black,tree_bush,slb-psittacula-cyanocephala,no,drafter,parakeets
t313,9,intermediate,town_garden,XL,green|red,aerial,slb-psittacula-krameri,no,drafter,parakeets
t314,4,dry_lowland,forest,M,green|black|orange,tree_bush,slb-chloropsis-aurifrons,no,drafter,leafbirds
t315,12,intermediate,forest,M,green|black|blue,tree_bush,slb-chloropsis-jerdoni,no,drafter,leafbirds
t316,7,intermediate,forest,M,green|blue,tree_bush,slb-chloropsis-jerdoni,no,drafter,leafbirds
t317,2,wet_lowland,forest,S,green|red,tree_bush,slb-loriculus-beryllinus,no,drafter,leafbirds
t318,6,intermediate,open_country,M,green|black,perched_open,slb-merops-orientalis,no,drafter,bee-eaters
t319,9,arid_coast_north,town_garden,M,green|red|yellow,tree_bush,slb-psilopogon-haemacephalus,no,drafter,barbets
t320,3,dry_lowland,forest,L,green|brown|orange,tree_bush,slb-psilopogon-zeylanicus,no,drafter,barbets
t321,5,intermediate,forest,L,red|black|white,tree_bush,slb-dinopium-psarodes,no,drafter,flamebacks
t322,11,dry_lowland,open_country,L,blue|brown|purple,perched_open,slb-coracias-benghalensis,no,drafter,kingfishers-roller
t323,8,wet_midhill,town_garden,S,green|red|blue,tree_bush,slb-loriculus-beryllinus,no,drafter,leafbirds
t324,2,dry_lowland,forest,M,green|orange|black,tree_bush,slb-chloropsis-aurifrons,no,drafter,leafbirds
```

The scenarios I expect to be weakest:
- t308 (Crimson-backed, WM) vs Red-backed: identical answers, and Red-backed is WM common. The target may miss the
  top 3, but a group member will be there, so the hard-group gate should still pass.
- t297 (Crimson-fronted, WL forest) vs Coppersmith: identical colours and size. Only the forest/town_garden lean
  separates them. t296 (Coppersmith, WL town_garden) vs Crimson-fronted.
- t286 and t288 (Common vs Blue-eared Kingfisher): identical colours. Only forest and zone separate them.
- t312 (Plum-headed male) vs Rose-ringed and Layard's: purple is the only handle.
- t303 (Streak-throated, XL) depends on the `ext:` size row; with only the wb M/L rows it would lose to the size
  question.
- t300 (Yellow-crowned) vs White-naped female (black, white, yellow): size (M vs L/XL) is the only handle.

Scarce targets, which are reported but not gated: t283 (Black-capped Kingfisher), t288 (Blue-eared Kingfisher).

---

## 5. Workbook doubts (for `workbook-doubts.csv`). Nothing has been changed.

```csv
species_id,field,doubt,suggested_source
slb-picus-xanthopygaeus,species_description,Length about 20-22 cm; I believe the species is about 30 cm (oiseaux.net gives 30 cm) and larger than Lesser Yellownape. Also says yellowish throat; the throat is whitish and streaked and the yellow is on the rump. Size rows M and L kept at low plus an ext XL row,Warakagoda et al. 2012; Rasmussen & Anderton 2012; https://oiseaux.net/birds/streak-throated.woodpecker.html
slb-dinopium-psarodes,species_description,Says golden-yellow crown and crest; male_female_identification gives a red crown (male) or a black crown with white spots (female). Yellow not tagged (same issue as the batch-0 Crimson-backed Flameback),Warakagoda et al. 2012
slb-chloropsis-jerdoni,species_description,Says yellow-orange forehead; I believe that is the Golden-fronted Leafbird's mark and Jerdon's has only a yellowish border to the black mask. Orange not tagged,Warakagoda et al. 2012; Rasmussen & Anderton 2012
slb-halcyon-pileata,species_description,Says lilac-purple back and wings; in life the back and wings look deep violet-blue. Tagged blue at medium,Warakagoda et al. 2012
slb-ceyx-erithaca,species_description,Says blackish crown and back; I believe the crown is rufous-orange with a lilac gloss and only the back is blue-black. Minor,Warakagoda et al. 2012
slb-chrysocolaptes-festivus,species_description,Does not mention the golden-yellow wings shown by both sexes. Female yellow tagged as expert medium,Warakagoda et al. 2012
```

**Sinhala and plate-title notes (shown as-is, not changed):**
- White-naped Woodpecker and the batch-0 Sri Lanka Crimson-backed Flameback share the same `names.si`,
  "මහ රතු කෑරලා". Please confirm both are intended.
- The leafbirds' names "රන් නළල් ගිරාමලිත්තා" and "ගෙලනිල් ගිරාමලිත්තා" contain "ගිරාමලිත්තා", and the
  Hanging-parrot is "ගිරා මලිත්තා" (with a space). A native reviewer should check these.
- Brown-headed Barbet has two names, "පොලොස් කොට්ටෝරුවා / පැනි කොට්ටෝරුවා"; both are shown.
- Plate titles that differ from the species' `names.si`: plate-25 "යුරේසියානු කොණ්ඩලාත්තා" vs Eurasian Hoopoe
  "පොරෝකුරුල්ලා"; plate-27 "රත්මුහුණත් කොට්ටෝරුවා" vs Crimson-fronted Barbet "සිනි කොට්ටෝරුවා"; plate-28
  "පුංචි කවුරු කෑරලා" vs Streak-throated Woodpecker "ලප කෑරලා"; plate-29 "ජර්ඩන්ගේ කොළ කුරුල්ලා" vs Jerdon's Leafbird
  "ගෙලනිල් ගිරාමලිත්තා".

A native reviewer should say which forms are intended.

---

## 6. Sensitive-species candidates (for `sensitive-species.csv`). Owner decides.
Already listed (`trade_targeted`): Sri Lanka Hanging-parrot, Alexandrine, Layard's and Plum-headed Parakeets (and the
batch-0 Rose-ringed). Their CSV notes and sheet blocks name no site below zone level.

| species_id | Reason | My recommendation |
|---|---|---|
| slb-ceyx-erithaca | NT; birders and photographers seek it at a few known forest streams; nest banks are easily disturbed (the wb warns against disturbing them) | add (`obscure_location`) |
| slb-anthracoceros-coronatus | NT; the sealed-in female and chicks depend on one cavity tree for months | consider (`obscure_location`) |
| slb-halcyon-pileata | VU, but a scarce winter visitor that does not breed here | do not list |
| slb-coracias-benghalensis | NT, but common and conspicuous in open country | do not list |
| bee-eater colonies (Chestnut-headed, Blue-tailed) | Burrow colonies in sandy banks; the wb asks for caution | do not list. Prefer a general rule that no note or credit names a nest colony or a nest cavity, as proposed for raptor nests in batch 5. |

I kept site names out of the CSV notes for the 4 listed parrots and for the Dwarf-kingfisher. For other species I
quoted the wb's sites, as in batches 1-5. The workbook prose already shipped in `species-text.json` names sites for
the Dwarf-kingfisher, Layard's and Plum-headed Parakeets and the Alexandrine. This raises the same open question as
batches 1 and 3-5: does the "no site finer than zone" rule cover the displayed workbook prose too?

---

## 7. Questions for the owner
1. **Doubts (section 5):** do you accept the 6 doubts for `workbook-doubts.csv`, especially the Streak-throated size
   and the Red-backed Flameback crown?
2. **Streak-throated size:** keep the wb M and L rows at `low` with the `ext:` XL row, or drop M and L once a regional
   guide confirms about 30 cm?
3. **Blue-tailed Bee-eater months:** keep `all` (the vocabulary rule for R/M), or list October-March only? Months
   only would penalise the few summer and breeding birds.
4. **Black-capped Kingfisher colour:** keep blue (what beginners see) or use the wb's purple?
5. **t24 and t23 (original 25):** if either fails its top-5 gate, do you prefer a slice-9 tie-break, or lowering my
   expert `common` ratings (Red-backed Flameback DL; Yellow-fronted and Crimson-fronted Barbet WM)?
6. **Sensitive list (section 6):** add the Dwarf-kingfisher, consider the Malabar Pied-Hornbill, and adopt a general
   "no nest colony or nest cavity" rule?
7. **Scenario mix:** the 20% `other` gap is still open. Could you or a guide write about 12 to 14 scenarios?
8. **Black-rumped Flameback:** the wb restricts this entry to the northern golden-backed form. Zones are AR and DL only.
   Is that the treatment you want shown in the app?

---

## 8. Validator notes
- I could **not** run `npm run traits:review-sheet -- --batch 6`, `npm run validate:content`, jest or git (no shell
  in this session). `traits-review/batch-06.md` was **written by hand to match `renderBatchSheet`** in
  `tools/content/review-sheet.ts`. Regenerate it with the command before committing; CI fails if a single character
  differs.
- I checked the rows by hand against `tools/content/traits.ts`:
  - vocabulary values;
  - plumage keys (`adult`, `juvenile`, `male`, `female` only);
  - ≤ 3 colours per key;
  - no blank and named keys mixed for colour, and size is always blank-keyed;
  - no `all` mixed with months;
  - every zone row has exactly one commonness row (108 = 108);
  - no duplicates;
  - no row has more than 8 fields, and no note has a comma, quote or `|`;
  - no `expert:ornithologist` row is `high`.
- Row totals: 523 proposed rows, 55 `low`, 87 expert-sourced, 1 `ext:`.
