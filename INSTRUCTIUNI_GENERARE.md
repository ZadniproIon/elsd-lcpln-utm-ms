# Generarea celor 100 de articole

Pentru tema dată de doamna Istrati, generează 100 de articole sintetice în româna din Republica Moldova, fiecare pe o temă diferită. Fiecare dintre cele patru modele produce câte 25. Lucrează numai la lotul și la pozițiile pe care ți le cere utilizatorul. Citește acest document integral înainte să începi.

În OpenCode poți începe cu „Citește `INSTRUCTIUNI_GENERARE.md`, execută lotul 1, pozițiile 1–5, și verifică cele cinci perechi.”

## Loturi și fișiere

| Lot | Model ales | Interfață | ID-uri de lucru | `set_nr` |
| --- | --- | --- | --- | --- |
| 1 | DeepSeek V4.1 Flash | OpenCode | `gen_ro_00001`–`gen_ro_00025` | 1–25 |
| 2 | MiMo V2.6 Flash | OpenCode | `gen_ro_00026`–`gen_ro_00050` | 26–50 |
| 3 | GPT-6 Luna | Codex | `gen_ro_00051`–`gen_ro_00075` | 51–75 |
| 4 | GPT-6.1 Terra | Codex | `gen_ro_00076`–`gen_ro_00100` | 76–100 |

- Folosește modelul activ indicat de utilizator. Înregistrează în JSON denumirea exactă afișată în interfață. Dacă modelul activ este altul decât cel cerut sau nu poți stabili ce lot ți s-a cerut, cere clarificare înainte de generare.
- Ia tema și parametrii din tabelul lotului tău. Poziția 01 primește primul ID și primul `set_nr` din lot, poziția 02 primește următoarele valori și așa mai departe. Dacă utilizatorul primește un interval oficial de 100 de ID-uri consecutive, folosește acel interval și transmite primul număr verificatorului prin `--primul-id`. Intervalele `set_nr` din tabel rămân valabile și în acest caz.
- Creează directorul `generat/` dacă lipsește. Pentru fiecare ID scrie acolo două fișiere UTF-8 cu același nume de bază, de exemplu `generat/gen_ro_00001.txt` și `generat/gen_ro_00001.json`. Exemplele de pe Outlook se află în rădăcina proiectului.
- Lucrează pe câteva poziții odată dacă este nevoie. La reluare, verifică perechile existente și continuă cu pozițiile lipsă. Dacă găsești o pereche incompletă sau neconcordantă, raportează ID-ul. Păstrează fișierele existente, cu excepția celor pe care utilizatorul ți-a cerut să le refaci.

## Promptul fiecărui articol

Planul de mai jos înlocuiește fișele care nu au fost primite. Toate pozițiile folosesc cererea directă `A1`, stilul `Scientific`, domeniul `Science` și tipul de document `Other`, redactat ca articol de sinteză. Temele, lungimile și termenii sunt alegeri de lucru. Rubrica de entități extrase din corpus rămâne goală până când utilizatorul furnizează astfel de date.

Pentru toate loturile, folosește româna scrisă standard din Republica Moldova. În `detalii_generare.varianta` trece exact `română din Republica Moldova`.

Pentru fiecare poziție, completează și aplică următorul prompt ca un singur mesaj sau ca instrucțiune de redactare în lot. În JSON păstrează promptul completat. Textul dintre acolade trebuie înlocuit cu valorile poziției.

```text
Scrie în limba română din Republica Moldova. Folosește registrul scris standard și terminologia de specialitate firească pentru subiect. Produci exclusiv textul cerut. Scrie cu diacritice, fără preambul, fără comentarii despre text, fără formatare Markdown și fără a prelua enunțuri din alte texte.

Redactează un articol complet de sinteză.

Cadru
- stil / domeniu / subdomeniu: Scientific / Science / {subdomeniu}
- tip de text: Other
- locul și anul publicării: nespecificate

Formă
- corpul articolului: {interval} de cuvinte în {număr} paragrafe
- fraze de lungime variată, în general 15–25 de cuvinte
- persoana a III-a, timp verbal dominant: prezent

Conținut
- temă: {temă}
- terminologie de integrat firesc: {termeni}

Constrângeri de gen
- susține ideile prin explicații și relații între concepte
- marchează incertitudinea acolo unde concluziile depind de context sau de dovezi
- include o referire generală la literatura de specialitate relevantă, fără bibliografie
- evită tonul didactic, impresiile personale, afirmațiile repetitive și datele, studiile sau citatele inventate
- nu căuta pe internet

Scrie un titlu pe primul rând, o linie goală și articolul. Separă paragrafele prin câte o linie goală. Lungimea cerută exclude titlul. Livrează doar titlul și articolul.
```

## Planul celor 100 de teme

### Lotul 1 — DeepSeek V4.1 Flash

| Poziție | Subdomeniu | Temă | Termeni | Cuvinte în corp | Paragrafe |
| --- | --- | --- | --- | --- | --- |
| 01 | Sociology | Cum susțin relațiile dintre vecini inițiativele comune la nivel de cartier | capital social, reciprocitate, participare civică | 340–420 | 4 |
| 02 | Psychology | Efectul întreruperilor asupra menținerii atenției în sarcini cotidiene | atenție susținută, memorie de lucru, comutarea sarcinilor | 410–500 | 5 |
| 03 | Political Sciences | Rolul consultărilor publice în formularea deciziilor locale | deliberare, reprezentare, transparență decizională | 510–620 | 6 |
| 04 | Philosophy | Diferența dintre a avea o convingere și a putea să o justifici | justificare, credință, dovezi | 340–420 | 4 |
| 05 | Philology | Ce pot arăta variantele aceluiași text despre transmiterea lui | variantă textuală, manuscris, ediție critică | 410–500 | 5 |
| 06 | Pharmacology | De ce aceeași substanță activă poate fi prezentată în forme farmaceutice diferite | formă farmaceutică, excipient, eliberare | 510–620 | 6 |
| 07 | Medicine | Cum influențează comunicarea dintre servicii continuitatea îngrijirii | continuitatea îngrijirii, trimitere, echipă multidisciplinară | 340–420 | 4 |
| 08 | History | Ce pot arăta registrele comerciale despre viața unui oraș în secolul al XIX-lea | arhivă, schimb comercial, sursă primară | 410–500 | 5 |
| 09 | Geography | Legătura dintre extinderea zonelor rezidențiale și traseele de navetă | suburbanizare, mobilitate, accesibilitate | 510–620 | 6 |
| 10 | Sociology | Transmiterea informațiilor despre locuri de muncă prin rețele informale | rețea socială, legături slabe, mobilitate ocupațională | 410–500 | 5 |
| 11 | Psychology | Rolul indiciilor de context în reamintirea informațiilor | memorie episodică, recuperare, indiciu contextual | 510–620 | 6 |
| 12 | Political Sciences | Cum transformă partidele revendicările locale în priorități politice | agregarea intereselor, agendă politică, organizație de partid | 340–420 | 4 |
| 13 | Philosophy | Ce înseamnă să răspunzi moral pentru consecințe pe care nu le-ai urmărit | responsabilitate, intenție, previzibilitate | 410–500 | 5 |
| 14 | Philology | Ce se schimbă când un text vechi este publicat cu ortografie modernizată | normă ortografică, transcriere, aparat critic | 510–620 | 6 |
| 15 | Pharmacology | Ce urmărește farmacovigilența după introducerea unui medicament pe piață | farmacovigilență, reacție adversă, semnal de siguranță | 340–420 | 4 |
| 16 | Medicine | Diferența dintre depistarea precoce într-o populație și stabilirea unui diagnostic individual | screening, diagnostic, populație-țintă | 410–500 | 5 |
| 17 | History | Cum completează mărturiile orale documentele administrative despre migrație | istorie orală, memorie colectivă, triangulare | 510–620 | 6 |
| 18 | Geography | De ce se încălzesc diferit cartierele aceluiași oraș | insulă de căldură, suprafață impermeabilă, vegetație urbană | 340–420 | 4 |
| 19 | Sociology | Cum se redistribuie munca de îngrijire în gospodăriile multigeneraționale | solidaritate intergenerațională, muncă de îngrijire, gospodărie | 510–620 | 6 |
| 20 | Psychology | Cum se formează obiceiuri legate de locul în care se desfășoară o activitate | automatizare, indiciu contextual, rutină | 340–420 | 4 |
| 21 | Political Sciences | Cum schimbă descentralizarea raporturile dintre instituțiile locale și cele centrale | descentralizare, autonomie locală, responsabilitate publică | 410–500 | 5 |
| 22 | Philology | Ce indică împrumuturile lexicale despre contactul dintre comunități lingvistice | împrumut lexical, adaptare fonetică, contact lingvistic | 340–420 | 4 |
| 23 | Medicine | Cum contribuie evidențele clinice la urmărirea calității îngrijirii | dosar clinic, indicator de calitate, audit clinic | 510–620 | 6 |
| 24 | History | Folosirea fotografiilor de epocă pentru a documenta transformarea spațiului public | sursă vizuală, context istoric, urbanizare | 340–420 | 4 |
| 25 | Geography | Cum influențează rețeaua de transport accesul la servicii în localitățile mici | conectivitate, accesibilitate teritorială, transport public | 410–500 | 5 |

### Lotul 2 — MiMo V2.6 Flash

| Poziție | Subdomeniu | Temă | Termeni | Cuvinte în corp | Paragrafe |
| --- | --- | --- | --- | --- | --- |
| 01 | Sociology | Cum apar inegalitățile de acces la activități extrașcolare | stratificare socială, resurse familiale, participare | 340–420 | 4 |
| 02 | Psychology | Cum sunt interpretate emoțiile în conversații cu indicii contradictorii | recunoaștere emoțională, expresie facială, context social | 410–500 | 5 |
| 03 | Political Sciences | Cum influențează pragul electoral reprezentarea partidelor mici | prag electoral, reprezentare proporțională, mandate | 510–620 | 6 |
| 04 | Philosophy | Cum se schimbă identitatea personală odată cu pierderea unor amintiri | identitate personală, continuitate, memorie autobiografică | 340–420 | 4 |
| 05 | Philology | Funcția ritmului și a repetiției în versul popular | metru, paralelism, formulă poetică | 410–500 | 5 |
| 06 | Pharmacology | Cum se leagă interacțiunea cu receptorii de efectul farmacologic | receptor, agonist, antagonist | 510–620 | 6 |
| 07 | Medicine | Rolul consimțământului informat în deciziile clinice | consimțământ informat, autonomie, comunicarea riscului | 340–420 | 4 |
| 08 | History | Ce pot arăta regulamentele școlare despre educația din secolul al XIX-lea | regulament școlar, disciplină, programă | 410–500 | 5 |
| 09 | Geography | Cum influențează relieful amplasarea așezărilor din văi | vale, luncă, terasă fluvială | 510–620 | 6 |
| 10 | Sociology | Cum schimbă comercializarea sărbătorilor locale participarea comunității | ritual colectiv, comercializare, apartenență | 340–420 | 4 |
| 11 | Psychology | Cum își explică oamenii reușitele și eșecurile personale | atribuire cauzală, control perceput, autoevaluare | 410–500 | 5 |
| 12 | Political Sciences | Ce rol au comisiile parlamentare în examinarea amendamentelor | comisie parlamentară, amendament, procedură legislativă | 510–620 | 6 |
| 13 | Philosophy | Cum se raportează utilitatea unui obiect la valoarea lui estetică | utilitate, valoare estetică, judecată de gust | 340–420 | 4 |
| 14 | Philology | Evoluția formulelor de adresare în corespondența privată | formulă de adresare, registru epistolar, politețe | 410–500 | 5 |
| 15 | Pharmacology | Ce înseamnă stabilitatea unui medicament pe durata depozitării | stabilitate, degradare, termen de valabilitate | 510–620 | 6 |
| 16 | Medicine | Organizarea consultațiilor medicale la distanță | telemedicină, triaj, acces la servicii | 340–420 | 4 |
| 17 | History | Cum se pot reconstitui misiunile diplomatice din corespondența oficială | corespondență diplomatică, misiune, protocol | 410–500 | 5 |
| 18 | Geography | Cum interacționează eroziunea litorală și utilizarea terenurilor de coastă | eroziune costieră, dinamică litorală, utilizarea terenurilor | 510–620 | 6 |
| 19 | Political Sciences | Cum se verifică finanțarea campaniilor electorale | finanțare electorală, raportare, supraveghere independentă | 340–420 | 4 |
| 20 | Philosophy | Ce obligații apar când o persoană face o promisiune | promisiune, obligație morală, încredere | 410–500 | 5 |
| 21 | Philology | Funcția metaforelor timpului în proza narativă | metaforă, temporalitate, perspectivă narativă | 510–620 | 6 |
| 22 | Pharmacology | Cum se interpretează răspunsul placebo în evaluarea unui medicament | placebo, grup de control, efect terapeutic | 340–420 | 4 |
| 23 | Medicine | Rolul reabilitării funcționale după o perioadă de imobilizare | reabilitare, mobilitate funcțională, autonomie | 410–500 | 5 |
| 24 | History | Rolul societăților de lectură în circulația ideilor la începutul secolului al XX-lea | societate de lectură, viață asociativă, circulația ideilor | 510–620 | 6 |
| 25 | Geography | Cum se reprezintă diferențele de densitate a populației pe hărți | densitate demografică, hartă coropletă, unitate teritorială | 340–420 | 4 |

### Lotul 3 — GPT-6 Luna

| Poziție | Subdomeniu | Temă | Termeni | Cuvinte în corp | Paragrafe |
| --- | --- | --- | --- | --- | --- |
| 01 | Sociology | Cum influențează stigmatizarea solicitarea ajutorului social | stigmatizare, eligibilitate, utilizarea serviciilor sociale | 410–500 | 5 |
| 02 | Psychology | Cum se modifică percepția duratei în situații cu niveluri diferite de activare | percepția timpului, activare, estimarea duratei | 510–620 | 6 |
| 03 | Political Sciences | Cum controlează legislativul activitatea executivului | control parlamentar, interpelare, răspundere politică | 340–420 | 4 |
| 04 | Philosophy | Ce diferențiază judecățile despre fapte de judecățile de valoare | fapt, valoare, normativitate | 410–500 | 5 |
| 05 | Philology | Funcțiile notelor traducătorului într-o ediție literară | notă a traducătorului, paratext, referință culturală | 510–620 | 6 |
| 06 | Pharmacology | Rolul metabolizării de prim pasaj în parcursul unui medicament | prim pasaj hepatic, metabolizare, biodisponibilitate | 340–420 | 4 |
| 07 | Medicine | Accesibilitatea consultațiilor pentru pacienții cu dizabilități senzoriale | accesibilitate, adaptarea comunicării, bariere senzoriale | 410–500 | 5 |
| 08 | History | Rolul hărților istorice în documentarea schimbărilor de frontieră | cartografie istorică, delimitare, tratat | 510–620 | 6 |
| 09 | Geography | Cum influențează caracteristicile versanților riscul de alunecări de teren | pantă, stabilitatea versantului, precipitații | 340–420 | 4 |
| 10 | Sociology | Cum se formează normele de lucru în echipe multilingve | cultură organizațională, normă informală, repertoriu lingvistic | 410–500 | 5 |
| 11 | Psychology | De ce pierderile și câștigurile echivalente pot fi evaluate diferit | aversiune față de pierdere, punct de referință, încadrare | 510–620 | 6 |
| 12 | Political Sciences | Cum sunt reprezentate statele mici în organizațiile internaționale | reprezentare multilaterală, regulă de vot, negociere | 340–420 | 4 |
| 13 | Philosophy | Dacă și în ce sens avem obligații față de generațiile viitoare | justiție intergenerațională, responsabilitate, obligație morală | 410–500 | 5 |
| 14 | Philology | Cum se schimbă perspectiva narativă prin discursul indirect liber | discurs indirect liber, focalizare, voce narativă | 510–620 | 6 |
| 15 | Pharmacology | Rolul legării de proteinele plasmatice în distribuția medicamentelor | proteină plasmatică, fracție liberă, distribuție | 340–420 | 4 |
| 16 | Medicine | Rolul medicinei muncii în prevenirea afecțiunilor profesionale | expunere profesională, supravegherea sănătății, prevenție | 410–500 | 5 |
| 17 | History | Cum funcționau societățile de ajutor reciproc înaintea sistemelor moderne de asigurări | mutualitate, cotizație, protecție socială | 510–620 | 6 |
| 18 | Geography | Relația dintre utilizarea terenurilor și scurgerea apei într-un bazin hidrografic | bazin hidrografic, scurgere de suprafață, infiltrație | 340–420 | 4 |
| 19 | Sociology | Cum gestionează consumul gospodăriile cu venituri fluctuante | buget gospodăresc, instabilitatea veniturilor, norme de consum | 410–500 | 5 |
| 20 | Psychology | Cum ajută feedbackul specific la corectarea unei mișcări învățate | învățare motorie, feedback, corectarea erorii | 510–620 | 6 |
| 21 | Philosophy | Ce înseamnă că două copii ale unui fișier sunt același obiect digital | identitate, exemplar, tip | 340–420 | 4 |
| 22 | Pharmacology | De ce un medicament are o denumire comună internațională și una comercială | denumire comună internațională, denumire comercială, substanță activă | 410–500 | 5 |
| 23 | Medicine | Cum se completează examenul clinic și investigația imagistică | examen clinic, imagistică, diagnostic diferențial | 510–620 | 6 |
| 24 | History | Ce ne spun gările vechi despre extinderea rețelelor feroviare | infrastructură feroviară, gară, mobilitate istorică | 340–420 | 4 |
| 25 | Geography | De ce diferă forma parcelelor agricole între regiuni | parcelare, cadastru, structură agrară | 410–500 | 5 |

### Lotul 4 — GPT-6.1 Terra

| Poziție | Subdomeniu | Temă | Termeni | Cuvinte în corp | Paragrafe |
| --- | --- | --- | --- | --- | --- |
| 01 | Sociology | Cum se construiesc norme de interacțiune în spațiile de lucru partajate | muncă flexibilă, normă socială, spațiu de lucru partajat | 510–620 | 6 |
| 02 | Psychology | Cum influențează etichetele verbale clasificarea imaginilor ambigue | categorizare, indiciu verbal, ambiguitate perceptivă | 340–420 | 4 |
| 03 | Political Sciences | Cum se negociază formarea unei coaliții după alegeri | coaliție, acord de guvernare, majoritate parlamentară | 410–500 | 5 |
| 04 | Philosophy | Ce face o explicație științifică satisfăcătoare | cauzalitate, mecanism, putere explicativă | 510–620 | 6 |
| 05 | Philology | Cum este reprodusă oralitatea în dialogul literar | oralitate, transcriere stilizată, dialog | 340–420 | 4 |
| 06 | Pharmacology | Cum poate funcția renală să influențeze eliminarea medicamentelor | eliminare renală, clearance, excreție | 410–500 | 5 |
| 07 | Medicine | Rolul anamnezei în structurarea unei consultații | anamneză, antecedente medicale, simptom | 510–620 | 6 |
| 08 | History | Cum a schimbat introducerea iluminatului public viața nocturnă a orașelor | iluminat public, infrastructură urbană, viață nocturnă | 340–420 | 4 |
| 09 | Geography | Cum variază zgomotul urban de la o zonă la alta | hartă acustică, sursă de zgomot, morfologie urbană | 410–500 | 5 |
| 10 | Sociology | Ce modele de locuire urmează tinerii după plecarea din casa părintească | tranziție la maturitate, autonomie rezidențială, ciclu de viață | 510–620 | 6 |
| 11 | Psychology | Cum contribuie schimbarea reprezentării la rezolvarea unei probleme | restructurare, reprezentare mentală, fixare funcțională | 340–420 | 4 |
| 12 | Political Sciences | Ce rol are instituția ombudsmanului în relația dintre cetățeni și administrație | ombudsman, petiție, răspundere administrativă | 410–500 | 5 |
| 13 | Philosophy | Ce criterii fac echitabilă distribuirea unei resurse limitate | echitate, egalitate, nevoie | 510–620 | 6 |
| 14 | Philology | Cum sunt marcate și explicate regionalismele în dicționare | regionalism, marcă de uz, definiție lexicografică | 340–420 | 4 |
| 15 | Pharmacology | Cum se deosebesc toleranța farmacologică și dependența | toleranță, dependență, neuroadaptare | 410–500 | 5 |
| 16 | Medicine | Cum se organizează accesul la îngrijirea sănătății mintale în asistența primară | asistență primară, sănătate mintală, referire | 510–620 | 6 |
| 17 | History | Ce arată petițiile despre litigiile de proprietate după reformele agrare | petiție, proprietate funciară, reformă agrară | 340–420 | 4 |
| 18 | Geography | Cum poate fi observată fragmentarea habitatelor pe hărți | fragmentare, coridor ecologic, conectivitate | 410–500 | 5 |
| 19 | Sociology | Ce rol au asociațiile de părinți în negocierea regulilor școlare | acțiune colectivă, reguli informale, participare parentală | 510–620 | 6 |
| 20 | Psychology | Cum afectează presiunea timpului acuratețea deciziilor | presiune temporală, acuratețe, strategie decizională | 340–420 | 4 |
| 21 | Political Sciences | Cum influențează dependența de un lider organizarea internă a unui partid | personalizare, conducere, democrație internă | 410–500 | 5 |
| 22 | Philosophy | Cum apare paradoxul vagului în clasificarea obiectelor cotidiene | vaguitate, caz-limită, paradoxul grămezii | 510–620 | 6 |
| 23 | Philology | Cum stabilește prologul așteptările cititorului | prolog, convenție de gen, anticipare narativă | 340–420 | 4 |
| 24 | Pharmacology | Ce arată intervalele de încredere despre estimarea efectului unui medicament | interval de încredere, efect estimat, incertitudine statistică | 410–500 | 5 |
| 25 | Geography | De ce variază etajele de vegetație odată cu altitudinea | etajare altitudinală, microclimat, expoziția versantului | 510–620 | 6 |

## Metadatele JSON

Păstrează structura exemplului `gen_ro_04661(1).json`, cu denumirile exacte ale câmpurilor, inclusiv accentele și spațiile. Construiește un obiect de date și serializează-l ca JSON valid, de exemplu cu `json.dumps(..., ensure_ascii=False, indent=2)`. Nu pune delimitatoare Markdown în fișier. Câmpurile indispensabile și valorile pe care trebuie să le completezi sunt ilustrate mai jos. Valorile din șablon reprezintă poziția 01 din lotul 1 și se schimbă pentru fiecare articol.

```json
{
  "id_fisier": "gen_ro_00001",
  "model": "Denumirea exactă a modelului folosit",
  "interfață": "OpenCode",
  "data": "AAAA-LL-ZZ",
  "versiune prompt": "v2-local",
  "căutare web": "oprită",
  "prompt": "Promptul complet folosit pentru articol",
  "regenerări": 0,
  "intervenții": "—",
  "cuvinte obținute (fără titlu)": 380,
  "observații": "Generare în lot. De citit de către autorul lotului.",
  "detalii_generare": {
    "proiect": "CoRoLa",
    "varianta": "română din Republica Moldova",
    "titlu": "Titlul identic cu primul rând din TXT",
    "triplet": {
      "DocumentTextStyle": "Scientific",
      "DocumentTextDomain": "Science",
      "DocumentTextSubDomain": "Sociology"
    },
    "tip_document": "Other",
    "cuvinte_cerute": "340–420",
    "ajustari_lungime": 0,
    "entitati_denumite": [],
    "termeni": ["capital social", "reciprocitate", "participare civică"],
    "set_nr": 1,
    "stare": "ok",
    "raspuns_brut": "Răspunsul complet, cu titlu și paragrafe"
  }
}
```

- Completează data reală în format `AAAA-LL-ZZ`. `set_nr` identifică unic tema în întregul plan, de la 1 la 100. De exemplu, poziția 01 din lotul 2 are `set_nr` 26. `v2-local` identifică șablonul din acest document.
- Numără cuvintele din corp prin `len(corp.split())`. `raspuns_brut` păstrează răspunsul acceptat, înainte de curățarea formatării. Dacă nu ai intervenit, îl poți prelua direct din TXT. Consemnează orice editare, regenerare sau ajustare de lungime făcută efectiv.
- Exemplul din Outlook mai are câmpuri precum `optiuni`, `model_detalii`, timpi și tokeni. Include-le când interfața îți oferă valorile reale. Dacă sunt indisponibile, le poți omite sau pune `null`. Nu copia setările Gemma și nu inventa valori.
- Starea `ok` reflectă verificarea efectuată de model înainte de salvare. Utilizatorul citește textele, conform indicației transmise de colega sa Iuliana.

## Verificare înainte de predare

1. Citește fiecare text generat. Verifică dacă e cursiv, respectă tema, integrează termenii și sună firesc în română. Caută greșeli evidente, repetiții, paragrafe neterminate și referințe sau afirmații inventate. Încearcă să repari prin regenerare în același model și actualizează metadatele după caz.
2. Rulează verificarea automată de mai jos din rădăcina proiectului. Pentru o sesiune parțială adaugă, de exemplu, `--pozitii 1-5`. Pentru toate cele 100 de perechi rulează comanda fără `--lot` și fără `--pozitii`. Verificarea citește fișierele și raportează orice problemă găsită.

   ```sh
   python3 -B -c 'from pathlib import Path; s = Path("INSTRUCTIUNI_GENERARE.md").read_text(encoding="utf-8"); exec(s.split("```python\n", 1)[1].split("\n```", 1)[0])' --lot 1
   ```

3. Rezolvă erorile găsite în fișierele create în sesiunea curentă și rulează din nou verificarea. La final, raportează modelul, pozițiile terminate, numărul de perechi validate și eventualele ID-uri cu probleme. Utilizatorul parcurge articolele și se uită cu prioritate la ID-urile semnalate.

```python
import argparse
import json
import re
from datetime import date
from pathlib import Path

parser = argparse.ArgumentParser()
parser.add_argument("--lot", type=int, choices=range(1, 5))
parser.add_argument("--pozitii", help="Interval inclusiv din lot, de exemplu 1-5")
parser.add_argument("--primul-id", type=int, default=1, help="Primul număr din intervalul de 100 de ID-uri")
args = parser.parse_args()
if not 1 <= args.primul_id <= 99900:
    parser.error("Primul ID trebuie să permită 100 de ID-uri consecutive cu cinci cifre.")

start, end = 1, 25
if args.pozitii:
    match = re.fullmatch(r"(\d+)-(\d+)", args.pozitii)
    if args.lot is None or not match:
        parser.error("Folosește --pozitii START-FINAL împreună cu --lot.")
    start, end = map(int, match.groups())
    if not 1 <= start <= end <= 25:
        parser.error("Pozițiile trebuie să fie între 1 și 25, în ordine.")

plan = {}
plan_lot = None
for line in Path("INSTRUCTIUNI_GENERARE.md").read_text(encoding="utf-8").splitlines():
    heading = re.match(r"^### Lotul ([1-4]) — ", line)
    if heading:
        plan_lot = int(heading[1])
    elif re.match(r"^\| \d{2} \|", line):
        pos, domain, topic, terms, words, paragraphs = (part.strip() for part in line.split("|")[1:-1])
        key = (plan_lot, int(pos))
        if key in plan:
            parser.error(f"Poziție duplicată în plan: lotul {plan_lot}, poziția {pos}.")
        plan[key] = (domain, topic, terms.split(", "), words, int(paragraphs))
if set(plan) != {(lot, pos) for lot in range(1, 5) for pos in range(1, 26)}:
    parser.error("Planul trebuie să conțină pozițiile 01–25 pentru fiecare dintre cele patru loturi.")
if len({topic.casefold() for _, topic, *_ in plan.values()}) != 100:
    parser.error("Planul trebuie să conțină 100 de teme distincte.")

folder = Path("generat")
lots = [args.lot] if args.lot else range(1, 5)
issues, passed, models, bodies = [], 0, {}, {}
variant = "română din Republica Moldova"
artifact = re.compile(r"\[(?:[A-Z]|Legea/Codul)\]|\b(?:TODO|Lorem ipsum)\b|```")
expected_files = set()

for lot in lots:
    for pos in range(start, end + 1):
        set_nr = (lot - 1) * 25 + pos
        article_id = f"gen_ro_{args.primul_id + set_nr - 1:05d}"
        expected_files.update((f"{article_id}.txt", f"{article_id}.json"))
        errors = []
        try:
            article = (folder / f"{article_id}.txt").read_text(encoding="utf-8").rstrip()
            meta = json.loads((folder / f"{article_id}.json").read_text(encoding="utf-8"))
            title, separator, body = article.partition("\n\n")
            if not separator or not title.strip() or "\n" in title or title.lstrip().startswith("#"):
                errors.append("formatul trebuie să fie titlu, linie goală și corp")
            if artifact.search(article):
                errors.append("marcaj incomplet sau delimitator Markdown")
            domain, topic, terms, target, paragraphs = plan[lot, pos]
            low, high = map(int, target.split("–"))
            count = len(body.split())
            if not low <= count <= high:
                errors.append(f"{count} cuvinte în corp, se cer {target}")
            if len(re.split(r"\n\s*\n", body.strip())) != paragraphs:
                errors.append(f"se cer {paragraphs} paragrafe")
            info = meta["detalii_generare"]
            triplet = info["triplet"]
            raw = info["raspuns_brut"].replace("\r\n", "\n").rstrip()
            prompt = meta["prompt"].strip()
            checks = {
                "ID JSON": meta["id_fisier"] == article_id,
                "titlu JSON": info["titlu"] == title,
                "număr cuvinte JSON": meta["cuvinte obținute (fără titlu)"] == count,
                "set_nr din plan": type(info["set_nr"]) is int and info["set_nr"] == set_nr,
                "stil, domeniu și subdomeniu": triplet == {
                    "DocumentTextStyle": "Scientific", "DocumentTextDomain": "Science",
                    "DocumentTextSubDomain": domain,
                },
                "termeni": info["termeni"] == terms,
                "interval de cuvinte": info["cuvinte_cerute"] == target,
                "interfață": meta["interfață"] == ("OpenCode" if lot <= 2 else "Codex"),
                "prompt completat": all(part in prompt for part in (domain, topic, target, *terms))
                and not re.search(r"\{(?:variantă|subdomeniu|interval|număr|temă|termeni)\}", prompt),
                "răspuns brut": bool(raw),
                "răspuns brut identic cu TXT când nu sunt intervenții": meta["intervenții"] != "—" or raw == article,
                "dată": date.fromisoformat(meta["data"]).isoformat() == meta["data"],
                "căutare web": meta["căutare web"] == "oprită",
                "versiune prompt": meta["versiune prompt"] == "v2-local",
                "regenerări": type(meta["regenerări"]) is int and meta["regenerări"] >= 0,
                "intervenții și observații": isinstance(meta["intervenții"], str) and isinstance(meta["observații"], str),
                "tip de document": info["tip_document"] == "Other",
                f"varianta {variant} în prompt și JSON": info["varianta"] == variant
                and prompt.startswith(f"Scrie în limba {variant}."),
                "proiect și stare": info["proiect"] == "CoRoLa" and info["stare"] == "ok",
                "entități": isinstance(info["entitati_denumite"], list),
                "ajustări de lungime": type(info["ajustari_lungime"]) is int and info["ajustari_lungime"] >= 0,
            }
            errors.extend(f"verifică {field}" for field, ok in checks.items() if not ok)
            model = meta["model"].strip()
            if not model or model == "Denumirea exactă a modelului folosit":
                errors.append("lipsește modelul")
            elif model != models.setdefault(lot, model):
                errors.append(f"model diferit în același lot: {model}")
            elif sum(value == model for value in models.values()) > 1:
                errors.append(f"același model apare în mai multe loturi: {model}")
            if body.strip():
                content = " ".join(body.casefold().split())
                previous = bodies.setdefault(content, article_id)
                if previous != article_id:
                    errors.append(f"corp identic cu {previous}")
        except (OSError, ValueError, TypeError, KeyError, AttributeError) as error:
            errors.append(str(error))

        if errors:
            issues.append(f"{article_id}: " + "; ".join(errors))
        else:
            passed += 1

if args.lot is None and folder.is_dir():
    for path in sorted(folder.iterdir()):
        if path.is_file() and path.suffix.lower() in {".txt", ".json"} and path.name not in expected_files:
            issues.append(f"Fișier suplimentar: {path.name}")

print(f"Perechi verificate fără erori ({variant}): {passed}/{len(lots) * (end - start + 1)}")
for issue in issues:
    print(issue)
raise SystemExit(bool(issues))
```
