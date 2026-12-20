# Continuitatea proiectului WatchDog Oltenia – calitatea aerului

Decizii convenite la 20.12.2026. Acest document este punctul de pornire pentru reluarea proiectului în alte sesiuni.

## Obiectiv
Monitorizare civică transparentă pentru Craiova: ce respirăm, care sunt sursele posibile și cele demonstrate, ce măsuri propun autoritățile, ce realizează și ce efecte pot fi evaluate. Nu confundăm corelația cu cauzalitatea.

## Două direcții independente
1. Calitatea aerului: taskul existent la 09:00 și 21:00, inclusiv weekend; stații oficiale și senzori independenți, istoric orar retroactiv unde disponibil, revizuiri ale valorilor oficiale, hartă, grafice, rapoarte HTML, Facebook și imagine editorială.
2. Planul integrat de calitate a aerului (PICA): task separat zilnic la 10:00, notificare la noutăți relevante; cronologie, studiu, achiziții, responsabilități, măsuri, bugete, consultări, implementare și rezultate.

Ambele folosesc acest repository, branch main, fără a amesteca fișierele. Datele brute și sursele au prioritate față de livrabilele editoriale. Nu publica automat pe site sau Facebook.

## Documentație și date
- [Documentație tehnică](DOCUMENTATIE-TEHNICA.md): contractul de date, fluxuri, grafice, import și criterii de acceptare.
- [Conținut public](CONTINUT-PUBLIC.md): texte de bază pentru paginile WatchDog Oltenia.
- [Ghid de monitorizare](GHID-MONITORIZARE.md): interpretare și metodologie.
- [Responsabilitățile autorităților](RESPONSABILITATI-AUTORITATI.md) și [Identificarea surselor](IDENTIFICAREA-SURSELOR-POLUARII.md).
- [Metodologia PICA](../plan-monitorizare/README.md), [planul anterior](../plan-monitorizare/plan-anterior/README.md), [planul nou](../plan-monitorizare/plan-nou-2026/README.md), [cronologia JSONL](../plan-monitorizare/chronology.jsonl).
- Inventarul: ../stations.jsonl; istoricul vechi: ../measurements.jsonl; arhiva săptămânală propusă: measurements/YYYY/week-WW.jsonl.

## Decizii de păstrat
Orele de colectare nu sunt orele măsurătorilor. Ferestre comparative propuse: 02–05, 07–09, 15–18, în ora României. Nu sunt confirmări ale volumelor de trafic. Datele oficiale: preliminare, validare primară confirmată, certificare confirmată; statut necunoscut și invalidări distincte. Senzorii independenți nu primesc validare oficială RNMCA. Păstrăm versiunile și sursele; nu inventăm date.

PICA: studiul identifică surse și scenarii, planul stabilește măsuri. Alocările bugetare, atribuirea, plata și recepția sunt noțiuni diferite. Cronologia comună începe în 2018, anul de referință al planului anterior; legătura contractuală a unor investiții cu planurile rămâne neconfirmată. Baseline-urile sunt separate; calea veche plan-monitorizare/baseline.json rămâne compatibilă cu taskurile existente. Achizițiile și cronologia sunt comune. Urmărim Primăria, Consiliul Local, DJM/ANMAP, Garda de Mediu, SEAP și Transparenta.eu, plus presa ca sursă secundară. Arhivăm descoperirile retroactive cu data reală a evenimentului și sursa.

## Următorii pași
- Verifică execuția reală și scrierea GitHub din ambele taskuri; programul configurat nu demonstrează că rularea a reușit.
- Aliniază instrucțiunile taskului senzorilor cu ferestrele comparative convenite; verifică accesul la date orare și statutul validării.
- Confirmă contractul studiului, furnizorul, caietul de sarcini, termenele și stadiul planului.
- Implementează importul, graficele și paginile publice; propunere pentru PICA: /monitorizare/calitatea-aerului/plan-integrat/. Nu este o adresă publicată confirmată.
- Actualizează documentația când apar decizii noi. Nu rescrie baseline-ul istoric în rulările de rutină; adaugă evenimente și revizuiri în jurnal.

Registrul public de achiziții: `plan-monitorizare/achizitii.json` este sursa unică pentru interfață, iar Markdown este documentația. Marcaj în curs de completare; null = neconfirmat. Păstrează ID-urile, sursele, valorile inițiale și istoricul Git. Nu considera implementarea publică terminată fără test.

Plan anterior: `plan-monitorizare/plan-anterior/baseline.json` cuprinde M1–M15 (scenarii distincte). `strazi-m1.json` păstrează lista candidată din bugetul 2020, 107 poziții, fără a afirma identitatea cu pachetul planului sau execuția. Lista celor 34 lipsește. Încadrarea pe cartiere și sesizările VCT sunt analiză separată.
