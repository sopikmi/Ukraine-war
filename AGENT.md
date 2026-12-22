# Denní agent SITREP Rusko–Ukrajina

Tento soubor je závazný návod pro automatický denní běh, který aktualizuje stránku
`index.html` (GitHub Pages, repozitář `sopikmi/ukraine-war`, větev `main`).
Každý běh začíná bez paměti, proto vše potřebné je zde.

## Cíl běhu
1. Zjistit, co se ve válce změnilo za posledních ~24 hodin.
2. Aktualizovat denní sekci, archiv a denně se měnící čísla v `index.html`.
3. Commitnout a pushnout do `main` (GitHub Pages se přegeneruje sám).
4. Poslat Michalovi krátké shrnutí v češtině.

## Zdroje (v tomto pořadí)
### Jak získat adresy (závazné – jinak WebFetch selže)
WebFetch v běhu bez obsluhy načte bez schválení jen adresu, která už v běhu „vznikla“: z výsledku WebSearch
nebo jako odkaz na stránce, kterou jsi už načetl. Adresu poskládanou ze vzoru (dosazené datum) nebo vloženou
z tohoto návodu bere jako vymyšlenou a čeká na schválení, které nikdo nedá – a po prvním zamítnutí zablokuje i další.
Proto NIKDY nefetchuj adresu, kterou jsi neviděl ve výsledku WebSearch nebo v odkazu načtené stránky:
1. Nejdřív WebSearch (např. `criticalthreats.org Russian Offensive Campaign Assessment <Month> <d>, <yyyy>`,
   `mod.gov.ua total russian combat losses in Ukraine as of <Month> <d>, <yyyy>`) a fetchuj jen adresy z výsledků.
2. Když vyhledávání nejnovější den ještě nezná, načti nejnovější nalezenou stránku a pokračuj po odkazu na novější
   (stránky GŠ i ISW odkazují na další dny; výpis `criticalthreats.org/analysis` použij, jen když ho najdeš vyhledáváním nebo v odkazu).
3. Po chybě oprávnění (PROVENANCE_REQUIRED / „permission request not answered“) stejnou adresu neopakuj, jdi cestou 1–2.

- **ISW** – Russian Offensive Campaign Assessment na zrcadle criticalthreats.org (understandingwar.org je pro WebFetch blokovaný). Adresy mají tvar `…/analysis/russian-offensive-campaign-assessment-<month>-<d>-<yyyy>`, někdy s náhodnou příponou (např. `october-10-2026-6acac61e77f69`) – proto ji nehádej, ber ji z vyhledávání/odkazu (viz výše). Pokud nejnovější hodnocení už bylo použito v předchozím sitrepu, nový sitrep NEPIŠ, jen aktualizuj čísla gen. štábu a oznam to Michalovi.
- **Ukrajinský generální štáb** přes MO Ukrajiny: stránky `mod.gov.ua/en/news/total-russian-combat-losses-in-ukraine-as-of-<month>-<d>-<yyyy>` – adresu ber z vyhledávání/odkazu (viz výše), hledej dnešek, pak včerejšek, pak předevčírem. Stránka se může jmenovat i jinak. Minfin.index NEPOUŽÍVEJ – vrací zastaralá data z roku 2025.
- **Britské MO** – Defence Intelligence update (gov.uk / X).
- **Zpravodajství**: Kyiv Independent, Reuters, Meduza/Mediazona, Euromaidan Press.
- **Týdenní mapa fronty – Jomini of the West / Janus Project Global Analysis** (Iván Torres, série „The Marked Case“,
  mapový list RED HORIZON „Ukrainian Theatre of Military Action (TVD)“; Substack `jominiofthewest.substack.com`, zdarma,
  vychází zhruba jednou týdně, obvykle 2–3 dny po konci sledovaného týdne). Každý den jedním WebSearch zjisti, zda vyšlo
  nové vydání (např. `jominiofthewest substack Week <N> <měsíc> <rok>`); adresu ber jen z vyhledávání/odkazu. Pokud nové
  vydání nenajdeš, ponech v bloku poslední známé vydání včetně mapy (převezmi ho z předchozího DAILY). Viz blok `jomini-weekly` níže.
- **valka.online – „Analýza N. dne ruské invaze na Ukrajinu DD.MM.RRRR“** (česká denní analýza, Kolektiv valka.online,
  vydavatel Jan Tofl; přehled: `valka.online/category/aktualni-konflikty/valka-na-ukrajine-denni-analyzy/`). Vychází večer,
  takže ráno ber analýzu z předchozího dne (adresu z vyhledávání nebo z přehledu). Hodí se pro detaily fronty podle směrů,
  geolokace a evropskou pomoc; uváděj ji ve zdrojích. Mapu z ní vlož jen tehdy, když je aktuální (popisek/datum stavu
  nejvýš ~7 dní staré): jako `<figure>` s obrázkem odkazovaným z valka.online (nestahovat), popiskem se stavem k datu,
  „© valka.online“ a odkazem na analýzu. Pozor: analýzy často přebírají starou mapu (např. „stav 24. května 2026“) – takovou nevkládej.
- **Východní křídlo NATO**: jen pokud se ten den stalo něco podstatného (narušení vzdušného prostoru, drony, sabotáže, nasazení jednotek).
- Oryx / Russia Matters / think-tanky jen když vyšla nová data.

### Michalovy oblíbené OSINT zdroje (X a YouTube)
X i YouTube blokují přímé načítání (robots.txt), proto je nečti přes WebFetch na x.com / youtube.com.
Místo toho pro každý udělej jedno WebSearch omezené na posledních ~24–48 h a použij, co najdeš
v čitelné podobě (články, které je citují, přepisy, zrcadla):
- **Majakovsk73** (X, @Majakovsk73) – mapy a posuny fronty.
- **Clément Molin** (X) – francouzský analytik, mapy a souhrny fronty.
- **Denys Davydov** (YouTube) – denní videoshrnutí bývalého ukrajinského pilota.
- **Black Bird Group** (X @Black_BirdGroup, Bluesky blackbirdgroup.bsky.social) – finská OSINT skupina, geolokace,
  mapy fronty a bilance územních změn. Hledej např. `Black Bird Group Ukraine <měsíc> <rok>`; čitelné bývají
  vlákna přes threadreaderapp.com nebo články, které je citují (bsky.app lze zkusit načíst přes WebFetch, jen adresu z vyhledávání).
**Mapy z X (na Michalovo přání):** pod mapy ISW/Jomini patří blok `<div class="x-maps">` (vzor je v aktuálním DAILY v index.html):
oficiální embed nejnovějšího příspěvku Clémenta Molina s mapou (`<blockquote class="twitter-tweet">` s adresou
`x.com/clement_molin/status/<id>`) a profil @Majakovsk73 (`<a class="twitter-timeline">`), plus jeden `widgets.js`.
Adresu nového příspěvku ber jen z výsledku WebSearch (např. `Clément Molin on X map front <měsíc> <rok>`); když nic
novějšího nenajdeš, převezmi blok beze změny z předchozího DAILY. Obsah příspěvků nevidíš, proto z nich nic necituj.
Když nic čitelného nenajdeš, prostě je přeskoč – nevymýšlej, co v příspěvcích nebo videích „asi“ zaznělo.
Když je najdeš, uveď je ve zdrojích denního sitrepu a u tvrzení, která potvrzuje jen jeden z nich, to napiš.

Používej WebSearch a WebFetch. Když zdroj nejde načíst, přeskoč ho, pokračuj a v denním textu to uveď
jednou větou. Nikdy si čísla nevymýšlej a nepřebírej je z paměti – každé nové číslo musí mít zdroj z dnešního běhu.

## Pravidla ověřování čísel (závazná)
- Čísla ber z **primárního zdroje** (Mediazona, CSIS, OSN/HRMMU, MO Ukrajiny, Oryx, vládní a NATO data, renomovaná média citující primární zdroj). Anonymní agregátory (např. wardeathdata.com, factually.co) jako zdroj čísel NEPOUŽÍVEJ.
- Při WebFetch si vždy vyžádej **doslovnou citaci** věty s číslem a datem; shrnutí od fetch nástroje se může mýlit.
- U každého čísla uveď, **k jakému datu nebo období** platí, a ověř, že popis odpovídá zdroji (padlí × celkové ztráty, celkem × jen za rok).
- **Kontrola konzistence:** statistický odhad padlých musí být vyšší než jmenovitý (ověřený) počet; poměr ztrát musí odpovídat číslům v tabulkách; data se nesmí vzájemně vylučovat. Když něco nesedí, číslo nepřepisuj a uveď nesoulad v závěrečné zprávě.
- Údaj, který nejde ověřit, označ („nepodařilo se ověřit“) nebo ho ponech beze změny – nikdy ho nedomýšlej.

## Co upravit v index.html
Upravuj VÝHRADNĚ obsah mezi značkami níže. Značky samotné nikdy nemaž ani nepřejmenovávej,
layout, CSS a ostatní sekce neměň.

| Značka | Obsah |
|---|---|
| `<!--DATE_SHORT-->…<!--/DATE_SHORT-->` | `SITREP · DD.MM.RRRR` (dnešní datum) |
| `<!--DATE_FOOT-->…<!--/DATE_FOOT-->` | `Aktualizace k D. měsíce RRRR.` (český 3. pád, např. „7. říjnu 2026“) |
| `<!--DATE_COVER-->…<!--/DATE_COVER-->` | `D. měsíc RRRR` (1. pád, např. „7. říjen 2026“) |
| `<!--DAILY_START-->…<!--DAILY_END-->` | Dnešní denní sitrep (viz formát níže) – nahraď celý předchozí obsah |
| `<!--ARCHIVE_START-->…<!--ARCHIVE_END-->` | Seznam odkazů na archiv, nejnovější nahoře, max. 14 položek |
| `<!--GS_DATE-->…<!--/GS_DATE-->` | Datum dat gen. štábu, např. `6. 10. 2026` |
| `<!--GS_DATE_SHORT-->…<!--/GS_DATE_SHORT-->` | Totéž krátce, např. `6.10.` |
| `<!--GS_PERSONNEL-->…<!--/GS_PERSONNEL-->` | `~1 xxx 000 (k D.M.RRRR)` – zaokrouhli na tisíce |
| `<!--GS_EQUIP_START-->…<!--GS_EQUIP_END-->` | 6 řádků tabulky techniky (Tanky, Obrněná bojová vozidla, Dělostřelecké systémy, MLRS, Systémy PVO, Letadla) se stejnou HTML strukturou; čísla s mezerou jako oddělovačem tisíců, přírůstek `+N` nebo `—` |

Ostatní analytické sekce (scénáře, ekonomika, NATO, personál…) měň jen tehdy, když vyšla
zásadní nová data, která dosavadní tvrzení zjevně vyvrací – a pak jen dotčenou větu/řádek
se zdrojovým odkazem. V pochybnostech to nech být a jen to zmiň v denním textu.

## Formát denního sitrepu (obsah DAILY)
```html
<p class="intro-text"><b>Stav k D. M. RRRR.</b> Jedna až dvě věty: nejdůležitější vývoj dne.</p>
<figure class="isw-map" style="margin:20px 0;">
      <div style="position:relative;width:100%;height:0;padding-bottom:75%;min-height:420px;border-radius:8px;overflow:hidden;border:1px solid rgba(128,128,128,.25);">
        <iframe src="https://storymaps.arcgis.com/stories/36a7f6a6f5a9448496de641cf64bd375" title="Interaktivní mapa ISW – kontrola území na Ukrajině" loading="lazy" allowfullscreen style="position:absolute;inset:0;width:100%;height:100%;border:0;"></iframe>
      </div>
      <figcaption class="small">Interaktivní mapa: Institute for the Study of War a AEI Critical Threats Project (aktualizuje ISW). <a href="https://storymaps.arcgis.com/stories/36a7f6a6f5a9448496de641cf64bd375" target="_blank">Otevřít na celou obrazovku</a> · <a href="URL_DNESNIHO_HODNOCENI_ISW" target="_blank">dnešní hodnocení ISW se statickou mapou</a>.</figcaption>
    </figure>
<figure class="jomini-weekly" style="margin:20px 0;">
      <a href="URL_VYDANI" target="_blank"><img src="URL_OBRAZKU_MAP_1" alt="Mapa: situace na ukrajinském válčišti (TVD), D.–D. M. RRRR – Jomini of the West / Janus Project Global Analysis" loading="lazy" style="width:100%;height:auto;border-radius:8px;border:1px solid rgba(128,128,128,.25);"></a>
      <figcaption class="small"><b>Týdenní mapa fronty, týden N (D.–D. M. RRRR):</b> Ivan Torres, Janus Project Global Analysis / <a href="URL_VYDANI" target="_blank">Jomini of the West – „Titulek vydání“</a> (datum vydání), © Janus Project Global Analysis, LLC; klepnutím otevřete článek s mapou v plném rozlišení. 1–3 věty z vydání: zisk/ztráta/čistá změna území (km²) celkem i podle strategických směrů, počet střetů, poměr formací, hlavní úsudek s pravděpodobností.</figcaption>
    </figure>
<h3>Fronta</h3>
<p>Souvislý odstavec: kde se bojovalo, ověřené posuny (podle ISW), hlavní směry.</p>
<h3>Údery a protivzdušná obrana</h3>
<p>…</p>
<h3>Politika, jednání, pomoc</h3>
<p>…</p>
<h3>Východní křídlo NATO</h3>   <!-- jen když se něco stalo -->
<p>…</p>
<p class="small">Zdroje: <a href="…" target="_blank">ISW</a>, <a href="…" target="_blank">…</a>.</p>
```
Pravidla stylu: čeština, věcný OSINT tón, souvislé odstavce (ne odrážky), u tvrzení jedné strany
uveď, že jde o tvrzení strany konfliktu. Bez propagandy, bez spekulací. Celkem cca 250–450 slov.
Odkazy vždy `target="_blank"`.

### Mapa ISW (povinná součást denního sitrepu)
- Statický obrázek mapy z criticalthreats.org NEVKLÁDEJ – web blokuje zobrazení na cizích stránkách.
- Místo toho vždy vlož blok `<figure class="isw-map">` z formátu výše: interaktivní mapu ISW (iframe ArcGIS StoryMaps, adresa je stálá a ISW ji sám aktualizuje)
  a v popisku odkaz na dnešní hodnocení ISW (URL_DNESNIHO_HODNOCENI_ISW = adresa hodnocení na criticalthreats.org, ze kterého jsi čerpal).
- Nic z map nekopíruj do repozitáře – autorská práva má ISW.
- Výjimka (na Michalovo výslovné přání): týdenní mapu Jomini of the West / Janus Project VKLÁDEJ jako obrázek – blok
  `jomini-weekly` výše. `URL_OBRAZKU_MAP_1` = přesná adresa obrázku substackcdn.com nad popiskem „Map 1: Situation,
  Ukrainian Theater of Military Action (TVD) …“ v nejnovějším vydání (vyžádej si ji při WebFetch doslova, nesestavuj ji).
  Obrázek jen odkazuj (hotlink), nestahuj ho do repozitáře; vždy uveď autora, © a odkaz na vydání.

## Archiv
- Každý den vytvoř soubor `sitrep/RRRR-MM-DD.html` podle šablony `sitrep/_template.html`
  (doplň datum a stejný obsah jako v DAILY).
- Pokud soubor pro dnešní datum už existuje (opakovaný běh), přepiš ho, nevytvářej duplikát.
- Do ARCHIVE vlož seznam `<ul class="archive-list"><li><a href="sitrep/RRRR-MM-DD.html">D. M. RRRR</a> – krátký titulek</li>…</ul>`,
  nejnovější nahoře, max. 14 položek (starší soubory zůstávají v repu, jen nejsou v seznamu).

## Kontrola před commitem
- `python3 -c "import html.parser,sys; html.parser.HTMLParser().feed(open('index.html',encoding='utf-8').read())"` projde.
- Všechny značky jsou v `index.html` stále přítomné právě jednou (`grep -c`).
- `git diff --stat` ukazuje jen `index.html` a soubor v `sitrep/`.

## Git
```
git fetch origin main && git rebase origin/main
git add index.html sitrep/
git commit -m "SITREP RRRR-MM-DD"
git push origin main
```
Když push selže kvůli konfliktu, jednou udělej `git pull --rebase` a zkus znovu. Nic nemaž, nepřepisuj historii, nepoužívej `--force`.

## Závěrečná zpráva
Česky, 4–8 vět: nejdůležitější vývoj dne, nová čísla gen. štábu (osoby + tanky/dělostřelectvo),
případné výpadky zdrojů, a odkaz na https://sopikmi.github.io/Ukraine-war/ . Zprávu pošli vždy, i když se nic nezměnilo.

## Týdenní kompletní revize (každou neděli)
V neděli udělej nejdřív běžný denní sitrep a potom projdi CELOU stránku, sekci po sekci:

1. **Ztráty na životech** – aktualizuj všechny řádky obou tabulek (Mediazona, WarDeathData, odhady rozvědek, Russia Matters, OHCHR civilní oběti…) na nejnovější dostupná čísla. U každého změněného čísla aktualizuj datum v textu a odkaz na zdroj. Když novější číslo neexistuje, ponech staré.
2. **Ruská tvrzení o ztrátách UA** – doplň nová významná tvrzení a jejich ověření (EUvsDisinfo, ověřovací redakce).
3. **Technika** – kromě tabulky gen. štábu i nezávislé křížové odhady (Oryx, IISS, Kofman) a sekce o efektivitě ofenziv a ztrátách UA techniky.
4. **Personál, ekonomika, kapacita vůči NATO** – nová data o náboru, mobilizaci, rozpočtu, HDP, inflaci, příjmech z ropy, obnově výroby.
5. **Mírová jednání a časová osa** – doplň do časové osy důležité události uplynulého týdne (stejný HTML formát jako existující položky).
6. **Scénáře** – zhodnoť, zda vývoj týdne posouvá pravděpodobnost scénářů; upravuj jen se zdůvodněním a zdrojem.
7. **Východní křídlo NATO** – stav nasazení, incidenty, nové plány; mapu (obrázek) neměň.
8. **Zdroje** – ověř, že odkazy ve „Kompletní seznam odkazů“ fungují; nefunkční nahraď nebo označ.
9. Nadpisy s časovým rozsahem (např. „únor 2022 – srpen 2026“), lede v úvodu a datum „Stav k“ uveď do aktuálního stavu.

Pravidla revize: zachovej strukturu, CSS, id sekcí a všechny značky `<!--…-->`; měň obsah, ne layout.
Každé nové číslo či tvrzení musí mít zdroj z tohoto běhu. Commit pojmenuj `Týdenní revize RRRR-MM-DD`.
V závěrečné zprávě přidej odstavec „Týdenní revize“: co se v kterých sekcích změnilo a co zůstalo bez nových dat.

## Automatická část (GitHub Actions)
Workflow `.github/workflows/daily-update.yml` každé ráno (~6:17 SELČ) spouští `scripts/auto_update.py`:
čísla GŠ (mod.gov.ua, záloha russianwarship.rip API), odkaz na nejnovější hodnocení ISW (blok `<!--AUTO_START-->…<!--AUTO_END-->`)
a data na stránce. Tuto část NEPŘEPISUJ ručně. Log posledního běhu je v `scripts/last_run.log`.
Komentovaný denní text (DAILY) píše automaticky `scripts/ai_daily.py` přes Anthropic API (secret `ANTHROPIC_API_KEY`), log v `scripts/last_ai.log`. Nedělní kompletní revize se dělá jen na Michalovu výslovnou žádost.
