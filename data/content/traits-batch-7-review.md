# M8 traits batch 7: ornithologist summary for the owner (approved by the owner, 2026-12-03)

Status: **approved** by the owner on 2026-12-03. Spec: `docs/specs/006-scale-to-all-species.md`. Rows: `traits.csv` (`review_status=reviewed`).
This hand-written summary comes before the generated `traits-review/batch-07.md`
(`npm run traits:review-sheet -- --batch 7`), which is the source of truth for row-level review.

Scope: plates `plate-30` to `plate-35` (woodswallow, cuckooshrikes, Common Iora, minivets, shrikes, drongos, crow,
pitta, tit, tailorbird, prinias, warblers, nuthatch and bulbuls), minus the 4 pilot species already reviewed in batch 0
(Black Drongo, Black-hooded Oriole, House Crow, Red-vented Bulbul) and the batch-0 Sri Lanka Blue Magpie. That leaves
**34 species** and **563 proposed rows**: 436 trait rows plus 127 commonness rows. Workbook occurrence codes and IUCN
values are working values *pending verification*. Nothing here upgrades or changes them.

Key: zones WL wet_lowland, WM wet_midhill, MO montane, IN intermediate, DL dry_lowland, AR arid_coast_north.
Commonness: C common, u uncommon, s scarce. Sources: `D` species_description, `MF` male_female_identification,
`J` juvenile_immature_plumage, `T` field_spotting_tips, `H` sri_lanka_distribution_and_hotspots, `S`
seasonality_months_seen (all `workbook:`). `X` = `expert:ornithologist`. `E` = `ext:` (cited in the row note with
its URL). Confidence: h, m, l. All 34 species have English prose; none is Sinhala-only. **Two species have blank or
vague workbook text that leaves questions unknown** (1h).

---

## 1. Focus areas (read these first)

### 1a. External source (`ext:`): 2 rows, 1 species
Every species has a workbook length except one. I added two cited rows for it.

| Species | Class | Cited value | Source | Caveat |
|---|---|---|---|---|
| Greater Racket-tailed Drongo | XL, XXL | Size: 30 to 65 cm | `ext:oiseaux.net/greater.racket-tailed.drongo` (https://www.oiseaux.net/birds/greater.racket-tailed.drongo.html) | The wb `species_description` gives no length at all ("Large, glossy black drongo"). The range includes the rackets. XL (body) and XXL (with full rackets) are both `medium`. Wikipedia's article gives no measurements; it only says the Sri Lankan race *ceylonicus* is "slightly smaller" than the nominate. **Owner question 2.** |

**Warakagoda et al. 2012 or Rasmussen & Anderton 2012 page numbers would let you upgrade these rows.** I could not
read either book in this session.

Workbook sizes that need a look:
- Indian Cuckooshrike "around 25-30 cm" gives L (`high`) and XL (`medium`, the 30 cm edge).
- Sri Lanka Drongo "about 28-30 cm" gives L (`high`) and XL (`low`, the 30 cm edge only).
- Long-tailed Shrike "20-25 cm" gives M and L (both `high`).
- Grey-breasted Prinia "11-13 cm" and Velvet-fronted Nuthatch "11-12 cm" give XS and S.
- Large-billed Crow "typically 45-50 cm" gives XXL only, one class above House Crow (XL, 40 cm). A beginner will often
  call a Large-billed Crow "crow-sized" (XL). I kept the wb class. **Owner question 3.**

### 1b. Values that conflict with the workbook, or that I doubt
| Species | Issue | What I drafted |
|---|---|---|
| Greater Racket-tailed Drongo | No length in the wb (see 1a). The wb also restricts it to the "forested wet zone and wooded hills". I believe it is also a fairly regular forest bird in the dry and intermediate zones. | WL, WM (H h); IN, DL (X m), commonness u (X l). Doubt logged. |
| Velvet-fronted Nuthatch | The wb says "Underparts are orange-rufous". I believe the underparts are pale lilac-buff to whitish, and the wb does not mention the bright red bill, which is the best mark after the blue back. | blue (D h), red (X m), black (D m). Orange not used. Doubt logged. **Owner question 4.** |
| Square-tailed Bulbul | The wb omits the red bill and legs, the most obvious mark on a dark bulbul. It also says "pale eye"; I am not sure of that and did not use it. | grey (D h), black (D m), red (X m). Doubt logged. |
| Common Tailorbird | The wb does not mention the rufous forecrown, and calls the upperparts "olive-brown". In life they look olive-green. | green (D m), white (D h), rufous (X m). Doubt logged. |
| Black-headed Cuckooshrike | The wb says the male has a "blackish head and upperparts". I believe the male's back and breast are grey and only the head and wings are black. | male black (MF h), grey (X m), white (MF m). Doubt logged. |
| White-bellied Drongo | The wb places it "especially in dry and intermediate-zone" habitats. I believe the wet-zone race (*leucopygialis*, with white confined to the lower belly and vent) is a regular forest bird in the wet zone too. | DL, IN (H h); WL, WM (X m), commonness u (X l). Doubt logged. **Owner question 5.** |
| Sri Lanka Bush Warbler | The wb says "generally at higher elevations up to about 1,500 m" but names Horton Plains (about 2,100 m). I believe "up to" should read "above", or that the figure is a lower bound. | MO only (H h). No WM row. Doubt logged. |
| Jungle Prinia | The wb says "a relatively short tail". I believe Jungle Prinia has a long graduated tail like other prinias. It does not affect any trait row. | Doubt logged (minor). |
| Ashy Drongo | The wb names no region and gives no months ("mostly during the northern winter; exact arrival/departure months vary"). | zone, month and commonness unknown (1h). Doubt logged. **Owner question 1.** |
| Greenish Warbler | The wb distribution names no region ("Winter migrant to Sri Lanka, mainly in wooded habitats..."). | zone and commonness unknown (1h). Months drafted from S. Doubt logged. **Owner question 1.** |
| Long-tailed Shrike | The wb confines it to the north and north-west and says it is "uncommon or absent in much of the rest of the island". I followed this. | AR (H h), DL (H l). AR commonness `uncommon` (X m) is my cautious guess; it may be commoner in the Jaffna peninsula. No doubt logged. |
| IUCN values | Sri Lanka Bush Warbler NT. All others LC. I did not re-check the factsheets. | No doubt logged. The values are still "working". |

### 1c. Expert-sourced rows (`expert:ornithologist`): 122 of 563
- **Commonness: 104 of 127 rows.** 23 come from the workbook, where its prose states abundance. Examples: Common Iora
  and Common Tailorbird ("common resident"), Scarlet Minivet ("common breeding resident"; "especially frequent in
  hills"), Sri Lanka Wood-shrike ("commonest in the low-country dry zone"; "scarce and local in wet zone"), Yellow-eared
  Bulbul ("common around Nuwara Eliya"), Indian and Black-headed Cuckooshrike ("uncommon and local"), Grey-breasted and
  Jungle Prinia ("locally distributed"; "localised"), Long-tailed Shrike ("uncommon or absent"), and Ashy Woodswallow
  ("less frequent at higher elevations").
- **The share of expert commonness is higher than in batch 6 (82% vs 66%).** Most passerine accounts in the workbook do
  not state abundance. The migrants (Brown Shrike, Indian Pitta, both warblers) and the prinias are all mine.
- **No commonness row is `ext:`**, as in batches 1-6.
- Zone (11): Iora AR; Racket-tailed Drongo IN and DL; White-bellied Drongo WL and WM; Tailorbird AR; Plain Prinia AR;
  Ashy Prinia WM and AR; Clamorous Reed-warbler IN and AR.
- Colour (4): Black-headed Cuckooshrike male grey; Tailorbird rufous; Nuthatch red; Square-tailed Bulbul red.
- Behaviour (3): Large-billed Crow `perched_open` and `ground` (the wb says nothing on behaviour); Zitting Cisticola
  `perched_open`.
- **No `size`, `habitat` or `month` row is expert-sourced.** No expert row is `high`.

### 1d. Low-confidence rows: 49
Mostly edge zones (Woodswallow MO, Indian Cuckooshrike WL, Scarlet Minivet DL, Small Minivet MO, Pitta MO, Tit WL and
IN, Tailorbird MO, Blyth's Reed-warbler AR and WM, Yellow-eared Bulbul WM), edge commonness, the Sri Lanka Drongo XL
edge, the Long-tailed Shrike DL and woodland rows, and two edge months (Brown Shrike May, Blyth's October).

### 1e. Endemics (5)
Sri Lanka Wood-shrike, Sri Lanka Drongo, Sri Lanka Bush Warbler, Sri Lanka Black-capped Bulbul and Sri Lanka
Yellow-eared Bulbul: **photos from Sri Lanka only.**
**Distinct Sri Lankan forms for photos (named in the wb):** Bar-winged Flycatcher-shrike *leggei*, Long-tailed Shrike
*caniceps*, Plain Prinia *insularis*, Grey-breasted Prinia *pectoralis* (grey-breasted all year, unlike mainland birds),
Clamorous Reed-warbler *meridionalis*, Large-billed Crow *culminatus*, Cinereous Tit *mahrattarum*. From my own
knowledge, White-bellied Drongo has a wet-zone form with much less white; photos should show the form named in the
caption. Sri Lanka Drongo photos must not be Racket-tailed or hybrids (the wb notes past confusion).

### 1f. Hard groups in this batch (for scenarios: top-10, with any member in the top 3)
| hard_group | Members | Why it is hard with our six questions |
|---|---|---|
| `leafbirds` | Common Iora (new), Golden-fronted Leafbird (b6), Jerdon's Leafbird (b6), Sri Lanka Hanging-parrot (b6) | Green canopy birds, S to M. Iora adds **yellow** (both sexes) and black (breeding male). Iora is S; the leafbirds are M. |
| `minivets` | Scarlet Minivet, Small Minivet | Females share grey and yellow. Size (M vs S), zone (WM/WL vs DL/AR) and the male's red vs orange decide. |
| `cuckooshrikes` | Indian Cuckooshrike, Black-headed Cuckooshrike, Sri Lanka Wood-shrike, Bar-winged Flycatcher-shrike | Grey, black and white birds in dry-zone trees. **Black-headed Cuckooshrike male and Wood-shrike male have identical colours** (grey, black, white), size M and DL forest. Only commonness separates them. |
| `shrikes` | Brown Shrike, Long-tailed Shrike | Masked shrikes on open perches. Rufous and grey (Long-tailed) vs brown (Brown), AR vs island-wide, and months. |
| `drongos` | Greater Racket-tailed, Sri Lanka Drongo, White-bellied, Ashy, Black Drongo (b0) | All black (or grey). Size (XL/XXL Racket-tailed vs L), habitat (forest vs open), white belly and grey (Ashy) are the only handles. **Sri Lanka Drongo and Racket-tailed share WL/WM forest, black, tree_bush.** |
| `crows` | Large-billed Crow, House Crow (b0) | Grey collar and size class (XL vs XXL). |
| `prinias` | Common Tailorbird, Plain, Ashy, Jungle and Grey-breasted Prinias, Zitting Cisticola | Small brown or grey-brown birds with pale underparts. **Plain and Jungle Prinia have identical colours (brown, white) and size (S)**; only habitat lean and the Jungle's `ground` row separate them. Zitting is XS and aerial; Grey-breasted has rufous; Tailorbird has green. |
| `warblers` | Blyth's Reed-warbler, Clamorous Reed-warbler, Large-billed Leaf-warbler, Greenish Warbler, Sri Lanka Bush Warbler | Plain brown or green warblers. **Blyth's (S, brown, white) is also identical to Plain Prinia** in wet-lowland scrub. Clamorous is M and in reeds. Large-billed (S) vs Greenish (XS) is size only. |
| `bulbuls` | Black-capped, Yellow-eared, Square-tailed, White-browed, Yellow-browed, Red-vented (b0) | M canopy birds. Yellow-browed (green, yellow) vs Black-capped (green, yellow, black) differ by one colour; both WL/WM common. |

Easy targets: Ashy Woodswallow, Indian Pitta, Cinereous Tit, Velvet-fronted Nuthatch.

### 1g. Migrant months (M and mixed codes)
| Species | Code | Months drafted | Source |
|---|---|---|---|
| Brown Shrike | M | 10 (m), 11-3 (h), 4 (m), 5 (l) | S ("arriving around October and departing by April/early May") |
| Indian Pitta | M | 9 (m), 10-3 (h), 4 (m) | S ("arriving around September/October and departing by March/April") |
| Blyth's Reed-warbler | M | 10 (l), 11-3 (h), 4 (m) | S ("from late October/November ... through March/April") |
| Large-billed Leaf-warbler | M | 10 (m), 11-3 (h), 4 (m) | S ("approximately October-April") |
| Greenish Warbler | M | 10 (m), 11-3 (h), 4 (m) | S ("generally October-April") |
| Ashy Drongo | M | **unknown** | S gives no months (1h) |
| all others | R or E | all | S |

**Migrant plumage rule applied:** no species in this batch needs a non-breeding or eclipse key. First-winter Brown
Shrikes are barred but keep the same colour set (blank key). Common Iora males change seasonally; I used `male` and
`female` keys and put green in the male set at `medium` so that a non-breeding male still matches.

### 1h. Unknowns
| Species | Unknown | Reason |
|---|---|---|
| Ashy Drongo | zone, month, commonness | The wb names no region and no months ("scarce winter migrant ... irregular"; "mostly during the northern winter"). **2 unknown core questions** (zone and month), so the sheet will flag it after approval. |
| Greenish Warbler | zone, commonness | The wb distribution names no region. 1 unknown core question. |

This follows the batch 1 precedent (Chestnut-winged Cuckoo: "zone unknown: workbook names no region") and the batch
2-3 precedents for migrants with no months. If you prefer, I can draft expert rows instead (owner question 1):
Greenish Warbler in all lowland and mid-hill zones (X m, common or uncommon), and Ashy Drongo months 11-3 (S l). I do
not have a confident view of where Ashy Drongo records cluster in Sri Lanka, so I would leave its zone unknown either
way.

### 1i. Cut (plate-35 / plate-36 boundary)
**Cut after plate-35: 34 species**, inside the ~30-35 target.
- Ending at plate 34 would give 29 species and split the bulbuls from the batch-0 Red-vented Bulbul by a whole batch.
- Plate 35 keeps all six bulbuls together.
- Plate 36 (scimitar-babbler and babblers) starts the next confusion group. **No cross-boundary link**: the babblers
  join the batch-0 Yellow-billed Babbler, not anything here.
- This batch closes the batch-6 link: **Common Iora joins `leafbirds`**. Re-run the batch-6 `leafbirds` scenarios
  (t309, t314-t317, t323, t324) when batch 7 lands.

Cross-batch links to re-run when this batch lands:
- **batch 0 (original-25 gate, top-5, watch closely):**
  - **t23** (Red-vented Bulbul; 9, WM, town_garden, M, no colours, tree_bush). Three new species match every answer and
    are WM **common**: Sri Lanka Black-capped Bulbul (WM C, town_garden m, M), Yellow-browed Bulbul (WM C,
    town_garden m, M) and Scarlet Minivet (WM C, town_garden m, M). Batch 6 already added Yellow-fronted and
    Crimson-fronted Barbet. With no colour given, the bulbul has at least five full-match common rivals. **High risk.**
  - **t18** (Paradise-flycatcher; 1, DL, forest, M, black|white, tree_bush). Sri Lanka Wood-shrike male (DL **common**,
    forest, M, grey/black/white, tree_bush) matches every answer and is commoner than the flycatcher (DL uncommon).
    Black-headed Cuckooshrike male (DL u) also matches every answer, and batch 6 added Yellow-crowned Woodpecker.
    **High risk.**
  - **t02** (House Crow, **demo, top 3 needed**; 6, WL, town_garden, XL, black|grey, perched_open). Large-billed Crow
    (WL C, town_garden, black, perched_open) misses only on size (XXL) and grey. House Crow should stay first.
    **Medium risk**, higher if the scorer gives credit to a neighbouring size class.
  - t14 (Sri Lanka White-eye; 2, MO, town_garden, XS, green|yellow|white, tree_bush). Greenish Warbler (Feb, zone
    unknown so neutral, town_garden, XS, green/white, tree_bush) matches 2 of 3 colours and size. Large-billed
    Leaf-warbler (MO C, S) and Yellow-eared Bulbul (MO C, M, yellow/white) miss on size. **Medium risk.**
  - t01 (Common Myna, demo; 1, WL, town_garden, L, brown|black|yellow, ground). Indian Pitta (Jan, WL C, town_garden,
    M, green/brown/black, ground) matches 2 of 3 colours but misses on size. **Low-medium risk.**
  - t19 (Barn Swallow; 11, IN, open_country, M, black|rufous|white, aerial). Ashy Woodswallow (IN C, open_country, M,
    aerial) matches 1 colour; Brown Shrike (Nov, IN C, M, black/white) matches 2 colours but is `perched_open`. Low
    risk.
  - t25 (House Sparrow) vs Cinereous Tit and Ashy Prinia; t05 (Blue Magpie) vs Velvet-fronted Nuthatch (blue and red,
    but XS/S). Low risk.
- Batches 1-6 scenarios (t26-t324) are not in `id-test-sightings.csv` on `main`; only t01-t25 are. I could not run
  them against this batch. Re-run all batch gates after the sightings land.

If t23 or t18 drop out of their top-5 gates, the fix belongs to the conditional slice 9 (weights or commonness
tie-breaks), not to the data. Data options, if you prefer them: Sri Lanka Wood-shrike DL `common` is from the wb
("commonest in the low-country dry zone"), so I would not lower it; the bulbul and minivet WM `common` ratings are mine
(X m) or the wb's (Scarlet Minivet), and the `town_garden` rows for those three are `medium`.

---

## 2. Per-species summary (34)

"Plumages" lists the plumages that matter in Sri Lanka, for the photo batch. "Sexes alike" means one colour set
with a blank key. No species in this batch is on the sensitive list. Notes quote the wb's sites, as in batches 1-6.

**1. Ashy Woodswallow · කල්පිහිල්ලා · *Artamus fuscus*** — plate-30 · R · LC
- Zone WL, WM, IN, DL, AR (H m), MO (H l) · commonness WL, WM, IN, DL C (X m), AR u (X l), MO s (H m)
- Habitat open_country (D h), town_garden (H m) · Size M (D h, 18-19 cm) · Behaviour perched_open, aerial (T h) · Month all (S h)
- Colour (sexes alike): grey (D h), brown, white (D m)
- Plumages: adult, adult in flight (white tail tip). Easy target.

**2. Indian Cuckooshrike · මහ කොවුල්කැරලියා · *Coracina macei*** — plate-30 · R · LC
- Zone DL, IN (H h), WM (H m), WL (H l) · commonness DL, IN u (H m), WM u (X l), WL s (H m)
- Habitat forest (D h) · Size L (D h), XL (D m) · Behaviour tree_bush (D h) · Month all (S h)
- Colour (sexes alike apart from female barring): grey (D h), black, white (D m)
- Plumages: male, female (barred below). Hard group: `cuckooshrikes`.

**3. Black-headed Cuckooshrike · සිහිනළු කොවුල්කැරලියා · *Lalage melanoptera*** — plate-30 · R · LC
- Zone DL, IN (H h) · commonness DL u (H h), IN u (H m)
- Habitat forest (D h), open_country (H m) · Size M (D h, ~20 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour male black (MF h), grey (X m), white (MF m) · female grey, brown (MF h), white (MF m)
- Plumages: male, female. Hard group: `cuckooshrikes`. Colour doubt (1b).

**4. Bar-winged Flycatcher-shrike · පුංචි කොවුල්කැරලියා · *Hemipus picatus*** — plate-30 · R · LC
- Zone WM, IN (H h), WL, MO (H m) · commonness WM C, IN, WL u (X m), MO u (X l)
- Habitat forest (D h) · Size S (D h, 12-13 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour male black, white (MF h) · female brown (MF h), white (D h)
- Plumages: male, female. Sri Lankan race *leggei*. Hard group: `cuckooshrikes`.

**5. Common Iora · කහකුරුල්ලා · *Aegithina tiphia*** — plate-30 · R · LC
- Zone WL, IN, DL (H h), WM (H m), AR (X m) · commonness WL, IN, DL C (H h), WM C (H m), AR C (X m)
- Habitat town_garden, forest (D h), open_country (D m) · Size S (D h, 12-15 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour male yellow, black (MF h), green (MF m) · female yellow (D h), green (MF h)
- Plumages: breeding male, non-breeding male or female. Hard group: `leafbirds`.

**6. Scarlet Minivet · ගිනිකුරුල්ලා · *Pericrocotus flammeus*** — plate-30 · R · LC
- Zone WL, WM (H h), MO, IN (H m), DL (H l) · commonness WL, WM C (H h), MO, IN u (X m), DL s (X l)
- Habitat forest (D h), town_garden (D m) · Size M (D h, ~20 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour male red, black (MF h) · female yellow, grey (MF h)
- Plumages: male, female. Hard group: `minivets`. See t23 (1i).

**7. Small Minivet · හීන් ගිනිකුරුල්ලා · *Pericrocotus cinnamomeus*** — plate-30 · R · LC
- Zone DL, IN, AR (H h), WL, WM (H m), MO (H l) · commonness DL, IN, AR C, WL, WM u (X m), MO s (X l)
- Habitat open_country, forest (D h), town_garden (D m) · Size S (D h, ~16 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour male grey, orange, yellow (MF h) · female grey, yellow (MF h)
- Plumages: male, female. Hard group: `minivets`.

**8. Brown Shrike · දුඹුරු ඇස්පිච්චා · *Lanius cristatus*** — plate-31 · M · LC
- Zone AR, DL, WL (H h), WM, MO, IN (H m) · commonness all C (X m)
- Habitat open_country, town_garden (D h), forest (D m) · Size M (D h, ~19 cm) · Behaviour perched_open (T h) · Months 10-5 (S)
- Colour (sexes broadly similar): brown, black (D h), white (D m)
- Plumages: adult, first-winter (barred). Hard group: `shrikes`.

**9. Long-tailed Shrike · රතු ඇස්පිච්චා · *Lanius schach*** — plate-31 · R · LC
- Zone AR (H h), DL (H l) · commonness AR u (X m), DL s (H m)
- Habitat open_country (D h), forest (D l) · Size M, L (D h, 20-25 cm) · Behaviour perched_open (D h) · Month all (S h)
- Colour (sexes similar): rufous, grey, black (D h)
- Plumages: adult (northern *caniceps*). Hard group: `shrikes`.

**10. Sri Lanka Wood-shrike · වන කොවුල්කැරලියා · *Tephrodornis affinis*** — plate-31 · E · LC
- Zone DL, IN, AR (H h), WL (H l) · commonness DL C (H h), IN C, AR u (X m), WL s (H h)
- Habitat forest, open_country (D h) · Size M (D h, 17-18 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour male grey, black (MF h), white (MF m) · female brown (MF h), white (MF m)
- Plumages: male, female. Sri Lankan photos only. Hard group: `cuckooshrikes`. See t18 (1i).

**11. Greater Racket-tailed Drongo · මහ කවුඩා · *Dicrurus paradiseus*** — plate-31 · R · LC
- Zone WL, WM (H h), IN, DL (X m) · commonness WL, WM C (X m), IN, DL u (X l)
- Habitat forest (D h) · Size XL, XXL (E m, 30-65 cm with rackets) · Behaviour tree_bush (T h), aerial (D m) · Month all (S h)
- Colour (sexes alike): black (D h)
- Plumages: adult with rackets, juvenile or moulting bird without rackets. Hard group: `drongos`.

**12. Sri Lanka Drongo · කොණ්ඩා කවුඩා · *Dicrurus lophorinus*** — plate-31 · E · LC
- Zone WL, WM (H h) · commonness WL u (X m), WM u (X l)
- Habitat forest (D h) · Size L (D h, 28-30 cm), XL (D l) · Behaviour tree_bush (D h) · Month all (S h)
- Colour (sexes alike): black (D h)
- Plumages: adult. Sri Lankan photos only; no hybrids. Hard group: `drongos`.

**13. White-bellied Drongo · කවුඩා · *Dicrurus caerulescens*** — plate-31 · R · LC
- Zone DL, IN (H h), WL, WM (X m) · commonness DL, IN C (X m), WL, WM u (X l)
- Habitat forest (D h), town_garden, open_country (D m) · Size L (D h, ~25 cm) · Behaviour perched_open (T h), tree_bush (D m) · Month all (S h)
- Colour (sexes alike): black, white (D h)
- Plumages: dry-zone form, wet-zone form (less white). Hard group: `drongos`.

**14. Ashy Drongo · අළු කවුඩා · *Dicrurus leucophaeus*** — plate-31 · M · LC
- Zone **unknown** · commonness **unknown**
- Habitat forest (H h) · Size L (D h, 25-29 cm) · Behaviour tree_bush (D m) · Month **unknown**
- Colour (sexes alike): grey (D h), black (D m)
- Plumages: adult. Hard group: `drongos`. Scarce target. 2 unknown core questions (1h).

**15. Large-billed Crow · කළු කපුටා · *Corvus macrorhynchos*** — plate-32 · R · LC
- Zone WL, DL, WM (H h), MO, IN, AR (H m) · commonness WL, DL, WM, MO, IN C (X m), AR u (X l)
- Habitat forest, town_garden, open_country (D h) · Size XXL (D h, 45-50 cm) · Behaviour perched_open, ground (X m) · Month all (S h)
- Colour (sexes alike): black (D h)
- Plumages: adult. Hard group: `crows`. See t02 (1i).

**16. Indian Pitta · අවිච්චියා · *Pitta brachyura*** — plate-32 · M · LC
- Zone WL, DL (H h), WM, IN, AR (H m), MO (H l) · commonness WL, DL, WM, IN C (X m), AR u, MO s (X l)
- Habitat forest, town_garden (H h) · Size M (D h, ~19 cm) · Behaviour ground (D h) · Months 9-4 (S)
- Colour (sexes alike): green, brown (D h), black (D m). Red vent and blue wing patch omitted by the cap.
- Plumages: adult. Easy target.

**17. Cinereous Tit · අළු පිටිතුඩුවා · *Parus cinereus*** — plate-32 · R · LC
- Zone WM, MO (H h), WL, IN (H l) · commonness WM, MO C (X m), WL s, IN u (X l)
- Habitat forest, town_garden (D h) · Size S (D h, 13-14 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour (sexes similar): grey, black, white (D h)
- Plumages: adult. Easy target.

**18. Common Tailorbird · බට්ටිච්චා · *Orthotomus sutorius*** — plate-33 · R · LC
- Zone WL, WM, IN, DL (H h), AR (X m), MO (H l) · commonness WL, WM, IN, DL C (H h), AR C (X m), MO u (X l)
- Habitat town_garden (D h), forest, open_country (D m) · Size S (D h, ~13 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour (sexes similar): green (D m), white (D h), rufous (X m)
- Plumages: adult. Hard group: `prinias`. Colour doubt (1b).

**19. Plain Prinia · බැමසුදු හම්බුකුරුල්ලා · *Prinia inornata*** — plate-33 · R · LC
- Zone DL (H h), WL, IN (H m), WM (H l), AR (X m) · commonness DL, WL, IN C (X m), WM, AR u (X l)
- Habitat open_country (D h), freshwater (D m) · Size S (D h, 13-15 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour (sexes alike): brown (D h), white (D m)
- Plumages: adult. Hard group: `prinias`.

**20. Zitting Cisticola · දාර හම්බුකුරුල්ලා · *Cisticola juncidis*** — plate-33 · R · LC
- Zone DL, IN (H h), WL, AR (H m), WM (H l) · commonness DL, IN, AR C, WL u (X m), WM u (X l)
- Habitat open_country (D h), freshwater (H m) · Size XS (D h, 10-11 cm) · Behaviour aerial (T h), perched_open (X m) · Month all (S h)
- Colour (sexes similar): brown (D h), white (D m)
- Plumages: adult. Hard group: `prinias`.

**21. Grey-breasted Prinia · උසපෙඳ හම්බුකුරුල්ලා · *Prinia hodgsonii*** — plate-33 · R · LC
- Zone DL, IN (H m) · commonness DL, IN u (H m)
- Habitat open_country (D h), forest (D m) · Size XS, S (D h, 11-13 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour (sexes similar apart from the breast band): grey, white (D h), rufous (T m)
- Plumages: adult (Sri Lankan *pectoralis*). Hard group: `prinias`. No expert rows.

**22. Ashy Prinia · හීන් හම්බුකුරුල්ලා · *Prinia socialis*** — plate-33 · R · LC
- Zone DL, IN (H h), WL (H m), WM, AR (X m) · commonness DL, IN, WL, AR C (X m), WM u (X l)
- Habitat open_country, town_garden (D h) · Size S (D h, 13-14 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour (sexes similar): grey (D h), brown, white (D m)
- Plumages: adult. Hard group: `prinias`.

**23. Jungle Prinia · කුඩා හම්බුකුරුල්ලා · *Prinia sylvatica*** — plate-33 · R · LC
- Zone DL (H h), AR (H m) · commonness DL u (H m), AR u (X l)
- Habitat open_country (D h), forest (D m) · Size S (D h, 13-15 cm) · Behaviour tree_bush (D h), ground (T m) · Month all (S h)
- Colour (sexes similar): brown (D h), white (D m)
- Plumages: adult. Hard group: `prinias`.

**24. Blyth's Reed-warbler · පඳුරු හම්බුකුරුල්ලා · *Acrocephalus dumetorum*** — plate-34 · M · LC
- Zone WL, DL, IN (H m), AR, WM (H l) · commonness WL, DL, IN C (X m), AR, WM u (X l)
- Habitat open_country, freshwater (D h), town_garden (H m) · Size S (D h, 12-13 cm) · Behaviour tree_bush (T h) · Months 10-4 (S)
- Colour (sexes alike): brown (D h), white (D m)
- Plumages: adult. Hard group: `warblers`.

**25. Clamorous Reed-warbler · මහ හම්බුකුරුල්ලා · *Acrocephalus stentoreus*** — plate-34 · R · LC
- Zone DL (H h), WL (H m), IN (X m), AR (X l) · commonness DL C, WL, IN u (X m), AR u (X l)
- Habitat freshwater (D h) · Size M (D h, 18-20 cm) · Behaviour tree_bush (D h), perched_open (T m) · Month all (S h)
- Colour (sexes alike): brown (D h), white (D m)
- Plumages: adult (Sri Lankan *meridionalis*). Hard group: `warblers`.

**26. Large-billed Leaf-warbler · මහතුඩු හම්බුකුරුල්ලා · *Phylloscopus magnirostris*** — plate-34 · M · LC
- Zone WL, WM, MO (H h), IN, DL (H m) · commonness WL, WM, MO C (X m), IN, DL u (X l)
- Habitat forest (D h), town_garden (H m) · Size S (D h, 13-14 cm) · Behaviour tree_bush (D h) · Months 10-4 (S)
- Colour (sexes alike): green (D h), white (D m)
- Plumages: adult. Hard group: `warblers`.

**27. Greenish Warbler · පලාත් හම්බුකුරුල්ලා · *Phylloscopus trochiloides*** — plate-34 · M · LC
- Zone **unknown** · commonness **unknown**
- Habitat forest (H h), town_garden (H m) · Size XS (D h, 10-11 cm) · Behaviour tree_bush (H h) · Months 10-4 (S)
- Colour (sexes alike): green (D h), white (D m)
- Plumages: adult. Hard group: `warblers`. 1 unknown core question (1h).

**28. Sri Lanka Bush Warbler · කළු හම්බුකුරුල්ලා · *Elaphrornis palliseri*** — plate-34 · E · NT
- Zone MO (H h) · commonness MO u (X m)
- Habitat forest (D h) · Size S (D h, 14-15 cm) · Behaviour ground (D h), tree_bush (T m) · Month all (S h)
- Colour (sexes similar): brown, grey (D h)
- Plumages: adult. Sri Lankan photos only. Hard group: `warblers`. Elevation doubt (1b).

**29. Velvet-fronted Nuthatch · නිල් පෑකුඹුරැල්ලා · *Sitta frontalis*** — plate-34 · R · LC
- Zone WL, WM, MO, DL (H h), IN (H m) · commonness WL, WM, DL, IN u (X m), MO u (X l)
- Habitat forest (H h) · Size XS, S (D h, 11-12 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour (one set; the black stripe is male only): blue (D h), red (X m), black (D m)
- Plumages: male, female. Easy target. Colour doubt (1b).

**30. Sri Lanka Black-capped Bulbul · සිහිනළු කොණ්ඩයා · *Rubigula melanictera*** — plate-35 · E · LC
- Zone WL, WM (H h) · commonness WL, WM C (X m)
- Habitat forest (D h), town_garden (H m) · Size M (D h, ~19 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour (sexes similar apart from the iris): yellow, black (D h), green (D m)
- Plumages: adult. Sri Lankan photos only. Hard group: `bulbuls`. See t23 (1i).

**31. Sri Lanka Yellow-eared Bulbul · රන් කොණ්ඩයා · *Pycnonotus penicillatus*** — plate-35 · E · LC
- Zone MO (H h), WM (H l) · commonness MO C (H h), WM s (X l)
- Habitat forest, town_garden (D h) · Size M (D h, ~20 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour (sexes alike): yellow, black, white (D h). Olive upperparts omitted by the cap.
- Plumages: adult. Sri Lankan photos only. Hard group: `bulbuls`.

**32. Square-tailed Bulbul · කළු කොණ්ඩයා · *Hypsipetes ganeesa*** — plate-35 · R · LC
- Zone WL, WM (H h), MO (H m) · commonness WL u, WM, MO C (X m)
- Habitat forest (D h) · Size L (D h, 23-25 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour (sexes alike): grey (D h), black (D m), red (X m)
- Plumages: adult. Hard group: `bulbuls`. Colour doubt (1b).

**33. White-browed Bulbul · හෙළසුදු කොණ්ඩයා · *Pycnonotus luteolus*** — plate-35 · R · LC
- Zone DL, AR (H h), IN (H m) · commonness DL, AR C (X m), IN u (X l)
- Habitat open_country (D h), forest (D m) · Size M (D h, ~20 cm) · Behaviour tree_bush (D h) · Month all (S h)
- Colour (sexes similar): brown, white (D h), yellow (D m)
- Plumages: adult. Hard group: `bulbuls`. AR comes from the wb's Tissamaharama record (Tissa counts as AR under the
  vocabulary mapping rule).

**34. Yellow-browed Bulbul · කහ කොණ්ඩයා · *Acritillas indica*** — plate-35 · R · LC
- Zone WL, WM (H h) · commonness WL, WM C (X m)
- Habitat forest (D h), town_garden (D m) · Size M (D h, ~20 cm) · Behaviour tree_bush (T h) · Month all (S h)
- Colour (sexes alike): yellow, green (D h)
- Plumages: adult. Hard group: `bulbuls`. See t23 (1i).

---

## 3. Proposed ledger lines (add to `traits-batches.csv` only after owner approval)
`reviewed_by` and `reviewed_at` are placeholders. Two species have unknown traits (1h).

```csv
slb-artamus-fuscus,7,,owner,YYYY-MM-DD,M8 batch 7
slb-coracina-macei,7,,owner,YYYY-MM-DD,M8 batch 7
slb-lalage-melanoptera,7,,owner,YYYY-MM-DD,M8 batch 7
slb-hemipus-picatus,7,,owner,YYYY-MM-DD,M8 batch 7
slb-aegithina-tiphia,7,,owner,YYYY-MM-DD,M8 batch 7
slb-pericrocotus-flammeus,7,,owner,YYYY-MM-DD,M8 batch 7
slb-pericrocotus-cinnamomeus,7,,owner,YYYY-MM-DD,M8 batch 7
slb-lanius-cristatus,7,,owner,YYYY-MM-DD,M8 batch 7
slb-lanius-schach,7,,owner,YYYY-MM-DD,M8 batch 7
slb-tephrodornis-affinis,7,,owner,YYYY-MM-DD,M8 batch 7
slb-dicrurus-paradiseus,7,,owner,YYYY-MM-DD,M8 batch 7; size from ext source
slb-dicrurus-lophorinus,7,,owner,YYYY-MM-DD,M8 batch 7
slb-dicrurus-caerulescens,7,,owner,YYYY-MM-DD,M8 batch 7
slb-dicrurus-leucophaeus,7,zone|month|commonness,owner,YYYY-MM-DD,M8 batch 7; zone and month unknown: workbook names no region and no months
slb-corvus-macrorhynchos,7,,owner,YYYY-MM-DD,M8 batch 7
slb-pitta-brachyura,7,,owner,YYYY-MM-DD,M8 batch 7
slb-parus-cinereus,7,,owner,YYYY-MM-DD,M8 batch 7
slb-orthotomus-sutorius,7,,owner,YYYY-MM-DD,M8 batch 7
slb-prinia-inornata,7,,owner,YYYY-MM-DD,M8 batch 7
slb-cisticola-juncidis,7,,owner,YYYY-MM-DD,M8 batch 7
slb-prinia-hodgsonii,7,,owner,YYYY-MM-DD,M8 batch 7
slb-prinia-socialis,7,,owner,YYYY-MM-DD,M8 batch 7
slb-prinia-sylvatica,7,,owner,YYYY-MM-DD,M8 batch 7
slb-acrocephalus-dumetorum,7,,owner,YYYY-MM-DD,M8 batch 7
slb-acrocephalus-stentoreus,7,,owner,YYYY-MM-DD,M8 batch 7
slb-phylloscopus-magnirostris,7,,owner,YYYY-MM-DD,M8 batch 7
slb-phylloscopus-trochiloides,7,zone|commonness,owner,YYYY-MM-DD,M8 batch 7; zone unknown: workbook names no region
slb-elaphrornis-palliseri,7,,owner,YYYY-MM-DD,M8 batch 7
slb-sitta-frontalis,7,,owner,YYYY-MM-DD,M8 batch 7
slb-rubigula-melanictera,7,,owner,YYYY-MM-DD,M8 batch 7
slb-pycnonotus-penicillatus,7,,owner,YYYY-MM-DD,M8 batch 7
slb-hypsipetes-ganeesa,7,,owner,YYYY-MM-DD,M8 batch 7
slb-pycnonotus-luteolus,7,,owner,YYYY-MM-DD,M8 batch 7
slb-acritillas-indica,7,,owner,YYYY-MM-DD,M8 batch 7
```

---

## 4. Draft test sightings for batch 7 (append to `id-test-sightings.csv` after approval)

There are 55 scenarios (**t325-t379**; t26-t324 are reserved by batches 1-6, whose sightings are not yet in the
file). Every one of the 34 species is a target at least once. Every new hard-group member has at least one sighting
with its `hard_group`, including the 3 batch-0 members (t350 Black Drongo, t353 House Crow, t379 Red-vented Bulbul).
The batch-6 `leafbirds` members already have sightings (1i). 7 are easy (blank `hard_group`) and 48 are hard.

Composition:
- **Common share: 41 of 55 (75%)**, above the spec's ~60%. These ratings come from my proposed commonness, so the
  check is partly circular until commonness is reviewed. 2 targets have unknown commonness (t349, t371).
- **`scenario_source` gap:** all 55 are `scenario_source=drafter`, so the spec's at-least-20% share from someone else
  is **not met**. The owner or a guide should write about 12 to 14 more, with `scenario_source=other`, or `plates` if
  written from plates or photos **before** reading `traits.csv`. Good common targets: Common Iora, Common Tailorbird,
  Ashy Prinia, Brown Shrike, White-bellied Drongo, Small Minivet, Yellow-eared Bulbul.
- t349 and t371 leave `zone` blank because the target's zone is unknown (as t22 does).

```csv
sighting_id,month,zone,habitat,size,colours,behaviour,expected_species_id,demo,scenario_source,hard_group
t325,3,wet_lowland,open_country,M,grey|brown|white,perched_open,slb-artamus-fuscus,no,drafter,
t326,8,dry_lowland,open_country,M,grey|white,aerial,slb-artamus-fuscus,no,drafter,
t327,6,dry_lowland,forest,L,grey|black|white,tree_bush,slb-coracina-macei,no,drafter,cuckooshrikes
t328,1,intermediate,forest,XL,grey|black,tree_bush,slb-coracina-macei,no,drafter,cuckooshrikes
t329,4,dry_lowland,forest,M,black|grey|white,tree_bush,slb-lalage-melanoptera,no,drafter,cuckooshrikes
t330,10,intermediate,open_country,M,brown|grey|white,tree_bush,slb-lalage-melanoptera,no,drafter,cuckooshrikes
t331,2,wet_midhill,forest,S,black|white,tree_bush,slb-hemipus-picatus,no,drafter,cuckooshrikes
t332,7,wet_lowland,forest,S,brown|white,tree_bush,slb-hemipus-picatus,no,drafter,cuckooshrikes
t333,5,dry_lowland,town_garden,S,yellow|black|green,tree_bush,slb-aegithina-tiphia,no,drafter,leafbirds
t334,11,wet_lowland,forest,S,yellow|green,tree_bush,slb-aegithina-tiphia,no,drafter,leafbirds
t335,3,wet_midhill,forest,M,red|black,tree_bush,slb-pericrocotus-flammeus,no,drafter,minivets
t336,9,wet_lowland,town_garden,M,yellow|grey,tree_bush,slb-pericrocotus-flammeus,no,drafter,minivets
t337,1,dry_lowland,open_country,S,grey|orange|yellow,tree_bush,slb-pericrocotus-cinnamomeus,no,drafter,minivets
t338,6,arid_coast_north,forest,S,grey|yellow,tree_bush,slb-pericrocotus-cinnamomeus,no,drafter,minivets
t339,12,wet_lowland,town_garden,M,brown|black|white,perched_open,slb-lanius-cristatus,no,drafter,shrikes
t340,2,montane,open_country,M,brown|black,perched_open,slb-lanius-cristatus,no,drafter,shrikes
t341,7,arid_coast_north,open_country,L,rufous|grey|black,perched_open,slb-lanius-schach,no,drafter,shrikes
t342,4,dry_lowland,forest,M,grey|black|white,tree_bush,slb-tephrodornis-affinis,no,drafter,cuckooshrikes
t343,9,arid_coast_north,open_country,M,brown|white,tree_bush,slb-tephrodornis-affinis,no,drafter,cuckooshrikes
t344,5,wet_lowland,forest,XXL,black,tree_bush,slb-dicrurus-paradiseus,no,drafter,drongos
t345,10,wet_midhill,forest,XL,black,aerial,slb-dicrurus-paradiseus,no,drafter,drongos
t346,8,wet_lowland,forest,L,black,tree_bush,slb-dicrurus-lophorinus,no,drafter,drongos
t347,3,dry_lowland,forest,L,black|white,perched_open,slb-dicrurus-caerulescens,no,drafter,drongos
t348,11,intermediate,town_garden,L,black|white,tree_bush,slb-dicrurus-caerulescens,no,drafter,drongos
t349,1,,forest,L,grey|black,tree_bush,slb-dicrurus-leucophaeus,no,drafter,drongos
t350,6,dry_lowland,open_country,L,black,perched_open,slb-dicrurus-macrocercus,no,drafter,drongos
t351,4,wet_midhill,town_garden,XXL,black,perched_open,slb-corvus-macrorhynchos,no,drafter,crows
t352,9,dry_lowland,forest,XXL,black,ground,slb-corvus-macrorhynchos,no,drafter,crows
t353,7,wet_lowland,town_garden,XL,black|grey,ground,slb-corvus-splendens,no,drafter,crows
t354,12,wet_lowland,town_garden,M,green|brown|black,ground,slb-pitta-brachyura,no,drafter,
t355,2,dry_lowland,forest,M,green|brown,ground,slb-pitta-brachyura,no,drafter,
t356,5,wet_midhill,forest,S,grey|black|white,tree_bush,slb-parus-cinereus,no,drafter,
t357,10,montane,town_garden,S,grey|black,tree_bush,slb-parus-cinereus,no,drafter,
t358,3,wet_lowland,town_garden,S,green|white|rufous,tree_bush,slb-orthotomus-sutorius,no,drafter,prinias
t359,8,dry_lowland,open_country,S,green|white,tree_bush,slb-orthotomus-sutorius,no,drafter,prinias
t360,6,dry_lowland,open_country,S,brown|white,tree_bush,slb-prinia-inornata,no,drafter,prinias
t361,1,wet_lowland,freshwater,S,brown,tree_bush,slb-prinia-inornata,no,drafter,prinias
t362,11,intermediate,open_country,XS,brown|white,aerial,slb-cisticola-juncidis,no,drafter,prinias
t363,4,arid_coast_north,freshwater,XS,brown,perched_open,slb-cisticola-juncidis,no,drafter,prinias
t364,7,dry_lowland,open_country,S,grey|white|rufous,tree_bush,slb-prinia-hodgsonii,no,drafter,prinias
t365,2,wet_lowland,town_garden,S,grey|brown|white,tree_bush,slb-prinia-socialis,no,drafter,prinias
t366,9,dry_lowland,town_garden,S,grey|white,tree_bush,slb-prinia-socialis,no,drafter,prinias
t367,5,dry_lowland,open_country,S,brown|white,ground,slb-prinia-sylvatica,no,drafter,prinias
t368,12,wet_lowland,freshwater,S,brown|white,tree_bush,slb-acrocephalus-dumetorum,no,drafter,warblers
t369,3,dry_lowland,freshwater,M,brown|white,perched_open,slb-acrocephalus-stentoreus,no,drafter,warblers
t370,1,montane,forest,S,green|white,tree_bush,slb-phylloscopus-magnirostris,no,drafter,warblers
t371,2,,town_garden,XS,green|white,tree_bush,slb-phylloscopus-trochiloides,no,drafter,warblers
t372,6,montane,forest,S,brown|grey,ground,slb-elaphrornis-palliseri,no,drafter,warblers
t373,8,wet_lowland,forest,XS,blue|red|black,tree_bush,slb-sitta-frontalis,no,drafter,
t374,4,wet_lowland,forest,M,yellow|black|green,tree_bush,slb-rubigula-melanictera,no,drafter,bulbuls
t375,10,montane,town_garden,M,yellow|black|white,tree_bush,slb-pycnonotus-penicillatus,no,drafter,bulbuls
t376,7,wet_midhill,forest,L,grey|black|red,tree_bush,slb-hypsipetes-ganeesa,no,drafter,bulbuls
t377,11,dry_lowland,open_country,M,brown|white|yellow,tree_bush,slb-pycnonotus-luteolus,no,drafter,bulbuls
t378,5,wet_midhill,forest,M,yellow|green,tree_bush,slb-acritillas-indica,no,drafter,bulbuls
t379,3,dry_lowland,town_garden,M,brown|black|red,tree_bush,slb-pycnonotus-cafer,no,drafter,bulbuls
```

The scenarios I expect to be weakest:
- t329 (Black-headed Cuckooshrike male) vs Sri Lanka Wood-shrike male: identical answers, and the Wood-shrike is DL
  common. The target may miss the top 3, but a group member will be there, so the hard-group gate should still pass.
- t360 and t367 (Plain vs Jungle Prinia): identical colours and size; only habitat lean and `ground` separate them.
  t368 (Blyth's Reed-warbler, WL freshwater) vs Plain Prinia (WL common, freshwater): identical answers. Plain Prinia
  is in `prinias`, not `warblers`, so **t368 may fail its group gate**. Merging the two groups into one `small-brown`
  group would fix the gate but not the ranking.
- t346 (Sri Lanka Drongo) vs Racket-tailed (WL common, forest, black, tree_bush): size L vs XL/XXL is the only handle.
- t378 (Yellow-browed Bulbul) vs Black-capped Bulbul: the target is a subset of the rival's colours.
- t370 (Large-billed Leaf-warbler, S) vs Greenish Warbler (XS, zone unknown).
- t344 and t345 depend on the `ext:` size rows; without them the Racket-tailed Drongo has no size row at all.

Scarce or unknown targets, which are reported but not gated: t349 (Ashy Drongo), t371 (Greenish Warbler, commonness
unknown). Uncommon targets: t327-t330, t332, t341, t343, t346, t364, t367, t372, t373.

---

## 5. Workbook doubts (for `workbook-doubts.csv`). Nothing has been changed.

```csv
species_id,field,doubt,suggested_source
slb-dicrurus-paradiseus,species_description,Gives no length. oiseaux.net gives 30-65 cm including the rackets. Size rows XL and XXL added from that ext source,Warakagoda et al. 2012; Rasmussen & Anderton 2012; https://www.oiseaux.net/birds/greater.racket-tailed.drongo.html
slb-dicrurus-paradiseus,sri_lanka_distribution_and_hotspots,Restricted to the forested wet zone and wooded hills; I believe it also occurs regularly in dry and intermediate-zone forest. Expert IN and DL rows added at medium,Warakagoda et al. 2012; eBird Sri Lanka
slb-sitta-frontalis,species_description,Says underparts are orange-rufous; I believe they are pale lilac-buff to whitish. Does not mention the bright red bill. Orange not tagged; red tagged as expert medium,Warakagoda et al. 2012; Rasmussen & Anderton 2012
slb-hypsipetes-ganeesa,species_description,Does not mention the red bill and legs; also says pale eye which I could not confirm. Red tagged as expert medium,Warakagoda et al. 2012
slb-orthotomus-sutorius,species_description,Does not mention the rufous forecrown; olive-brown upperparts look olive-green in life. Rufous tagged as expert medium,Warakagoda et al. 2012
slb-lalage-melanoptera,male_female_identification,Says the male has blackish head and upperparts; I believe the male back and breast are grey and only the head and wings are black. Grey tagged as expert medium,Warakagoda et al. 2012; Rasmussen & Anderton 2012
slb-dicrurus-caerulescens,sri_lanka_distribution_and_hotspots,Places it mainly in the dry and intermediate zones; I believe the wet-zone race leucopygialis (less white below) is regular in wet-zone forest. Expert WL and WM rows added at medium,Warakagoda et al. 2012; eBird Sri Lanka
slb-elaphrornis-palliseri,sri_lanka_distribution_and_hotspots,Says up to about 1500 m but names Horton Plains (about 2100 m); I believe the species lives mainly above about 1000 m. MO tagged only,Warakagoda et al. 2012; CBC
slb-prinia-sylvatica,species_description,Says relatively short tail; I believe Jungle Prinia has a long graduated tail. No trait row affected,Warakagoda et al. 2012
slb-dicrurus-leucophaeus,sri_lanka_distribution_and_hotspots,Names no region and the seasonality gives no months. Zone month and commonness left unknown,CBC seasonal records; eBird Sri Lanka
slb-phylloscopus-trochiloides,sri_lanka_distribution_and_hotspots,Names no region (winter migrant to Sri Lanka in wooded habitats). Zone and commonness left unknown,CBC; eBird Sri Lanka
```

**Sinhala and plate-title notes (shown as-is, not changed):**
- Common Iora and the batch-0 Black-hooded Oriole share the same `names.si`, "කහකුරුල්ලා". Please confirm both are
  intended.
- The plate-31 Sinhala title is "තහවුරු කළ යුතුයි", which reads as a placeholder ("to be confirmed") rather than a bird
  name. The plate's English title is "Ashy Drongo", whose `names.si` is "අළු කවුඩා".
- Plate titles that differ from the species' `names.si`: plate-30 "කුඩා මිනිවිටියා" vs Small Minivet "හීන් ගිනිකුරුල්ලා";
  plate-32 "මහ ටිකිරිත්තා" vs Cinereous Tit "අළු පිටිතුඩුවා"; plate-33 "වන ප්‍රිනියා" vs Jungle Prinia
  "කුඩා හම්බුකුරුල්ලා"; plate-34 "විල්ලුද යටිතුඩුවා" vs Velvet-fronted Nuthatch "නිල් පෑකුඹුරැල්ලා"; plate-35
  "කහබැම-කොණ්ඩයා" vs Yellow-browed Bulbul "කහ කොණ්ඩයා".
- White-bellied Drongo is "කවුඩා", the generic drongo word that the other drongo names build on. Shown as-is.
- Blyth's Reed-warbler's English name uses a curly apostrophe ("Blyth’s") in `names.en`. Shown as-is.

A native reviewer should say which forms are intended.

---

## 6. Sensitive-species candidates (for `sensitive-species.csv`). Owner decides.
No species in this batch is on the list today.

| species_id | Reason | My recommendation |
|---|---|---|
| slb-elaphrornis-palliseri | NT endemic, but widespread in montane forest within protected areas, and not trade-targeted | do not list |
| slb-pitta-brachyura | Sought by photographers at a few garden sites, but a common winter visitor that does not breed here | do not list |
| slb-dicrurus-lophorinus, slb-tephrodornis-affinis | Endemics, but not threatened, not trade-targeted, and widespread in their zones | do not list |

I recommend no additions. The general rule proposed in batches 5 and 6 (no note or credit names a nest site, colony or
cavity) would still apply. No CSV note in this batch names a nest site. The same open question as batches 1 and 3-6
stands: does the "no site finer than zone" rule cover the displayed workbook prose too?

---

## 7. Questions for the owner
1. **Unknowns (1h):** keep Ashy Drongo zone, month and commonness and Greenish Warbler zone and commonness as unknown
   (the batch 1-3 precedent), or let me draft expert rows (Greenish Warbler lowland and mid-hill zones; Ashy Drongo
   months 11-3 at low)?
2. **Racket-tailed Drongo size:** accept the `ext:` XL and XXL rows from oiseaux.net, or wait for a regional guide
   page? Without them the species has no size row.
3. **Large-billed Crow size:** keep XXL only (the wb's 45-50 cm), or add XL at `low` because beginners call it
   crow-sized? Adding XL would bring it closer to House Crow in t02.
4. **Velvet-fronted Nuthatch colour:** accept red (bill) as an expert colour and drop the wb's orange underparts?
5. **White-bellied Drongo:** accept my expert WL and WM rows for the wet-zone form?
6. **Doubts (section 5):** do you accept the 11 doubts for `workbook-doubts.csv`?
7. **t23 and t18 (original 25):** both look high-risk. If either fails its top-5 gate, do you prefer a slice-9
   tie-break, or lowering my expert `common` ratings (Black-capped and Yellow-browed Bulbul WM)?
8. **Hard groups:** keep `prinias` and `warblers` apart (t368 may fail its group gate), or merge them?
9. **Scenario mix:** the 20% `other` gap is still open. Could you or a guide write about 12 to 14 scenarios?

---

## 8. Validator notes
- I could **not** run `npm run traits:review-sheet -- --batch 7`, `npm run validate:content`, jest or git (no shell
  in this session). `traits-review/batch-07.md` was **written by hand to match `renderBatchSheet`** in
  `tools/content/review-sheet.ts`. Regenerate it with the command before committing; CI fails if a single character
  differs.
- I checked the rows by hand against `tools/content/traits.ts`:
  - vocabulary values;
  - plumage keys (`male`, `female` only in this batch);
  - ≤ 3 colours per key;
  - no blank and named keys mixed for colour, and size is always blank-keyed;
  - no `all` mixed with months;
  - every zone row has exactly one commonness row (127 = 127);
  - no duplicates;
  - no row has more than 8 fields, and no note has a comma, quote or `|`;
  - no `expert:ornithologist` row is `high`.
- `traits-plan.csv` has 34 new rows with batch 7. The 11 doubts are only proposed here; `workbook-doubts.csv` is
  unchanged, so the sheet shows no doubt lines.
- Row totals: 563 proposed rows, 49 `low`, 122 expert-sourced, 2 `ext:`.
