# Batch 4 photo candidates (M8, spec 006)

Status: **approved by the owner on 2026-12-02**. No images were downloaded into the repo, no `.webp` files were created and `licences.csv` was not edited. The owner reviews every candidate before any row is added.

Species: the 23 batch-4 species (plates 16 to 19), taken from `traits-plan.csv` (batch 4) and the plumage lists in `traits-batch-4-review.md` (section 2), with colour keys from `traits.csv`. Two are on `sensitive-species.csv` (**Black-necked Stork, Lesser Adjutant**). The traits summary proposes five more to add (**Spot-billed Pelican, Painted Stork, Eurasian Spoonbill, Oriental Darter, Asian Woolly-necked Stork**) and two to consider (**Black-crowned Night-heron, Black-headed Ibis**). All nine are treated as sensitive here: Sri Lankan photos are credited at zone level only. For the other species I followed the summary's general rule: no credit names a heronry, roost or nesting colony. No proposed photo shows a nest, egg or chick.

How these were checked (same practice as batches 1 to 3):
- **Licence and author.** Read from the Wikimedia Commons API (`extmetadata`: Artist, LicenseShortName) or the iNaturalist API (`photos.license_code`, `attribution`, `user.login`), which is the metadata of the file page itself. Re-check the file page at ingest time.
- **Visual review.** I looked at a 500 px preview of every candidate marked "viewed". ID and plumage come from field marks in the image, backed by research grade and agreement count on iNat. Rows marked "not viewed" are fallbacks only.
- **Rejected.** Watermarked images, text or arrow overlays, wrong-plumage labels, nest scenes and birds too small or too soft to show the marks.
- **Pixel size.** iNat originals were not measured (the API returns no dimensions). Many are ≤ 2048 px.
- **Plumage order.** Migrants (Flamingo, Glossy Ibis): adult first, then juvenile, as keyed in the traits sheet. Residents: adult first.
- **Licence URLs.** CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/ · CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ · CC BY-SA 4.0: https://creativecommons.org/licenses/by-sa/4.0/ · CC BY-SA 3.0: https://creativecommons.org/licenses/by-sa/3.0/ · CC BY 2.0: https://creativecommons.org/licenses/by/2.0/ · CC BY-SA 2.0: https://creativecommons.org/licenses/by-sa/2.0/ (iNat "cc-by" / "cc-by-sa": confirm the version on the photo page).

Confidence: **High** = diagnostic marks clearly visible; **Medium** = correct, but a mark is hidden or there is a quality issue; **Low** = fallback only.

## Summary

| # | Species | Plumages | Candidates found (viewed) | Gaps / weak |
|---|---|---|---|---|
| 1 | Greater Flamingo | adult, juvenile | adult 2 (India; SL small file), juvenile 2 (India, Greece) | SL adult file is only 640 px |
| 2 | Painted Stork (sensitive) | adult, juvenile | adult 3 (SL), juvenile 3 (SL, India x2) | – |
| 3 | Asian Openbill | adult, juvenile | adult 3 (SL x2, India), juvenile 2 (India; SL low) | – |
| 4 | Asian Woolly-necked Stork (sensitive) | adult | 3 (SL) | – |
| 5 | Black-headed Ibis (sensitive) | adult, juvenile | adult 2 (SL), juvenile 1 (India) | Juvenile single candidate |
| 6 | Glossy Ibis | adult, juvenile | adult 2 (SL; India), juvenile 2 (Spain; SL medium) | No clean SL juvenile |
| 7 | Black-necked Stork (sensitive) | adult (male, female), juvenile | male 1, female 1, scale 1 (all SL); juvenile 2 (India) | Juvenile files small (≤ 1083 px) |
| 8 | Lesser Adjutant (sensitive) | adult | 3 (SL) | – |
| 9 | Eurasian Spoonbill (sensitive) | non-breeding, breeding, juvenile | 2 + 1 + 1 (all SL) | Breeding soft (CC0 crop) |
| 10 | Spot-billed Pelican (sensitive) | adult, immature | adult 2 (SL), immature 1 (India) | Flight alt weak |
| 11 | Great Cormorant | adult, juvenile | adult 2 (India), juvenile 2 (SL; India) | **No good open SL adult** |
| 12 | Indian Cormorant | breeding, non-breeding | breeding 1 (SL, flight), non-breeding 2 (SL; India) | **Breeding weak** (no perched breeding adult) |
| 13 | Oriental Darter (sensitive) | male, female | male 2 (India; SL), female 1 (SL) | Female single candidate |
| 14 | Cinnamon Bittern | male, female | male 1 (India), female 2 (Cambodia; India) | **No open SL record** (all SL records CC BY-NC or unlicensed) |
| 15 | Yellow Bittern | male, female | male 1, female 2, flight 1 (all SL) | Male partly hidden |
| 16 | Black-crowned Night-heron (sensitive) | adult, juvenile | adult 2 (SL), juvenile 2 (India; SL flight) | – |
| 17 | Black Bittern | male, female | male 3 (SL x2, India), female 1 (Nepal) | No SL female; SL male file 800 px |
| 18 | Little Heron | adult, juvenile | adult 2 (SL), juvenile 2 (SL) | Juvenile medium |
| 19 | Grey Heron | adult, juvenile | adult 2 (SL), juvenile 1 (SL) | – |
| 20 | Purple Heron | adult, juvenile | adult 2 (SL), juvenile 2 (India) | – |
| 21 | Little Egret | non-breeding, breeding | non-breeding 1 + comparison 1, breeding 1 (all SL) | – |
| 22 | Medium Egret | non-breeding, breeding | non-breeding 2 (SL), breeding 1 (SL, low) | **Breeding weak** |
| 23 | Great Egret | non-breeding, breeding | non-breeding 3 (SL x2, India) | **Breeding: none found** |

Totals: 23 species, 23 with at least one viewed candidate. **1 plumage gap** with no candidate (Great Egret breeding). **5 weak or conditional fills** (Indian Cormorant breeding; Medium Egret breeding; Great Cormorant adult, where no open SL adult is usable; Cinnamon Bittern, where no open SL photo exists; Glossy Ibis juvenile, where the SL photo is uncertain in age). No CC BY-NC candidate is proposed. There are no endemics in this batch. 10 species have a Sri Lankan main photo for every plumage (Painted Stork, Woolly-necked Stork, Lesser Adjutant, Spoonbill, Indian Cormorant, Yellow Bittern, Little Heron, Grey Heron, Little Egret, Medium Egret).

## Gaps and owner decisions

1. **No acceptable candidate:** Great Egret breeding (black bill, green lores, long back plumes). All open SL and Indian photos I viewed show yellow-billed non-breeding birds. Next steps: check CC BY-NC SL records (owner allows NC with the "replace before launch" flag) or ask Sri Lankan photographers (heronries are active roughly November to March; photos must not reveal the colony).
2. **Weak fills to review first:** Indian Cormorant breeding (the only SL photo is a flight shot carrying a nest stick; see 5); Medium Egret breeding (perched bird with back plumes, but bill still yellow); Great Cormorant adult (no clean SL adult; Indian photos proposed); Cinnamon Bittern (no open SL photo); Glossy Ibis juvenile (Spanish photo; the SL alternative may be a non-breeding adult).
3. **Cinnamon Bittern has no open-licence SL record.** iNat lists 13 research-grade SL observations; every photo is CC BY-NC, CC BY-NC-ND or unlicensed (e.g. malakar, niallp, leithallb, amila_salgado2025). The only open SL photo (pamplemousse28 598546844, CC BY) is a distant needs-ID bird that may be a Yellow Bittern female; not used. Note that `taxon_name=Ixobrychus cinnamomeus` returns 0 on the iNat API; iNat now uses *Botaurus cinnamomeus* (taxon id 1583070).
4. **Sensitive locations (zone level only):** for the nine sensitive species, SL photos are credited at zone level ("dry lowland", "arid north coast", "wet lowland"). For Black-necked Stork, Lesser Adjutant and Woolly-necked Stork, iNat already shows only "Sri Lanka" (place obscured). For Painted Stork, Spoonbill, Pelican, Darter, Night-heron and Black-headed Ibis, the iNat or Commons pages show finer places; these must not be copied into credits. The Commons description of the Painted Stork juveniles file (Sameeramed) mentions a breeding ground; do not copy it. Non-SL photos keep their stated place. I suggest the owner decide the "add" and "consider" list in `sensitive-species.csv` (not edited here).
5. **Nest-related content:** Matthew Blissett's Indian Cormorant (31963448) is in flight carrying a nest stick at a wet mid-hill lake. No nest is visible, but it implies a nearby colony. I propose it only with a zone-level credit and suggest the owner prefers a perched breeding adult if one is found. I rejected Timothy A. Gonsalves's "Indian Cormorant Pair Nest Kabini" and "Indian Cormorant Sunning Kabini" (the embedded caption says the birds are nesting). I also avoided all Night-heron photos from the Kandy town day roost (several iNat records name a hotel), and renju's Painted Stork 235436199 (a chick on concrete, possibly dead).
6. **Mislabelled or doubtful Commons files:**
   - "Medium Egret by Tisha Mukherjee 01.jpg" shows an **Eastern Cattle Egret** (buff head, short thick bill). Not used.
   - "Medium Egret in Bhigwan August 2025 by Tisha Mukherjee 01.jpg" shows a black-billed, black-legged egret that looks more like a **Little Egret** to me (feet not visible). Not used.
   - "Glossy Ibis juvenile.jpg" (UdayKiran28, Mangalajodi) shows a bird with a chestnut neck and body and glossy wings, which looks like an **adult** to me. I list it as an adult alternative only, with this doubt.
   - "Asian open-billed storks ... juvenile on right.jpg" (Charles J. Sharp): the right bird has a grey mantle and looks like a non-breeding adult or older immature, not a juvenile. I use the file for adult plumages only.
7. **The CC0 accounts.** Batch 4 uses no **wilmotsenaratne** photo (watermark account). It proposes one **ssrikumar** CC0 photo (Spoonbill breeding 676390186, Mannar, 2 April 2026); no watermark showed at 500 px; check the full-size file. Other CC0 photos proposed: Tero Linjama (Openbill alt), jeanpaulboerekamps (Black-headed Ibis alt). Attribution suggestion as before: "<login> (iNaturalist), CC0".
8. **Licence or metadata notes:**
   - Charles J. Sharp files (Flamingo juvenile, Openbill adult alt, Cinnamon Bittern female, Glossy Ibis juvenile) carry the photographer's phone number and website in EXIF; strip at ingest (same as batches 2 and 3).
   - Three Shino jacob koottanad files (Great/Indian Cormorant comparison, both Purple Heron juveniles) carry a GIMP "Public Domain" tag in the embedded colour profile; the Commons licence (CC BY-SA 4.0) governs.
   - The Rohit Sharma Great Cormorant file has a "Copyright RawTherapee 2018, CC0" string in its colour profile; this is the profile's own licence, not the photo's. The Commons licence (CC BY-SA 4.0) governs.
   - Small files: Sarala Gamage Flamingo (640×427), Lip Kee Black Bittern (800×640), Koshy Koshy Black-necked Stork juvenile (661×1016), Sarusscape Black-necked Stork juvenile (1083×784). Usable for a phone screen; flag if the app needs larger originals.
9. **Rejected for watermarks or overlays:** all **J.M. Garg** files (pilot watermark policy; many flamingo, Painted Stork, bittern, night-heron and pelican files); all **Imran Shah** files (Cinnamon and Black Bitterns); wilmotsenaratne CC0 records (Flamingo, Openbill, Black-necked Stork, Glossy Ibis, Lesser Adjutant, Spoonbill, Little Heron, Grey and Purple Heron).
10. **Split-sensitive taxa:** Woolly-necked Stork photos are all Sri Lankan (Asian *episcopus*). Little Heron photos are all Sri Lankan (one iNat record in the same set is labelled *B. a. javanica*). Great Egret photos are Sri Lankan or Indian (Asian birds); if the owner's list splits Eastern Great Egret (*modesta*), these fit, but I have not confirmed the subspecies of each bird.
11. **Subspecies to confirm (I am not certain):** Great Cormorant (*sinensis*?), Grey Heron (nominate?), Purple Heron (*manilensis*?), Black-crowned Night-heron (nominate?), Little Egret (nominate?), Medium Egret (nominate?), Great Egret (*modesta*?), Black Bittern (nominate?), Spoonbill (*major* or nominate?), Little Heron (*javanica*?). Check against Avibase or the CBC list before recording any subspecies. I believe Flamingo, Painted Stork, Openbill, Lesser Adjutant, Pelican, Darter, Indian Cormorant, Glossy Ibis and Black-headed Ibis are monotypic (confirm). Black-necked Stork: Indian photos are presumably nominate *asiaticus*; I avoided the Australian *australis* files.
12. **Not Sri Lanka (allowed for non-endemics):** Flamingo adult main and both juveniles; Openbill adult alt and juvenile main; Black-headed Ibis juvenile; Glossy Ibis adult alt and juvenile main; Black-necked Stork juveniles; Pelican immature; Great Cormorant adult (both) and juvenile alt; Indian Cormorant non-breeding alt; Darter male main; Cinnamon Bittern (all); Black Bittern male alt 2 and female; Night-heron juvenile main; Purple Heron juveniles; Great Egret alt.
13. **Sex marks worth using in captions (owner decision):** Black-necked Stork male has a dark iris and the female a yellow iris; the two proposed SL photos show one of each. The traits sheet keys only one colour set, so this is caption material, not a trait.

---

## 1. Greater Flamingo (`slb-phoenicopterus-roseus`)
Plumages: **adult**, **juvenile/immature** (traits key `adult`, `juvenile`). Migrant. Only 4 open SL records on iNat (3 from the watermark account; Judy Gallagher's is a distant flock).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [Commons "Greater Flamingo Phoenicopterus roseus by Dr. Raju Kasambe DSCN1578 (4).jpg"](https://commons.wikimedia.org/wiki/File:Greater_Flamingo_Phoenicopterus_roseus_by_Dr._Raju_Kasambe_DSCN1578_(4).jpg) (3864×2542) | Dr. Raju Kasambe | CC BY-SA 4.0 | Mahul-Sewri mudflats, Mumbai, India (22 January) | High, viewed. Group wading: **pale pink body, bright pink wing coverts, pink bill with black tip**, pink legs | Not Sri Lanka; several birds |
| adult (SL alt) | [Commons "Greater Flamingo.jpg"](https://commons.wikimedia.org/wiki/File:Greater_Flamingo.jpg) (640×427) | Sarala Gamage | CC BY-SA 3.0 | Hambantota, Sri Lanka (7 September) | Medium, viewed. Adults with wings open: **red coverts and black flight feathers**; a paler, duller-billed bird in the centre (probably immature) | **Only 640 px**; birds small in frame |
| juvenile | [iNat photo 466176174](https://www.inaturalist.org/photos/466176174) (obs [259667211](https://www.inaturalist.org/observations/259667211)) | Pål A. Olsvik | CC BY 4.0 | Chak Bharoti, Rajasthan, India (13 December) | High, viewed. **Grey-brown immature** with streaked brown coverts, grey legs, grey bill with dark tip, feeding | Not Sri Lanka; 1 agreement (ID is clear) |
| juvenile (alt) | [Commons "Greater flamingo (Phoenicopterus roseus) juvenile Korission.jpg"](https://commons.wikimedia.org/wiki/File:Greater_flamingo_(Phoenicopterus_roseus)_juvenile_Korission.jpg) (2383×1588) | Charles J. Sharp | CC BY-SA 4.0 | Lake Korission, Corfu, Greece | High, viewed. Close: **brown-scalloped grey-brown back, grey-white neck, dark legs**, dark-tipped bill | Not South Asia (monotypic species); EXIF contact details |
Not used: Judy Gallagher iNat 681423315 (Mannar flock, distant; a fallback only); J.M. Garg files (watermark policy); wilmotsenaratne CC0 records.

## 2. Painted Stork (`slb-mycteria-leucocephala`) — treat as sensitive (colonial nester)
Plumages: **adult**, **juvenile**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 92416165](https://www.inaturalist.org/photos/92416165) (obs [57912737](https://www.inaturalist.org/observations/57912737), 7 agreements) | Christoph Moning | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | High, viewed. Close side view: **orange-yellow decurved bill, orange face, black-and-white breast band and wings, pink tertials**, holding a fish | Fish across the bill |
| adult (alt) | [iNat photo 66824250](https://www.inaturalist.org/photos/66824250) (obs [42100512](https://www.inaturalist.org/observations/42100512), 8 agreements) | Johannes Schuster | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | High, viewed. Group of five: **bright pink tertials**, black breast band, pink legs | Several birds overlap |
| adult (alt 2) | [iNat photo 62167608](https://www.inaturalist.org/photos/62167608) (obs [39205802](https://www.inaturalist.org/observations/39205802), 5 agreements) | William Stephens | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Medium-high, viewed. Full standing bird with reflection, pink legs | Portrait frame; bird small |
| juvenile | [Commons "Painted stork juveniles.jpg"](https://commons.wikimedia.org/wiki/File:Painted_stork_juveniles.jpg) (3008×2000) | Sameeramed | CC BY-SA 4.0 | Sri Lanka (dry lowland; finer place withheld) | High, viewed. Two juveniles feeding: **brown-grey head and neck, grey-brown wings**, dull yellow bill, pale pink legs | Description names a breeding site (do not copy) |
| juvenile (alt) | [Commons "Juvenile Painted Stork.jpg"](https://commons.wikimedia.org/wiki/File:Juvenile_Painted_Stork.jpg) (2922×1644) | Rahulsharma photography | CC BY-SA 4.0 | Sultanpur Bird Sanctuary, Gurgaon, India | Medium-high, viewed. Flight: brownish head and neck, dark wings, dull bill | Not Sri Lanka |
| juvenile (alt 2) | [iNat photo 58754272](https://www.inaturalist.org/photos/58754272) (obs [37098151](https://www.inaturalist.org/observations/37098151), 6 agreements) | datadan | CC BY 4.0 | Malah, Rajasthan, India (30 December) | Medium, viewed. Five juveniles with brown heads and grey-brown wings | Fog; soft |
Rejected: renju 235436199 (a chick on concrete, possibly dead); gold_explorer555 533692230 (soft, compressed); J.M. Garg files (watermark policy; several show nests).

## 3. Asian Openbill (`slb-anastomus-oscitans`)
Plumages: **adult**, **juvenile**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 62234831](https://www.inaturalist.org/photos/62234831) (obs [39243488](https://www.inaturalist.org/observations/39243488), 5 agreements) | William Stephens | CC BY 4.0 | Minneriya, Polonnaruwa, Sri Lanka (7 February) | High, viewed. Standing in water: **grey-white body, black wing tips, the gap between the mandibles**, pink legs | Non-breeding grey tone (fits the traits "grey-white") |
| adult (alt) | [Commons "Asian open-billed storks (Anastomus oscitans) juvenile on right.jpg"](https://commons.wikimedia.org/wiki/File:Asian_open-billed_storks_(Anastomus_oscitans)_juvenile_on_right.jpg) (4033×2912) | Charles J. Sharp | CC BY-SA 4.0 | Chambal River, Uttar Pradesh, India | High, viewed. Two birds: **white bird with black flight feathers** and a grey-mantled bird; open bills on both | Not Sri Lanka; the "juvenile" label looks wrong to me (see decision 6); EXIF contact details |
| adult (alt 2) | [iNat photo 447630327](https://www.inaturalist.org/photos/447630327) (obs [250305661](https://www.inaturalist.org/observations/250305661), 3 agreements) | Tero Linjama | CC0 1.0 | Yala, Hambantota, Sri Lanka | Medium, viewed. Feeding, bill gap clear | A second bird's head is cut off at the top |
| juvenile | [Commons "Asian Open-bill Stork (Anastomus oscitans) juvenile (20742070041).jpg"](https://commons.wikimedia.org/wiki/File:Asian_Open-bill_Stork_(Anastomus_oscitans)_juvenile_(20742070041).jpg) (2005×3074) | Bernard DUPONT | CC BY-SA 2.0 | Keoladeo NP, Bharatpur, Rajasthan, India | High, viewed. **Brownish-grey juvenile, bill not yet gapped**, perched against blue sky | Not Sri Lanka; old scan look |
| juvenile (SL alt) | [iNat photo 60017633](https://www.inaturalist.org/photos/60017633) (obs [37811404](https://www.inaturalist.org/observations/37811404), 7 agreements) | Aravinth | CC BY 4.0 | Erlalai South, Sri Lanka (21 January) | Low-medium, viewed. Young bird with grey-brown head and neck | Man-made setting (wooden deck, tents) |
Rejected: Gannu03 352620723 (hidden in grass).

## 4. Asian Woolly-necked Stork (`slb-ciconia-episcopus`) — treat as sensitive (NT); Asian *episcopus* only
Plumages: **adult**. All three candidates are Sri Lankan (Asian form). iNat obscures the place to "Sri Lanka" for these records.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 62169596](https://www.inaturalist.org/photos/62169596) (obs [39206432](https://www.inaturalist.org/observations/39206432), 4 agreements) | William Stephens | CC BY 4.0 | Sri Lanka (place obscured) | High, viewed. Close: **woolly white neck, black cap, glossy purple-black body, red legs**, red-tipped bill | None notable |
| adult (alt) | [iNat photo 409801641](https://www.inaturalist.org/photos/409801641) (obs [230782879](https://www.inaturalist.org/observations/230782879), 3 agreements) | Tom Heijnen | CC BY 4.0 | Sri Lanka (place obscured) | High, viewed. Feeding in water, purple sheen, white neck, red legs | Head down |
| adult (alt 2) | [iNat photo 60504009](https://www.inaturalist.org/photos/60504009) (obs [38099589](https://www.inaturalist.org/observations/38099589), 5 agreements) | Pieter Prins | CC BY-SA 4.0 (confirm version) | Sri Lanka (place obscured) | Medium-high, viewed. Perched on a branch: white neck, **white undertail**, red legs | Busy foliage |
Also viewed: avocat 259473159 (walking in grass, head down; a fallback).

## 5. Black-headed Ibis (`slb-threskiornis-melanocephalus`) — treat as sensitive (colonial nester; "consider")
Plumages: **adult**, **juvenile**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 31874814](https://www.inaturalist.org/photos/31874814) (obs [20671909](https://www.inaturalist.org/observations/20671909), 5 agreements) | Matthew Blissett | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | High, viewed. **Bare black head and neck, long decurved black bill**, white body, grey tertial plumes, black legs | Grass across the legs |
| adult (alt) | [iNat photo 111288684](https://www.inaturalist.org/photos/111288684) (obs [68688824](https://www.inaturalist.org/observations/68688824), 7 agreements) | jeanpaulboerekamps | CC0 1.0 | Sri Lanka (finer place withheld) | Medium, viewed. Flock of 14 feeding on grass | Birds small; check the full-size file |
| juvenile | [iNat photo 352746826](https://www.inaturalist.org/photos/352746826) (obs [199983870](https://www.inaturalist.org/observations/199983870), 3 agreements) | Tejas M | CC BY 4.0 | Madugundi, Karnataka, India (21 February) | High, viewed. **Feathered grey-streaked head and neck**, white body, dark grey tail plumes | Not Sri Lanka |
Rejected: pavlaki1968 70172405 (distant group).

## 6. Glossy Ibis (`slb-plegadis-falcinellus`)
Plumages: **adult** (non-breeding first), **juvenile**. Migrant. Only 10 open SL records.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 262144303](https://www.inaturalist.org/photos/262144303) (obs [151890298](https://www.inaturalist.org/observations/151890298), 3 agreements) | avocat | CC BY 4.0 | Hambantota, Sri Lanka (23 January) | High, viewed. Standing on a log: **dark chestnut-brown body with green-purple gloss on the wings, long decurved bill** | Backlit; gloss subdued |
| adult (alt) | [Commons "Glossy Ibis juvenile.jpg"](https://commons.wikimedia.org/wiki/File:Glossy_Ibis_juvenile.jpg) (1920×1280) | UdayKiran28 | CC BY-SA 4.0 | Mangalajodi, Odisha, India | Medium-high, viewed. **Chestnut neck and body, glossy wings**, clean green background | Not Sri Lanka; **label says juvenile but the bird looks adult** (see decision 6) |
| juvenile | [Commons "Glossy ibis (Plegadis falcinellus) adult and juvenile.jpg"](https://commons.wikimedia.org/wiki/File:Glossy_ibis_(Plegadis_falcinellus)_adult_and_juvenile.jpg) (2556×1704) | Charles J. Sharp | CC BY-SA 4.0 | El Rocío, Huelva, Spain | High, viewed. Adult and juvenile side by side: juvenile **duller brown with a pale-streaked head and neck** | Not South Asia; EXIF contact details |
| juvenile / non-breeding (SL alt) | [iNat photo 681421677](https://www.inaturalist.org/photos/681421677) (obs [372886574](https://www.inaturalist.org/observations/372886574), 2 agreements) | Judy Gallagher | CC BY-SA 4.0 | Mannar Island, Sri Lanka (11 March) | Medium, viewed. **White-streaked head and neck**, dull brown body | Age unclear (first-year or non-breeding adult); grass in front |
Rejected: Vsevolod Rudyi 471457376 (distant).

## 7. Black-necked Stork (`slb-ephippiorhynchus-asiaticus`) — sensitive (listed)
Plumages: **adult male, adult female** (iris only; one colour set), **juvenile**. iNat obscures the place to "Sri Lanka".
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult (male) | [iNat photo 738123549](https://www.inaturalist.org/photos/738123549) (obs [402141918](https://www.inaturalist.org/observations/402141918), 3 agreements) | Wolfgang Ahlmer | CC BY 4.0 | Sri Lanka (place obscured) | High, viewed. **Glossy blue-black head and neck, white body with black wing band, long red legs**, massive black bill; dark iris (male) | None notable |
| adult (female) | [iNat photo 469918128](https://www.inaturalist.org/photos/469918128) (obs [261557037](https://www.inaturalist.org/observations/261557037), 3 agreements) | Vsevolod Rudyi | CC BY 4.0 | Sri Lanka (place obscured) | High, viewed. Feeding with prey; **yellow iris (female)**, red legs, black-and-white wings | Head down |
| adult (scale) | [iNat photo 259621526](https://www.inaturalist.org/photos/259621526) (obs [150550298](https://www.inaturalist.org/observations/150550298), 3 agreements) | avocat | CC BY 4.0 | Sri Lanka (place obscured) | Medium, viewed. Front view beside a **Little Egret** (size comparison) | Bird smaller in frame |
| juvenile | [Commons "Black-necked Stork, juvenile, Hodal, India (6856781900).jpg"](https://commons.wikimedia.org/wiki/File:Black-necked_Stork,_juvenile,_Hodal,_India_(6856781900).jpg) (661×1016) | Koshy Koshy | CC BY 2.0 | Hodal, Palwal, Haryana, India | High, viewed. **Brown head and neck, dark brown wings, white belly, grey legs** | Not Sri Lanka; small file |
| juvenile (alt) | [Commons "Black-necked Stork juvenile eating snail.jpg"](https://commons.wikimedia.org/wiki/File:Black-necked_Stork_juvenile_eating_snail.jpg) (1083×784) | Sarusscape | CC BY 4.0 | Uttar Pradesh, India | Medium-high, viewed. Feeding, brown plumage, white belly | Not Sri Lanka; small file; head down |
Not used: Australian *australis* files (Swimpanzee, Sheba_Also); wilmotsenaratne and savija CC0 records not viewed.

## 8. Lesser Adjutant (`slb-leptoptilos-javanicus`) — sensitive (listed)
Plumages: **adult**. iNat obscures the place to "Sri Lanka". The photos **support the traits doubt**: the upperparts look slaty blackish, not grey-brown.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 379049614](https://www.inaturalist.org/photos/379049614) (obs [214448333](https://www.inaturalist.org/observations/214448333), 5 agreements) | Edmundas Greimas | CC BY 4.0 | Sri Lanka (place obscured) | High, viewed. Full side view walking: **bare pale head, massive bill, slaty-black wings, white underparts**, grey legs | None notable (no arrows or overlays on this photo) |
| adult (alt) | [iNat photo 325795028](https://www.inaturalist.org/photos/325795028) (obs [186427864](https://www.inaturalist.org/observations/186427864), 4 agreements) | Griha Hasanov | CC BY 4.0 | Sri Lanka (place obscured) | High, viewed. Two adults on a dead snag, wings spread: **yellowish neck skin**, white belly, black wings | Two birds overlap |
| adult (alt 2) | [iNat photo 353099687](https://www.inaturalist.org/photos/353099687) (obs [200169519](https://www.inaturalist.org/observations/200169519), 4 agreements) | spacegecko | CC BY 4.0 | Sri Lanka (place obscured) | Medium, viewed. **Yellow neck**, bill, dark back | Legs hidden in grass |
Rejected: Ольга Бобровская 558177522 (small, in flight).

## 9. Eurasian Spoonbill (`slb-platalea-leucorodia`) — treat as sensitive (small breeding colonies)
Plumages: **non-breeding**, **breeding** (yellow breast patch), **juvenile** (pink bill).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| non-breeding | [iNat photo 262354321](https://www.inaturalist.org/photos/262354321) (obs [152002740](https://www.inaturalist.org/observations/152002740), 5 agreements) | avocat | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | High, viewed. **Black spatulate bill with yellow tip, all-white plumage, black legs**, no breast patch | Grass around the legs |
| non-breeding (alt) | [iNat photo 348184352](https://www.inaturalist.org/photos/348184352) (obs [197660296](https://www.inaturalist.org/observations/197660296), 5 agreements) | spacegecko | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | High, viewed. Wading with bill open, yellow chin skin, black legs | Out-of-focus leaves at left |
| breeding | [iNat photo 676390186](https://www.inaturalist.org/photos/676390186) (obs [370253054](https://www.inaturalist.org/observations/370253054), 2 agreements) | ssrikumar | CC0 1.0 | Sri Lanka (arid north coast; finer place withheld; 2 April) | Medium, viewed. **Ochre-yellow breast band, yellow throat skin**, short crest | Soft (heavy crop); check the full-size file for a watermark |
| juvenile | [iNat photo 488739502](https://www.inaturalist.org/photos/488739502) (obs [271703175](https://www.inaturalist.org/observations/271703175), 2 agreements) | swanand kesari | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld; 11 April) | High, viewed. **Pale pink-orange bill**, dark wing tips, feeding | Head down |
Not viewed: Christoph Moning 92416472 set, Judy Gallagher 747735059 (CC BY-SA).

## 10. Spot-billed Pelican (`slb-pelecanus-philippensis`) — treat as sensitive (NT colonial tree nester)
Plumages: **adult**, **immature**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 349440374](https://www.inaturalist.org/photos/349440374) (obs [198282431](https://www.inaturalist.org/observations/198282431), 4 agreements; also on Commons as "Pelecanus philippensis 349440374.jpg", 2048×1365) | spacegecko | CC BY 4.0 | Sri Lanka (place obscured on iNat) | High, viewed. Swimming close: **grey crest, spotted pinkish bill and pouch**, pale grey-white body, dark flight feathers | Background boat blurred |
| adult (alt) | [iNat photo 92422270](https://www.inaturalist.org/photos/92422270) (obs [57915516](https://www.inaturalist.org/observations/57915516), 5 agreements) | Christoph Moning | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Medium-high, viewed. Swimming among grass, crest and bill | Spots hard to see at this size |
| immature | [Commons "Spot-billed Pelican by Tisha Mukherjee 01.jpg"](https://commons.wikimedia.org/wiki/File:Spot-billed_Pelican_by_Tisha_Mukherjee_01.jpg) (5034×3356) | Tisha Mukherjee | CC BY-SA 4.0 | Kaziranga NP, Assam, India (19 March) | High, viewed. Two birds swimming: front one **brownish-grey immature** with scaly brown wings; rear one older | Not Sri Lanka |
| flight (alt) | [iNat photo 31724207](https://www.inaturalist.org/photos/31724207) (obs [20549822](https://www.inaturalist.org/observations/20549822), 4 agreements) | Matthew Blissett | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Low, viewed. Two in flight, dark flight feathers | Soft |
Rejected: Vsevolod Rudyi 29130192 (a buffalo dominates; pelican tiny); scott edmunds CC0 334940455 (distant); P S Aravind Pulicat file (distant); J.M. Garg files (watermark policy; one with nesting material).

## 11. Great Cormorant (`slb-phalacrocorax-carbo`)
Plumages: **adult** (breeding white patches), **juvenile**. Only 16 open SL records; none shows a clear perched adult.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [Commons "Great Cormorant Panting Tree Kabini Apr22 D72 23583.jpg"](https://commons.wikimedia.org/wiki/File:Great_Cormorant_Panting_Tree_Kabini_Apr22_D72_23583.jpg) (2068×3102) | Timothy A. Gonsalves | CC BY-SA 4.0 | Kabini, Karnataka, India (April) | High, viewed. Perched on a snag: **large, glossy black, yellow gular skin edged white**, heavy hooked bill | Not Sri Lanka; bill open (panting) |
| adult breeding (flight) | [Commons "Great cormorant 28012021.jpg"](https://commons.wikimedia.org/wiki/File:Great_cormorant_28012021.jpg) (4291×3499) | Rohit Sharma | CC BY-SA 4.0 | Keoladeo NP, Bharatpur, India (28 January) | High, viewed. Four in flight; two show **white thigh patches and white head plumes** | Not Sri Lanka; flight only |
| juvenile | [iNat photo 172043873](https://www.inaturalist.org/photos/172043873) (obs [102865730](https://www.inaturalist.org/observations/102865730), 3 agreements) | Ben Costamagna | CC BY 4.0 | Kandy, Sri Lanka (24 May) | Medium-high, viewed. Perched: **brown upperparts, whitish mottled belly**, yellow face | Leaves at the frame edge |
| juvenile (alt, comparison) | [Commons "Great cormorant (Phalacrocorax carbo) and Indian cormorant (Phalacrocorax fuscicollis).jpg"](https://commons.wikimedia.org/wiki/File:Great_cormorant_(Phalacrocorax_carbo)_and_Indian_cormorant_(Phalacrocorax_fuscicollis).jpg) (4959×2458) | Shino jacob koottanad | CC BY-SA 4.0 | Ponnani, Malappuram, Kerala, India | High, viewed. A juvenile Great Cormorant (**white breast, yellow gular**) beside four Indian Cormorants: shows the size and bill difference | Not Sri Lanka; GIMP "Public Domain" profile tag (Commons licence governs) |
Also viewed: William Stephens 62234769 (SL, head and neck only while swimming; a fallback). Rejected: avocat 262965994 (flight silhouette); jeanpaulboerekamps 111283420 (mixed flock, species per bird not clear); afsarnayakkan "Kattampally 2" (species not clear to me).

## 12. Indian Cormorant (`slb-phalacrocorax-fuscicollis`)
Plumages: **breeding** (glossy black, white ear tuft), **non-breeding** (browner, pale throat).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| breeding | [iNat photo 31963448](https://www.inaturalist.org/photos/31963448) (obs [20732574](https://www.inaturalist.org/observations/20732574), 4 agreements) | Matthew Blissett | CC BY 4.0 | Sri Lanka (wet mid-hill; finer place withheld) | Medium, viewed. Flight: **glossy black, small white tuft behind the eye**, slim bill | **Carrying a nest stick** (decision 5); flight only |
| non-breeding | [iNat photo 28655182](https://www.inaturalist.org/photos/28655182) (obs [18714001](https://www.inaturalist.org/observations/18714001), 3 agreements) | Thibaud Aronson | CC BY-SA 4.0 (confirm version) | Muthurajawela, Sri Lanka (4 January) | High, viewed. Perched on a stake: **slim bill, blue-green eye, yellow gular**, scaly brown back, mottled pale underparts | May be a first-year bird (heavily mottled) |
| non-breeding (alt) | [Commons "Indian Cormorant by Tisha Mukherjee 01.jpg"](https://commons.wikimedia.org/wiki/File:Indian_Cormorant_by_Tisha_Mukherjee_01.jpg) (3729×2486) | Tisha Mukherjee | CC BY-SA 4.0 | Purbasthali, West Bengal, India (11 June) | Medium-high, viewed. Swimming close: **green eye, slender bill**, dark head and neck | Not Sri Lanka; head and neck only |
Rejected: Eamon Corbett 113142707 (perched black cormorant; short bill and rounded head look like Little Cormorant to me); Timothy A. Gonsalves Kabini files (nest); Rohit Sharma Keoladeo swimming bird (not clearly breeding).

## 13. Oriental Darter (`slb-anhinga-melanogaster`) — treat as sensitive (nests in mixed heronries)
Plumages: **male**, **female**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| male | [Commons "Oriental darter (Anhinga melanogaster), male in Guwahati, Assam DSC 2526.jpg"](https://commons.wikimedia.org/wiki/File:Oriental_darter_(Anhinga_melanogaster),_male_in_Guwahati,_Assam_DSC_2526.jpg) (3909×4885) | JyotiPN | CC BY-SA 4.0 | Guwahati, Assam, India | High, viewed. Perched on a pole: **brown snake-like neck with white stripe, black body, silvery-white wing streaks**, dagger bill | Not Sri Lanka |
| male (SL alt) | [iNat photo 62657333](https://www.inaturalist.org/photos/62657333) (obs [39488286](https://www.inaturalist.org/observations/39488286), 6 agreements) | William Stephens | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Medium-high, viewed. Wing-drying pose: black body, streaked wings, brown neck | Back view; head small |
| female | [iNat photo 113031663](https://www.inaturalist.org/photos/113031663) (obs [69637085](https://www.inaturalist.org/observations/69637085), 5 agreements) | Eamon Corbett | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Medium-high, viewed. **Paler buff-brown head and neck with pale throat**, dark wings with silver streaks, beside a Black-winged Stilt | Very pale neck: could be a young bird; check |
Rejected: avocat 262354350 (preening, partly hidden); spacegecko 348183476 (distant).

## 14. Cinnamon Bittern (`slb-botaurus-cinnamomeus`)
Plumages: **male**, **female**. **No open-licence SL photo** (decision 3).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| male | [Commons "Cinnamon Bittern Botaurus cinnamomeus best DSCN7105 (10).jpg"](https://commons.wikimedia.org/wiki/File:Cinnamon_Bittern_Botaurus_cinnamomeus_best_DSCN7105_(10).jpg) (4608×3456) | Dr. Raju Kasambe | CC BY 4.0 | Not stated (India; owner check) | High, viewed. **Uniform rich cinnamon upperparts**, buff underparts, yellow bill, in short grass | Place not stated; body partly in grass |
| female | [Commons "Cinnamon bittern (Botaurus cinnamomeus) female in flight Prek Toal.jpg"](https://commons.wikimedia.org/wiki/File:Cinnamon_bittern_(Botaurus_cinnamomeus)_female_in_flight_Prek_Toal.jpg) (4481×2987) | Charles J. Sharp | CC BY-SA 4.0 | Prek Toal, Cambodia | Medium-high, viewed. Flight: **rufous wings, darker brown back, streaked neck** | Not South Asia; EXIF contact details |
| female (alt) | [Commons "Cinnamon Bittern (Ixobrychus cinnamomeus) (20086431543).jpg"](https://commons.wikimedia.org/wiki/File:Cinnamon_Bittern_(Ixobrychus_cinnamomeus)_(20086431543).jpg) (3152×2080) | Bernard DUPONT | CC BY-SA 2.0 | Keoladeo NP, Bharatpur, India | Medium, viewed. Perched: brown, streaked foreneck | Branches across the bird; sex label not given by the uploader |
Rejected: Imran Shah files (watermark); afsarnayakkan "Cinnamon bittern 2" (flight bird with darker flight feathers; ID not clear to me); Dr. Raju Kasambe "immature DSCN7150 (9)" (bird small in grass).

## 15. Yellow Bittern (`slb-botaurus-sinensis`)
Plumages: **male**, **female** (juvenile optional).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| male | [iNat photo 92418090](https://www.inaturalist.org/photos/92418090) (obs [57913372](https://www.inaturalist.org/observations/57913372), 4 agreements) | Christoph Moning | CC BY 4.0 | Hambantota, Sri Lanka (23 January) | Medium-high, viewed. **Plain buff-brown back, dark crown, pale buff underparts**, yellow legs | Grass in front |
| female | [iNat photo 62662456](https://www.inaturalist.org/photos/62662456) (obs [39490976](https://www.inaturalist.org/observations/39490976), 6 agreements) | William Stephens | CC BY 4.0 | Ambalanthota, Hambantota, Sri Lanka | High, viewed. **Brown-streaked foreneck**, brown crown, buff wing coverts, upright pose | A grass blade crosses the frame |
| female / juvenile (alt) | [iNat photo 62657310](https://www.inaturalist.org/photos/62657310) (obs [39488282](https://www.inaturalist.org/observations/39488282), 6 agreements) | William Stephens | CC BY 4.0 | Hambantota, Sri Lanka | High, viewed. **Heavily streaked back and neck** (young bird or female), with a dragonfly | Head down |
| flight | [iNat photo 328554788](https://www.inaturalist.org/photos/328554788) (obs [187821605](https://www.inaturalist.org/observations/187821605), 5 agreements) | Griha Hasanov | CC BY 4.0 | Kalladi, Sri Lanka (19 September) | Medium-high, viewed. **Black flight feathers against buff coverts** (the flight mark) | Sex not clear; blurred background |
Not used: avocat 260943053 (streaked rufous bird; could be confused with a female Cinnamon Bittern in a guide).

## 16. Black-crowned Night-heron (`slb-nycticorax-nycticorax`) — treat as sensitive (day roosts and colonies; "consider")
Plumages: **adult**, **juvenile**. I avoided the many Kandy-town roost records (decision 5).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 31966358](https://www.inaturalist.org/photos/31966358) (obs [20733758](https://www.inaturalist.org/observations/20733758), 3 agreements) | Matthew Blissett | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Medium-high, viewed. Perched front-on: **black crown, red eye, white face and underparts, grey wings**, yellow legs | Back not visible; foliage |
| adult (alt) | [iNat photo 92419006](https://www.inaturalist.org/photos/92419006) (obs [57915470](https://www.inaturalist.org/observations/57915470), 3 agreements) | Christoph Moning | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Medium, viewed. Adult with black back, plus a grey-brown immature in the same tree | Daytime perch (keep zone level) |
| juvenile | [Commons "Black-crowned Night Heron Nycticorax nycticorax juvenile by Dr. Raju Kasambe DSCN3837 (5).jpg"](https://commons.wikimedia.org/wiki/File:Black-crowned_Night_Heron_Nycticorax_nycticorax_juvenile_by_Dr._Raju_Kasambe_DSCN3837_(5).jpg) (4390×2940) | Dr. Raju Kasambe | CC BY-SA 4.0 | Thane district, Maharashtra, India | High, viewed. Close: **brown with white-spotted wings, streaked neck, orange eye**, yellow-green bill | Not Sri Lanka; dark background |
| juvenile (SL, flight) | [iNat photo 327703104](https://www.inaturalist.org/photos/327703104) (obs [187393771](https://www.inaturalist.org/observations/187393771), 3 agreements) | Griha Hasanov | CC BY 4.0 | Sri Lanka (finer place withheld) | Medium-high, viewed. Flight: streaked brown-grey young bird | Flight only |
Not used: J.M. Garg files (watermark policy).

## 17. Black Bittern (`slb-botaurus-flavicollis`)
Plumages: **male**, **female**. Secretive; only 8 open SL records, most distant.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| male | [Commons "Black Bittern (Dupetor flavicollis).jpg"](https://commons.wikimedia.org/wiki/File:Black_Bittern_(Dupetor_flavicollis).jpg) (800×640) | Lip Kee Yap | CC BY-SA 2.0 | Ranweli, Waikkal, Sri Lanka | High, viewed. **Slaty-black upperparts, buff-yellow neck stripe**, streaked throat, long dagger bill | **800 px only**; twigs in front |
| male (SL alt) | [iNat photo 92263568](https://www.inaturalist.org/photos/92263568) (obs [57821610](https://www.inaturalist.org/observations/57821610), 3 agreements) | Christoph Moning | CC BY 4.0 | Kumaragewatta, Sri Lanka (28 January) | Medium, viewed. Perched in forest: dark slate back, **yellow neck stripe** | Bird small; leaves in front |
| male (alt 2) | [Commons "Black bittern in its habitat.jpg"](https://commons.wikimedia.org/wiki/File:Black_bittern_in_its_habitat.jpg) (5184×3888) | Jishnu Narayanan | CC BY-SA 4.0 | Ernakulam district, Kerala, India | Medium-high, viewed. Standing in water: black, yellow neck stripe, streaked breast | Not Sri Lanka; soft green haze |
| female | [Commons "Black Bittern, female, Lumbini, Nepal.jpg"](https://commons.wikimedia.org/wiki/File:Black_Bittern,_female,_Lumbini,_Nepal.jpg) (4644×3094) | Paladitya | CC BY-SA 4.0 | Lumbini, Nepal | High, viewed. Wading: **dark brown upperparts, yellow neck stripe, rufous-streaked foreneck** | Not Sri Lanka (South Asia) |
Rejected: Imran Shah files (watermark); J.M. Garg files (watermark policy); Aleksandr Gromov 567017169 (silhouette); Vsevolod Rudyi 520326006 (distant flight); Tero Linjama 467611030 (flight, small); Dr. Raju Kasambe Thane file (distant flight).

## 18. Little Heron (`slb-butorides-atricapilla`) — South Asian photos only
Plumages: **adult**, **juvenile**. The SL photos **support the traits doubt**: adults have a **grey neck and underparts**, not chestnut. iNat lists these under *Butorides atricapilla*.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 379034920](https://www.inaturalist.org/photos/379034920) (obs [214440342](https://www.inaturalist.org/observations/214440342), 6 agreements) | Edmundas Greimas | CC BY 4.0 | Hambantota, Sri Lanka (10 April) | High, viewed. On a rock by the sea: **black cap, grey neck and underparts, dark greenish-grey back**, yellow legs | Bird mid-frame (crop) |
| adult (alt) | [iNat photo 348184686](https://www.inaturalist.org/photos/348184686) (obs [197660298](https://www.inaturalist.org/observations/197660298), 5 agreements) | spacegecko | CC BY 4.0 | Hambantota, Sri Lanka | Medium-high, viewed. Wading: dark cap, **pale-edged grey wing feathers**, yellow legs | Rear three-quarter view |
| juvenile | [iNat photo 107906268](https://www.inaturalist.org/photos/107906268) (obs [66874584](https://www.inaturalist.org/observations/66874584), 2 agreements; iNat annotation: juvenile) | Andrew Simon | CC BY 4.0 | Wattala, Sri Lanka (7 October) | Medium-high, viewed. Perched: **streaked brown-grey underparts, pale-spotted wing coverts**, dark cap, yellow legs | Foliage behind |
| juvenile (alt) | [iNat photo 62657690](https://www.inaturalist.org/photos/62657690) (obs [39488352](https://www.inaturalist.org/observations/39488352), 4 agreements) | William Stephens | CC BY 4.0 | Tangalle, Hambantota, Sri Lanka | Low-medium, viewed. Upright young bird: streaked neck with a pale throat stripe | Unusual stretched pose may confuse users |
Not used: wilmotsenaratne CC0 record.

## 19. Grey Heron (`slb-ardea-cinerea`)
Plumages: **adult**, **juvenile**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 260943010](https://www.inaturalist.org/photos/260943010) (obs [151253792](https://www.inaturalist.org/observations/151253792), 5 agreements) | avocat | CC BY 4.0 | Hambantota, Sri Lanka (23 January) | High, viewed. **Black eye stripe and plumes, white head and neck with black streaks, grey back**, yellow-orange bill | Body partly in vegetation |
| adult (alt) | [iNat photo 259935166](https://www.inaturalist.org/photos/259935166) (obs [150714670](https://www.inaturalist.org/observations/150714670), 5 agreements) | avocat | CC BY 4.0 | Yala, Hambantota, Sri Lanka (22 January) | Medium, viewed. Standing by water: **black shoulder patch**, white neck | Blurred foreground branch |
| juvenile | [iNat photo 62657416](https://www.inaturalist.org/photos/62657416) (obs [39488308](https://www.inaturalist.org/observations/39488308), 4 agreements) | William Stephens | CC BY 4.0 | Hambantota, Sri Lanka | High, viewed. Young bird: **grey crown without black plumes, duller grey neck**, beside a Painted Stork (size comparison) | Second species in frame |
Rejected: spacegecko 349440750 (boat with large painted text in frame).

## 20. Purple Heron (`slb-ardea-purpurea`)
Plumages: **adult**, **juvenile**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 328540526](https://www.inaturalist.org/photos/328540526) (obs [187815954](https://www.inaturalist.org/observations/187815954), 6 agreements) | Griha Hasanov | CC BY 4.0 | Ruhunupura, Hambantota, Sri Lanka (28 September) | High, viewed. **Rufous neck with black stripes, dark grey-purple back**, chestnut belly | None notable |
| adult (alt) | [iNat photo 378842543](https://www.inaturalist.org/photos/378842543) (obs [214334744](https://www.inaturalist.org/observations/214334744), 4 agreements) | Edmundas Greimas | CC BY 4.0 | Hambantota, Sri Lanka (10 April) | Medium-high, viewed. Full side view at the water's edge, striped neck | Paler, greyer tone |
| juvenile | [Commons "Purple heron (Ardea purpurea) in paddy field.jpg"](https://commons.wikimedia.org/wiki/File:Purple_heron_(Ardea_purpurea)_in_paddy_field.jpg) (1877×2548) | Shino jacob koottanad | CC BY-SA 4.0 | Not stated (Kerala, India?; owner check) | High, viewed. **Brown back with buff-fringed coverts, plain buff-rufous neck** (no bold stripes), in a paddy | Place not stated; GIMP "Public Domain" profile tag |
| juvenile (alt) | [Commons "Purple Heron ,Ardea purpurea.jpg"](https://commons.wikimedia.org/wiki/File:Purple_Heron_,Ardea_purpurea.jpg) (2121×2942) | Shino jacob koottanad | CC BY-SA 4.0 | Not stated | Medium, viewed. Pale young bird in paddy, buff neck | Place not stated; an egret blurred behind |
Not used: J.M. Garg immature files (watermark policy).

## 21. Little Egret (`slb-egretta-garzetta`)
Plumages: **non-breeding**, **breeding** (nape plumes; colours unchanged, blank key).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| non-breeding | [iNat photo 62170491](https://www.inaturalist.org/photos/62170491) (obs [39206866](https://www.inaturalist.org/observations/39206866)) | William Stephens | CC BY 4.0 | Karuwalagaswewa, Puttalam, Sri Lanka | High, viewed. Feeding among lilies: **fine black bill, black legs**, all-white, slim | 1 agreement (ID is clear); yellow feet just visible |
| breeding | [iNat photo 379225028](https://www.inaturalist.org/photos/379225028) (obs [214539526](https://www.inaturalist.org/observations/214539526), 5 agreements) | Edmundas Greimas | CC BY 4.0 | Hambantota, Sri Lanka (10 April) | High, viewed. Walking: **two long nape plumes, bright yellow feet**, black legs and bill | None notable |
| comparison | [iNat photo 410145865](https://www.inaturalist.org/photos/410145865) (obs [230959589](https://www.inaturalist.org/observations/230959589), 5 agreements) | Tom Heijnen | CC BY 4.0 | Talaimannar, Mannar, Sri Lanka | Medium, viewed. Beach flock of **Little and Great Egrets together** (size and bill colour) | Busy; a dog and a crow in frame |
Rejected: spacegecko 348177262 (small in frame); Andrew Simon 108500343 (flight, feet dark in shade).

## 22. Medium Egret (`slb-ardea-intermedia`)
Plumages: **non-breeding**, **breeding**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| non-breeding | [iNat photo 62231222](https://www.inaturalist.org/photos/62231222) (obs [39241200](https://www.inaturalist.org/observations/39241200), 2 agreements) | William Stephens | CC BY 4.0 | Karuwalagaswewa, Puttalam, Sri Lanka | Medium-high, viewed. Among water lilies: **short yellow bill with dark tip, rounded head**, S-neck | Legs hidden; gape line not visible |
| non-breeding (alt) | [iNat photo 8759836](https://www.inaturalist.org/photos/8759836) (obs [6870401](https://www.inaturalist.org/observations/6870401), 3 agreements) | Jacky Judas | CC BY 4.0 | Moneragala, Sri Lanka (24 June) | Medium, viewed. Wading on mud: **yellow bill, black legs**, full bird | Soft |
| breeding | [iNat photo 488740347](https://www.inaturalist.org/photos/488740347) (obs [271703353](https://www.inaturalist.org/observations/271703353), 2 agreements) | swanand kesari | CC BY 4.0 | Yala NP, Sri Lanka (11 April) | Low-medium, viewed. Perched in a bush with **fluffy back plumes** | Bill still yellow; legs hidden; soft |
Rejected: Tisha Mukherjee "Medium Egret 01" (an Eastern Cattle Egret) and "Medium Egret in Bhigwan August 2025 01" (looks like a Little Egret) (decision 6).

## 23. Great Egret (`slb-ardea-alba`)
Plumages: **non-breeding**, **breeding**. See decision 10 on *modesta*.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| non-breeding | [iNat photo 92410820](https://www.inaturalist.org/photos/92410820) (obs [57908691](https://www.inaturalist.org/observations/57908691), 4 agreements) | Christoph Moning | CC BY 4.0 | Bundala, Sri Lanka (23 January) | Medium-high, viewed. Four large egrets: **long yellow bill, long kinked neck**, dark legs | Several birds; check each is Great |
| non-breeding (ID detail) | [Commons "Great Egret by Tisha Mukherjee 01.jpg"](https://commons.wikimedia.org/wiki/File:Great_Egret_by_Tisha_Mukherjee_01.jpg) (3043×2029) | Tisha Mukherjee | CC BY-SA 4.0 | Sundarbans NP, West Bengal, India (24 November) | High, viewed. Close head with a fish: **gape line running behind the eye** (the mark that separates it from Medium Egret) | Not Sri Lanka; head and neck only |
| non-breeding (alt) | [iNat photo 31966350](https://www.inaturalist.org/photos/31966350) (obs [20733757](https://www.inaturalist.org/observations/20733757), 6 agreements) | Matthew Blissett | CC BY 4.0 | Anuradhapura, Sri Lanka (15 February) | Medium, viewed. Upright: long yellow bill, long neck | Low light |
| breeding | **none found** | – | – | – | – | Gap: needs black bill, green lores and back plumes |
Rejected: swanand kesari 488739504 (distant). Not used: *modesta* files from Bali, Taiwan, Japan and Australia (not South Asia).
