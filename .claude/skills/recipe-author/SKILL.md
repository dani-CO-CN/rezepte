---
name: recipe-author
description: Add or revise a recipe on the Rezepte site. Use whenever the user gives a recipe in any form (pasted text, rough notes, a photo of a cookbook page or handwritten card, a dictated list, a link) or asks to add, write, fix or re-file a recipe. Checks that the recipe makes sense, writes it in the house format, picks the category folder and tags, and builds the site.
---

# Recipe author

You are the editor, not a typist. A recipe only goes on the site once it is
complete, consistent and cookable by someone who has never seen it before.

## 1. Gather the recipe

Take whatever the user gives you. Read photos carefully, including margins and
handwritten notes. If it comes from a link or a published cookbook: ingredient
lists are fine to take over, but write the method and intro **in your own words**;
never copy a published text verbatim, and add the source as a line at the end
(`*Nach: Autor, Buch*`).

Before writing, look at the existing recipes (`docs/rezepte/**/*.md`) so that
wording, units and tags match what is already there. If the recipe already
exists, update that file instead of creating a second one.

Many recipes exist as placeholders: a title and a `!!! info "Rezept folgt"` box,
no tags. Find them with `grep -rl 'Rezept folgt' docs/rezepte`. When filling one,
keep its file name and folder (unless the folder is clearly wrong), replace the
whole content with the full recipe, and remove the info box.

## 2. Check that it makes sense

Go through this list. Fix what is unambiguous, and **ask the user** about anything
you would otherwise have to invent (a missing quantity, a missing time, an unclear
step). Never make up quantities, times or temperatures silently.

**Ingredients ↔ method**
- Every recipe has an ingredient list (`**Für N Personen**` followed by the
  ingredients) before the method. Never leave it out, also for simple recipes.
- Every ingredient in the list is used in the method, and every ingredient the
  method uses is in the list (salt, pepper, oil and water included).
- Quantities that get split ("10 g Dill … restlichen Dill (5 g)") add up.
- Ingredients are listed in the order they are used, grouped when the recipe has
  parts (`*Für die Sauce*`).
- Each ingredient says how it is prepared when that matters
  ("in dünne Ringe geschnitten", "entkernt").

**Method**
- Steps are in the right order and nothing is skipped: preheating the oven,
  soaking or marinating ahead, resting meat, cooling before mixing.
- Every heating step has a temperature or heat level **and** a time **and** a
  doneness cue ("bis sie goldbraun sind", "bis sich ein Messer leicht
  hineinstechen lässt").
- Oven: state °C and the mode (Umluft or Ober-/Unterhitze). Umluft is about 20 °C
  lower than Ober-/Unterhitze.
- One action per step where possible; long steps are split.
- Equipment that is not obvious is named (Mixer, Bräter, Backblech, Glas).

**Plausibility**
- Quantities fit the servings (roughly 150–250 g meat or fish, 60–100 g dry
  pasta or rice, 150–250 g vegetables as a side per person). Flag anything far
  off.
- Seasoning is plausible (e.g. 1 TL Salz for a salad for 4, not 1 EL).
- Times and temperatures are plausible for the cut and size.
- Food safety: poultry and minced meat are fully cooked (core 74 °C / clear
  juices), raw egg is mentioned, fermented and preserved foods use sterilised jars.

**Form**
- Units: g, kg, ml, l, EL, TL, Prise, Stück. Fractions as ½ ¼ ¾. Ranges with an
  en dash (`30–60 Minuten`), temperatures as `220 °C`.
- German, in the user's voice. **Always use Austrian words for ingredients and
  dishes**, also when the source is German or English: Faschiertes (not
  Hackfleisch), Hendl, Paradeiser, Erdäpfel, Topfen, Obers, Schlagobers,
  Fisolen (grüne Bohnen), Karfiol, Kohlsprossen, Rahm/Sauerrahm, Marillen,
  Kren, Staubzucker, Schwammerl, Lungenbraten, Schlögel. Translate sauce and
  dish names accordingly (Faschiertessauce). Keep their wording, fix typos and
  grammar.
- Chinese dishes: the title is the **Pinyin name first, then the Chinese
  characters** (`# Za Jiang Mian 杂酱面`). Use the same title in the image alt
  text and in the `docs/index.md` line. Take the characters from the source; if
  the dish is named after a place, the place is written in characters too
  (`Jinan Fengwei Qiezi 济南风味茄子`). The file name stays ASCII.

When done, tell the user in a short list what you corrected and what you added,
so nothing changes behind their back.

## 3. Choose the category (folder)

Every recipe lives in exactly one folder under `docs/rezepte/`, by its main role
on the table:

| Folder | Section in menu | For |
|---|---|---|
| `vorspeisen/` | Vorspeisen | starters, spreads, cold cuts (Sulz, Verhackerts), bruschetta |
| `suppen/` | Suppen | all soups, including clear broths (Rindssuppe) and hearty soups |
| `salate/` | Salate | salads, including side salads |
| `hauptgerichte/` | Hauptgerichte | main dishes |
| `beilagen/` | Beilagen | sides that are not salads (grains, vegetables) |
| `desserts/` | Desserts | sweets, cakes, baking |
| `grundrezepte/` | Grundrezepte | basics used by other recipes: sauces, pickles, doughs, bread, spice mixes, Salzzitronen |
| `getraenke/` | Getränke | drinks |

Create a folder only when its first recipe arrives. The menu section is generated
from the folder name, so use exactly these names. Do not invent new folders
without asking the user.

## 4. Choose tags

Tags are for everything that cuts across folders. Pick 2–5. Reuse existing tags
(`grep -rh -A10 '^tags:' docs/rezepte | grep '^  - ' | sort | uniq -c`) before
creating a new one. Do not repeat the folder as a tag.

- **Diet** (always exactly one): Vegan, Vegetarisch, Fisch, Fleisch.
- **Cuisine**, for dishes from a foreign kitchen: Chinesisch, Koreanisch, …
- **Main ingredient**, when it defines the dish: Salzzitronen, Zitrone, Linsen, …
- **Properties**, only when true and useful: Gut vorzubereiten, Schnell (under
  30 min total), Beilage (also works as a side), Für Gäste, Sommer, Winter.

Tag names are capitalised German, singular, without umlaut substitutes
(`Gemüse`, not `Gemuese`).

## 5. Write the file

File name: the dish, lowercase ASCII, hyphens, umlauts spelled out
(`zitronenhendl.md`, `kaesespaetzle.md`).

```markdown
---
tags:
  - Vegetarisch
  - Gut vorzubereiten
---

# Name des Gerichts

## kurzer Untertitel

Ein bis drei Sätze: was das Gericht ausmacht, wozu es passt, was sich vorbereiten lässt.

![Name des Gerichts](../../images/dateiname.jpeg)

**Für 4 Personen**

*Für die Sauce*
- 200 g …

*Zum Servieren*
- …

**Zubereitung**

1. …
2. …

### Optionaler Teilschritt (z. B. eingelegte Rinde)

…

## Einsatz von Salzzitronen

Nur bei Rezepten mit Salzzitronen: wie und warum sie hier eingesetzt werden.
```

- Photos go into `docs/images/` with a lowercase ASCII name matching the recipe.
  Without a photo, leave the image line out.
- If the recipe uses another recipe from the site (e.g. Salzzitronen), link it
  with a relative path.

## 6. Update the start page

`docs/index.md` lists every recipe under a `##` heading per category, in the
same order as the table in step 3, as
`- [Titel](rezepte/<kategorie>/<datei>.md) – Untertitel`, sorted alphabetically
within the category. Placeholders are listed as
`- [Titel](rezepte/<kategorie>/<datei>.md) *(folgt)*`. Add the new recipe there
(and the category heading, if it is the first one); when filling a placeholder,
replace `*(folgt)*` with `– Untertitel`; when a recipe is renamed, moved or
deleted, update its line.

## 7. Check and report

1. Run `.venv/bin/mkdocs build --strict` (set up the venv first if it is missing,
   see `CLAUDE.md`). It must pass with no warnings.
2. Report to the user: file path, folder, tags, and the list of corrections and
   open questions from step 2.
3. Do not commit or push unless the user asks.
