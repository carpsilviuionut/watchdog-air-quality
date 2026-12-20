# Documentație tehnică – WatchDog Oltenia

Versiune de proiectare 1.0, 20.12.2026. Specificație pentru implementare; nu confirmă existența componentelor pe site.

## Fluxuri și persistență
Taskul senzorilor (09:00, 21:00) colectează valorile curente și istoricul orar disponibil din ultimele 24 ore, verifică revizuirile și salvează înaintea generării rapoartelor. Taskul PICA (zilnic la 10:00) verifică documentele și salvează evenimente, măsuri și evidența verificărilor separat. Fus: Europe/Bucharest. Scriere în main cu SHA actual, îmbinare nedistructivă, recitire și raportarea commitului. Nu presupune acces automat înainte de test.

## Contract de date
| Fișier | Rol |
| --- | --- |
| stations.jsonl | Inventar, station_id stabil, tip, rețea, operator, poziție publică verificată, poluanți, sursă, stare |
| measurements/YYYY/week-WW.jsonl | Măsurători și revizuiri, săptămână ISO după data locală a măsurării |
| measurements.jsonl | Istoric legacy, citire/deduplicare |
| plan-monitorizare/plan-anterior/baseline.json | Situația de referință a planului anterior, inventar parțial de măsuri |
| plan-monitorizare/plan-nou-2026/baseline.json | Situația inițială a planului nou, neschimbată în rulările de rutină |
| plan-monitorizare/baseline.json | Copie de compatibilitate a baseline-ului nou; nu se importă ca plan separat |
| plan-monitorizare/achizitii.json | Registru comun al achizițiilor |
| plan-monitorizare/chronology.jsonl | Evenimente datate și documentate, inclusiv retroactive |
| plan-monitorizare/measures.jsonl | Registru al măsurilor și revizuirilor; de populat când sunt identificate |
| plan-monitorizare/checks.jsonl | Verificări, surse, noutăți, erori; de populat prin task |

JSONL UTF-8: câte un obiect per linie. Măsurători: schema_version, measurement_id, station_id, pollutant, measured_at, retrieved_at, value, unit, averaging_period, validation_status, source_url, validation_evidence_url, run_id. Identitatea se bazează pe stație, poluant, moment, unitate și mediere; revizuirile păstrează ID-ul. Deduplică valoarea și statutul identic, păstrează schimbările, nu transforma lipsa datelor în zero. Statut: preliminary, unknown, primary_validated, final_certified, invalidated, not_applicable. Ultimul este aplicabil senzorilor independenți în raport cu validarea oficială. Verificarea zilei lucrătoare următoare nu este dovadă de validare.

## Interfață și grafice
Grafic distinct per poluant, unitate și mediere comparabile. Mai multe stații oficiale și independente pot apărea pe același grafic. Culoare per stație; stil distinct pentru preliminar/validat/certificat, marcaje independente și statut neconfirmat; legendă accesibilă. Date lipsă: goluri și hașuri explicate. Selectarea punctului arată stația, tipul rețelei, valoarea, ora reală, medierea, statutul și sursa. Revizuirile pot fi afișate separat, fără a dubla măsurătorile în medii.

Intervale: 7 zile implicit, 24 ore, 30/90 zile, un an și interval personalizat, navigare și zoom. Ferestre de analiză: 02:00–05:00, 07:00–09:00, 15:00–18:00; preluare retrospectivă când sursa permite. Afișează acoperirea datelor; două instantanee nu echivalează cu medie zilnică. Nu compara concentrații cu AQI, nici praguri cu medieri incompatibile. Compară weekend și zile lucrătoare, ținând cont de meteorologie și alte surse de emisii. Hartă cu poziții publice confirmate și filtre pe stație, rețea, zonă, poluant.

## Pagina PICA
Propunere: /monitorizare/calitatea-aerului/plan-integrat/. Citește baseline-urile separate și cronologia comună, unește pe event_id fără dublare; afișează fire paralele pentru planuri și investiții independente/complementare și sortează după event_date. Data publicării și data descoperirii sunt distincte. Afișează separat studiul, planul, achiziția, bugetele și măsurile. Câmpurile necunoscute apar ca neconfirmate. Registrul măsurilor: ID stabil, descriere, responsabil, termen, buget, finanțare, indicator, țintă, stadiu și sursă. Nu echivala alocarea cu plata, finalizarea sau recepția. Urmărește surse oficiale, SEAP, Transparenta.eu și surse externe cu proveniență explicită.

## Afișarea publică a achizițiilor
Sursa unică de date este `plan-monitorizare/achizitii.json`; Markdown este documentație de referință, nu o a doua sursă de import. Afișează marcajul „Registru în curs de completare”, data de referință, totalul valorilor inițiale fără TVA și calificarea totalului. Pentru fiecare ID stabil, afișează obiectul, furnizorul, anul cu tipul acestuia (`year_basis`), data și numărul contractului, valoarea estimată, inițială, rezerva de ajustare, ajustările efective, valoarea contractuală finală, valoarea de inventar și suma plătită, separat, cu regimul TVA cunoscut; finanțarea, stadiul, relația cu planul, sursele și verificările rămase. Null înseamnă „Neconfirmat”, nu zero; nu deduce data contractului din anul de referință. Nu însuma valori cu semnificații diferite. Procedurile din `uncontracted_watchlist` se afișează separat și nu intră în total. Cronologia folosește `procurement_id` pentru legături, fără duplicarea sumelor. La actualizări păstrează ID-urile, valorile inițiale, sursele și istoricul Git; actualizează documentația concomitent. Interfața nu este încă implementată; publicarea și actualizarea automată pe site necesită implementare și testare.

## Implementare și verificare
Importul MySQL, dacă este ales, trebuie să fie idempotent și să păstreze istoricul. Recomandare: serviciu de import pe infrastructura existentă, fără MCP suplimentar; arhitectura finală și schema DB nu sunt încă decise. Validează JSON/JSONL, referințele la stații, fusul orar, revizuirile, deduplicarea, conflictele Git, lipsa surselor și separarea taskurilor. Nu modifica fișiere pe baza unei citiri incomplete. Afișarea publică se face numai după implementare și verificare. Date publice exclusiv, fără secrete sau locații private nepublice.
