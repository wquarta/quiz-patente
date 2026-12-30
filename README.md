# Quiz Patente AM e A/B · 2.2

App statica in italiano e inglese. I testi dei quiz e gli esempi di confronto rimangono in italiano per usare le formulazioni ministeriali. Le note didattiche sono redazionali e non hanno valore ufficiale.

## Revisione r8 in corso · 16 dicembre 2026

Salvataggio di lavoro. La pubblicazione è sospesa fino al completamento della verifica individuale.

Su 9.055 schede bilingui, 752 sono state riesaminate individualmente per contenuto didattico, regola o principio tecnico e resa inglese. Di queste, 354 sono state riformulate e 398 confermate. Restano 8303 schede da esaminare. Le risposte e le immagini dei listati sono invariate.

Il confronto automatico sulla r6 ha riguardato testo della domanda, spiegazione, traduzione inglese e una seconda traduzione automatica del testo di base. Per 8729 quesiti è stato possibile confrontare il testo con passaggi del Codice o del regolamento. La somiglianza fra testi serve a orientare la lettura. Non attesta la correttezza giuridica. I controlli delle coppie linguistiche comuni non contano come revisioni individuali.

Per studiare usa la risposta del listato. Quando la formulazione richiede cautela, leggi la nota. Ad esempio, AB24626 distingue la sospensione indicata nel quiz dalla possibile revoca per il custode ai sensi dell’art. 213, comma 8, alla luce della [sentenza 246/2022](https://www.cortecostituzionale.it/stampa-pdf-pronuncia/2022/246). AB22934 chiarisce l’ambiguità della domanda sulla linea continua. AB25277 e AB25278 distinguono il principio teorico di soffocamento dalle precauzioni in caso di incendio reale.

## Pubblicazione su GitHub Pages

Estrai l'archivio e copia i file nella radice di pubblicazione di wquarta/quiz-patente, conservando lo stesso indirizzo web. Pubblica i file insieme, inclusi index.html e sw.js. Non serve una compilazione. Per provare l'app in locale avvia un server HTTP su localhost. La modalità offline richiede localhost o HTTPS e una prima visita connessa.

L'app conserva la chiave quizPatente_v1, gli identificativi e il formato di backup 1. I progressi restano nel browser e nel profilo usati per studiare. Per cambiare dispositivo usa Esporta progressi e Importa progressi. Un aggiornamento durante una simulazione interrompe la sessione corrente. Completa la simulazione prima di aggiornare.

## Contenuti e provenienza

- [Listati per il conseguimento pubblicati dal Ministero](https://www.ilportaledellautomobilista.it/web/portale-automobilista/listati-quiz-patenti)
- [AM, 4 aprile 2025](https://www.ilportaledellautomobilista.it/documents/56611/57321/Domande+AM+italiano+04+04+2025/ad547e38-92c7-4f92-850d-487be020ccc3) · 158 pagine · 2.035 domande.
- [A/B](https://www.ilportaledellautomobilista.it/documents/56611/57319/210926_Conseguimento+A-B+italiano.pdf/07091bb8-a16b-4fa1-b921-4fd21fa5b650) · copia di progetto patente ab.pdf · 586 pagine · 7.020 domande.
- [Codice della strada e regolamento](https://mit.gov.it/documentazione/codice-della-strada) · [Patente AM](https://www.mit.gov.it/conseguimento-patente-am) · [Patente B](https://www.mit.gov.it/conseguimento-patente-b).

## Controlli del 15 dicembre 2026

Il confronto con i PDF copre identificativo, testo normalizzato per gli spazi, risposta, pagina e associazione alla figura. Le 4.868 domande illustrate usano 410 immagini distinte. I dati immagine riestratti coincidono con quelli della 2.1. La visualizzazione mantiene le proporzioni, evita gli ingrandimenti automatici nella scheda e usa un filtro di nitidezza. Il pulsante apre il visualizzatore a schermo intero con ingrandimento fino a 4×. Nei browser senza API Fullscreen si utilizza l'intera area della pagina.

## Come leggere le spiegazioni

Ogni domanda ha una scheda in italiano e inglese. La frase ministeriale è riportata integralmente, con evidenziazione del passaggio da confrontare quando individuato. Il colore indica il testo da osservare. La valutazione vero o falso si riferisce sempre alla frase intera.

Le 9.055 schede contengono 4.397 testi esplicativi distinti per lingua. Più domande sulla stessa regola possono condividere la motivazione. Per 3.846 schede la sostituzione delle parole evidenziate produce un altro quiz con esito opposto. In altri 2.227 casi è proposto un esempio vero dello stesso gruppo con la stessa figura, se presente. L'esempio può riguardare un'altra applicazione della regola.

Le voci NOTES in index.html sono indicizzate per categoria e ID. In ordine contengono passaggio, spiegazione italiana, spiegazione inglese, eventuale ID di esempio vero, gruppo MIT, articoli di approfondimento e eventuale ID di variante opposta. I link agli articoli richiedono una connessione e servono per approfondire il tema generale. Le risposte riflettono i listati indicati sopra. La verifica automatica copre tutte le schede. Il listato ministeriale può contenere formulazioni semplificate o anteriori alle modifiche legislative. Le note non costituiscono indicazioni operative per emergenze.

## Registro di verifica del 16 dicembre 2026

Il file verifica.csv contiene una riga per ID in UTF-8 con separatore punto e virgola. I controlli PDF e le impronte delle figure sono stati riscontrati con una nuova lettura dei dati estratti dalle 744 pagine. Le priorità e le colonne delle revisioni precedenti hanno valore storico. Filtra "Revisione individuale r8" per distinguere i quesiti riesaminati dai rimanenti. Nelle fonti CdS, il punto separa articolo e comma. Le colonne r5 e r6 descrivono le versioni storiche. Il registro non contiene progressi personali.

La r5 copriva i seguenti gruppi.

- 910 quesiti sui segnali di pericolo, 54 figure. Confronto di simbolo, risposta ed enunciato. Nuove motivazioni per figura con integrazioni mirate in base alle condizioni descritte.
- 533 quesiti su 44 figure di incroci. Lettura per traiettorie e singola affermazione. I simboli + e → esprimono rispettivamente transito contemporaneo e successione.
- 88 quesiti sulle categorie di patente e relative abilitazioni.
- 102 quesiti sul soccorso e 45 su condizioni di guida, sostanze e prescrizioni visive.

## Fonti per leggere il registro

- CdS indica gli articoli del [Codice della strada](https://aci.gov.it/codice-della-strada/). Per esempio [art. 145](https://aci.gov.it/codice-della-strada/art-145/) sulle precedenze e [art. 147](https://aci.gov.it/codice-della-strada/art-147/) sui passaggi a livello. Per i segnali si rinvia agli articoli indicati del [DPR 495/1992](https://olympus.uniurb.it/index.php?Itemid=137&catid=5&id=15022%3Adpr49592&option=com_content&view=article). I riferimenti alla figura MIT rimandano alla pagina del rispettivo PDF indicata nella stessa riga.
- Le indicazioni MIT per le patenti comprendono [AM](https://www.mit.gov.it/conseguimento-patente-am), [A1](https://mit.gov.it/conseguimento-patente-a1), [A2](https://www.mit.gov.it/conseguimento-patente-a2-per-esame), [B](https://www.mit.gov.it/conseguimento-patente-b), [BE](https://www.mit.gov.it/conseguimento-patente-be) e la [circolare per il codice 96](https://mit.gov.it/nfsmitgov/files/media/normativa/2017-11/Circolare_protocollo_7456_29-03-2017.pdf). Vedi anche [patenti UE](https://europa.eu/youreurope/citizens/vehicles/driving-licence/get-driving-licence/index_it.htm) e [codici armonizzati](https://eur-lex.europa.eu/eli/dir/2015/653/oj/ita).
- Per il soccorso si distinguono gli obblighi giuridici, [CdS 189](https://aci.gov.it/codice-della-strada/art-189/) e [CP 593](https://www.gazzettaufficiale.it/eli/gu/2003/04/15/88/sg/pdf#page=8), dalle indicazioni sanitarie. In emergenza chiama il 112 e segui le istruzioni della centrale. Riferimenti [SALUTE](https://www.salute.gov.it/new/it/tema/112-118-e-pronto-soccorso/il-numero-118-e-il-numero-di-emergenza-unico-europeo-112/), [CRI](https://cri.it/cosa-facciamo/salute/primo-soccorso/pillole-di-primo-soccorso/emorragie/), [ARC](https://www.redcross.org/take-a-class/resources/learn-first-aid/shock), [SJA](https://www.sja.org.uk/first-aid-advice/), [RCUK](https://www.resus.org.uk/cy/node/36662), NHS per [ferite](https://www.nhs.uk/conditions/cuts-and-grazes/), [occhi](https://www.nhs.uk/conditions/eye-injuries/) e [ustioni](https://www.nhs.uk/conditions/burns-and-scalds/).
- Per la guida si vedano [ACI guida](https://aci.gov.it/attivita-e-progetti/educazione-e-sicurezza-stradale/guida-sicura-su-strada/comportamenti-alla-guida/), [SALUTE alcol](https://www.salute.gov.it/new/it/faq/faq-alcol/), [Cassazione, agosto 2023, p. 32](https://www.cortedicassazione.it/resources/cms/documents/Rassegna_mensile_agosto_2023.pdf#page=32), [FDA](https://www.fda.gov/consumers/consumer-updates/some-medicines-and-driving-dont-mix) e [NHTSA](https://www.nhtsa.gov/summer-driving-tips). Le fonti estere sono utilizzate per il contesto sanitario e di sicurezza. La normativa applicata è italiana.

- Per assicurazioni e responsabilità si vedano [Codice delle assicurazioni private, CAP](https://www.ivass.it/normativa/nazionale/primaria/cap.pdf), [IVASS](https://www.ivass.it/consumatori/quesiti/r.c.auto/index.html) e [CONSAP](https://www.consap.it/fondo-di-garanzia-per-le-vittime-della-strada/). Le sigle c.c. e c.p. indicano il codice civile e il codice penale.
- Per le dotazioni si vedano [direttiva MIT sull’equipaggiamento invernale](https://www.mit.gov.it/nfsmitgov/files/media/normativa/2017-09/direttiva_ministeriale_prototocollo_1580_del_16-01-2013.pdf), [regolamento ONU 121 sui comandi e le spie](https://eur-lex.europa.eu/eli/reg/2010/121%282%29/oj/ita/pdf), [norme europee sui dispositivi di protezione](https://eur-lex.europa.eu/legal-content/IT/TXT/PDF/?uri=CELEX%3A32026D1279) e [regolamento batterie](https://eur-lex.europa.eu/eli/reg/2023/1542/oj/ita).
- Per gli esempi tecnici si vedano [ruota di scorta e cric](https://www.fordservicecontent.com/Ford_Content/Catalog/owner_information/CG3549itITA_201407.pdf#page=109), [istruzioni AL-KO](https://nlb2b.alko-tech.com/nl-nl/product/attachment/1225158/Manual_1.PDF#page=44), [controlli moto](https://www.westyorks-ca.gov.uk/resources/west-yorkshire-vision-zero-motorbike-maintenance-and-protective-equipment/) e [manutenzione](https://www.gov.uk/guidance/the-highway-code/annex-6-vehicle-maintenance-safety-and-security). Segui il manuale del tuo modello.
- Per i rischi alla guida si vedano [ISTAT](https://www.istat.it/wp-content/uploads/2026/07/REPORT_ROAD-ACCIDENTS_Year-2025.pdf), [sicurezza in galleria](https://www.autostrade.it/it/tecnologia-sicurezza/la-sicurezza-in-galleria) e [USFA, incendi di veicoli](https://www.usfa.fema.gov/prevention/vehicle-fires/). In Italia per le emergenze chiama il 112.

## Collaudo

I controlli automatici hanno verificato la copertura di tutti gli ID, la presenza dei testi in entrambe le lingue, la corrispondenza dei passaggi con gli originali, le risposte degli esempi e la ricostruzione delle 3.846 varianti per sostituzione testuale. La cache v2.2-r8 consente di aggiornare anche la prima edizione 2.2.

In Chromium sono stati confrontati i testi e gli esiti di 18.110 schede visualizzate e 9.736 riferimenti alle immagini nelle due lingue. Sono stati provati i filtri di entrambe le categorie. Il collaudo con Chromium ha incluso gli aggiornamenti dalla 2.1 e dalla precedente 2.2, il confronto dello stato salvato, esportazione e importazione, esercitazioni, simulazione a tempo, esiti, generazione delle schede nelle due lingue, decodifica delle immagini, ingrandimento e riapertura offline. Le dimensioni di prova sono 390 × 844 e 1280 × 800. Non è stato svolto un test su dispositivi iOS reali.
