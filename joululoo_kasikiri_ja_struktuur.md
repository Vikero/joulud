# Eesti jõulude hargnev lugu – Peamised pidepunktid ja struktuur

See dokument võtab kokku mobiilse veebiprototüübi (`index.html`) uuendatud kontseptsiooni, struktuuri ja kuue peatüki käsikirja koos allikaviidetega.

---

## 1. Loo kontseptsioon ja hargnev loogika

Lugu ei liigu kronoloogiliselt algusest lõppu, vaid **hargneb nagu detektiivilugu** ühest unustatud kuupäevast (6. detsember – talvine nigulapäev) ning toob kõik ajaloolised ja kultuurilised voolud lõpuks kokku ühte tavalisse Eesti elutuppa.

* **Sügav keskpunkt:** Eesti kodu, pööripäeva pimeduse murdumine (*Yule*) ja eestlase vaikne, kuid hingeline suhe jõuludega.
* **Emotsionaalne eesmärk:** Raputada lugejat välja tänapäevasest ostu- ja kohustuste rutiinist, näidates, et Eesti jõulud on tuhandeaastane ellujäämisrituaal ja kultuuriline sulam.

---

## 2. Veebiprototüübi ülesehitus (UX / UI)

Mobiilikeskne veebileht (`100dvh`, vertikaalne *scroll-snap*) jaguneb kaheks tasandiks:

### A. Peavaade (*Main Page*)
Iga peatüki slaidi juurde kuulub täpselt **4 elementi**:
1. **Pealkiri:** Provotseeriv ja tähelepanu äratav küsimus või väide.
2. **Alltekst (konks):** Kohe nähtav lühike sissejuhatus (15–25 sõna), mis tekitab uudishimu ja suunab lugu edasi (ei kattu helitekstiga).
3. **Heli nupp (`🔊 Kuula`):** Loeb ette peatüki pikema loo (kasutades prototüübis seadme kõnesünteesi `et-EE`).
4. **Veel nupp (`🖼️ Veel`):** Avab peatüki detailse galeriivaate.

### B. Detailne galeriivaade (nupu „Veel“ all)
* **Horisontaalne galerii:** Võimaldab sõrmega lehitseda peatüki alla koondatud illustratsioone ja pildiallkirju.
* **Taustal mängiv heli:** Heliluger püsib aktiivne, nii et kasutaja saab pilte lapata ja samal ajal lugu kuulata.
* **Tekst ja viited (`📖 Tekst ja viited`):** Eraldi nupu alt avanev lugemisvaade, kus on kirjas sama tekst, mida loeb heliluger, koos allikaviidetega.

---

## 3. Kuue peatüki käsikiri ja viited

### 1. peatükk: Unustatud piiripunkt (6. detsember – talvine nigulapäev)
* **Pealkiri:** Päev, mil Nigul needis jõed kinni
* **Alltekst (nähtav konks):** Kogu Euroopa ootab 6. detsembril püha Nikolause kingitusi. Miks valitseb Eestis sel päeval vaikus – ja kellele me selle rolli ära andsime?
* **Heli- ja lugemistekst:**
  > Vaata seda talvist ikooni ja jäätunud jõge. Eesti rahvakalendris on kuues detsember talvine nigulapäev – vaikne piiripunkt Setumaal ja Peipsimaal, kus püha Nikolaus ehk Mikul paneb vetele kaane peale ja kuulutab päris talve algust. Mujal Euroopas toob just tema sel ööl lastele maiustusi. Eestis jäi aga piiskop Nikolaus vaikselt tagaplaanile, sest tema lärmaka ja maagilise töö oli siin juba kuu aega varem ära teinud keegi teine.
* **Viited:**
  * Eesti rahvakalendri andmebaas BERTA (*Talvine nigulapäev*)
  * Mall Hiiemäe, *Eesti rahvakalender VI*

---

### 2. peatükk: Kahe piiskopi tehing (Mardisandid vs. Nikolaus)
* **Pealkiri:** Kas mardisandid on jõuluvana kadunud kaksikvennad?
* **Alltekst (nähtav konks):** Novembris kolistavad meie ukse taga tahmased mardisandid. Tegelikult on nad sama 4. sajandi piiskopipärimuse ja esivanemate hingede saadikud.
* **Heli- ja lugemistekst:**
  > Pahupidi kasukates ja maskides sanditajad tunduvad täna nagu sügisene karneval. Tegelikult jagas Eesti rahvapärimus kahe neljanda sajandi piiskopi, püha Martini ja püha Nikolause rollid omavahel ära. Novembrikuine mardipäev lõpetas hingedeaja ning tõi tuppa esivanemate hinged, kes tõid karjaõnne, kuid küsisid ka aru. Kui Kesk-Euroopas käis piiskop Nikolausega kaasas sarviline karistaja Krampus, siis meil tegid selle raputava töö ära just mardi- ja kadrisandid.
* **Viited:**
  * Ülo Tedre, *Eesti pulmad ja rahvakalender*
  * Eesti Rahva Muuseumi (ERM) mardisantide fotokogu

---

### 3. peatükk: Valgus ja vari (Krampus, *Sinterklaas* ja Tallinna kuusk)
* **Pealkiri:** Miks me põletasime oma esimese kuuse ära?
* **Alltekst (nähtav konks):** 1441. aastal tantsisid Tallinna kaupmehed Raekoja platsil kuuse ümber ja panid selle siis põlema. Samal ajal hoidis Euroopa lapsi hirmul sarviline deemon.
* **Heli- ja lugemistekst:**
  > Kõrvuti seisavad siin kaks keskaegset maailma: Läänemere kaubalinn Tallinn ja Kesk-Euroopa Alpid. Kui Tallinna Mustpeade vennaskond püstitas tuhat nelisada nelikümmend üks Raekoja platsile avaliku jõulupuu ja süütas selle peo lõpus elujõu märgiks põlema, liideti Alpides püha Nikolaus eelkristlike talvedeemonitega. Nii sündis kettidega kolistav Krampus – aus meeldetuletus, et pime aeg nõuab silmitsi seismist oma varjupoolega. Hollandis sündis samast pühakust aga heatahtlik Sinterklaas, kes rändas üle ookeani Ameerikasse.
* **Viited:**
  * Tallinna Linnaarhiiv (Mustpeade vennaskonna 1441. aasta arveraamatud)
  * Al Ridenour, *The Krampus and the Old, Dark Christmas*

---

### 4. peatükk: Mäss ja uus valgus (Reformatsioon, *Weihnachtsmann* ja Põhjala haldjad)
* **Pealkiri:** Kuidas üks munk nihutas jõulud kuu lõppu
* **Alltekst (nähtav konks):** Martin Luther tahtis pühakud unustada, kuid kinkis meile hoopis küünaldega kodukuuse. Põhjamaadelt hiilisid aga akna taha taluhaldjad.
* **Heli- ja lugemistekst:**
  > Kuueteistkümnendal sajandil lõhkus Martin Lutheri usupuhastus katoliikliku pühakutekultuse ja tõstis kingituste jagamise kuuendalt detsembrilt jõululaupäevale. Saksamaal sündis küünaldega kodukuusk ja ilmalik Weihnachtsmann. Põhjamaades sulandus kingitooja aga talu hoidva majahaldja Tomtega. Kui need kaks hoovust mõisate ja koolide kaudu Eestisse jõudsid, sai meie pime detsember endale lõpuks sooja valguse ja sussi sisse piiluvad päkapikud.
* **Viited:**
  * *The Illustrated London News* (1848, kuninganna Victoria ja prints Alberti kuusegravüür)
  * Jenny Nyströmi *Tomte*-illustratsioonid
  * Moritz von Schwindi *Herr Winter* (1847)

---

### 5. peatükk: Sügavaim juur (Muinasaegne *Yule* ja Eesti jõuluõled)
* **Pealkiri:** Sinu suus kõlab siiani muinaspõhja pööripäeva loits
* **Alltekst (nähtav konks):** Enne kuuski ja piiskoppe oli siin vaid pimedus, mida murdis pööripäevatuli. Miks me ütleme siiani „jõulud“, mitte „Kristuse sünd“?
* **Heli- ja lugemistekst:**
  > Siin ei ole ühtegi punast kuube ega poeketti – on vaid õlgedega kaetud talutoa põrand ja sarviline jõulusokk. Eesti sõna jõulud on muinaspõhja laen, mis ulatub tagasi eelkristlikku talvepööripäeva ehk Yule’i. See oli aasta kõige hapram hetk, mil pimedus murdus ja päike hakkas tagasi tulema. Toas hoiti tuld kogu öö, lauale jäeti toit esivanemate hingedele ning viljakust ja nalja tõi tallu jõulusokk. See ei olnud ostupüha, vaid vaikne ellujäämisrituaal keset talve südant.
* **Viited:**
  * Matthias Johann Eisen, *Eesti uuem mütoloogia*
  * Olaus Magnus, *Historia de Gentibus Septentrionalibus* (1555)
  * Eesti Rahva Muuseumi (ERM) jõuluõlgede ja jõulusoku kogud

---

### 6. peatükk: Kokkutulek ühes toas (1896–tänapäev)
* **Pealkiri:** Keda sa täna õhtul tegelikult oma lauda kutsud?
* **Alltekst (nähtav konks):** 1896. aastal astus Audru-Malla koolimajja esimene Eesti jõuluvana. Täna istuvad kõik need tuhat aastat sinu elutoas koos.
* **Heli- ja lugemistekst:**
  > Kui sa täna õhtul oma elutoas küünla süütad, siis peatu hetkeks. Sinu laual on muistse pööripäeva verivorst ja suus muinaspõhja Yule’i nimi. Toanurgas särab Saksa reformatsiooni kuusk, aknalaual tegutseb Skandinaavia taluhaldjas ning uksele koputab neljanda sajandi Väike-Aasia piiskopist ja Ameerika reklaamidest sündinud jõuluvana. Isegi Nõukogude aja näärisurve ei suutnud seda sidet lõhkuda. Meie jõulud ei ole laenatud pealispind – see on tuhandeaastane vaikne kindlus keset pimedust.
* **Viited:**
  * Eesti Rahvusarhiiv (1920.–1930. aastate Eesti jõulufotod)
  * Thomas Nasti illustratsioonid (*Harper’s Weekly*, 1881)
  * ERR Novaator (*Millal asendus jõulusokk jõuluvanaga?*)
