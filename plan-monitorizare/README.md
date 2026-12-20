# Monitorizarea civică a Planului integrat de calitate a aerului – Craiova

Versiunea 0.1 · 20.12.2026 · WatchDog Oltenia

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
