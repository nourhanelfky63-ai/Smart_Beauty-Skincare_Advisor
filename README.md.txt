# Smart Beauty & Skincare Advisor

An OWL 2 DL ontology, built in Protégé, that classifies skincare products from what is actually in them, with HermiT doing the classification instead of hand-written labels.

**Course:** CF321 Fundamentals of Artificial Intelligence - Project 2  
**Students:** Nourhan Mohamed - 24030041 | Roaa Mohamed - 24030170 | Haidy Mohamed - 24030061  
**Ontology IRI:** `http://www.iu.edu.eg/cf321/smart-beauty-skincare-advisor/v3#` (version 3.0)

## The idea

A skincare product page tells you the brand, the category, the ingredients and, sometimes, which skin types the brand says it suits. The useful question - *is this product a retinoid product? is it hydrating? does it suit oily skin? should it be used at night?* - is not written on the page. It follows from the ingredients and the definitions.

This ontology models that. Products, ingredients, brands, skin types, skin concerns and product categories are the individuals. Ingredients are organised into classes (retinoids, exfoliating acids, humectants, antioxidants, barrier lipids, soothing agents, sebum-regulating agents, UV filters, irritants). The product classes are then **defined** with OWL restrictions, so a product's classification is derived by the reasoner from its ingredient list, its category and the values the brand states. Change one ingredient and the classification follows automatically - that is what test case T3 demonstrates.

The model is educational. It is not medical advice and it does not diagnose anything.

## Problem, intended user and questions

**Intended user:** a student or a shopper reading a product page, who can see the brand, the category and the ingredient list, and wants the questions the page does not answer.

**Questions the model answers:**

1. Which products belong to a class the page never names - retinoid product, exfoliating product, hydrating, antioxidant, barrier-repair, sebum-control, irritant-containing, fragrance-free?
2. Which products suit a skin type the brand does not state, because their ingredients say so?
3. Which products carry a routine warning - a leave-on retinoid or acid that makes skin photo-sensitive, or anything that belongs in an evening routine?
4. Which products meet two conditions at once - fragrance-free and soothing, fragrance-free and acne-active, broad-suitability, combination-skin friendly?
5. What happens to all of that when one fact in the file changes?

**What it does not answer:** whether a product is safe or suitable for a medical condition, and any price other than the snapshot recorded on 2026-12-12.

## What is in the ontology

- **45 named classes**, 23 of them defined classes with an equivalent definition (the rules in `rules/Logical_Definitions.md`).
- **6 object properties:** `hasCategory`, `inferredSkinTypeAssociation`, `containsIngredient`, `suitableForSkinType`, `targetsConcern`, `manufacturedBy`.
- **7 data properties:** `productName`, `fragranceFree`, `productDescription`, `sourceCheckedOn`, `price`, `SPFValue`, `priceCurrency`.
- **68 named individuals:** 20 products, 25 ingredients, 7 brands, 5 skin types, 6 skin concerns, 5 product categories.
- Disjointness axioms on the six top-level classes and on the five product categories, so a product cannot be two categories at once.

## Repository layout

The files are delivered as a flat set (WhatsApp does not take folders). Create these folders and drop each file in:

| Path | File | What it is |
|---|---|---|
| `README.md` | `README.md` | this file |
| `ontology/` | `SmartBeautySkincareAdvisor_v3_24030041.owl` | the ontology, open this one in Protégé |
| `ontology/` | `SmartBeautySkincareAdvisor_v3_24030041.owl.txt` | the same file as plain text, for places that refuse a `.owl` upload; rename it back to `.owl` |
| `ontology/test-copy/` | `SmartBeautySkincareAdvisor_v3_Test_24030041.owl` | the test copy used in T3, with one assertion removed |
| `data/` | `products.csv` | the 20 products, one row each, with the source URL and the date the page was read |
| `data/` | `product_ingredients.csv` | which ingredient goes into which product |
| `data/` | `product_skin_types.csv` | the skin types the brand states for each product |
| `data/` | `product_concerns.csv` | the skin concerns the brand states for each product |
| `data/` | `ingredients.csv` | the 25 ingredients and the ingredient classes each one belongs to |
| `data/` | `brands.csv` | the 7 brands and how many products each has |
| `data/` | `skin_types.csv`, `skin_concerns.csv`, `product_categories.csv` | the lookup values used by the restrictions |
| `queries/` | `DL_Queries.md` | 23 DL queries, exactly as typed, with the instances the reasoner returned |
| `rules/` | `Logical_Definitions.md` | every rule in Manchester syntax, plus the property axioms and the IF/THEN version |
| `tests/` | `Test_Cases.md` | 8 test cases, Input / Expected / Actual / Result |
| `tests/screenshots/` | `T3_01_before_query.png` ... `T3_08_after_evening_routine.png` | the eight Protégé screenshots for T3. They are not in this flat set; they are already in `T3_RetinoidProduct_Test_Report.pdf`. Drop the PNGs into that folder so the repo carries its own evidence |

## How to open it and run the reasoner

1. Install **Protégé 5.6.x** (desktop version; it needs Java 11 or newer).
2. `File > Open` and pick `SmartBeautySkincareAdvisor_v3_24030041.owl`. If you downloaded the `.owl.txt` copy, rename it to `.owl` first.
3. `Reasoner > HermiT > Start reasoner` (Ctrl+R). The status bar should say the reasoner is active, and no error dialog should appear.
4. Browse with the **Entities** tab (class hierarchy, properties) and the **Individuals** tab (the 20 products). With the reasoner running, a product's Types section also lists the classes that were inferred for it, not only the ones written in the file.
5. Open the **DL Query** tab, type a query from `queries/DL_Queries.md`, tick **Instances** in the Query for panel and press **Execute**.

Query syntax note: the queries use the class **labels** in single quotes, for example `'retinoid product'`, because that is what the Protégé renderer shows. The IRI name of that class is `RetinoidProduct`; both work. Labels are lower case, so the quoting and the case have to match.

## Reproduce every result from a clean clone

Do these in order on a fresh copy of the repo. Each step states the result you should see; if a step does not match, stop there, because that is where the difference is.

**What you need:** Protégé 5.6.x desktop (Java 11 or newer). No plugins, no other tools.

| Step | Do this | You should see |
|---|---|---|
| 1 | Open `ontology/SmartBeautySkincareAdvisor_v3_24030041.owl` (if you only have the `.owl.txt` copy, rename it to `.owl` first - the content is identical) | The class hierarchy shows 45 classes, the Individuals tab shows 68 individuals, no import errors |
| 2 | `Reasoner > HermiT > Start reasoner` | No dialog, status bar says the reasoner is active, `Explain inconsistent ontology` stays greyed out |
| 3 | DL Query: `'retinoid product'`, tick Instances, Execute | 3 instances: CeraVe Resurfacing Retinol Serum, Neutrogena Rapid Wrinkle Repair Retinol Night Moisturizer, The Ordinary Retinol 0.5% in Squalane |
| 4 | DL Query: `'sunscreen with SPF 50 or more'` | 4 instances, and EltaMD UV Clear SPF 46 is **not** one of them |
| 5 | DL Query: `'fragrance-free product'` | 17 instances; the three Neutrogena products whose INCI lists fragrance are absent |
| 6 | `File > Save As` and save a copy as `SmartBeautySkincareAdvisor_v3_Test_24030041.owl`. Never save over the original | Two files now exist; the original keeps MD5 `c6d591b6b2333c4746f4302b5d610e1b` |
| 7 | On the **copy**: Individuals tab > `ceraVeResurfacingRetinolSerum` > Property assertions > delete the row `containsIngredient Retinol`. Then `Reasoner > HermiT > Start reasoner` | The ontology stays consistent |
| 8 | On the copy, run `'retinoid product'` again | 2 instances; CeraVe Resurfacing Retinol Serum is gone. `'photo-sensitive product'` drops from 5 to 4 and `'evening routine product'` from 5 to 4 |
| 9 | Re-run the 23 queries in `queries/DL_Queries.md` on the copy | 20 of them return exactly the same instances; only `'retinoid product'`, `'photo-sensitive product'` and `'evening routine product'` changed, and the product that left each list is CeraVe Resurfacing Retinol Serum |

Steps 3 to 9 are exactly test cases T2 to T7 in `tests/Test_Cases.md`. Step 8 is the changed-fact test the discussion checklist asks for, and T8 gives a second one on a different product (remove `containsIngredient SalicylicAcid` from `ceraVeAcneControlGel`: only one class changes).

## How the reasoning works, in one example

`CeraVe Resurfacing Retinol Serum` is written in the file as a `Serum` and a `LeaveOnProduct`, with `containsIngredient Retinol`. It is **not** written as a retinoid product. The chain is:

1. `Retinol` is an individual of the class `Retinoid`.
2. `RetinoidProduct` is defined as `SkincareProduct and containsIngredient some Retinoid`.
3. The serum is a `SkincareProduct` and it has `containsIngredient Retinol`, and `Retinol` is a `Retinoid`, so it satisfies the restriction.
4. HermiT therefore classifies it as a `retinoid product`.
5. `LeaveOnWithRetinoidOrAcid` (label: photo-sensitive product) is defined as a leave-on product that is a retinoid product or an exfoliating product, so it is classified there too, and `ContainsRetinoidOrAcid` (label: evening routine product) follows for the same reason.

Nothing about those three classes was typed by hand. Remove the one line `containsIngredient Retinol` and all three disappear, which is test case T3.

## The data

- 20 real products from 7 brands (CeraVe, Cetaphil, EltaMD, La Roche-Posay, Neutrogena, Paula's Choice, The Ordinary), all checked on **2026-12-12**.
- Every product row carries the `source_url` of the brand page it came from and the `source_checked_on` date, so any value can be traced back.
- Ingredient lists are the tracked active ingredients, not the full INCI list. The full list is used only for one fact: whether fragrance appears in it, which is what `fragranceFree` records.
- Skin types are recorded only where the brand states them on its own page (14 of 20 products state at least one). Where a page states none, the value is left empty rather than guessed, and the inference from ingredients still works - see T4.
- Prices are in USD as displayed on the page, recorded for the 15 products whose page showed one. No price was added for the other 5.
- SPF is recorded for the 5 sunscreens.

## Test cases

`tests/Test_Cases.md` holds eight cases: the consistency run, category and ingredient queries, the retinol experiment (T3, with the screenshots), a data-property threshold, a negative control, a check that the edit changed nothing else, and a second changed-fact case on a different product (T8). All eight pass. The same file opens with a live demo script that maps the four checks in the discussion checklist to the tests that demonstrate them.

## Design decisions worth knowing

- **Stated vs inferred are separate properties.** `suitableForSkinType` holds only what the brand says. `inferredSkinTypeAssociation` holds only what the reasoner concluded. Keeping them apart means the source data is never confused with a machine conclusion.
- **`sourceCheckedOn` is a string, not `xsd:date`.** `xsd:date` is not in the OWL 2 datatype map; using it would push the file outside OWL 2 DL. The values are still ISO dates (`YYYY-MM-DD`).
- **Skin types, concerns and categories are individuals, not subclasses**, so a product can be described with `value` restrictions without inventing a class per value.
- **The five category classes are defined from `hasCategory`**, so the category and the class stay consistent in both directions.
- **Hybrid sunscreen is a subclass of mineral sunscreen.** A hybrid contains a mineral filter and a chemical filter, so it satisfies both definitions. That is a consequence of the definitions, not an accident.

## Limitations

- The dataset is 20 products. It is big enough to exercise the rules, not big enough to be a product catalogue.
- Ingredient lists are simplified to tracked actives, so a product can be "fragrance-free" while still containing an alcohol, which is exactly what the model shows for the La Roche-Posay Anthelios sunscreen.
- The rules encode label-reading, not dermatology. Nothing here should be read as advice for a real skin condition.