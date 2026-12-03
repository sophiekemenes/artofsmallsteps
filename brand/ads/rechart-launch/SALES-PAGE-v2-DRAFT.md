# RECHART sales page v2: belső vázlat (DRAFT)

- **Státusz:** VÁZLAT Sophie-nak. Az élő oldalhoz (`site/src/pages/wayfinder-method/index.astro`) még nem nyúltunk.
- **Írta:** `web-campaign` session, 2026-12-03.
- **Miért:** a hirdetés 2 hét alatt ~46 embert hozott az oldalra, de egyikük sem kattintott a vásárlás gombra. Két visszajelzés is jött: (1) az oldal nagyon hosszú, (2) a „Becalmed” szót még az angol anyanyelvűek is nehezen értik.
- **Cél:** az első két képernyőn kiderüljön, mi ez, mennyibe kerül, mikor indul, és legyen ott egy gomb. Az oldal hossza kb. 29 képernyőről **kb. 13-ra** csökken.
- **Szabályok:** nincs em dash; brit helyesírás; Magyarország nincs megnevezve; csak igaz állítások (hangos változat: lásd 7. pont).

---

## 1. Az új sorrend röviden

| # | Szakasz | Mi történik vele | Becsült mobil-képernyő |
|---|---|---|---|
| 1 | **Nyitás (hero)** | ÚJ szöveg, a „Becalmed?” helyett | 1 |
| 2 | **Ajánlat-doboz + gomb** | ÚJ: mi ez, ár, indulás, gomb, visszafizetési ígéret | 1–2 |
| 3 | **Ráismerés** | A „Not in a storm” és a „You don't need to fix your life” összevonva, rövidebben | 2–3 |
| 4 | **Négy állomás** | Marad (a kattintható térkép), a „Meet your inner Wayfinder” 2 mondatra rövidül előtte | 4–6 |
| 5 | **Mit kapsz + ár + gomb (2.)** | Marad, kicsit rövidebben | 7–8 |
| 6 | **Kinek szól** | Marad (az 5 gondolatbuborék jó és rövid) | 9 |
| 7 | **Sophie** | A „Hi, I'm Sophie” és az „A little more about me” egy szakaszban, + 1 vélemény | 10–11 |
| 8 | **Kérdések (FAQ)** | Marad, + egy új kérdés: „What happens after I buy?” (ide kerül a mostani „One more thing” levél lényege) | 12 |
| 9 | **Zárás + gomb (3.)** | Marad, a „free taste” link a Find Your Bearings saját oldalára mutat | 13 |

**Ami kikerül a sales oldalról:**
- **A Find Your Bearings feliratkozó blokk** (most az ár ELŐTT van). Van saját oldala (`/wayfinder-method/find-your-bearings/`), oda mutat egy kis link alul. Aki ingyen akar játszani, megtalálja, de nem az ár elé kerül.
- **„The Philosophy”** szakasz („You don't need the whole map…”). Szép, de ugyanazt mondja harmadszor. Egy mondata a zárásba kerülhet.
- **„One more thing, before you click”** levél: a lényege a FAQ-be kerül.
- **Vélemények: 7 helyett 3.** Javaslat: Laura N. („soul-healing angles”), Attila S. („it respects your pace”), Zsolt M. („not just fooling around, real value”). Ez a három három különböző félelmet válaszol meg: túl komoly lesz-e, túl tolakodó lesz-e, túl játékos-e.
- **„What's underneath the play” pszichológia-lenyíló**: maradhat lenyitva csukott állapotban a Sophie-szakaszban, nem foglal helyet.

---

## 2. Nyitás (hero): három változat, válassz egyet

A cél: aki a hirdetésből jön, ugyanazt a gondolatot lássa elsőnek. A legtöbb költést a „Draw your other map” videó vitte, a második a „I don't know what I want” (B1).

### A) A térkép (a D videóhoz illik, ez vitte a költés 90%-át)

> # Maybe you don't need a new life.
> ## Just a different map.
>
> RECHART is a 15-lesson course by email for the moment when nothing is particularly wrong, but nothing feels particularly right, either.

### B) A kérdés (a B1 hirdetéshez illik) ← **SOPHIE VÁLASZTÁSA, 2026-12-03**

> # “So what do you actually want?”
> ## If that question makes you go quiet, you're in the right place.
>
> RECHART is a 15-lesson course by email that helps you find out, one small step at a time.

### C) A rossz-de-nem-baj (a mostani oldal legerősebb sora)

> # Nothing is particularly wrong.
> ## But nothing feels particularly right, either.
>
> RECHART is a 15-lesson course by email for pausing, finding your bearings and working out what comes next. Without burning your life down first.

**A kép marad** (a kis vitorlás a nyugodt vízen), csak kisebb, hogy a gomb is beférjen. A kép `alt` szövegéből és a megosztási előnézetből (og:title) is kikerül a „Becalmed”.

---

## 3. Ajánlat-doboz (közvetlenül a nyitás alatt)

> **RECHART · The Wayfinder Method**
>
> - 15 short lessons by email, one every two days
> - Starts Sunday 3 January 2027, then at your own pace
> - The full 126-page workbook to keep
>
> **£39** ~~£69~~ until 3 January
>
> [ Come aboard for £39 ]
>
> 14-day money-back promise. No questions asked.
>
> *I'm a head-first kind of person. Show me what's inside ↓*

(Az utolsó sor a mostani oldalról jön, csak most a lefelé görgetésre hív, nem a gomb helyett.)

---

## 4. Ráismerés (összevont, rövidebb)

> ### Not in a storm. Just… stuck?
>
> You have a life. A job. People. Responsibilities. Maybe even a perfectly decent coffee machine. You keep going because, well, that's what you do. And somewhere in the middle of all that functioning, a small voice starts asking:
>
> **“Is this still what I want?”**
>
> You don't need a crisis to ask a different question. And you don't need to fix your life. You need to step back far enough to see what's actually going on, and then, rather than making seventeen questionable decisions in a moment of existential enthusiasm, explore. Curiously. At your own pace.

(Csak a meglévő mondataid, összefésülve. Kimarad: „Maybe you've outgrown a version of yourself…” bekezdés és a Reframe második fele.)

---

## 5. A módszer + négy állomás

Előtte a „Meet your inner Wayfinder” két mondatra:

> ### Meet your inner Wayfinder
>
> Polynesian wayfinders cross whole oceans without instruments, reading the swell, the wind, the birds and the stars. In RECHART you do something similar with your own life: you think, play, write, draw and look at yourself from every possible direction. (I've never believed self-knowledge has to happen with a straight face in front of a beige background.)

Utána a **kattintható 4 állomás változatlanul**. A „Ship's log” 0. állomásánál a „Weather: becalmed, hazy” helyett: **„Weather: still, hazy”**.

---

## 6. Mit kapsz + ár + gomb

Marad a mostani „What you pack for the trip” lista és ár-doboz. Egyetlen változtatás: a „Ready to go beyond the first insight?” cím helyett (ez az ingyenes játékra utal vissza, ami már nem lesz előtte):

> ### What you pack for the trip

---

## 7. Kinek szól

Változatlan: „For the person with a perfectly reasonable answer to ‘How are you?’” + az 5 buborék + Attila S. véleménye.

---

## 8. Sophie (egy szakaszban)

> ### Hi, I'm Sophie. Your first mate, if you'll have me.
>
> If you decide to climb into your boat as its captain, I'll be your first mate on the way. (Okay, that might be a tiny bit cheesy. I'm keeping it.) The order matters, though: you're the captain. I'm the first mate.
>
> I've been sailing the sea of change myself for a long time: the storms, the whirlpool, and the moment when the wind simply disappears and you sit motionless in the middle of a huge ocean. The only reason I dare to say I can help is that I've already done it, for myself and for others.
>
> **10 years** of running this programme · **100+** people have taken the journey
>
> [+ See the psychology behind it] (csukva)

+ Laura N. véleménye.

---

## 9. Kérdések

A mostani 8 kérdés marad, + egy új az elejére:

> **What happens after I buy?**
> Find Your Bearings, a short game for your imagination, is yours straight away. In December I'll write to you a couple of times, so the waiting doesn't feel like waiting. Then on Sunday 3 January your first lesson arrives, and a new one every two days after that.

---

## 10. Zárás

> ## Your life doesn't need a dramatic plot twist.
> Just a little room to reconsider what's next.
>
> [ Start for £39 ]
>
> *Not ready yet? Try Find Your Bearings, free →* (link a saját oldalára)

+ Zsolt M. véleménye a gomb fölött.

---

## 11. Süti-ablak mobilon

Most az első képernyő alsó harmadát takarja. Javaslat: mobilon **keskeny sáv az alján** (egy sor szöveg + két gomb), a hosszabb magyarázat a „More about cookies” mögött. A szöveg nem változik, csak a megjelenés. Ez a `legal-pages` sessiont is érinti (ők gazdái a sütiszövegnek), a megjelenést én csinálom.

---

## 12. Nyitott kérdések Sophie-nak

1. ~~**Melyik nyitás?**~~ **B, a kérdés** (Sophie, 2026-12-03).
2. **A gomb szövege:** „Come aboard for £39” vagy maradjon „Start the Wayfinder journey”?
3. **Hangos változat:** a „What you pack” lista azt írja: „Audio for every lesson”. A hirdetésszöveg szerint ez még nem létezik. **Igaz már?** Ha nem, ki kell venni, mert ez ígéret egy fizetős terméknél.
4. **Melyik 3 vélemény** maradjon (a javaslatom: Laura, Attila, Zsolt)?
5. **Január 3. után:** az ajánlat-dobozból kikerül a „Starts…” és az áthúzott ár; erre a végleges változatban külön sort írunk.

---

## 13. Repeat after me (Sophie saját szövege, JÓVÁHAGYVA 2026-12-03)

Helye: sötétkék sáv közvetlenül az utolsó vásárlás gomb előtt (a „Your life doesn't need a dramatic plot twist” fölött).

> **Repeat after me**
> *(Out loud, if no one's listening. Quietly, if they are.)*
>
> I am the captain of my vessel.
> Sometimes I don't feel it, but if I close my eyes, I can feel the wood of the wheel under my palm. I remember this feeling, and I never want to forget it.
> The wind is my friend. The stars will guide me.
> Everything I need is already mine. I just need to dig it up, like a buried chest full of treasure.
> I can rechart my journey.
> I deserve a clearer path.
> I no longer want to live in the fog.
> The world would be a far better place if more people found their true north…

Javítások Sophie diktált szövegéhez képest: feelind → feeling; forget → forget it; unearth them / treasures → dig it up / treasure; exists in fog → live in the fog; will be a way better place if more people find → would be a far better place if more people found; steering wheel → wheel. „I deserve a clearer path”: Sophie választása. A zárójeles sor a `web-campaign` javaslata, Sophie jóváhagyta.

## 14. Ami az előnézetben már kész (2026-12-03)

- B nyitás, ajánlat-doboz, „Come aboard for £39” gomb (3 helyen).
- Új sorrend; a Find Your Bearings feliratkozás a GYIK után (csak ezen az oldalon van feliratkozó űrlap, ezért nem vettük ki).
- Telefonon a négy állomás keskeny sorokként, a hajónapló a megérintett sor alatt.
- Süti-sáv telefonon (Tracking.astro, csak a megjelenés).
- Repeat after me sáv.
- A hangos leckék sora marad: Sophie szerint decemberben elkészülnek, még az első lecke előtt.
