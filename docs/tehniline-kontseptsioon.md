# Tehniline kontseptsioon — „Kes koputab uksele?”

> Versioon: 0.1 · 30.11.2026  
> Staatus: **tehniline ettepanek**, mitte kinnitatud spetsifikatsioon.  
> Sisulised eesmärgid: [loo-kontseptsioon.md](./loo-kontseptsioon.md).

## 1. Toote määratlus

Mobiilikeskne, piltide ja lühikese jutustusega **interaktiivne digiraamat**. Eesmärk on avada Eesti ja Euroopa talvekommete ootamatuid ajaloolisi seoseid, mitte esitada tavapärast blogi, entsüklopeediat või lõputut valikupuud.

**Soovitatav lugemismudel:** üks kureeritud põhijutustus, peatükkide sees vertikaalne liikumine, valikuline süvakiht ja piiratud kõrvalrajad, mis toovad lugeja põhiloosse tagasi. Kõrvalraja avamine ei tohi hävitada lugemisjärge.

## 2. Olemasolev lähtepunkt (main, 30.11.2026)

- Ühe failina toimiv `index.html`, kus HTML, CSS, JavaScript ja peatükkide sisu on koos.
- Mobiiliraam (lauaarvutis maksimaalselt umbes 430 px), täisekraanilised vertikaalselt keritavad peatükivaated koos `scroll-snap`-iga.
- Peatükkide detailivaated, horisontaalne pildigalerii, viidete loend ja brauseri `speechSynthesis`.
- Illustratsioonid luuakse praegu JavaScriptis stiliseeritud SVG-dena (`makeArtSVG`); see ei ole veel arhiivipiltide süsteem.
- See dokument **ei muuda** töötavat prototüüpi ega väida, et allpool kavandatav failipuu on juba olemas.

## 3. Arhitektuuri lähtevalik

**Esimene teostus:** staatiline HTML + CSS + vanilla JavaScript, GitHub Pages. Ei vaja alguses Reacti, serverit ega andmebaasi. Sisu ja rakenduskood eraldada järk-järgult, vältides prototüübi täielikku ümberkirjutamist.

Võimalik tulevane struktuur:

```text
joulud/
├── index.html
├── src/
│   ├── app.js
│   ├── reader.js
│   └── styles.css
├── content/
│   └── et/
│       ├── chapters.json
│       └── discoveries/
│           └── 001-kes-koputab.json
├── assets/
│   ├── images/
│   └── audio/
└── docs/
    ├── loo-kontseptsioon.md
    └── tehniline-kontseptsioon.md
```

Esialgu on **JSON kõige väiksema keerukusega lahendus**. Markdown on alternatiiv, kui vajame toimetajale mugavamat kirjutamisvormingut; brauseris vajab see parserit või ehitusetappi. Vältida sama sisu dubleerimist HTML-is ja JSON-is.

## 4. Sisumudel ja allikakriitika

Iga avastus on iseseisev sisuelement, millel on püsiv `id`, pealkiri, lühike põhijutustus, illustratsioonid, allikad ja vajadusel süvatekst. Allikaid ei tohi segada tõlgendustega.

```json
{
  "id": "001-kes-koputab",
  "title": "Kes koputab uksele?",
  "lead": "Miks tulevad kingitoojad eri maades eri päevadel?",
  "body": ["Lühike jutustuse lõik."],
  "deepDive": ["Põhjalikum selgitus."],
  "media": [
    {
      "src": "assets/images/naide.webp",
      "alt": "Kirjeldav alternatiivtekst",
      "caption": "Pildi kirjeldus",
      "sourceId": "src-001"
    }
  ],
  "claims": [
    {
      "text": "Kontrollimist vajav ajalooline väide.",
      "status": "hypothesis",
      "sourceIds": ["src-001"]
    }
  ],
  "sources": [
    {
      "id": "src-001",
      "citation": "Bibliograafiline viide või arhiivisäilik",
      "url": null,
      "rights": "kontrollimata"
    }
  ]
}
```

Näide kirjeldab **skeemi, mitte avaldamiskõlblikku sisu**. `status` võib olla `verified`, `interpretation` või `hypothesis`. Avaldamiseelne kontroll peab kinnitama ka pildi allika, kasutusõiguse ja korrektse autoriviite. Tundmatute õigustega pilte mitte automaatselt avaldada.

## 5. Kasutajaliides ja navigeerimine

- **Avaleht:** tööpealkiri, üks keskne küsimus, nupp „Alusta” ja võimalus jätkata poolelijäänud kohast.
- **Põhijutustus:** üks selge avastus korraga, suur pilt, lühike tekst; lugemine toimib ka ilma heli või animatsioonita.
- **Süvakiht:** avanev paneel pikema selgituse, allikate ja pildikirjeldustega; sulgemisel säilib lugemispositsioon.
- **Galerii:** eraldi pildivaade, ajaloolise pildi juures kuupäev, päritolu ja õigusteave; suum ainult siis, kui see on kasutatav.
- **Kõrvalrajad:** maksimaalselt paar sisuliselt põhjendatud hargnemist avastuse kohta, nähtav tee tagasi.
- **Lugemisjärg:** püsiv URL fragment või marsruut iga avastuse jaoks; `localStorage` võib mäletada viimast vaadet, kuid peab toimima ka ilma salvestuseta.
- **Ligipääsetavus:** semantiline HTML, klaviatuur ja ekraanilugeja, fookuse haldus modaalides, tekstisuuruse muutmise võimalus, `prefers-reduced-motion`, piisav kontrast; vältida kasutajapoolse suumimise keelamist.
- **Mobiil:** väikesed ekraanid, puutežestide kõrval alati nähtavad juhtnupud; `100dvh` ja `scroll-snap` vajavad eri brauserites testimist.

## 6. Heli ja keeled

- **MVP:** brauseri Web Speech API `speechSynthesis` kui lisafunktsioon. Häälte olemasolu, eesti keele kvaliteet ja taustal jätkamine sõltuvad seadmest; heli ei tohi olla ainus viis sisu saada.
- **Hiljem:** toimetatud helifailid koos selge esituse/peatamise ja tekstiga sünkroniseerimise võimalusega.
- **Keeled:** esimene avaldatav sisu eesti keeles; liidese tekstid ja sisu asuvad eraldi, et tulevikus lisada näiteks inglise või prantsuse keel. Tõlkeid ei eeldata olemasolevaks.

## 7. Pildid, jõudlus ja võrguühenduseta kasutus

- Eelistada optimeeritud WebP/AVIF pilte, sobiva suurusega variandid, `loading="lazy"` ja korrektsed mõõtmed; pildi allikas ja litsents hoida metaandmetes.
- Illustratsioonide allalaaditud koopiad peavad viitama tegelikult olemasolevatele failidele; kontrollida failinimede tõstutundlikkust ja suhtelisi URL-e GitHub Pagesi projektialamteel `/joulud/`.
- **Esimene versioon:** veebis toimiv staatiline sait.
- **Teine etapp:** PWA manifest ja service worker; võrguühenduseta kasutamine ainult eelnevalt salvestatud peatükkidele. Vahemälu uuendamise ja mahu piirangud tuleb eraldi kavandada.

## 8. Etapid ja vastuvõtukriteeriumid

1. **Tehniline korrastus:** eraldada stiilid ja skriptid, korrastada pilditeed; praegune prototüüp peab endiselt töötama GitHub Pagesis.
2. **Ühe avastuse andmemudel:** tõsta üks peatükk JSON-i; renderdada sama kasutajaliidesega, ilma kõiki peatükke korraga migreerimata.
3. **Lugemiskogemus:** püsiv URL, tagasi põhiliinile, süvakiht, mobiili- ja klaviatuuritest.
4. **Sisuline piloot:** kolm allikatega kontrollitud avastust, 15–25 ekraanivaadet; pildid koos õiguste ja viidetega.
5. **Valikuline edasiarendus:** helifailid, mitmekeelsus, PWA/offline, ainult tõendatud vajaduse korral.

**Valmisoleku miinimum:** toimib mobiilis ja lauaarvutis, ei sisalda katkiseid pilte ega linke, peatükk on otse URL-iga avatav, allikad on leitavad, lugemisjärg säilib süvakihist naastes, põhitekst on kasutatav ka ilma JavaScripti helita.

## 9. Lahtised otsused

- Kas põhiliin on rangelt järjestikune või saab avastusi avada ka sisukorrast? **Soovitus:** mõlemad, vaikimisi kureeritud järjestus.
- Kas põhijutustuse tekst esitatakse ühe pika kerimisena või lühikeste täisekraaniliste stseenidena? **Soovitus:** piloodis võrrelda; vältida sunnitud `scroll-snap`-i pikkadel tekstidel.
- Kas süvatekst on samas JSON-is või eraldi failides? **Soovitus:** alguses samas failis, eraldada alles vajadusel.
- Kas ajaloolised illustratsioonid on ainult dokumentaalsed või kasutatakse ka uusi kunstilisi rekonstruktsioone? **Soovitus:** mõlemad, selgelt eristatult.
- Kas ja millal võtta kasutusele PWA? **Soovitus:** pärast töötavat sisulist pilooti.

---

*Dokument fikseerib tehnilise lähteplaani; otsuseid võib piloodi ja kasutustestide põhjal muuta.*
