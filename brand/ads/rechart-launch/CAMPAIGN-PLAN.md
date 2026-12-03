# RECHART Meta kampányterv (keret és leállítási szabály JÓVÁHAGYVA 2026-11-23)

`web-campaign` session, 2026-11-22. Amit Sophie jóváhagy, azt itt **JÓVÁHAGYVA** jelöljük.

## 1. Felépítés

- **1 kampány**: `RECHART_launch_2026` · cél: **Sales (Értékesítés)** · konverziós esemény: **Purchase** (a weboldal datasetje).
- **1 hirdetéscsoport** (a kis költés miatt nem bontjuk szét, így gyorsabban tanul): `UK_cold_interest`
  - Ország: **Egyesült Királyság**. Kor: **28–60**. Nem: mindenki.
  - **Advantage+ audience: BE, érdeklődési körök nélkül** (Sophie, 2026-11-23). A magyar kincses térképes kampány így működött: csak ország és kor, és a Meta maga találta meg a vásárlókat. A kor (28–60) itt csak javaslat a Metának. Ha legalább 28-at kemény határnak szeretnénk, az a „Show more controls” alatti **minimum életkor**.
  - Tartalék, ha december 1-jén gyenge: érdeklődési körök (personal development, self-help, life coaching, mindfulness, journaling, career change, Brené Brown, Psychology Today).
  - Kampánynév az Ads Managerben: „AoSS Rechart First Cold Sales Campaign”. Napi £5 kampányszintű költségkeret (Advantage+ campaign budget), egy hirdetéscsoport, így mindegy.
  - Elhelyezés: **Advantage+ placements, kizárás nélkül** (Sophie, 2026-11-23: vásárlásra optimalizálunk, és a magyar kampány is így futott).
- **Hirdetések, első kör (Sophie, 2026-11-23):** **B1** (80-as évekbeli lány, `b1-80s-girl.md`, JÓVÁHAGYVA), **D** (Draw your other map videó, 4:5 feed+Reels, 9:16 Stories, szöveg a `RECHART-LAUNCH-ADS-v1.md` D részében, JÓVÁHAGYVA), és a 3. a copy session angol hangalámondásos bézs videója (új hanggal és halk zenével, **JÓVÁHAGYVA 2026-11-23**, „Igen, mehet”): **minden elhelyezésben a `beige-drawing_4x5_en.mp4` megy** (a 9:16-osban a felső felirat a Stories/Reels felső 14%-ába esik, ott a profilnév eltakarná). Tartalék: a copy session A–F változatai.
- Korábbi terv: a RECHART copy session 6 változatából (A–F) az első körben a Sophie által kiválasztott **3**. Ha 4 nap után valamelyik egyértelműen gyenge, kicseréljük a következőre.
- **CTA gomb**: „See details” (a Meta alapértelmezése, Sophie 2026-11-23). A sales oldalra visz, nem egyből fizetésre.
- **Hirdetésnevek az Ads Managerben**: `B1_80s-girl_4x5`, `D_other-map_video` (4:5 + 9:16 Stories), `C_beige-drawing_4x5` (4:5 mindenhol). A bézs szövege: `beige-drawing-voiceover.md`.
- **Ki van kapcsolva**: Dynamic creative, Multi-advertiser ads, Optimise website destination, minden Advantage+ creative generation és enhancement (szöveg, CTA, animáció, ad layout details, visual touch-ups, music, overlays). **Be**: Flex media.
- **Advantage+ creative**: a szöveget vagy képet átíró/átalakító javítások KI (hogy a hangod és az akvarellek változatlanok maradjanak). Az elhelyezésekhez igazító vágás maradhat.
- **Céloldal**: minden hirdetés → `https://artofsmallsteps.com/wayfinder-method/` (a Find Your Bearings játék nem része a tölcsérnek).

## 2. Napi keret és futás (Sophie, 2026-11-23: lassan indulunk)

- **£5 / nap**, legalább november végéig. (A magyar B1 is pici kerettel indult, és megtalálta a közönségét.)
- **Fiók-szintű költési limit**: **£50** (JÓVÁHAGYVA, Sophie 2026-11-23) (Ads Manager → Fizetési beállítások → Fiók költési limitje). Végső fék: ennél többet akkor sem költ, ha elfelejtünk ránézni. Később emelhető.
- **December 1.: közös átnézés** a számokkal, és döntés: marad, emeljük, vagy változtatunk.
- **3 január**: az ár £69 lesz, a hirdetésszövegek ár- és dátum-sorait cserélni kell.

## 3. Leállítási szabály (kis kerethez igazítva)

| Ha... | akkor... |
|---|---|
| £15 költés után a link-CTR 0,7% alatt van | a leggyengébb hirdetést cseréljük |
| £20 költés után 0 InitiateCheckout (vásárlás gomb kattintás) | szünet, megnézzük együtt az oldalt és a hirdetéseket |
| **£40 költés után 0 vásárlás** | **szünet**, átnézzük, mit változtassunk |

## 4. UTM-ek

Ads Manager → hirdetés → **URL paraméterek** mezőbe, mindegyik hirdetésnél ugyanez:

```
utm_source=meta&utm_medium=paid_social&utm_campaign=rechart_launch_2026&utm_content={{ad.name}}&utm_term={{adset.name}}
```

Hirdetésnevek: `A_feels-off_4x5`, `B_permission_4x5`, stb. (betű + rövid név + formátum), így a jelentésben is olvasható.

Az UTM-eket csak akkor látjuk, ha van analitika az oldalon (lásd 6.).

## 5. Jelentés formátuma (mindig ebben a sorrendben)

| Időszak | Költés | Kattintás (link) | Oldalmegtekintés (LPV) | Vásárlás gomb (InitiateCheckout) | Vásárlás | Egy vásárlás ára |
|---|---|---|---|---|---|---|

Plusz egy mondat: hol esik le a legtöbb ember (kattintás → oldal, oldal → gomb, vagy gomb → fizetés), és mit javaslok rá.

## 6. Nyitott kérdés Sophie-nak: analitika

Javaslat: **Vercel Web Analytics** bekapcsolása (az oldal már a Vercelen van, nem használ sütit, ezért nem kell hozzá hozzájárulás, és látszanak az UTM-ek). GA4 sütiket használ, csak elfogadás után futhatna, és sok munka egy kis oldalhoz. Kell-e?

## 7. Indulás előtti teszt (pénzköltés előtt)

1. Telefonon: Chrome és Safari, banner, "Igen" / "Nem", oldal, vásárlás gomb.
2. **Facebook és Instagram alkalmazáson belüli böngészőben**: a hirdetés előnézetéből megnyitva végigkattintani az oldalt a Stripe fizetési oldalig (fizetés nélkül).
3. Meta Events Manager → Test Events: PageView, ViewContent, InitiateCheckout látszik.
4. Make: a Purchase szerveresemény tesztje (Sophie saját vásárlásával vagy egy Stripe-ban visszatérített rendeléssel, ezt Sophie csinálja, nem mi).

## 8. Eredmény, 2026-11-23 – 12-03 (Sophie leállította 12-03-án)

| Időszak | Költés | Kattintás (link) | LPV (Meta / Vercel) | InitiateCheckout | Vásárlás | Egy vásárlás ára |
|---|---|---|---|---|---|---|
| 11-23 – 12-03 | £55,01 | 50 | 10 / ~46 | 0 (Stripe: 0 checkout 11-24 óta) | 0 | – |

- D vitte a költés 90%-át (link-CTR ~3,9%), B1 ~3,4%, C alig kapott megjelenést.
- A Meta LPV alacsony, mert a pixel csak süti-elfogadás után fut; a Vercel ~46 FB/IG látogatót mutat (szinte mind mobil, UK).
- **Lemorzsolódás: oldal → vásárlás gomb.** A hirdetés működik, a sales oldal nem konvertál. Következő lépés: az oldal mobilos átnézése hirdetésből érkező szemmel.
- A £50-es fióklimit nem fogta meg a költést (valószínűleg nincs beállítva).
- Vercel UTM-bontás csak fizetős csomagban érhető el.

### 8b. Kiegészítés (Sophie, 2026-12-03): 4 Find Your Bearings feliratkozó

- A kampány alatt **4 új feliratkozó** jött a Find Your Bearings-re (EmailOctopus). Forrásuk nincs mérve, de a hirdetés hozta szinte az összes forgalmat.
- Ha mind a hirdetésből jött: ~46 látogatóból 4 = **~9%**, **~£13,75 / feliratkozó** (£55,01 / 4).
- Tanulság: az oldal nem volt halott, csak a fizetős lépés volt túl messze. Az emberek a közelebbi, ingyenes ajtón léptek be.
- **2026-12-03: élesbe ment a sales page v2** (commit 4f2e381, lásd `SALES-PAGE-v2-DRAFT.md`): ár és gomb az első két képernyőn, ~21 képernyő a 29 helyett.
