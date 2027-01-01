# ⚽ FM27 Talent Hub

A talent hub for **Football Manager 2027** — led by the **Save-Start Tool**
and the **Squad Analyzer**: screenshot your squad, get a sporting-director
report, and plan your first window.

**Live:** https://amirapexx.github.io/fm27-talent-hub/

## 🚀 Save-Start Tool (new, 1 January 2027)

Open it at https://amirapexx.github.io/fm27-talent-hub/save-start.html — or
download [`save-start.html`](save-start.html) and use it **fully offline**:
one 6.7 MB file with the database and OCR embedded, zero network requests.

- **3,995 players, 164 clubs** — Premier League, Championship, La Liga,
  Bundesliga, Serie A, Ligue 1, Eredivisie, plus 26 extra teams (Porto,
  Celtic, Galatasaray, Inter Miami, Flamengo, River Plate…). Raw data in
  [`players-db.json`](players-db.json).
- **Screenshot squad import** — upload your squad screen (tested on a real
  Liverpool save, Spanish UI: 21/21 rows read, 17 matched to the database;
  upload a second scrolled screenshot for the rest). Every player gets a
  future verdict — Keep / Keep—core / Keep—develop / Loan out / Renew now /
  Sell / Replace soon — from age, CA/PA, contract end, wage, value and depth.
- **Sell surplus players** with reasons and estimated income; young high-PA
  players are protected with loan suggestions instead.
- **Best XI + backup per position** for 4-2-3-1, 4-3-3, 4-4-2 and 3-5-2,
  with the CA drop to each backup.
- **Buy suggestions for weak positions** — weakest spots vs league average,
  upgrade targets within your budget, sorted by value.
- **Cheap wonderkids** — U21, budget and position filters, ranked by PA per €m.
- **Full database search & filters** — name, club, league, position, age,
  CA/PA, value.

Data honesty: CA/PA are real FM27 data for 3,243/3,995 players (81.2%,
FMInside + FM27Database, checked 1 January 2027); the rest are estimates
marked `*` in the tool. Values are modeled from CA/PA/age/league to sit on
the in-game scale — close, not exact asking prices, which vary per save.

## 🔍 Squad Analyzer (the headline)

Upload a screenshot of your FM27 squad screen. OCR (Tesseract.js, in-browser,
nothing uploaded) reads your players into a fully editable table — name,
position, age, plus optional **wage, value, contract years and homegrown**
fields that sharpen the verdicts. Tell it your **club level** (title contender
→ lower league) and **formation**, and it runs a transfer model based on how
real clubs actually operate:

- **Position-specific age curves** — GK/CB peak late (28–33 / 26–31),
  full-backs and wingers early (24–28 / 23–27). A 31-year-old striker and a
  31-year-old keeper are not the same problem.
- **Sell scoring for every player** with plain-language reasons and a verdict:
  💰 Sell now / 📅 Sell next summer / 👀 Monitor / ✅ Keep / 🔄 Loan out.
  Factors: age vs peak, peak-value timing (the Brighton/Dortmund model —
  buy 20–23, sell 25–28 before the ~27 value cliff), surplus depth blocking
  younger players, successor already in squad, contract running down,
  wage-bill share (the wage trap), homegrown protection. Title contenders
  keep prime stars; trading clubs are told to sell them at peak.
- **Formation-aware depth** — a 3-5-2 needs 3 CBs and 2 STs; a 4-3-3 doesn't.
  Critical gaps vs thin cover are separated (thin cover = one versatile
  signing or a loan, not five panic buys).
- **Succession planning** — flags positions where the starter is nearing the
  end of his peak with no successor under 25, and a 1/2/3-year timeline of
  who falls off the age cliff.
- **Two contrasting targets per need**, filtered by realism for your club
  level (a relegation side is never told to sign Yamal; if no realistic
  permanent target exists, it says loan/free-agent market instead):
  🌱 development asset vs ⚡ ready starter, each with a **profile archetype**
  to scout (ball-playing CB vs stopper, inverted FB vs overlapping wing-back,
  target man vs false 9…) and age-pyramid fit warnings (no more projects for
  an already-young squad).
- **Squad health score, age pyramid, wage-risk summary and a window plan**
  (this window / next summer / monitor).

## Also inside

- **🌟 Wonderkids** — 105 FM27 wonderkids by position with age, club,
  approximate value and CA/PA where published. Filter, search, star a shortlist.
- **🏫 Academy Talents** — 168 prospects & young graduates, 12 each from 14
  great academies. Reworked 28 Dec 2026 at Amir's direction: no global
  superstars (no Messi/Musiala), just the next wave — Trey Nyoni, Max
  Dowman, Lennart Karl, Thiago Pitarch, Jorthy Mokio… — plus solid
  mid-level graduates like Neco Williams and Sepp van den Berg.
- **🎓 My Academy** — track your own save's prospects, saved in your browser.

## Data (checked 28 December 2026)

FM27 released 10 November 2026. Wonderkids compiled from community lists:
Football Today (26 Nov 2026, names/ages/clubs/values), bet365 via
sortitoutsi (11 Nov 2026, CA/PA for top names), FM Scout revision 3
(14 Dec 2026, cross-check). Values are approximate in-game values at save
start and vary by save; CA/PA blank where no source published them —
nothing invented. Academy talents: researched 28 Dec 2026 (prospects, loanees and young graduates, roughly U23 plus a few mid-20s); ages approx Dec 2026, current clubs best-effort. Archetype labels describe the profile type to scout for;
the database has no attribute data, so it never claims a named player
*is* that archetype.

## Tech

One HTML file. Only dependency: Tesseract.js from CDN for OCR (loaded on
first use). Shortlist, squad and academy live in `localStorage`.
Transfer-engine logic is pure functions, unit-tested in Node against
ageing/young/overstocked sample squads.

## Update 28 Dec 2026 — items 1, 4, 5
- **Bigger OCR database:** +601 senior recognition players (120 per top-5 league, 8 clubs × 15, plus Mohamed Salah at Trabzonspor) in `recognition.json`; OCR now matches against wonderkids + academies + recognition = 790 names. Sources: ScoreArc 2026-27 directories crawled 28 Dec 2026, cross-checked with allthings.how FM27 (23 Nov 2026). Name/pos/age/club only, ages approx Dec 2026.
- **Share report:** 📋 Copy report + ⬇️ Download .txt buttons on the report (health, gaps, sell verdicts, targets, window plan) for Discord/Telegram.
- **Values refreshed:** Yamal £99m→£200m (elite, sources vary/not listed), Cubarsí £272m→£252m, Diomande £123m→£121m, Cavan Sullivan £0→£5m; checked Bouaddi £67m, Estêvão £68m, Dowman £32m, Ngumoha £45m against allthings.how (23 Nov 2026) / FM Workbench (18 Dec 2026). All values approximate ballpark.

## Update 28 Dec 2026 — Famous Academies expanded
- 84 → **168 graduates (12 per club × 14)** in `academies.json`, embedded in `index.html`.
- Notable additions: Messi/Olmo/Grimaldo (La Masia), Nacho/Llorente (La Fábrica), Frenkie de Jong/Mazraoui (Ajax), Cancelo/Guedes (Benfica), Moutinho/Palhinha/Dier (Sporting), Elliott/Wilson (Liverpool), Iwobi/Balogun (Arsenal), Musiala/Solanke/Gallagher/Tomori (Cobham), Sancho/Brahim/Delap (Man City), Bynoe-Gittens/Brunner (Dortmund), Lammens (Brugge), Laimer/Baumgartner/Daka (Salzburg), Xavi Simons/Werner/Forsberg (Leipzig pathway), Yıldız/Tillman/Stiller (Bayern Campus).
- OCR database grows to 874 entries (105 wonderkids + 168 academy + 601 recognition).

## Update 28 Dec 2026 — Academy Talents rework
- Famous Academies → **Academy Talents**: superstars removed (Messi, Musiala,
  Yamal, Trent, Saka-level names), replaced with academy prospects and
  recent breakthrough talents (Trey Nyoni included for Liverpool, as Amir
  asked), keeping mid-level graduates (Neco Williams, Sepp van den Berg).
- Still 168 (12 × 14), ages 16–26, embedded in `index.html`; OCR database
  unchanged in size (874 entries; superstar names remain only in the OCR
  recognition list so screenshots still match).
