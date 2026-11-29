# Records catalogue and rename proposal

Catalogue of the records folder, 28 Nov 2026. The files have been renamed as listed below; "Current file" is the old name, kept so older links can be traced. Duplicates were removed and their links pointed at the kept copy.

Anything I guessed is marked "guess". "Per site" means I took the description from the site's own caption or label and did not re-read the scan myself.

## Captions that need rechecking

1. **The 1900 marriage certificate number looks wrong on the site.** The site says certificate 16753 in two places. Both index screenshots (groom and bride) read **16763**, and the groom is indexed as "Johnson, Robert", not Johnston. Please check this before ordering the certificate from New York.
2. **1883 marriage** (site flag). The father's name reads "James G. Johnston" to me, and Robert's birthplace is written as Ontario, while later censuses say USA.
3. **1927 border card** (site flag). The relationship and destination fields need rechecking. Robert Johnston, Emsdale, is written on the card, which affects the "widowed by 1927?" question.
4. **1912 birth** (site flag). The lot number was misread once. I read "Lot 26? Con 10".
5. **Martha's 1922 death** (site says verify). Charlotte's FamilySearch source list includes a 1922 Ontario death indexed under "Charlotte Carey". It may be Martha's death record naming her mother (guess).
6. **The 1891 census is better than the site says.** It names the infant "James Gordon" directly. The site says that name comes only from a compiled genealogy.
7. **Land instrument numbers** (site flag) are working transcriptions. The Gurd register also has tentative name readings (Samuel Yorkie, Norman H. Behrke).
8. **Two versions of order 7639763.** The GitHub copy and the zip copy are different files.

## Duplicates

- `image(5).jpg` is identical to `image(3).jpg` (the 1883 marriage).
- `1000026781.jpg` is the same 1929 death page as `image(2).jpg`, at lower resolution.
- `...OrderID 7639763(1).pdf` is identical to the zip's `...OrderID 7639763.pdf`.

## Naming convention

`year_record-type_place_people[_flag].ext`, all lowercase with no spaces or brackets. The flag is `_disputed`, `_lead` or `_not-ours`, so a rejected candidate can't be mistaken for proof. Files without one date start with `tree_`, `land_`, `map_`, `photo_` or `research_`. OnLand order numbers stay at the end of land file names so you can re-order them.

I'd keep everything in one flat folder for now, because subfolders would change even more links in the site.

## Index

### Births, marriages, deaths and gravestones

| Current file | Proposed name | What it is | Who | Certainty |
|---|---|---|---|---|
| `image(3).jpg` | `1883_marriage_himsworth_robert-johnston-emma-whelan.jpg` | Ontario marriage register, 19 Nov 1883, Himsworth, reg. 007793. Robert, 26, born Ontario, parents "James G." and Ellen Johnston. Emma M. Whelan, 20, born Quebec, parents James and Sophia Whelan. | Robert, Emma, James and Ellen | Confirmed ⚑ |
| `image(5).jpg` | (delete) | Byte-for-byte copy of image(3).jpg. | – | Duplicate |
| `1000026761.jpg` | `1910_birth_himsworth_clara-effie-johnston.jpg` | Ontario birth register, born 22 Aug 1910, reg. 037403. Father Robert Johnston, farmer; mother Charlotte E. Cary; parents married Mooers, NY, 13 Sept 1900. | Clara, Robert, Charlotte | Confirmed |
| `1000026765.jpg` | `1912_birth_himsworth_wyatt-walter-johnston.jpg` | Ontario birth register, born 26 July 1912, Lot 26? Con 10, South Himsworth, reg. 040625. Surname written "Jonston". | Wyatt, Robert, Charlotte | Confirmed ⚑ |
| `image(2).jpg` | `1929_death_powassan_robert-johnston_disputed.jpg` | Powassan death register p. 55, reg. 028061. Robert Johnston, 78, born Canada, Irish, farmer, House of Refuge, died 22 Feb 1929, father "not known". | Possibly Robert | Disputed |
| `1000026781.jpg` | (delete) | Same register page as image(2).jpg at lower resolution. | – | Duplicate |
| `1000026779.jpg` | `1929_death-index_familysearch_robert-johnston_disputed.jpg` | FamilySearch index entry for the 1929 Powassan death (age 78, born 1851, Canada, Irish), attached to tree profile GMQD-J6T. | Possibly Robert | Disputed |
| `image(20261126-151154).png` | `1959_gravestone_emsdale_charlotte-cary-johnston.png` | Stone reads "Johnston. In loving memory of Charlotte E. Cary, 1870–1959, beloved wife of Robert Johnston." Robert is named but not necessarily buried here. | Charlotte, Robert | Confirmed |
| `image(20261126-205654).png` | `1982_gravestone_emsdale_john-hanson-clara-johnston.png` | John C. Hanson 1913–1970, beloved husband of Clara E. Johnston 1910–1982. | Clara, John Hanson | Confirmed |
| (added 2026-11-29) | `2025_gravestone_ralph-and-hazel-humphries.jpg` | Shared bronze marker: "Rev. Ralph 1920–1992", "Hazel 1925–2025", "Humphries", "The Greatest Is Love". Photo from Chris; cemetery not recorded. | Ralph and Hazel Humphries | Confirmed |
| (added 2026-11-29) | `1922_death_perry_martha-johnston.jpg` | Ontario death registration, Perry Twp, Parry Sound, no. 025328. Martha Johnston, born 21 Nov 1908 South Himsworth, died 17 Oct 1922 Lot 8 Con 11 Perry, 13y 10m 26d, heart failure, mitral stenosis. Father Robert Johnston, born "Moors [Mooers] N.Y. U.S.A."; mother Charlotte Carey, born Milton Vt. Informant Robert Johnston, Emsdale, father. Buried Emsdale 19 Oct 1922. | Martha, Robert, Charlotte | Confirmed ⚑ |
| (added 2026-11-29) | `1916_marriage-groom_richmond-vt_archie-sabens-ella-johnston.jpg` | Vermont marriage card, groom's side. Archie Sabens, 21, farmer, of Richmond, born Bolton VT, son of Bert H. Sabens (b. Richmond) and Lulu Tomlinson (b. Bolton), married Ella Sophia Johnston 14 Mar 1916 (licence at Richmond; married at Burlington per the register); Chauncey C. Adams, Congregational clergyman of Burlington. The bride's card is not yet found. | Ella, Archie Sabens | Confirmed |
| (added 2026-11-29) | `1916_marriage-register_richmond-vt_sabens-johnston.jpg` | Richmond, VT town register. Left page: Archie Dwight Sabens's oath before Salmon Green, JP and town clerk, Richmond, 14 Mar 1916; certificate by Chauncey C. Adams, Congregational, of Burlington, that Archie Dwight Sabens and Ella Sophia Johnston were married at **Burlington** on 14 Mar 1916. Right page is unrelated (Hinesburg licence, Orvis C. Place and Mamie Green). The declaration with Ella's parents is on the previous page. | Ella, Archie Sabens | Confirmed |
| (added 2026-11-29) | `1916_marriage-declaration_richmond-vt_sabens-johnston.jpg` | Richmond, VT register p. 146, marriage licence / declaration of intention, 14 Mar 1916. Groom Archie Dwight Sabens, 21, farmer, of Richmond, born Richmond VT (card says Bolton); father Bert H. Sabens b. Richmond; mother Lula Tomlinson b. Bolton. Bride Ella Sophia Johnston, 19, of Richmond VT, 1st marriage, born Canada; father Robert Johnston b. **New York**; mother Emma Whalen b. Canada. Signed by the groom. Left page unrelated (Harold Clarence Berry). | Ella, Robert, Emma, Archie Sabens | Confirmed ⚑ |
| (added 2026-11-29) | `1898_birth_parry-sound_sophia-ellen-johnston.jpg` | Ontario births, Parry Sound, Schedule A p. 251 (batch of mostly late registrations). "Johnston, Sophia Ellen, F, Mar. 7, 98", father Robert Johnston, mother Emma Maria Whelan. FamilySearch has 5 Mar 1897; conflict. Same page: Johnstone, William Edwin, 5 Jul 97 (John Johnstone, Edith Howe); Hummell, Eda, illegitimate, 12 Oct 1897 (Lena Hummell). | Ella, Robert, Emma | Confirmed ⚑ |
| (added 2026-11-29) | `2007_gravestone_north-bay_george-and-bernadette-levesque.jpg` | Shared granite stone: "Levesque", George 1920–2007, Bernadette 1923–1998 (partly hidden by an ornament; confirmed by Chris), "Our love is forever". Parents of Linda (Melissa's mother), per Chris. Saint Mary's Catholic Cemetery, North Bay, Nipissing District, Ontario, Block O (Find a Grave memorial 273696255 for Bernadette). | George and Bernadette Levesque | Confirmed |
| (added 2026-11-29) | `tree_familysearch_ella-sophia-johnston_life-summary.jpeg` | FamilySearch life summary: Ellen Sophia Johnston b. 5 Mar 1897 Ontario to Robert (37) and Emma Marie Whelan (33); m. Archer Dwight Sabens 14 Mar 1916 Richmond VT; Parry Sound 1911, Hartford CT 1920; d. 10 Dec 1928 Barre City VT. | Ella | Online tree |
| (added 2026-11-29) | `tree_familysearch_edgar-humphries-hester-scot_family.jpg` | FamilySearch family page: Edgar Humphries (PW6Y-42T) and Hester Scot (P7LN-7ZN), both deceased, no marriage event; one child, Ralph Humphries 1920–1992 (G4TP-NJR). Phone screenshot from Chris. | Edgar, Hester, Ralph | Online tree |
| `image(20261126-205750).png` | `1975_gravestone_emsdale_james-robert-johnston.png` | James R. Johnston 1906–1975, "beloved son of Robert & Charlotte Johnston". | James Robert | Confirmed |
| `image(20261126-210053).png` | `2011_gravestone_emsdale_wyatt-and-joan-johnston.png` | Wyatt Walter 1912–1986 and his wife Joan Ada 1921–2011. | Wyatt, Joan | Confirmed |
| `1000026786.jpg` | `1927_border-crossing_rouses-point_charlotte-and-james-johnston.jpg` | US border manifest card, Rouses Point, NY, 14 June 1927, Rutland Railroad. Charlotte Effie Johnston, 56 yrs 8 mos, with son James Robert; born Milton, Vt.; Robert Johnston, Emsdale, Ont. written on the card. | Charlotte, James Robert, Robert | Probable ⚑ |

### New York marriage index, 1900

| Current file | Proposed name | What it is | Who | Certainty |
|---|---|---|---|---|
| `image(20261126-160911).png` | `1900_marriage-index_ny_groom-robert-johnson-mooers.png` | Index page, groom entry "Johnson, Robert, 13 Sept, Mooers, 16763". Indexed under Johnson, not Johnston. | Robert | Probable ⚑ |
| `image(20261126-161126).png` | `1900_marriage-index_ny_bride-charlotte-cary-mooers.png` | Index page, bride entry "Cary, Charlotte E., 13 Sep, Mooers, 16763". | Charlotte | Probable ⚑ |
| `image(20261126-160723).png` | `1900_marriage-index_ny_johnston-search-1.png` | Johnston surnames, Maude D. to William R. No Mooers entry on this page. | Search trail | No match |
| `image(20261126-160930).png` | `1900_marriage-index_ny_johnston-search-2.png` | Near-identical crop of the same Johnston page. | Search trail | No match |
| `image(20261126-160812).png` | `1900_marriage-index_ny_johnson-search-1.png` | Strip of the Johnson page, Aaron to Augusta. | Search trail | No match |
| `image(20261126-160823).png` | `1900_marriage-index_ny_johnson-search-2.png` | Johnson page, Axel to Cora. | Search trail | No match |
| `image(20261126-160830).png` | `1900_marriage-index_ny_johnson-search-3.png` | Johnson page, Eugenia to Irene. | Search trail | No match |
| `image(20261126-160902).png` | `1900_marriage-index_ny_johnson-search-4.png` | Johnson page, Irving to Margaret. | Search trail | No match |
| `image(20261126-160920).png` | `1900_marriage-index_ny_johnson-search-5.png` | Johnson Sarah to William, then Johnston Alice to Mary. | Search trail | No match |
| `image(20261126-161039).png` | `1900_marriage-index_ny_carey-search-1.png` | Carey surnames, Alice to Margaret. | Search trail | No match |
| `image(20261126-161050).png` | `1900_marriage-index_ny_carey-search-2.png` | Carey surnames, Martin to William. | Search trail | No match |

### Censuses

| Current file | Proposed name | What it is | Who | Certainty |
|---|---|---|---|---|
| `1000026736.jpg` | `1891_census_himsworth_robert-emma-johnston.jpg` | 1891 census, Muskoka & Parry Sound, p. 67, lines 11–13. Enumerated as "Johnson, Robert S.", 34, born United States, parents born Scotland; Emma, 26, born Quebec; infant "James Gordon". | Robert, Emma, James Gordon | Confirmed ⚑ |
| `z000083612.jpg` | `1901_census_powassan_robert-johnston_lead.jpg` | 1901 census, Himsworth, village of Powassan, p. 5, line 49: Robert Johnston, born 1858, 42, Scotch origin, listed among lodgers or workers. I could not read occupation or marital status clearly. | Possibly Robert | Lead (guess) |
| `image.jpg` | `1911_census_himsworth_robert-johnston-household.jpg` | Robert's household in Himsworth (site caption; I did not re-read it). | Robert's family | Confirmed (per site) |
| `image(1).jpg` | `1911_census_himsworth_robert-johnston-household-p2.jpg` | Continuation: children, and the address clue that led to Lot 26 (site caption). | Robert's family | Confirmed (per site) |
| `e003026430.jpg` | `1921_census_perry_robert-charlotte-johnston.jpg` | Robert and Charlotte with their children in Perry Township (site caption). | Robert's family | Confirmed (per site) |
| `e011669099.jpg` | `1931_census_perry_charlotte-johnston-widowed.jpg` | Charlotte recorded as widowed, with James and Wyatt (site caption). | Charlotte, James, Wyatt | Confirmed (per site) |
| `e011669088.jpg` | `1931_census_perry_james-johnston-age50_lead.jpg` | Perry, p. 6, line 27: James Johnston, head, 50, single, born Ontario, mother born Scotland. Not James Robert (born 1906). | Unknown James | Lead (guess) |
| `e002944437.jpg` | `1921_census_airy_john-johnston-household_not-ours.jpg` | Airy Twp, Nipissing: John Johnston, about 50, father born Ireland, with a Charlotte and children incl. James, Andrew, Kenneth. Similar names, different family. | Other Johnstons | Probably not ours (guess) |
| `e008443626.jpg` | `1881_census_muskoka_samuel-johnston-family_not-ours.jpg` | 1881 census, Stephenson & Brunel: Samuel Johnston, 57, born Ireland; Elizabeth, 47; Robert James, 16. The site says to keep this family separate. | Samuel and Elizabeth's family | Not ours |
| `image(20261126-165411).png` | `1881_census_muskoka_samuel-johnston-family_not-ours_crop.png` | Close crop of the same 1881 entry. | Samuel and Elizabeth's family | Not ours |
| `4391935_00418.jpg` | `1861_census_trafalgar-halton_johnston-ellen-scotland_lead.jpg` | 1861 Canada West, Trafalgar Twp, Halton Co.: "C.? Johnston", 50, farmer; Ellen, 38, born Scotland; children incl. Martha, James (8), Ellen, Cornelius, John. No Robert of the right age seen. | Possibly James and Ellen's circle | Lead (guess) |
| `30953_148217-00180.jpg` | `1891_census_montreal_charlotte-cary-nurse_lead.jpg` | 1891 census, Quebec, St. John's ward: Charlotte (Ida?) Cary, 34, hospital nurse. Age does not fit a 1870 birth. | Probably another Charlotte | Probably not ours (guess) |
| `image(4).jpg` | `1870_us-census_yonkers-ny_james-johnston_lead.jpg` | 1870 US census, Yonkers, NY: James Johnston, 42, iron merchant, born Scotland; wife Martha; children Hannah, Rutherford, Grace, Bessie. No Robert; wife is not Ellen. | Another James | Probably not ours (guess) |

### Online family-tree screenshots (leads, not evidence)

| Current file | Proposed name | What it is | Who | Certainty |
|---|---|---|---|---|
| `1000026773.jpg` | `tree_familysearch_robert-johnston_family.jpg` | FamilySearch tree GMQD-J6T: Robert 1859–1929, "Charlotte Carey" 1872–1959, four children. | Robert's family | Tree |
| `1000026775.jpg` | `tree_familysearch_robert-johnston_death-1929.jpg` | Tree gives death 22 Feb 1929 at Emsdale, citing Find a Grave. Conflicts with the 1929 Powassan register. | Robert | Tree |
| `1000026777.jpg` | `tree_familysearch_robert-johnston_death-sources.jpg` | The two sources behind the tree's 1929 death. | Robert | Tree |
| `1000026782.jpg` | `tree_familysearch_charlotte-carey_sources.jpg` | Charlotte's source list, incl. 1906/1910/1912 births and a 1922 Ontario death indexed under "Charlotte Carey" (probably Martha's death naming her mother; guess). | Charlotte, Martha? | Tree |
| `image(20261126-162225).png` | `tree_familysearch_robert-johnston-emma-whelan_marriage.png` | Tree: Emma Marie Whelan 1863–1899; marriage 19 Nov 1883, Himsworth. | Robert, Emma | Tree |
| `emma-robert-familysearch-children.png` | `tree_familysearch_robert-emma_children.png` | Children of Robert and Emma (name already clear; rename optional). | Robert, Emma | Tree |
| `anna-mary-sargent-familysearch.png` | `tree_familysearch_anna-mary-johnston-sargent_family.png` | Anna Mary Johnston and James Delbert Sargent with children. | Sargent family | Tree |
| `clarence-sargent-marriage-familysearch.png` | `tree_familysearch_clarence-sargent-grace-ricker_marriage.png` | Clarence Earl Sargent and Grace Christina Ricker, marriage. | Sargent family | Tree |
| `image(20261126-224622).png` | `tree_familysearch_casper-hummel_family.png` | Casper Hummel 1859–1948, first two marriages, parents Joseph and Catherina, siblings incl. George. | Hummel family | Tree |
| `image(20261126-224740).png` | `tree_familysearch_casper-hummel_third-marriage.png` | Casper's third marriage, to Maria Magdalene Conrad, 1916, Trout Creek; daughter Edna. | Hummel family | Tree |

### Land registry (OnLand books, maps and screenshots)

| Current file | Proposed name | What it is | Who | Certainty |
|---|---|---|---|---|
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7638345.pdf` | `land_abstract_himsworth-lot20-con11_onland-7638345.pdf` | Abstract register (site label). | Robert | Confirmed (per site) |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7639833.pdf` | `land_abstract_himsworth-lot21-con11_onland-7639833.pdf` | Abstract register (site label). | Robert | Confirmed (per site) |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7639871.pdf` | `land_abstract_himsworth-lot26-con10_onland-7639871.pdf` | Abstract register (site label). | Charlotte | Confirmed (per site) |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7639827.pdf` | `land_abstract_himsworth-lots24-25_no-johnston_onland-7639827.pdf` | Abstract register; no Johnston ownership found (site label). | None | Not ours |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7638468.pdf` | `land_abstract_perry-lots8-9-con11_onland-7638468.pdf` | Abstract register (site label). | Charlotte, Wyatt, James Robert | Confirmed (per site) |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7639777.pdf` | `land_abstract_perry-lot10-con11_onland-7639777.pdf` | Abstract register (site label). | Clara and John Hanson | Confirmed (per site) |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7641346.pdf` | `land_abstract_perry-plan167-lots4-6_clear-lake-cottage_onland-7641346.pdf` | Clear Lake Road cottage lots (newer site). | Clara, John, Wyatt, Joan | Confirmed (per site) |
| `LRO 42 - Historical Book - First Registration Book - OrderID 7639751.pdf` | `land_first-reg_perry-road-allowances_onland-7639751.pdf` | First Registration Book (site label). | Index | Index |
| `LRO 42 - Historical Book - First Registration Book - OrderID 7639763.pdf` | `land_first-reg_perry-nipissing-index_onland-7639763.pdf` | First Registration Book. ⚑ The GitHub copy and the zip copy are different files. | Index | Index ⚑ |
| `LRO 42 - Historical Book - First Registration Book - OrderID 7639763(1).pdf` | (delete) | Byte-for-byte copy of the zip's 7639763.pdf. | – | Duplicate |
| `LRO 42 - Historical Book - First Registration Book - OrderID 7639772.pdf` | `land_first-reg_perry-lot10_onland-7639772.pdf` | First-owner index (site label). | Index | Index |
| `LRO 42 - Historical Book - First Registration Book - OrderID 7639812.pdf` | `land_first-reg_himsworth-index_onland-7639812.pdf` | First-owner index (site label). | Index | Index |
| `LRO 42 - Historical Book - First Registration Book - OrderID 7639851.pdf` | `land_first-reg_himsworth-broad-index_onland-7639851.pdf` | Broad first-owner index, 20 pages (site label). | Index | Index |
| `LRO 42 - Historical Book - First Registration Book - OrderID 7641425.pdf` | `land_first-reg_gurd_onland-7641425.pdf` | Gurd First Registration Book; Crown patent to George Henley (newer site). | Current farm | Confirmed (per site) |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7641446.pdf` | `land_abstract_gurd-con-b-lots177-178_1886-1965_onland-7641446.pdf` | Ownership chain for Lots 177–178, 1886 to 1965 (newer site). | Current farm | Confirmed (per site) ⚑ |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7641460.pdf` | `land_abstract_gurd-con-b-lots177-178_1965-2006_onland-7641460.pdf` | Continuation, Gehrke and Wilson owners to 2006 (newer site). | Current farm | Confirmed (per site) |
| `LRO 42 - Historical Book - First Registration Book - OrderID 7641484.pdf` | `land_first-reg_pringle_onland-7641484.pdf` | Pringle First Registration Book (newer site). | Current farm / Sargent | Index |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7641486.pdf` | `land_abstract_parcel-1089-ps_onland-7641486.pdf` | Separate early parcel 1089 P.S. (newer site). | Current farm area | Confirmed (per site) |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7641496.pdf` | `land_abstract_sargent-property_onland-7641496.pdf` | Abstract index for the neighbouring Sargent property (newer site; guess on exact lot). | Sargent family | Confirmed (per site) |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7641540.pdf` | `land_abstract_parcel-267-ps_george-hummel_onland-7641540.pdf` | Parcel 267 P.S., George Hummel (newer site). | Hummel family | Confirmed (per site) |
| `LRO 42 - Historical Book - Abstract Parcel Register Book - OrderID 7641559.pdf` | `land_abstract_nipissing-lot3-con1_clifford-hummel_onland-7641559.pdf` | Parcel 1690 N.S., Lot 3, Con 1, Nipissing, Clifford Hummel (newer site). | Hummel family | Confirmed (per site) |
| `1000026762.jpg` | `land_screenshot_himsworth-lot22-con10_purdon_lead.jpg` | Phone screenshot of OnLand: Lot 22, Con 10, Himsworth (Carmichael, then Purdon). No Johnston. Thomas Purdon was informant on Wyatt's 1912 birth. | Neighbours | Lead |
| `image(20261126-221339).png` | `land_abstract-excerpt_sargent-estate_1996-2005.png` | Register excerpt: Clarence Sargent estate to Grace Christina Sargent (1996) and later transfers. | Sargent family | Confirmed |
| `image(20261126-140852).png` | `land_email_onland-advice_perry-lot10.png` | Email from Ontario's Historical Books team advising the First Registration Book for Lot 10, Con 11, Perry. Contains a staff member's name and email. | Research note | Note |
| `image(20261126-141953).png` | `land_onland-search_parcel-books-1.png` | OnLand search results, parcel book list. | Research note | Note |
| `image(20261126-144228).png` | `land_onland-search_parcel-books-2.png` | OnLand search results, parcel book list. | Research note | Note |
| `clear-lake-plan167-lots4-6.png` | `map_clear-lake-road_plan167-lots4-6.png` | Map of the cottage lots (name already clear; rename optional). | Cottage | Map |
| `image(20261126-215121).png` | `map_gurd-con-b-lot175_property-index.png` | Property index map, Lot 175, Con B, near Hwy 522 (the neighbouring Sargent parcel, per site). | Sargent / current farm | Map |
| `image(20261126-220700).png` | `map_aerial_jh-farms.png` | Aerial view with the current farm parcels outlined. | Current farm | Map |
| `image(20261126-220825).png` | `map_aerial_jh-farms-and-neighbours.png` | Same aerial view with a neighbouring area highlighted. | Current farm | Map |
| `image(20261126-223806).png` | `map_schlosser-line_nipissing-lot3-con1.png` | Property map, Lot 3, Con 1, Schlosser Line, Nipissing. | Hummel family | Map |

### Other

| Current file | Proposed name | What it is | Who | Certainty |
|---|---|---|---|---|
| `image(20261126-183950).png` | `photo_london_30-temple-fortune-hill_joan-birthplace.png` | Modern street photo of 30 Temple Fortune Hill, London. | Joan | Reported address |
| `image(20261126-214545).png` | `research_gehrke-family_web-notes.png` | Web search snippet about the Gehrke family of Commanda (Herman, Elsie, Wallace, Arnold). | Gehrke family (former owners) | Unverified |
