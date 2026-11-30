Olen loomas interaktiivset, mobiilikeskset digitaalset juturaamatut / veebirakendust, mis räägib Eesti jõulude emotsionaalse ja kultuurilise kujunemisloo. Palun aita mul seda projekti edasi arendada, võttes aluseks järgmised sisulised, tehnilised ja ärilised raamid:

### 1. PROJEKTI KONTSEPTSIOON JA SISULINE FOOKUS
- **Keskpunkt:** Eesti kodu ja eestlase emotsionaalne side jõuludega (valguse ootus pimedal ajal, perekesksus, rahu ja järjepidevus).
- **Ülesehitus ("Jõgi ja lisajõed"):** Lugu näitab, kuidas ühes tavalises Eesti elutoas 24. detsembri õhtul kohtuvad tuhandeaastased Euroopa ja Põhjala kultuurivoolud:
  1. **Aluskiht – Muinasaeg ja Yule:** Eesti sõna *jõulud* (seos muinaspõhja *jól* / *Yule*), talvine pööripäev, esivanemate hinged, jõuluõled, krässid ja viljakusmaagiline jõulusokk.
  2. **Keskaegne kiht (13.–16. saj):** Tallinna Raekoja platsi 1441. aasta avalik kuusk (Mustpeade vennaskond), Niguliste kirik ja 4. sajandi Myra piiskop püha Nikolaus; Ida- ja Kagu-Eesti 6. detsembri talvine nigulapäev (*Mikul*). Võrdlus Kesk-Euroopa Alpi traditsiooniga (püha Nikolaus + sarviline karistaja Krampus vs Eesti mardi-, kadri- ja jõulusandid).
  3. **Reformatsioon ja Saksa-Põhjala kiht (16.–19. saj):** Martin Lutheri mõju (kingipäeva nihkumine 24. detsembrile, *Christkind*), ilmaliku *Weihnachtsmanni* sünd (nt Moritz von Schwindi *Herr Winter*, 1847), koduse küünaldega kuuse levik (kuninganna Victoria ja prints Alberti 1848. aasta gravüür) ning Skandinaavia taluhaldjad (*Tomte* / *Nisse*), kellest arenesid meie päkapikud.
  4. **Ameerika sulatusahi ja Eesti jõuluvana sünd (1896–tänapäev):** Hollandi *Sinterklaasi* ja Saksa *Weihnachtsmanni* sulandumine Ameerikas (Washington Irving, Clement Clarke Moore, Thomas Nast, Coca-Cola) ning Eesti esimese jõuluvana tulek (1896 Audru-Malla koolis), Nõukogude aja nääride üleelamine ja tänapäevane tervik.

### 2. FORMAAT JA KASUTAJAKOGEMUS (MOBIILNE PROTOTÜÜP)
- **Sihtseade:** Disainitud eelkõige nutitelefonile (`100dvh`, vertikaalne *scroll-snap* täisekraani kaartide formaat nagu *Stories* / *scrollytelling*).
- **Pildikeskne lähenemine:** Iga ekraanivaade (slaid) põhineb ühel mõjusal ajaloolisel illustratsioonil, gravüüril või arhiivifotol, mille peal on vaid lühike ajastu märge ja pealkiri.
- **Varjatud tekst:** Pikem jutt (u 35–50 sõna slaidi kohta) on vaikimisi peidetud ja avaneb pöidla ulatuses oleva nupuga („📖 Loe lugu“) alt üles libiseva poolläbipaistva kaardina (*bottom sheet*).
- **Heliluger (Audio):** Igal slaidil on nupp („🔊 Kuula“), mis loeb peidetud loo ette (prototüübis kasutan brauseri *Web Speech API* sünteesi `et-EE` või eelnevalt genereeritud `.mp3` helifaile). Slaidilt ära kerides peatub heli automaatselt.

### 3. TEHNILINE JA ÄRILINE SUUND
- **Tehnoloogia:** Puhas HTML/CSS/JS (ühe faili või lihtsa staatilise struktuurina), mida testin GitHubis / GitHub Pagesis.
- **Ärimudel ja autoriõigused:** Plaanin seda lugu tulevikus digitaalse tootena müüa (ilma eraldi mobiiliäpita – veebipõhise ligipääsu, kinkekaardi/QR-koodi või maksemüüriga PWA kujul). Seetõttu ei kasuta ma avatud lähtekoodi litsentse (*All Rights Reserved*) ning müügiversioonis kasutan ainult autoriõiguse alt vabanenud (*Public Domain*) või litsentseeritud visuaale ja äriliseks kasutuseks lubatud heli.

### 4. MINU JÄRGMINE ÜLESANNE SULLE
[Kirjuta siia, mida soovid praegu teha – nt: "Anna mulle täielik töötav index.html kood koos Public Domain pildilinkidega" VÕI "Aita lihvida 5 slaidi tekstid poeetiliseks ja loetavaks" VÕI "Lisa koodile .mp3 helifailide tugi ja lihtne paroolikaitse".]
