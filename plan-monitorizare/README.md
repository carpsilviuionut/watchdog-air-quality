# Monitorizarea civică a Planului integrat de calitate a aerului – Craiova

Versiunea 0.1 · 20.12.2026 · WatchDog Oltenia

## Organizarea pe planuri

- [Planul anterior, 2020–2024 / 2021](plan-anterior/README.md) – [baseline JSON](plan-anterior/baseline.json).
- [Planul nou, 2026](plan-nou-2026/README.md) – [baseline JSON](plan-nou-2026/baseline.json).
- `chronology.jsonl`, `achizitii.json` și `achizitii.md` rămân comune; ID-urile și sursele nu se modifică. Pentru afișare, folosește aceeași axă de timp cu fire paralele pentru etapele planurilor și investițiile independente/complementare. Nu interpreta o achiziție ca efect al unui plan neaprobat.
- `baseline.json` de la rădăcina acestui folder este copia istorică de compatibilitate a situației inițiale a planului nou. Nu o trata drept al treilea plan și nu dubla evenimentele. Jurnalele comune `measures.jsonl` și `checks.jsonl` păstrează căile convenite.
- Documentele oficiale sunt referențiate prin linkuri; copiile PDF și proiectul integral nou nu sunt arhivate aici.

## Situația de referință

- 24.09.2026: constituirea comisiei tehnice prin Dispoziția primarului nr. 2881, conform anunțului oficial.
- 07.12.2026: Primăria anunță inițierea elaborării planului în temeiul HG 257/2015, art. 13 alin. (1).
- 20.12.2026: ultima verificare de referință. Anunțul confirmă elaborarea, nu aprobarea sau începerea implementării. Nu avem încă un calendar de implementare confirmat în documentul consultat.

Sursă: [Anunțul Primăriei](https://primariacraiova.ro/ro/a/4091/prim%C4%83ria-municipiului-craiova-aduce-la-cuno%C8%99tin%C8%9Ba-opiniei-publice-c%C4%83-a-fost-ini%C8%9Biat%C4%83-elaborarea-planului-integrat-de-calitate-a-aerului-pentru-municipiul-craiova).

## Etapele urmărite

Comisie și inițiere → studiu și inventar de emisii → proiect de plan → consultare/dezbatere publică → avizare și aprobare → finanțare și achiziții (unde sunt necesare) → implementare → raportarea efectelor. Succesiunea este un model de monitorizare, nu o confirmare a tuturor etapelor efectuate.

## Registrul și evaluarea măsurilor

Pentru fiecare măsură: ID stabil, descriere, poluant și sursă vizată, act/document, instituție responsabilă, termen oficial, cost estimat, finanțare confirmată, indicator și țintă, stadiu, dovezi, ultima verificare. Stadii: propusă, aprobată, finanțare confirmată, în implementare, finalizată documentat, efect evaluat; marchează separat întârzierile și informațiile necunoscute. O măsură propusă nu devine automat fezabilă sau realizată.

Fezabilitatea se analizează după competență legală, resurse, buget, dependențe, durată, indicatori măsurabili și fundamentarea eficacității. Lipsa informațiilor se marchează ca necunoscută; nu se inventează scoruri ori concluzii. Compararea calității aerului înainte și după măsuri ține cont de anotimp, meteorologie, trafic și acoperirea datelor.

## Arhivare

- `chronology.jsonl`: evenimente documentate, data evenimentului, data publicării, data verificării, sursă și statut; păstrează istoricul.
- `measures.jsonl`: înregistrări și revizuiri ale măsurilor cu ID stabil și dovezi.
- `checks.jsonl`: verificări zilnice, surse consultate, noutăți sau erori; nu confunda lipsa accesului cu absența noutăților.

Task separat de colectarea senzorilor; verificări zilnice, notificări la noutăți relevante, fără publicare automată pe site. Acest document nu confirmă că scrierea din task a fost testată.

## Axa cronologică publică: 2018 – prezent

T0 = 2018 (anul de referință al primului proiect urmărit, nu data demonstrată a redactării). Comisia este documentată în 2019, proiectul 2020–2024 în consultare în 2020, versiunea integrată în 2021. În 2023 figura în curs de avizare; la 05.11.2026 presa relata, pe baza răspunsului Primăriei, că planul din 2020 nu fusese aprobat. Nu este cunoscută o dată de respingere formală sau motivul blocajului. Noul plan are propria comisie în septembrie 2026 și anunț public în decembrie 2026. Cele două cicluri se suprapun temporal și nu se presupune o succesiune juridică fără acte.

Afișarea publică folosește o axă temporală comună cu fire paralele din `chronology.jsonl`, sortată după `event_date`, cu filtre: plan anterior, plan nou, achiziții, implementare, bugete și stadiu juridic. `event_date` poate avea precizie de an (YYYY) sau zi (YYYY-MM-DD); `date_precision` indică precizia când este prezent, iar intrările vechi cu dată completă au implicit precizie de zi. Pentru anii fără zi exactă se afișează numai anul, fără a inventa 1 ianuarie sau o ordine intra-anuală certă. Separă data evenimentului de publicare și verificare. Fiecare card public conține titlu, descriere, statut, surse și, unde există, legătura la măsură/achiziție.

Registrul detaliat: [achizitii.md](achizitii.md), [achizitii.json](achizitii.json). Referințele `procurement_id` leagă evenimentele de contracte. O achiziție independentă poate fi marcată ca realizând integral sau parțial o măsură propusă doar pe baza dovezilor de livrare/recepție; atribuirea, recepția, plata și efectele măsurate rămân distincte. Nu însuma recepții, ajustări, inventar și valoarea inițială drept contracte suplimentare. Baseline-ul planului nou rămâne distinct și nu este sursa completă pentru axa istorică. La rulările ulterioare se păstrează toate ID-urile și sursele, fără a rescrie sau dubla evenimentele istorice. Interfața publică nu este încă implementată.

## Registrul public al achizițiilor
`achizitii.json` este sursa unică pentru interfață; `achizitii.md` este documentația. Afișează registrul ca fiind în curs de completare și câmpurile necunoscute ca neconfirmate. Separă valorile inițiale, estimate, ajustările, inventarul și plățile. Păstrează ID-urile și istoricul Git. Vezi [contractul de afișare](../docs/DOCUMENTATIE-TEHNICA.md#afișarea-publică-a-achizițiilor).
