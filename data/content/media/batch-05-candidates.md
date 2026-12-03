# Batch 5 photo candidates (M8, spec 006)

Status: **approved by the owner on 2026-12-03** (drafted 2026-12-03). No images were downloaded into the repo, no `.webp` files were created and `licences.csv` was not edited. The owner reviews every candidate before any row is added.

Species: the 30 batch-5 species (plates 20 to 24: sea-eagles, serpent-eagle, harriers, falcons, kites, Osprey, accipiters, hawk-eagles, owls, frogmouth, nightjars), taken from `traits-plan.csv` (batch 5) and the plumage lists in `traits-batch-5-review.md` (section 2), with colour keys from `traits.csv`. Three are on `sensitive-species.csv` (**Legge's Hawk-eagle, Serendib Scops-owl, Spot-bellied Eagle-owl**). The traits summary proposes four more to add (**Sri Lanka Frogmouth, Chestnut-backed Owlet, Rufous-bellied Eagle, Grey-headed Fish-eagle**) and three to consider (**Peregrine Falcon, Brown Wood-owl, Brown Fish-owl**). All ten are treated as sensitive here: Sri Lankan photos are credited at zone level only. The summary also proposes a general rule that no credit names a raptor or owl nest or roost, so I credit **every owl** (and the Frogmouth) at zone level too, because owl photos are almost always taken at day roosts or regular night perches. Diurnal raptors that are not sensitive keep the place stated on iNat (park or district). No proposed photo shows a nest, egg or chick.

How these were checked (same practice as batches 1 to 4):
- **Licence and author.** Read from the iNaturalist API (`photos.license_code`, `photos.attribution`, `user.login`, `user.name`) or the Wikimedia Commons API (`extmetadata`: Artist, LicenseShortName, ImageDescription), which is the metadata of the file page itself. Re-check the file page at ingest time.
- **Visual review.** I looked at a 500 px preview of every candidate marked "viewed". ID and plumage come from field marks in the image, backed by research grade and agreement count on iNat. Rows marked "not viewed" are fallbacks only (there are none in this batch).
- **Rejected.** Watermarked images, wrong-plumage labels, doubtful raptor IDs, nest scenes and birds too small, too dark or too soft to show the marks.
- **Pixel size.** iNat originals were not measured (the API returns no dimensions). Many are ≤ 2048 px.
- **Plumage order.** Migrants (harriers, Osprey): as keyed in the traits sheet (harriers female or juvenile first, then male). Residents: adult first.
- **Licence URLs.** CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/ · CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ · CC BY-SA 4.0: https://creativecommons.org/licenses/by-sa/4.0/ · CC BY-SA 3.0: https://creativecommons.org/licenses/by-sa/3.0/ · CC BY 2.0: https://creativecommons.org/licenses/by/2.0/ (iNat "cc-by" / "cc-by-sa": confirm the version on the photo page).
- **iNat taxon names.** All 30 names resolved on iNat as written in the workbook (`Icthyophaga`, `Tachyspiza virgata`, `Lophospiza trivirgata`, `Ketupa`, `Tyto javanica`, `Nisaetus kelaarti`). iNat's *Nisaetus kelaarti* (taxon 339591) includes Western Ghats birds; `taxon_name=Nisaetus nipalensis` returns nothing for Sri Lanka.

Confidence: **High** = diagnostic marks clearly visible; **Medium** = correct, but a mark is hidden or there is a quality issue; **Low** = fallback only.

## Summary

| # | Species | Plumages | Candidates found (viewed) | Gaps / weak |
|---|---|---|---|---|
| 1 | White-bellied Sea-eagle | adult, juvenile | adult 3 (SL), immature 2 (SL) | – |
| 2 | Grey-headed Fish-eagle (sensitive) | adult, juvenile | adult 2 (SL), juvenile 2 (SL) | – |
| 3 | Crested Serpent-eagle | adult, juvenile | adult 3 (SL), juvenile 2 (SL) | Juveniles soft or dim |
| 4 | Rufous-bellied Eagle (sensitive) | adult, juvenile | adult 3 (SL), juvenile 2 (India) | No SL juvenile |
| 5 | Western Marsh-harrier | female/juvenile, male | female 2, male 1 (all India) | **No open SL record**; **juvenile: none**; male small in frame |
| 6 | Montagu's Harrier | female, juvenile, male | male 1, female 2, juvenile 1 (all India) | **No open SL record**; ringtails ID-conditional |
| 7 | Common Kestrel | male, female | male 1 (India), female 1 (SL) | Female small in frame |
| 8 | Black-winged Kite | adult, juvenile | adult 1, juvenile 1 (SL) | Adult soft |
| 9 | Peregrine Falcon (sensitive) | adult Shaheen, adult *calidus*, juvenile | Shaheen 2, pale-bellied adult 1, juvenile 1 (all SL) | *calidus* not confirmed |
| 10 | Osprey | adult, juvenile | adult 2 (SL) | **Juvenile: none** |
| 11 | Black Kite | adult (*govinda*), juvenile | adult 2 (India, *govinda* on iNat) | **No usable SL photo**; **juvenile: none** |
| 12 | Besra | male, female, juvenile | juvenile 2 (India; SL low) | **Male and female: none**; juvenile conditional |
| 13 | Crested Goshawk | adult, juvenile | adult 3 (India x2; SL low) | **Juvenile: none**; no good SL photo |
| 14 | Black Eagle | adult (in flight) | 2 (SL) | – |
| 15 | Changeable Hawk-eagle | adult, juvenile | adult 3 (SL), juvenile 1 (SL) | Juvenile single candidate |
| 16 | Legge's Hawk-eagle (sensitive) | adult, juvenile | adult 3 (India) + 1 SL low | **Juvenile: none**; no good SL photo |
| 17 | Jungle Owlet | adult | 2 (SL) | – |
| 18 | Indian Scops-owl | adult | 2 (SL) | Flash; alt half-hidden |
| 19 | Oriental Scops-owl | rufous morph, grey morph | grey 2 (SL *leggei*; India), rufous 1 (India, low) | **Rufous morph weak**; no SL rufous |
| 20 | Chestnut-backed Owlet (E, sensitive) | adult | 2 (SL) | – |
| 21 | Serendib Scops-owl (E, sensitive) | adult | 3 (SL) | – |
| 22 | Brown Boobook | adult | 1 (SL) | Single candidate, partly hidden |
| 23 | Sri Lanka Frogmouth (sensitive) | male, female | male 2, female 2 (all SL) | – |
| 24 | Eastern Barn Owl | adult | 2 (SL) | Night photos only |
| 25 | Brown Wood-owl (sensitive) | adult | 2 (SL) | Both partly hidden or dark |
| 26 | Spot-bellied Eagle-owl (sensitive) | adult (juvenile optional) | adult 1, immature 1 (SL) | Adult single candidate |
| 27 | Brown Fish-owl (sensitive) | adult | 3 (SL) | – |
| 28 | Indian Nightjar | male, female | 2 (SL), sex not shown | **Weak**: sexes not separable in the photos |
| 29 | Jerdon's Nightjar | male, female | male 3 (SL low; India x2) | **Female: none**; IDs need expert check |
| 30 | Jungle Nightjar | male, female | 2 (India), sex not shown | **No usable SL photo**; sexes not separable |

Totals: 30 species, 30 with at least one viewed candidate. **8 plumage gaps** with no candidate (Marsh-harrier juvenile, Osprey juvenile, Black Kite juvenile, Besra male, Besra female, Crested Goshawk juvenile, Legge's Hawk-eagle juvenile, Jerdon's Nightjar female). **Weak or conditional fills**: Montagu's female and juvenile (ringtail ID), Besra juvenile, Oriental Scops-owl rufous morph, all three nightjars (sex not shown; IDs to check), Peregrine *calidus*, Brown Boobook (single), Brown Wood-owl. No CC BY-NC candidate is proposed. Both endemics (Chestnut-backed Owlet, Serendib Scops-owl) have Sri Lankan photos only. 17 species have a Sri Lankan main photo for every keyed plumage (Sea-eagle, Fish-eagle, Serpent-eagle, Black-winged Kite, Peregrine, Black Eagle, Changeable Hawk-eagle, Jungle Owlet, Indian Scops-owl, Chestnut-backed Owlet, Serendib Scops-owl, Boobook, Frogmouth, Barn Owl, Wood-owl, Eagle-owl, Fish-owl); for Peregrine the *calidus* plumage is conditional.

## Gaps and owner decisions

1. **No acceptable candidate (8 plumages):**
   - Western Marsh-harrier **juvenile** (dark chocolate-brown with a cream or rufous crown, no pale leading edge). The female photos are close but not the same plumage.
   - Osprey **juvenile** (pale-scaled upperparts). No open juvenile-annotated record in India; the SL photos are adults or too soft to age.
   - Black Kite **juvenile** (pale-streaked head and underparts). All open SL Black Kite records are unusable (see 5).
   - Besra **male** and **female**. The only open SL records are juveniles or doubtful; Commons files are from Taiwan (*fuscipectus*), Pakistan (Imran Shah, watermark) or mislabelled (see 6).
   - Crested Goshawk **juvenile** (streaked buff underparts). SL juvenile-annotated record (galewski 104463244) is a distant flight shot that I cannot age.
   - Legge's Hawk-eagle **juvenile** (white head and underparts). None found in SL or India.
   - Jerdon's Nightjar **female**.
   Next steps for all: check CC BY-NC SL records (owner allows NC with the "replace before launch" flag) or ask Sri Lankan photographers. Besra and Legge's need a careful ID check whoever supplies them.
2. **No open-licence Sri Lankan record at all:** both harriers (iNat returns 0 open SL records for *Circus aeruginosus* and *C. pygargus*; the only open SL *Circus* record is a Pallid Harrier) and Jungle Nightjar (one SL record, rejected, see 7). Indian photos are proposed for these.
3. **Weak or conditional fills to review first:**
   - Montagu's Harrier female and juvenile: each has only 1 iNat agreement, and **Montagu's vs Pallid ringtails** are hard. My reading: the two females show the dark cheek crescent and streaked underparts of Montagu's; the juvenile has unstreaked rufous underparts without a dark neck boa (Pallid juveniles show a pale collar and dark boa). Please have a raptor specialist confirm before use.
   - Besra juvenile (Kishore, Karnataka): bold drop-shaped breast spots and a strong throat stripe fit Besra, but juvenile Shikra is similar. The SL alternative (William Stephens, Ratnapura) is a juvenile accipiter I **cannot separate from juvenile Shikra** at 500 px; Low only.
   - Oriental Scops-owl rufous morph (Sushant More, Maharashtra): dark night photo; and Indian birds are not *leggei*.
   - Nightjars: in every perched photo the white wing and tail marks that separate males from females are hidden (except the Jerdon's tail spots). IDs of all SL nightjar records have 0 to 2 agreements. I list them, but an expert should confirm each species, and the app may need one "adult" photo per nightjar instead of male and female.
   - Peregrine "*calidus*" (Rosario Douglas, Colombo, 8 March): grey upperparts and pale, barred underparts fit a migrant, but I cannot tell *calidus* from *japonensis* or a pale bird at this size. Caption as "migrant (pale-bellied) Peregrine" unless confirmed.
4. **Sensitive locations (zone level only):** for the ten sensitive species and all owls, SL photos are credited at zone level ("dry lowland", "wet lowland", "wet mid-hill") or as "finer place withheld" where I am not sure of the zone. iNat already obscures the place for Rufous-bellied Eagle (3 records), Chestnut-backed Owlet and Serendib Scops-owl. **iNat does not obscure** the following records of listed or proposed sensitive species; their finer places must not be copied into credits:
   - Legge's Hawk-eagle: avocat 153010650 (open place in the wet lowlands).
   - Spot-bellied Eagle-owl: meegsc 302586727 and Pieter Prins 38686093 (both name a protected area).
   - Sri Lanka Frogmouth: all four candidates (each names a forest site; these are known day roosts).
   - Peregrine: Vsevolod Rudyi 259349654 (a well-known rock where Shaheens breed) and Sri Srikumar 383314661 (names a garden in the Uva hills).
   - Brown Wood-owl and Brown Fish-owl: all candidates name a town, garden or park.
   I suggest the owner decide the "add" and "consider" list in `sensitive-species.csv` (not edited here), and the general "no raptor or owl nest or roost" rule.
5. **Black Kite in Sri Lanka:** only 5 open SL records. Sri Srikumar 676333081 (Mannar, 1 April) shows a kite with a **dark ear patch**, which suggests the migrant black-eared *lineatus*, not resident *govinda*; Judy Gallagher 681294756 (Mannar) is a dark raptor on a post that I cannot confirm as Black Kite (it could be a juvenile Brahminy Kite); tetyanakuchma's two records are silhouettes. This fits the traits doubt that resident Black Kite is local and uncommon. The two Indian adults are filed under *Milvus migrans govinda* on iNat.
6. **Mislabelled or doubtful files (not used):**
   - Commons "Nisaetus kelaarti, Habarana, Sri Lanka.jpg" (Javahn19): no long crest, pale buff head, spotted buff underparts, and a dry-zone site. It looks like an **immature Changeable Hawk-eagle** to me, not Legge's.
   - Commons "Besra 02.jpg" (Vis M, CC0, Kottayam): pale grey upperparts, plain white underparts, no obvious throat stripe. It looks like a **Shikra** to me.
   - Commons "Besra (Accipiter virgatus). 23.jpg" (Creepanta / Shree Ram Khatri, Nepal category): finely barred brown underparts; I cannot exclude Shikra.
   - Commons "Accipiter virgatus.jpg" (Robert tdc): no place given and grey-barred underparts unlike South Asian *besra*; not used.
   - iNat Griha Hasanov 186891221 (Besra, Koppaveli, 1 agreement): a coastal dry-zone site and juvenile spotting that could be Shikra; not used.
   - iNat sturuss 253533387 (Jungle Nightjar, Hambantota, 1 agreement): a day-roosting nightjar in the dry south-east, outside the Jungle Nightjar's hill range. I think it is more likely Jerdon's; not used.
   - iNat aravinth6 87834463 (Indian Scops-owl): the bird is correct, but flash makes the eyes look **red**, which would mislead users; not used.
   - iNat annotations: Tero Linjama 260386966 and Jan Ebr & Ivana Ebrová 268919870 (Rufous-bellied Eagle) are annotated "juvenile", but both birds show a black hood and rufous belly, which look **adult** to me. I use them as adults.
   - iNat avocat 287692877 (Kestrel, Rajasthan) is annotated male but shows a brown, streaked female-type bird; not used for male.
7. **The CC0 accounts.** Batch 5 uses no **wilmotsenaratne** photo (watermark account; that account has records for most species here, including Legge's, Serendib and Rufous-bellied). It proposes two **ssrikumar** CC0 photos (Fish-eagle juvenile 701949555, Peregrine juvenile 701559769); both are per-photo CC0 on the API, and no watermark showed at 500 px; check the full-size files. Other CC0 photos proposed: Tero Linjama (Rufous-bellied adult, Wood-owl alt), Omar Haroon / ahmeddomarr (Rufous-bellied juvenile alt), Sushant More (Oriental Scops-owl rufous, Jerdon's alt). Attribution suggestion as before: "<name or login> (iNaturalist), CC0". No Imran Shah or J.M. Garg file is proposed.
8. **Licence or metadata notes:**
   - Mike Prince (Legge's alt): the EXIF carries "© Mike Prince"; the Commons licence (CC BY 2.0) governs. Credit "Mike Prince".
   - Yathin S Krishnappa (Legge's main) is only 870×1305 px; usable on a phone, flag if the app needs larger originals.
   - Several iNat users show only a login (avocat, desertnaturalist, spacegecko, melianie_max_and_asker, dhfischer, kalyanvarma); credit the login, as in earlier batches.
   - Jan Ebr & Ivana Ebrová (opisska): the API name contains "&amp;"; write "Jan Ebr & Ivana Ebrová" in credits.
9. **Split-sensitive taxa:**
   - Changeable Hawk-eagle: all photos are Sri Lankan crested birds; three of the four iNat records are filed as *N. c. ceylanensis*.
   - Eastern Barn Owl: both photos are Sri Lankan (iNat *Tyto javanica*), so not European *alba*.
   - Oriental Scops-owl: the SL grey bird is filed as *O. s. leggei*; the two Indian photos are not *leggei*.
   - Black Kite: Indian photos are filed as *govinda* on iNat; I did not confirm the subspecies myself.
   - Peregrine: the SL juvenile (383314661) and both Shaheen flight shots are filed as *F. p. peregrinator*; my plumage reading agrees (rufous underparts).
   - Legge's Hawk-eagle: main photos are from the Western Ghats (same species as treated by iNat, *N. kelaarti*); no clear open SL photo exists.
10. **Subspecies to confirm (I am not certain):** Crested Serpent-eagle *spilogaster* (several iNat records say so), Crested Goshawk (SL *layardi*? the Indian photos may be another race), Kestrel (resident *objurgatus*? the Karnataka male may be a migrant), Besra (*besra* in S India and SL?), Jungle Owlet, Indian Scops-owl, Boobook (*hirsuta*?), Brown Fish-owl, Brown Wood-owl, Jungle and Jerdon's Nightjars. Check against Avibase or the CBC list before recording any subspecies.
11. **Not Sri Lanka (allowed for non-endemics):** Rufous-bellied juvenile (both); both harriers (all); Kestrel male; Black Kite (both); Besra juvenile main; Crested Goshawk adult main and flight; Legge's adult (three); Oriental Scops-owl grey alt and rufous; Jerdon's Nightjar alts; Jungle Nightjar (both).
12. **Photos that support traits doubts:**
   - Western Marsh-harrier: the Indian adult male (Manoj Karingamadathil) has a **rufous-brown body with grey wings and tail**, which supports the doubt about the workbook's "pale grey" male.
   - Rufous-bellied Eagle: the adults look blackish above (hood and back), which supports the minor "dark brown above" doubt.
   - Peregrine: the SL juvenile Shaheen is streaked dark on rufous with a bluish cere; adults are rufous below. Rufous is the right third colour for the resident form (owner question 2 in the traits summary).

---

## 1. White-bellied Sea-eagle (`slb-icthyophaga-leucogaster`)
Plumages: **adult**, **juvenile/immature**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 324829199](https://www.inaturalist.org/photos/324829199) (obs [185938998](https://www.inaturalist.org/observations/185938998), 5 agreements) | Griha Hasanov | CC BY 4.0 | Koppaveli, Sri Lanka (7 September) | High, viewed. Flight against forest: **white head and body, grey upperwing coverts, black flight feathers**, white tail with grey base | Flight only |
| adult (perched) | [iNat photo 196988802](https://www.inaturalist.org/photos/196988802) (obs [116684252](https://www.inaturalist.org/observations/116684252), 5 agreements) | desertnaturalist | CC BY 4.0 | Yala NP, Hambantota, Sri Lanka (26 April) | Medium, viewed. Perched front-on on a snag: **white head and underparts, grey wings** | Soft; dawn light |
| adult (alt) | [iNat photo 62234732](https://www.inaturalist.org/photos/62234732) (obs [39243471](https://www.inaturalist.org/observations/39243471), 5 agreements) | William Stephens | CC BY 4.0 | Polonnaruwa, Sri Lanka (7 February) | Medium-high, viewed. Underside in flight: white body and coverts, **black flight feathers**, wedge-shaped white tail | Bird mid-size in frame |
| immature | [iNat photo 259778108](https://www.inaturalist.org/photos/259778108) (obs [150632425](https://www.inaturalist.org/observations/150632425), 4 agreements; iNat annotation: juvenile) | avocat | CC BY 4.0 | Yala, Hambantota, Sri Lanka (22 January) | High, viewed. Flight: **buff-white head and body, brown-mottled coverts, dark flight feathers, pale tail with dark band** | Grey sky; probably a second-year bird |
| immature (alt) | [iNat photo 256696323](https://www.inaturalist.org/photos/256696323) (obs [149005893](https://www.inaturalist.org/observations/149005893), 4 agreements; iNat annotation: juvenile) | avocat | CC BY 4.0 | Negombo, Sri Lanka (15 January) | Medium-high, viewed. Flight: **brown upperwing with pale bands, buff body**, a crow for scale | Crow in frame |
Rejected: Christoph Moning 92417487 (adult tiny among crows); Tom Heijnen 410145087 (immature distant over sea).

## 2. Grey-headed Fish-eagle (`slb-icthyophaga-ichthyaetus`) — treat as sensitive (NT; "add")
Plumages: **adult**, **juvenile**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 92421790](https://www.inaturalist.org/photos/92421790) (obs [57915509](https://www.inaturalist.org/observations/57915509), 5 agreements) | Christoph Moning | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | High, viewed. Perched against blue sky: **pale grey head, yellow eye, brown back**, hooked dark bill | Lower body hidden by twigs |
| adult (alt) | [iNat photo 325795578](https://www.inaturalist.org/photos/325795578) (obs [186428127](https://www.inaturalist.org/observations/186428127), 7 agreements) | Griha Hasanov | CC BY 4.0 | Sri Lanka (finer place withheld) | High, viewed. Full bird on a branch: **grey head and neck, grey-brown body**, white tail base just visible, pale legs | Belly and tail partly hidden |
| juvenile | [iNat photo 701949555](https://www.inaturalist.org/photos/701949555) (obs [383516910](https://www.inaturalist.org/observations/383516910), 3 agreements) | Sri Srikumar (ssrikumar) | CC0 1.0 | Sri Lanka (dry lowland; finer place withheld; 5 July) | High, viewed. Perched: **pale streaked head, dark eye, pale-fringed brown wing coverts** | CC0 account: check the full-size file for a watermark |
| juvenile (alt) | [iNat photo 403094510](https://www.inaturalist.org/photos/403094510) (obs [227235970](https://www.inaturalist.org/observations/227235970), 5 agreements) | spacegecko | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Medium, viewed. Front view: **streaked buff head and breast, white belly**, dark wings | Dusk light; bird small |
Not used: Johannes Schuster 66824273 (perched adult, but iris looks orange-brown; may be subadult); wilmotsenaratne CC0 records.

## 3. Crested Serpent-eagle (`slb-spilornis-cheela`)
Plumages: **adult**, **juvenile**. Several iNat records are filed as *S. c. spilogaster*.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 262736083](https://www.inaturalist.org/photos/262736083) (obs [152211800](https://www.inaturalist.org/observations/152211800), 4 agreements) | avocat | CC BY 4.0 | Moneragala, Sri Lanka (23 January) | High, viewed. Perched on a bare branch: **dark crown, yellow cere and eye, dark brown body with white spots below**, banded tail | Dusk sky |
| adult (alt) | [iNat photo 31966111](https://www.inaturalist.org/photos/31966111) (obs [20733720](https://www.inaturalist.org/observations/20733720), 4 agreements) | Matthew Blissett | CC BY 4.0 | Anuradhapura, Sri Lanka (15 February) | High, viewed. Calling: **bare yellow face, white-spotted brown belly**, yellow legs | Leaves in front |
| adult (alt 2) | [iNat photo 410158304](https://www.inaturalist.org/photos/410158304) (obs [230969677](https://www.inaturalist.org/observations/230969677), 5 agreements) | Tom Heijnen | CC BY 4.0 | Polonnaruwa, Sri Lanka (8 March) | Medium-high, viewed. On a palm frond: **yellow face skin**, brown body | Spots not visible; palm leaves in front |
| juvenile | [iNat photo 62546172](https://www.inaturalist.org/photos/62546172) (obs [39424827](https://www.inaturalist.org/observations/39424827), 4 agreements; iNat annotation: juvenile) | William Stephens | CC BY 4.0 | Medadumbara, Kandy, Sri Lanka (10 February) | Medium, viewed. **Pale buff head and underparts with dark streaks**, brown wings, banded tail | Branches across; slightly soft |
| juvenile (alt) | [iNat photo 589416152](https://www.inaturalist.org/photos/589416152) (obs [325537058](https://www.inaturalist.org/observations/325537058), 4 agreements; iNat annotation: juvenile) | Thuhiru S. Yapa | CC BY 4.0 | Thaldiyawala, Sri Lanka (24 August) | Low-medium, viewed. On a palm: **whitish head with dark eye-patch**, pale body | Dull light; bird small |
Rejected: William Stephens 63119786 (two birds, back view, soft).

## 4. Rufous-bellied Eagle (`slb-lophotriorchis-kienerii`) — treat as sensitive (NT; "add")
Plumages: **adult**, **juvenile** (pale, very different). iNat obscures the place for all 3 SL candidates. See decision 6 on the "juvenile" annotations.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 467601308](https://www.inaturalist.org/photos/467601308) (obs [260386966](https://www.inaturalist.org/observations/260386966), 2 agreements) | Tero Linjama | CC0 1.0 | Sri Lanka (place obscured) | High, viewed. Perched: **black hood, white throat and streaked breast, rufous belly and thighs**, blackish back | iNat annotation says juvenile (wrong, I think) |
| adult (alt) | [iNat photo 707175711](https://www.inaturalist.org/photos/707175711) (obs [386242039](https://www.inaturalist.org/observations/386242039), 3 agreements) | Judy Gallagher | CC BY-SA 4.0 (confirm version) | Sri Lanka (place obscured) | High, viewed. Side view: **black hood and short crest, white throat, blackish upperparts** | Rufous belly hardly visible |
| adult (flight) | [iNat photo 507456684](https://www.inaturalist.org/photos/507456684) (obs [268919870](https://www.inaturalist.org/observations/268919870), 3 agreements) | Jan Ebr & Ivana Ebrová | CC BY 4.0 | Sri Lanka (place obscured) | Medium-high, viewed. Underside: **white throat, rufous streaked body and underwing coverts**, barred flight feathers | iNat annotation says juvenile; looks adult or subadult to me |
| juvenile | [iNat photo 329390998](https://www.inaturalist.org/photos/329390998) (obs [188234141](https://www.inaturalist.org/observations/188234141), 3 agreements; annotation: juvenile) | Tejas M | CC BY 4.0 | Karnataka, India (place obscured) | High, viewed. Flight: **white underparts and underwing coverts, dark eye-mask**, grey-barred flight feathers | Not Sri Lanka |
| juvenile (alt) | [iNat photo 734300191](https://www.inaturalist.org/photos/734300191) (obs [400177606](https://www.inaturalist.org/observations/400177606), 2 agreements; annotation: juvenile) | Omar Haroon (ahmeddomarr) | CC0 1.0 | Kerala, India (place obscured) | High, viewed. Flight: **white below with dark mask**, barred tail | Not Sri Lanka |
Rejected: Griha Hasanov 330358570 and dhfischer 613055330 (tiny flight silhouettes); akshaysurendra 385137967 (distant).

## 5. Western Marsh-harrier (`slb-circus-aeruginosus`)
Plumages: **female/juvenile** first, **adult male**. Migrant. **No open SL record** (decision 2).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| female | [iNat photo 610154660](https://www.inaturalist.org/photos/610154660) (obs [335825018](https://www.inaturalist.org/observations/335825018), 5 agreements; annotation: female) | Tejas M | CC BY 4.0 | Bodidar, Gujarat, India (14 January) | High, viewed. Flight from below: **dark chocolate-brown body and wings, creamy crown and throat**, plain tail | Not Sri Lanka |
| female (alt) | [iNat photo 610153239](https://www.inaturalist.org/photos/610153239) (obs [335824331](https://www.inaturalist.org/observations/335824331), 3 agreements; annotation: female) | Tejas M | CC BY 4.0 | Chikhli, Gujarat, India (13 January) | High, viewed. Side-on flight: **dark brown with cream crown**, long wings | Not Sri Lanka |
| male | [iNat photo 70021105](https://www.inaturalist.org/photos/70021105) (obs [44164552](https://www.inaturalist.org/observations/44164552), 3 agreements; annotation: adult male) | Manoj Karingamadathil | CC BY-SA 4.0 (confirm version) | Thrissur, Kerala, India (7 January) | Medium, viewed. Quartering low: **rufous-brown body, grey wing panel and tail, black wing tips** (decision 12) | Not Sri Lanka; bird small in frame |
| juvenile | **none found** | – | – | – | – | Gap: dark brown with cream or rufous crown |
Rejected: meghaa 185190266 (distant); paalo121 260337465 (dark bird from below, age unclear); afsarnayakkan 282406588 (perched raptor with a white rump; ID not clear to me); gannu03 529271009 and christojo 65065120 (distant).

## 6. Montagu's Harrier (`slb-circus-pygargus`)
Plumages: **female**, **juvenile**, **adult male**. Migrant. **No open SL record** (decision 2). Ringtails are conditional (decision 3).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| female | [iNat photo 348945319](https://www.inaturalist.org/photos/348945319) (obs [198038779](https://www.inaturalist.org/observations/198038779), 1 agreement) | kalyanvarma | CC BY 4.0 | Velavadar, Gujarat, India (19 November) | Medium-high, viewed. On the ground: **brown upperparts, streaked buff underparts, pale face with dark cheek crescent**, yellow eye | Not Sri Lanka; **1 agreement; Pallid not excluded by me with certainty** |
| female (alt) | [iNat photo 459788419](https://www.inaturalist.org/photos/459788419) (obs [256442151](https://www.inaturalist.org/observations/256442151), 1 agreement) | Rohit Naniwadekar | CC BY 4.0 | Blackbuck NP, Velavadar, Gujarat, India (26 December) | Medium, viewed. On salt flat: **rufous-streaked breast**, brown back, barred tail | Not Sri Lanka; 1 agreement; could be a young bird |
| juvenile | [iNat photo 476354225](https://www.inaturalist.org/photos/476354225) (obs [265220671](https://www.inaturalist.org/observations/265220671), 1 agreement; annotation: juvenile) | Afsar Nayakkan | CC BY 4.0 | Madayipara, Kerala, India (10 December) | Medium, viewed. Flight: **plain rufous-buff underparts**, dark flight feathers, pale face; no dark neck boa | Not Sri Lanka; 1 agreement |
| male | [iNat photo 242363185](https://www.inaturalist.org/photos/242363185) (obs [141465951](https://www.inaturalist.org/observations/141465951), 3 agreements; annotation: adult male) | Tejas M | CC BY 4.0 | Baramati, Maharashtra, India (11 November) | High, viewed. Perched on rock: **grey head, breast and wings, black wing tips**, yellow eye, orange legs | Not Sri Lanka |
Rejected: gannu03 529254306 (male, small in flight); paulmathi 287064219 (perched far away); gannu03 other Little Rann records not viewed. The only open SL *Circus* record is a Pallid Harrier (terolinjama 250298164), not this species.

## 7. Common Kestrel (`slb-falco-tinnunculus`)
Plumages: **male**, **female**. Only 4 open SL records.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| male | [iNat photo 338211357](https://www.inaturalist.org/photos/338211357) (obs [192633451](https://www.inaturalist.org/observations/192633451), 3 agreements; annotation: male) | Tejas M | CC BY 4.0 | Madugundi, Karnataka, India (30 November) | High, viewed. Close flight: **grey head, rufous back, buff underparts with dark spots**, grey tail | Not Sri Lanka; subspecies unknown (decision 10) |
| female | [iNat photo 620148337](https://www.inaturalist.org/photos/620148337) (obs [340745761](https://www.inaturalist.org/observations/340745761), 1 agreement) | Lasse W. | CC BY 4.0 | Badulla, Sri Lanka (1 March) | Medium, viewed. On a conifer top: **rufous-brown, streaked underparts, brown head** | Bird small in frame; could be a young bird; 1 agreement |
Rejected: sturuss 449352173 (distant flight over forest); avocat 287692877 (labelled male, looks female-type; decision 6).

## 8. Black-winged Kite (`slb-elanus-caeruleus`)
Plumages: **adult**, **juvenile**. Only 11 open SL records.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 62231610](https://www.inaturalist.org/photos/62231610) (obs [39241250](https://www.inaturalist.org/observations/39241250), 3 agreements) | William Stephens | CC BY 4.0 | Karuwalagaswewa, Puttalam, Sri Lanka (5 February) | Medium, viewed. Perched front-on: **white underparts, grey back, black shoulder, red eye**, yellow feet | Soft at 500 px |
| juvenile | [iNat photo 258751271](https://www.inaturalist.org/photos/258751271) (obs [150099772](https://www.inaturalist.org/observations/150099772), 6 agreements; annotation: juvenile) | avocat | CC BY 4.0 | Nuwara Eliya, Sri Lanka (20 January) | High, viewed. Flight: **buff-washed breast, grey upperparts with pale feather tips**, black underside of primaries | Flight only |
Rejected: Johannes Schuster 66823865 (small, dull). Other SL records not viewed.

## 9. Peregrine Falcon (`slb-falco-peregrinus`) — treat as sensitive ("consider"; Shaheen eyries)
Plumages: **adult Shaheen**, **adult *calidus***, **juvenile**. Only 5 open SL records.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult (Shaheen) | [iNat photo 465538270](https://www.inaturalist.org/photos/465538270) (obs [259349654](https://www.inaturalist.org/observations/259349654), 2 agreements; filed as *peregrinator*) | Vsevolod Rudyi | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Medium-high, viewed. Flight past a rock face: **rufous underparts, black hood**, dark upperparts | Backlit; the site is a known eyrie (decision 4) |
| adult (Shaheen, alt) | [iNat photo 326698467](https://www.inaturalist.org/photos/326698467) (obs [186886792](https://www.inaturalist.org/observations/186886792), 2 agreements; filed as *peregrinator*) | Griha Hasanov | CC BY 4.0 | Sri Lanka (finer place withheld) | Medium, viewed. Flight: **dark hood, rufous breast**, slaty wings | Small in frame |
| adult (pale, migrant type) | [iNat photo 475245124](https://www.inaturalist.org/photos/475245124) (obs [264652800](https://www.inaturalist.org/observations/264652800), 1 agreement; annotation: adult) | Rosario Douglas | CC BY 4.0 | Colombo, Sri Lanka (8 March) | Medium-high, viewed. On a steel beam: **blue-grey back, black moustache, whitish barred underparts**, yellow cere | Subspecies not confirmed (decision 3); 1 agreement |
| juvenile (Shaheen) | [iNat photo 701559769](https://www.inaturalist.org/photos/701559769) (obs [383314661](https://www.inaturalist.org/observations/383314661), 2 agreements; filed as *peregrinator*) | Sri Srikumar (ssrikumar) | CC0 1.0 | Sri Lanka (finer place withheld; 29 June) | Medium-high, viewed. On a post: **rufous underparts with dark streaks, brown scaly back, bluish cere** | Slightly soft; CC0 account (check full size) |
Rejected: Sri Srikumar 701539389 (obs 383303815, same site, distant flight).

## 10. Osprey (`slb-pandion-haliaetus`)
Plumages: **adult**, **juvenile**. Migrant. Only 4 open SL records.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 62657470](https://www.inaturalist.org/photos/62657470) (obs [39488322](https://www.inaturalist.org/observations/39488322), 7 agreements) | William Stephens | CC BY 4.0 | Hambantota, Sri Lanka (16 February) | High, viewed. On a snag: **white head with black eye-stripe, white underparts, brown back**, yellow eye | Wings slightly raised |
| adult (alt) | [iNat photo 747743991](https://www.inaturalist.org/photos/747743991) (obs [406941627](https://www.inaturalist.org/observations/406941627), 2 agreements) | Judy Gallagher | CC BY-SA 4.0 (confirm version) | Bundala NP, Sri Lanka (18 March) | Low-medium, viewed. Front view: white underparts, dark eye-stripe | Soft |
| juvenile | **none found** | – | – | – | – | Gap: pale-scaled upperparts |
Rejected: avocat 262102989 (dark silhouette); ruseva 471455554 not viewed.

## 11. Black Kite (`slb-milvus-migrans`) — *govinda* wanted
Plumages: **adult**, **juvenile**. **No usable SL photo** (decision 5).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 714261277](https://www.inaturalist.org/photos/714261277) (obs [389913339](https://www.inaturalist.org/observations/389913339), 2 agreements; filed as *govinda*) | Srivatsan Ramkumar | CC BY 4.0 | Coimbatore, Tamil Nadu, India (10 August) | Medium-high, viewed. Landing on a post: **dull brown plumage, paler streaked head, shallow tail fork** | Not Sri Lanka; wings half open |
| adult (alt) | [iNat photo 471958073](https://www.inaturalist.org/photos/471958073) (obs [262782746](https://www.inaturalist.org/observations/262782746), 2 agreements; filed as *govinda*) | Carol Pereira | CC BY 4.0 | Mysuru, Karnataka, India (15 February) | Medium, viewed. Perched on a sloping branch: brown, pale-streaked head | Not Sri Lanka; bird small |
| juvenile | **none found** | – | – | – | – | Gap |
Rejected: Sri Srikumar 676333081 (dark ear patch, probably *lineatus*); Judy Gallagher 681294756 (ID unclear); tetyanakuchma 455183345, ash2016 12273287, hopeland 113011715 (silhouettes); Manoj Karingamadathil 48972761 (small).

## 12. Besra (`slb-tachyspiza-virgata`)
Plumages: **male**, **female**, **juvenile**. Only 4 open SL records; all doubtful or juvenile (decisions 3 and 6).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| male | **none found** | – | – | – | – | Gap |
| female | **none found** | – | – | – | – | Gap |
| juvenile | [iNat photo 41249872](https://www.inaturalist.org/photos/41249872) (obs [26559195](https://www.inaturalist.org/observations/26559195), 3 agreements) | Kishore | CC BY 4.0 | Kithagere, Karnataka, India (4 June) | Medium, viewed. Front view: **bold brown drop-shaped spots on white breast, throat stripe**, barred thighs, banded tail | Not Sri Lanka; **Shikra juvenile is similar** |
| juvenile (SL, low) | [iNat photo 63100976](https://www.inaturalist.org/photos/63100976) (obs [39755064](https://www.inaturalist.org/observations/39755064), 2 agreements) | William Stephens | CC BY 4.0 | Ratnapura, Sri Lanka (19 February) | Low, viewed. Perched juvenile accipiter: blotched breast, barred tail | **I cannot rule out juvenile Shikra** |
Rejected: Griha Hasanov 326708024 (doubtful site and ID); jeanpaulboerekamps 111270161 (hidden); opisska 483419601 (needs ID, flight); Tejas M 358751001 and 604187994, sunnyjosef 704411646 (back view or flight, soft); Commons files in decision 6; Imran Shah files (watermark).

## 13. Crested Goshawk (`slb-lophospiza-trivirgata`)
Plumages: **adult**, **juvenile**. Only 5 open SL records, none perched and clear.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 518144050](https://www.inaturalist.org/photos/518144050) (obs [288136861](https://www.inaturalist.org/observations/288136861), 4 agreements) | Afsar Nayakkan | CC BY 4.0 | Kattampally, Kerala, India (13 January) | High, viewed. Perched: **grey head, orange eye, dark throat stripe, brown-streaked breast and barred belly** | Not Sri Lanka; crest not raised |
| adult (flight) | [iNat photo 256319217](https://www.inaturalist.org/photos/256319217) (obs [148805206](https://www.inaturalist.org/observations/148805206), 3 agreements; annotation: adult) | Renjith Jacob Mathews | CC BY 4.0 | Urulanthanni, Kerala, India (11 February) | High, viewed. Underside: **barred belly, fluffy white undertail, broad-banded tail**, rounded wings | Not Sri Lanka |
| adult (SL, flight) | [iNat photo 62545585](https://www.inaturalist.org/photos/62545585) (obs [39424489](https://www.inaturalist.org/observations/39424489), 3 agreements; annotation: adult) | William Stephens | CC BY 4.0 | Panvila, Kandy, Sri Lanka (9 February) | Low-medium, viewed. Flight: barred wings, white undertail tuft | Soft |
| juvenile | **none found** | – | – | – | – | Gap |
Rejected: Christoph Moning 92429197 (silhouette); galewski 104463244 (flight, cannot age); ruseva 466193461 (tiny).

## 14. Black Eagle (`slb-ictinaetus-malaiensis`)
Plumages: **adult** (in flight).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 92270359](https://www.inaturalist.org/photos/92270359) (obs [57825483](https://www.inaturalist.org/observations/57825483), 8 agreements; annotation: adult) | Christoph Moning | CC BY 4.0 | Matale, Sri Lanka (16 January) | High, viewed. Soaring overhead: **all-black, long fingered wings pinched at the base, yellow cere and feet** | None notable |
| adult (alt) | [iNat photo 6328797](https://www.inaturalist.org/photos/6328797) (obs [5140219](https://www.inaturalist.org/observations/5140219), 7 agreements) | melianie_max_and_asker | CC BY 4.0 | Horton Plains NP, Sri Lanka (16 February) | Medium, viewed. Gliding: black, long tail, yellow cere | Underexposed |
Rejected: avocat 264390587 (distant).

## 15. Changeable Hawk-eagle (`slb-nisaetus-cirrhatus`) — crested *ceylanensis* only
Plumages: **adult**, **juvenile** (white-headed). All Sri Lankan.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 113031960](https://www.inaturalist.org/photos/113031960) (obs [69637088](https://www.inaturalist.org/observations/69637088), 6 agreements) | Eamon Corbett | CC BY 4.0 | Hambantota, Sri Lanka (6 June) | High, viewed. On a log with a snake: **streaked head, yellow eye, brown-barred white underparts**, feathered legs | Snake in frame |
| adult (alt) | [iNat photo 262144207](https://www.inaturalist.org/photos/262144207) (obs [151890285](https://www.inaturalist.org/observations/151890285), 4 agreements) | avocat | CC BY 4.0 | Hambantota, Sri Lanka (23 January) | High, viewed. On the ground: **long double crest**, streaked neck, scaly brown back, banded tail | Standing on a dead white bird |
| adult (head) | [iNat photo 62657426](https://www.inaturalist.org/photos/62657426) (obs [39488312](https://www.inaturalist.org/observations/39488312), 2 agreements; filed as *ceylanensis*) | William Stephens | CC BY 4.0 | Hambantota, Sri Lanka (16 February) | High, viewed. Portrait: **raised crest, yellow eye**, streaked head | Head and back only |
| juvenile | [iNat photo 62167484](https://www.inaturalist.org/photos/62167484) (obs [39205783](https://www.inaturalist.org/observations/39205783), 4 agreements) | William Stephens | CC BY 4.0 | Wilpattu, Anuradhapura, Sri Lanka (4 February) | High, viewed. **Pale buff head, unmarked white underparts and legs**, brown wings with white patches | Shade on the head |
Not viewed: other juvenile-annotated records (hatwise 474438366, desertnaturalist 49811915, jeanjacquesgodon 469512166); worth a look if a second juvenile is wanted.

## 16. Legge's Hawk-eagle (`slb-nisaetus-kelaarti`) — sensitive (listed)
Plumages: **adult**, **juvenile**. No clear open SL photo; main photos are from the Western Ghats (decision 9).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [Commons "Nisaetus kelaarti (Thattekad, Kerala).jpg"](https://commons.wikimedia.org/wiki/File:Nisaetus_kelaarti_(Thattekad,_Kerala).jpg) (870×1305) | Yathin S Krishnappa | CC BY-SA 3.0 | Thattekad, Kerala, India (20 February) | High, viewed. **Long black crest, dark-streaked throat and breast, heavily barred belly**, orange eye | Not Sri Lanka; small file |
| adult (alt) | [Commons "Legge's Hawk-Eagle (49443826066).jpg"](https://commons.wikimedia.org/wiki/File:Legge%27s_Hawk-Eagle_(49443826066).jpg) (2048×1536) | Mike Prince | CC BY 2.0 | Periyar NP, Kerala, India (14 January; from categories) | Medium, viewed. Front view: crest, **barred brown belly** | Not Sri Lanka; leaves in front; EXIF "© Mike Prince" |
| adult (alt 2) | [Commons "Legge's Hawk-Eagle Nisaetus kelaarti DSCN0001.jpg"](https://commons.wikimedia.org/wiki/File:Legge%27s_Hawk-Eagle_Nisaetus_kelaarti_DSCN0001.jpg) (4608×3456) | Manojk | CC BY-SA 4.0 | Nelliyampathy Hills, Kerala, India (8 May) | Medium, viewed. On a dead branch with prey: crest, barred underparts | Not Sri Lanka; bird small; prey |
| adult (SL, low) | [iNat photo 264216894](https://www.inaturalist.org/photos/264216894) (obs [153010650](https://www.inaturalist.org/observations/153010650), 4 agreements) | avocat | CC BY 4.0 | Sri Lanka (wet lowland; finer place withheld) | Low, viewed. Barred bird in misty forest | Very dark; not useful for ID |
| juvenile | **none found** | – | – | – | – | Gap |
Rejected: Commons Habarana file (decision 6); akshaysurendra 385134483 (distant flight); Tejas M 333401418 (distant flight); Manoj Karingamadathil 53816980 (tiny file); wilmotsenaratne CC0 records.

## 17. Jungle Owlet (`slb-glaucidium-radiatum`)
Plumages: **adult** (sexes alike). Zone level (owl roost rule).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 747737552](https://www.inaturalist.org/photos/747737552) (obs [406938456](https://www.inaturalist.org/observations/406938456), 3 agreements) | Judy Gallagher | CC BY-SA 4.0 (confirm version) | Sri Lanka (dry lowland; finer place withheld) | High, viewed. Front view against sky: **finely barred brown and white all over, yellow eyes**, no ear tufts | Seen from below |
| adult (alt) | [iNat photo 324969795](https://www.inaturalist.org/photos/324969795) (obs [186008191](https://www.inaturalist.org/observations/186008191), 5 agreements) | Griha Hasanov | CC BY 4.0 | Sri Lanka (finer place withheld) | High, viewed. On a thick branch: **barred head and breast, white streaks on scapulars**, yellow eyes | None notable |

## 18. Indian Scops-owl (`slb-otus-bakkamoena`)
Plumages: **adult**. Zone level (owl roost rule).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 324969942](https://www.inaturalist.org/photos/324969942) (obs [186008212](https://www.inaturalist.org/observations/186008212), 4 agreements) | Griha Hasanov | CC BY 4.0 | Sri Lanka (finer place withheld) | Medium-high, viewed. Night: **dark eyes, pale buff-grey face, fine dark streaks below**, small ear tufts | Flash; dark background |
| adult (alt) | [iNat photo 262519507](https://www.inaturalist.org/photos/262519507) (obs [152095763](https://www.inaturalist.org/observations/152095763), 4 agreements) | avocat | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Low-medium, viewed. Day roost: two grey-brown birds with ear tufts | Leaves cover most of the birds |
Rejected: aravinth6 144859504 (red flash eyes; decision 6).

## 19. Oriental Scops-owl (`slb-otus-sunia`) — *leggei* wanted
Plumages: **rufous morph**, **grey morph**. Only 1 open SL record. Zone level (owl roost rule).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| rufous morph | [iNat photo 56744839](https://www.inaturalist.org/photos/56744839) (obs [35942769](https://www.inaturalist.org/observations/35942769), 3 agreements) | Sushant More | CC0 1.0 | Sidhgad, Maharashtra, India (24 April) | Low, viewed. Night: rufous-brown upperparts, yellow-orange eye | Not Sri Lanka, not *leggei*; dark; small |
| grey morph | [iNat photo 754780924](https://www.inaturalist.org/photos/754780924) (obs [410401642](https://www.inaturalist.org/observations/410401642), 1 agreement; filed as *leggei*) | desertnaturalist | CC BY 4.0 | Sri Lanka (finer place withheld; 22 October) | High, viewed. Night: **yellow eyes, grey streaked plumage, white scapular line**, small ear tufts | 1 agreement (field marks are clear) |
| grey morph (alt) | [iNat photo 402925564](https://www.inaturalist.org/photos/402925564) (obs [227146841](https://www.inaturalist.org/observations/227146841), 4 agreements) | Tom Field | CC BY 4.0 | Kuttampuzha, Kerala, India (25 March) | Medium, viewed. Night: yellow eyes, grey-brown | Not Sri Lanka, not *leggei*; small |

## 20. Sri Lanka Chestnut-backed Owlet (`slb-glaucidium-castanotum`) — endemic; treat as sensitive ("add")
Plumages: **adult**. Sri Lankan photos only. iNat obscures the place for all records.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 613056958](https://www.inaturalist.org/photos/613056958) (obs [337264616](https://www.inaturalist.org/observations/337264616), 4 agreements) | dhfischer | CC BY 4.0 | Sri Lanka (place obscured) | High, viewed. **Barred dark head, chestnut back and wings, white belly with dark streaks**, yellow eyes | None notable |
| adult (alt) | [iNat photo 92273135](https://www.inaturalist.org/photos/92273135) (obs [57827256](https://www.inaturalist.org/observations/57827256), 6 agreements) | Christoph Moning | CC BY 4.0 | Sri Lanka (place obscured) | Medium, viewed. Front view on a twig: barred head, streaked white belly, chestnut edge of wing | Bird small in frame |
Rejected: akshaysurendra 385129436 (half hidden).

## 21. Sri Lanka Serendib Scops-owl (`slb-otus-thilohoffmanni`) — endemic; sensitive (listed)
Plumages: **adult**. Sri Lankan photos only. iNat obscures the place for all records. Spec R1 expected a gap; three usable photos exist.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 198464631](https://www.inaturalist.org/photos/198464631) (obs [117510785](https://www.inaturalist.org/observations/117510785), 6 agreements) | desertnaturalist | CC BY 4.0 | Sri Lanka (place obscured) | High, viewed. **Plain rufous-orange plumage with fine black spots, yellow eyes**, very short ear tufts | Twigs across the body |
| adult (alt) | [iNat photo 407243204](https://www.inaturalist.org/photos/407243204) (obs [229424319](https://www.inaturalist.org/observations/229424319), 6 agreements) | Marco Chan | CC BY 4.0 | Sri Lanka (place obscured) | High, viewed. Night on a mossy branch: **sparse black spots, yellow eyes**, full bird | Flash makes it look paler buff; ear tufts raised |
| adult (alt 2) | [iNat photo 63119606](https://www.inaturalist.org/photos/63119606) (obs [39775725](https://www.inaturalist.org/observations/39775725), 7 agreements) | William Stephens | CC BY 4.0 | Sri Lanka (place obscured) | Medium, viewed. Day roost: rufous with black spots | Shade and leaves |
Not used: wilmotsenaratne CC0 record.

## 22. Brown Boobook (`slb-ninox-scutulata`)
Plumages: **adult**. Zone level (owl roost rule). Only 11 open SL records.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 688451649](https://www.inaturalist.org/photos/688451649) (obs [376545720](https://www.inaturalist.org/observations/376545720), 5 agreements) | Tim (twan3253) | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Medium-high, viewed. **Hawk-like owl, dark head without a facial disc, yellow eyes, brown-blotched white underparts**, banded tail | Twigs in front; single candidate |
Rejected: nomad0101 37494195 (two tiny birds, phone photo); chrisdt 763916347 (hidden in leaves).

## 23. Sri Lanka Frogmouth (`slb-batrachostomus-moniliger`) — treat as sensitive (roosts; "add")
Plumages: **male** (grey), **female** (rufous). All candidates are day-roost photos; credit at zone level.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| male | [iNat photo 373852447](https://www.inaturalist.org/photos/373852447) (obs [211458678](https://www.inaturalist.org/observations/211458678), 4 agreements) | Edmundas Greimas | CC BY 4.0 | Sri Lanka (wet lowland; finer place withheld) | High, viewed. Pair at roost: front bird **grey with pale lichen-like mottling**, broad bill, yellow eye | Second bird behind |
| male (alt) | [iNat photo 92423501](https://www.inaturalist.org/photos/92423501) (obs [57918545](https://www.inaturalist.org/observations/57918545), 4 agreements) | Christoph Moning | CC BY 4.0 | Sri Lanka (wet lowland; finer place withheld) | Medium, viewed. **Grey-brown mottled** bird among dead leaves | Twigs across |
| female | [iNat photo 33398468](https://www.inaturalist.org/photos/33398468) (obs [21577317](https://www.inaturalist.org/observations/21577317), 4 agreements) | desertnaturalist | CC BY 4.0 | Sri Lanka (wet lowland; finer place withheld) | High, viewed. Upright on a stem: **rich rufous with white spots on the collar and breast**, long tail | A leaf across the body |
| female (alt) | [iNat photo 264390967](https://www.inaturalist.org/photos/264390967) (obs [153105571](https://www.inaturalist.org/observations/153105571), 5 agreements) | avocat | CC BY 4.0 | Sri Lanka (wet lowland; finer place withheld) | Medium-high, viewed. Two rufous birds at roost: **white-spotted scapulars** | Both birds rufous (sex of the rear bird unclear) |
Rejected: Johannes Schuster 66823514 (hidden in grass).

## 24. Eastern Barn Owl (`slb-tyto-javanica`) — *javanica* group only
Plumages: **adult**. Both Sri Lankan. Zone level (owl roost rule).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 692741627](https://www.inaturalist.org/photos/692741627) (obs [378753219](https://www.inaturalist.org/observations/378753219), 4 agreements) | Tim (twan3253) | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Medium-high, viewed. Night in a tree: **white heart-shaped face, golden-buff and grey upperparts, white underparts** | Blurred trunk in foreground |
| adult (alt) | [iNat photo 738694215](https://www.inaturalist.org/photos/738694215) (obs [402400874](https://www.inaturalist.org/observations/402400874), 3 agreements) | Wolfgang Ahlmer | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Low-medium, viewed. Front-on: **white facial disc**, spotted underparts | Harsh flash; colours off |

## 25. Brown Wood-owl (`slb-strix-leptogrammica`) — treat as sensitive ("consider")
Plumages: **adult**. Only 4 open SL records.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 621703032](https://www.inaturalist.org/photos/621703032) (obs [341503027](https://www.inaturalist.org/observations/341503027), 1 agreement) | Mickey Wu | CC BY 4.0 | Sri Lanka (finer place withheld) | Medium, viewed. **Rufous-rimmed facial disc, dark eye patches, finely barred buff underparts** | Branches across; 1 agreement |
| adult (alt) | [iNat photo 468615373](https://www.inaturalist.org/photos/468615373) (obs [260899539](https://www.inaturalist.org/observations/260899539), 1 agreement) | Tero Linjama | CC0 1.0 | Sri Lanka (finer place withheld) | Low-medium, viewed. Dark brown owl with **pale-rimmed facial disc**, barred breast | Dark; twigs |
Also viewed: avocat 258762842 (6 agreements, but mostly hidden by leaves; fallback).

## 26. Spot-bellied Eagle-owl (`slb-ketupa-nipalensis`) — sensitive (listed)
Plumages: **adult**, **juvenile** (optional). iNat does not obscure these records (decision 4).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 545333986](https://www.inaturalist.org/photos/545333986) (obs [302586727](https://www.inaturalist.org/observations/302586727), 7 agreements) | Megan Crewe | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | High, viewed. **Huge owl, long ear tufts, dark eyes, heavy dark chevron spots on whitish underparts** | Branches in front |
| immature | [iNat photo 61520794](https://www.inaturalist.org/photos/61520794) (obs [38686093](https://www.inaturalist.org/observations/38686093), 6 agreements) | Pieter Prins | CC BY-SA 4.0 (confirm version) | Sri Lanka (wet mid-hill; finer place withheld) | Medium, viewed. Night: **pale whitish head**, dark-barred chest | Soft; eyeshine on one eye |
Not viewed: terolinjama 468850089, avocat 264736994 (place obscured on iNat), Pieter Prins 55129588.

## 27. Brown Fish-owl (`slb-ketupa-zeylonensis`) — treat as sensitive ("consider")
Plumages: **adult**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult | [iNat photo 325793048](https://www.inaturalist.org/photos/325793048) (obs [186426785](https://www.inaturalist.org/observations/186426785), 6 agreements) | Griha Hasanov | CC BY 4.0 | Sri Lanka (wet mid-hill; finer place withheld) | High, viewed. Perched: **bright yellow eyes, ragged ear tufts, brown streaked underparts**, bare legs | None notable |
| adult (alt) | [iNat photo 92412778](https://www.inaturalist.org/photos/92412778) (obs [57910373](https://www.inaturalist.org/observations/57910373), 5 agreements) | Christoph Moning | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | High, viewed. By a palm trunk: yellow eye, **white-spotted wing coverts**, streaked body | Bright patches of light |
| adult (alt 2) | [iNat photo 258774911](https://www.inaturalist.org/photos/258774911) (obs [150111554](https://www.inaturalist.org/observations/150111554), 6 agreements) | avocat | CC BY 4.0 | Sri Lanka (dry lowland; finer place withheld) | Medium, viewed. On a coconut frond: yellow eye, mottled back | Overcast; soft |

## 28. Indian Nightjar (`slb-caprimulgus-asiaticus`)
Plumages: **male**, **female**. Sexes not separable in these photos (decision 3).
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult (sex not shown) | [iNat photo 92267385](https://www.inaturalist.org/photos/92267385) (obs [57823748](https://www.inaturalist.org/observations/57823748), 2 agreements) | Christoph Moning | CC BY 4.0 | Anuradhapura, Sri Lanka (13 January) | Low-medium, viewed. On a sandy track at night: **small, pale sandy-grey nightjar**, buff collar | Pale in the lamp; small |
| adult (sex not shown) | [iNat photo 260263594](https://www.inaturalist.org/photos/260263594) (obs [150889257](https://www.inaturalist.org/observations/150889257), 1 agreement) | avocat | CC BY 4.0 | Hambantota, Sri Lanka (22 January) | Low-medium, viewed. Perched at night: grey-brown with **buff nape collar** | 1 agreement; soft |
| male / female | **no separable photo** | – | – | – | – | Weak: white wing and tail marks hidden |
Rejected: Griha Hasanov 327972902 (dark, eyeshine).

## 29. Jerdon's Nightjar (`slb-caprimulgus-atripennis`)
Plumages: **male**, **female**.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| male | [iNat photo 197712895](https://www.inaturalist.org/photos/197712895) (obs [117092862](https://www.inaturalist.org/observations/117092862), research grade, 0 extra agreements shown) | desertnaturalist | CC BY 4.0 | Dambulla, Sri Lanka (19 April) | Medium, viewed. On a cable at night: **large white tail corners**, buff scapular line, dark spotted crown | ID and sex need expert check |
| male (alt) | [iNat photo 132645051](https://www.inaturalist.org/photos/132645051) (obs [80905566](https://www.inaturalist.org/observations/80905566), 2 agreements) | Renjith Jacob Mathews | CC BY 4.0 | Ernakulam, Kerala, India (15 May) | Medium, viewed. Perched in forest: **white tail tips, buff collar** | Not Sri Lanka; dark |
| male (alt 2) | [iNat photo 112724823](https://www.inaturalist.org/photos/112724823) (obs [69469392](https://www.inaturalist.org/observations/69469392), 2 agreements) | Sushant More | CC0 1.0 | Kudal, Maharashtra, India (26 April) | Medium, viewed. On the ground: **rufous-buff tones, white tail corners** | Not Sri Lanka; soft |
| female | **none found** | – | – | – | – | Gap |
Also viewed: avocat 260263586 (Tissamaharama, 1 agreement; white throat, perched at night; ID not certain to me).

## 30. Jungle Nightjar (`slb-caprimulgus-indicus`)
Plumages: **male**, **female**. **No usable SL photo** (decision 6). Sexes not separable in these photos.
| Plumage | Candidate | Author | Licence | Locality | Why good | Risks |
|---|---|---|---|---|---|---|
| adult (sex not shown) | [iNat photo 404424191](https://www.inaturalist.org/photos/404424191) (obs [227937891](https://www.inaturalist.org/observations/227937891), 3 agreements) | Tom Field | CC BY 4.0 | Sholur, Nilgiris, Tamil Nadu, India (3 April) | Medium-high, viewed. On a rock at night: **grey, heavily vermiculated, buff-spotted scapulars**, white throat edge | Not Sri Lanka |
| adult (sex not shown, alt) | [iNat photo 259631583](https://www.inaturalist.org/photos/259631583) (obs [150555130](https://www.inaturalist.org/observations/150555130), 4 agreements) | Tejas M | CC BY 4.0 | Matheran, Maharashtra, India (14 December) | Medium, viewed. On a pipe at night: grey mottled, black-centred scapulars | Not Sri Lanka; dark |
| male / female | **no separable photo** | – | – | – | – | Weak |
Rejected: sturuss 453980302 (decision 6).
