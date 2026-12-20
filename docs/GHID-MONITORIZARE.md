# Calitatea aerului în Craiova – ghid de interpretare și propunere de prezentare

Versiunea 0.2 · 20 decembrie 2026 · WatchDog Oltenia

Pagina vizată: https://watchdog-oltenia.ro/monitorizare/calitatea-aerului/

## 1. Ce măsurăm?

Monitorizăm atât stațiile Rețelei Naționale de Monitorizare a Calității Aerului (RNMCA), cât și senzorii independenți. Aceștia oferă informații complementare despre zonele în care sunt amplasați. Senzorii independenți nu sunt automat echivalenți cu instrumentele oficiale și nu beneficiază automat de validarea autorităților.

## 2. Cele trei stadii ale datelor oficiale

Nu sunt trei măsurători fizice diferite, ci trei stadii posibile ale aceleiași măsurători.

| Stadiu | Ce înseamnă pentru cetățeni |
| --- | --- |
| Preliminar | Valoarea publicată rapid, înainte de încheierea verificărilor. Poate fi corectată sau invalidată. |
| Validat primar | Valoarea verificată de specialiștii locali ai autorităților de mediu. Verificarea de rutină poate avea loc în următoarea zi lucrătoare. |
| Certificat | Valoarea care a parcurs și etapa de certificare la nivel național. Datele verificate raportate la nivel european sunt o sursă suplimentară de consultare. |

WatchDog Oltenia păstrează, ca obiectiv al proiectului, versiunile succesive ale aceleiași măsurători pentru a face vizibile modificările. O valoare recitită nu este automat validată, chiar dacă s-a schimbat sau a rămas identică. Statutul oficial trebuie confirmat de sursă. În lipsa confirmării, afișăm „Statut neconfirmat”. O valoare invalidată rămâne vizibilă în istoricul revizuirilor, dar nu intră în statisticile valorilor valide. O corecție nu este în sine o dovadă de manipulare.

## 3. Legenda poluanților și indicilor

| Indicator | Explicație |
| --- | --- |
| PM2.5 | Particule fine cu diametrul aerodinamic de cel mult 2,5 micrometri; pot pătrunde adânc în plămâni. |
| PM10 | Particule în suspensie de cel mult 10 micrometri, inclusiv fracția PM2.5. |
| NO₂ | Dioxid de azot; asociat în special proceselor de ardere, inclusiv traficului. |
| SO₂ | Dioxid de sulf; poate proveni din arderea combustibililor cu sulf. |
| O₃ | Ozon la nivelul solului; se formează prin reacții chimice în atmosferă și poate irita căile respiratorii. |
| CO | Monoxid de carbon; rezultă din arderea incompletă a combustibililor. |
| US AQI | U.S. Air Quality Index, indice american care sintetizează nivelul poluării și relevanța pentru sănătate. Nu este o concentrație și nu are unitate de măsură. |
| Indice RNMCA | Indice oficial românesc, de la 1 (bun) la 6 (extrem de rău). Nu se confundă cu US AQI. |

Concentrațiile particulelor sunt exprimate în µg/m³ (micrograme pe metru cub de aer). Pentru ceilalți poluanți se afișează unitatea exactă a sursei. Indicii se prezintă separat de concentrații. Nu se adună PM2.5 și PM10, deoarece fracțiile se suprapun.

### Scara US AQI

| Interval | Semnificație |
| --- | --- |
| 0–50 | Bun |
| 51–100 | Moderat |
| 101–150 | Nesănătos pentru grupurile sensibile |
| 151–200 | Nesănătos |
| 201–300 | Foarte nesănătos |
| 301–500 | Periculos |

Culorile uzuale sunt verde, galben, portocaliu, roșu, violet și bordo. Indicele și concentrațiile se interpretează conform perioadei de mediere și metodei sursei. Un prag al indicelui american nu reprezintă automat o limită legală în România.

## 4. Propunere inițială pentru pagina publică

- Hartă cu stațiile oficiale și senzorii independenți, marcaje distincte, amplasament, ultima măsurătoare și starea sursei.
- Grafic implicit pentru ultimele 7 zile, cu acces rapid la ultimele 24 de ore, 30 de zile, 90 de zile, un an și interval personalizat.
- Navigare în trecut prin alegerea datelor de început și sfârșit, butoane anterior/următor și zoom.
- Filtre pentru stație, rețea, poluant și statutul datelor. Posibilitatea de a selecta mai multe stații pentru același poluant.
- Evoluție orară dacă există date orare; pentru intervale lungi, medii zilnice sau lunare, cu acoperirea datelor vizibilă. Două instantanee pe zi nu sunt suficiente pentru a calcula o medie zilnică reprezentativă.
- Linie punctată pentru preliminar, linie întreruptă pentru validat primar, linie continuă pentru certificat; marcaje pentru revizuiri. Culori distincte pe stație, legendă permanentă.
- Benzi colorate pentru categoriile US AQI numai în graficul US AQI. Pentru concentrații, pragurile se afișează doar dacă sunt aplicabile poluantului și perioadei de mediere selectate. Hașurare pentru perioade cu date lipsă sau statut neconfirmat, cu explicație în legendă; nu se completează golurile cu zero și nu se unesc artificial segmentele fără date.
- La selectarea unui punct: valoare, unitate, stație, momentul măsurării, momentul colectării, sursă și statut.
- Grafic separat pentru diferența dintre valoarea inițială și cea verificată, pentru aceeași stație, același poluant și aceeași perioadă de mediere. Comparația oficial–independent este orientativă și nu dovedește singură erori sau cauze ale poluării.
- Tabel accesibil al valorilor și posibilitatea de descărcare a datelor.

## 5. Organizarea istoricului

Colectarea programată rămâne la 09:00 și 21:00, ora României. Acestea sunt ore de colectare, nu neapărat orele de măsurare. La fiecare rulare se preia istoricul disponibil, se păstrează sursa, data și ora reală a măsurării și se caută revizuiri pentru perioadele anterioare. În zilele lucrătoare se urmăresc și eventualele validări. Datele certificate se pot adăuga ulterior, când devin accesibile.

Inventarul stațiilor rămâne în `stations.jsonl`, iar măsurătorile în fișiere JSONL săptămânale, organizate după anul și săptămâna ISO. Arhiva nu se limitează la săptămâna sau luna curentă. Versiunile distincte se păstrează; înregistrările identice nu se multiplică inutil. Pagina trebuie să permită consultarea întregului istoric disponibil, fără a prezenta ca măsurate perioadele pentru care nu avem date.

Datele brute constituie baza hărții, graficelor și a rapoartelor HTML/Facebook. Articolele sunt produse derivate, nu înlocuitori ai arhivei.

### 5.1. Comparația între intervalele de trafic

Propunere inițială, ajustabilă după acumularea datelor și verificarea volumelor reale de trafic (ora locală):

| Interval | Rol în analiză |
| --- | --- |
| 02:00–05:00 | Referință nocturnă, cu trafic probabil redus |
| 07:00–09:00 | Vârf de dimineață, interval propus |
| 15:00–18:00 | Vârf de după-amiază, indicat în planul local de mobilitate |

Planul de mobilitate aprobat prin [HCL Craiova nr. 412/2017](https://hcl.usr.ro/craiova/2017/h412) documentează vârful de după-amiază pe baza unor recensăminte din 2014; intervalele sunt ipoteze de lucru, nu confirmarea traficului actual.

Rulările de la 09:00 și 21:00 pot colecta retroactiv valorile orare din aceste ferestre atunci când sursa le oferă. Dacă o sursă furnizează exclusiv valori curente, se marchează lipsa istoricului și se evaluează separat necesitatea unor colectări suplimentare. Programul taskului nu se modifică prin această propunere.

În graficul zilnic, ferestrele de analiză vor fi marcate distinct pe axa timpului (benzi discrete, legendă separată de hașurile pentru date lipsă). În graficul istoric, utilizatorul poate compara aceleași ferestre între zile, inclusiv separat pentru zile lucrătoare și weekend, folosind același poluant, aceeași stație și perioade de mediere comparabile. Se afișează acoperirea datelor pentru fiecare interval; lipsa valorilor nu se înlocuiește cu zero. Traficul redus nu garantează concentrații reduse: încălzirea, activitatea industrială, vântul și inversiunile termice pot influența rezultatul. Corelația temporală nu dovedește cauzalitatea.

## 6. Stadiul proiectului

Acesta este un document de pornire, nu o confirmare că interfața, importul automat sau graficul sunt deja implementate. Trebuie confirmate accesul la sursele oficiale, câmpurile privind validarea primară/certificarea, comparabilitatea datelor și accesul automat al taskului la repository. Nu se presupune că toate sursele oferă istoricul integral.

## Surse de referință

- [RNMCA – informații generale](https://www.calitateaer.ro/public/description-page/general-info-page/index.html)
- [RNMCA – indici de calitate](https://servers.calitateaer.ro/public/monitoring-page/quality-indices-page/index.html)
- [RNMCA – date publice în curs de validare și certificare](https://calitateaer.ro/public/home-page/?__locale=ro)
- [EPA / AirNow – interpretarea US AQI](https://www.airnow.gov/aqi/aqi-basics/)
- [Agenția Europeană de Mediu – acces la date verificate și recente](https://www.eea.europa.eu/en/datahub/datahubitem-view/778ef9f5-6293-4846-badd-56a29c70880d)
