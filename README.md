<a id="inizio"></a>

<p align="center">
  <img src="img/banner.png" alt="Allena la tua prima IA: riconoscere oggetti con YOLO, Google Colab e il dataset COCO" width="100%">
</p>

<h1 align="center">🤖 Allena la tua prima Intelligenza Artificiale</h1>

<p align="center"><b>Riconoscere oggetti con YOLO, Google Colab e il dataset COCO, partendo da zero</b></p>

<p align="center">
  <img alt="Livello: principiante" src="https://img.shields.io/badge/livello-principiante-brightgreen">
  <img alt="Ambiente: Google Colab" src="https://img.shields.io/badge/ambiente-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white">
  <img alt="Modello: YOLO26n" src="https://img.shields.io/badge/modello-YOLO26n-2563eb">
  <img alt="Dati: COCO" src="https://img.shields.io/badge/dati-COCO-orange">
  <img alt="Durata: circa 6 ore" src="https://img.shields.io/badge/durata-circa%206%20ore-lightgrey">
</p>

---

Il telefono che riconosce un volto in una foto, l'auto che «vede» un pedone, l'app che ti dice se nel piatto c'è una pizza: dietro tutte queste cose c'è un'intelligenza artificiale che **ha imparato guardando tantissimi esempi**.

Qui non ci limiteremo a *usare* un'IA già pronta: **la alleneremo noi**. Capiremo cosa succede mentre «studia», giocheremo con le manopole dell'allenamento e poi la metteremo alla prova con foto di **cibi, piante e animali**.

## 🎯 Cosa farai

| | |
|---|---|
| 🧠 **Capire** | cos'è l'intelligenza artificiale e perché, invece di scrivere regole, a volte basta *mostrare esempi* |
| 🏷️ **Guardare** | un vero dataset etichettato: le foto e le «soluzioni» scritte da persone |
| 🏋️ **Allenare** | un modello YOLO su Google Colab, gratis e direttamente dal browser |
| 🎛️ **Regolare** | i parametri dell'allenamento (epoche, learning rate, risoluzione…) e vedere cosa cambia davvero |
| 📊 **Leggere** | i grafici dei risultati, come fanno i ricercatori |
| 🍕🪴🐶 **Testare** | il modello su foto nuove di cibi, piante e animali, e capire perché a volte sbaglia |

**Cosa ti serve**

- un computer (va bene anche un Chromebook) con un browser e una connessione a internet;
- un account Google (se sei minorenne usa quello della scuola oppure chiedi il permesso a un adulto);
- **nessuna installazione e nessuna esperienza di programmazione**: copi, incolli, premi ▶ e *leggi cosa succede*.

**Quanto tempo ci vuole:** circa 6 ore, facili da dividere in 3 incontri da 2 ore (i tempi di ogni tappa sono indicativi).

## 🧪 Le 4 regole del laboratorio

1. **Leggi sempre cosa scrive il computer.** Anche gli errori in rosso: ti dicono cosa non va.
2. **Cambia una cosa alla volta.** Se giri tre manopole insieme, non saprai mai quale ha fatto la differenza.
3. **Prima prevedi, poi prova.** Scrivi cosa pensi che succederà e solo dopo premi ▶: è così che si fa scienza.
4. **Sbagliare è utile.** È esattamente come impara anche l'IA: sbaglia, misura l'errore, corregge.

Nelle prossime pagine troverai questi segnali:

> 💡 **Idea chiave** · 🧪 **Esperimento** · 🤔 **Pensaci** · ⚠️ **Attenzione** · ✅ **Checkpoint** (cosa devi aver capito prima di andare avanti)

## 🗺️ La mappa del percorso

```mermaid
flowchart LR
    A["🧠 Tappe 1-3<br/>CAPIRE<br/>IA, dati, YOLO"] --> B["💻 Tappe 4-6<br/>PREPARARE<br/>Colab e dataset"]
    B --> C["🏋️ Tappe 7-8<br/>ALLENARE<br/>e leggere i grafici"]
    C --> D["🎛️ Tappa 9<br/>REGOLARE<br/>i parametri"]
    D --> E["🍕🪴 Tappe 10-11<br/>TESTARE<br/>e capire i limiti"]
    E --> F["🚀 Bonus<br/>Insegna all'IA<br/>una cosa nuova"]
    classDef fase fill:#e0f2fe,stroke:#0284c7,color:#0f172a,stroke-width:2px;
    class A,B,C,D,E,F fase;
```

## 📚 Indice

| Tappa | Di cosa si parla | Tempo |
|:---:|---|:---:|
| [1](#tappa-1) | 🧠 Che cos'è l'intelligenza artificiale | 15′ |
| [2](#tappa-2) | 🏷️ Imparare con un maestro: l'apprendimento supervisionato | 30′ |
| [3](#tappa-3) | 🎯 Il nostro strumento: YOLO | 15′ |
| [4](#tappa-4) | 💻 Prepariamo il laboratorio: Google Colab | 15′ |
| [5](#tappa-5) | 🗂️ Il dataset: COCO e le sue etichette | 40′ |
| [6](#tappa-6) | 🔭 Prova generale: un modello già allenato | 25′ |
| [7](#tappa-7) | 🏋️ L'allenamento | 40′ |
| [8](#tappa-8) | 📊 Leggere i risultati | 40′ |
| [9](#tappa-9) | 🎛️ Le manopole dell'allenamento (i parametri) | 60′ |
| [10](#tappa-10) | 🍕🪴🐶 Il test finale: cibi, piante e animali | 50′ |
| [11](#tappa-11) | ⚖️ Perché sbaglia? Limiti, pregiudizi e responsabilità | 20′ |
| [Bonus](#bonus) | 🚀 Missioni extra | a piacere |
| [Fine](#riepilogo) | 🧾 Riepilogo, glossario, problemi comuni, risorse | |

---

<a id="tappa-1"></a>
## 1. 🧠 Che cos'è l'intelligenza artificiale?

⏱️ *15 minuti*

Un computer, da solo, non sa fare niente: **esegue istruzioni**. Per decenni, per fargli fare una cosa, un programmatore doveva scrivere *tutte* le regole.

> 🤔 **Pensaci:** come spiegheresti a un computer, con regole precise, **come riconoscere un gatto in una foto**?

Ha le orecchie a punta? Anche certi cani. Ha i baffi? Anche il topo. Ha il pelo? Anche l'orso. E se è sdraiato, di spalle, al buio, mezzo nascosto dietro un vaso? **Le regole non finiscono mai.**

L'idea dell'IA moderna (si chiama **apprendimento automatico**, in inglese *machine learning*) è girare il problema:

> 💡 **Idea chiave:** invece di scrivere le regole, **mostriamo al computer tantissimi esempi con la risposta giusta** e lasciamo che le regole le scopra da solo.

```mermaid
flowchart LR
    subgraph classica["🧑‍💻 Programmazione classica"]
        direction LR
        R1["📜 Regole<br/>scritte da una persona"] --> P1(("💻<br/>Programma"))
        D1["📷 Dati"] --> P1
        P1 --> O1["✅ Risposte"]
    end
    subgraph ml["🧠 Machine learning"]
        direction LR
        D2["📷 Dati"] --> P2(("🏋️<br/>Allenamento"))
        O2["🏷️ Risposte giuste<br/>(le etichette)"] --> P2
        P2 --> R2["📜 Regole imparate<br/>= il MODELLO"]
    end
    classica ~~~ ml
    classDef box fill:#f1f5f9,stroke:#64748b,color:#0f172a;
    class R1,D1,O1,D2,O2,R2 box;
```

### Come sono collegate le parole che senti in giro

```mermaid
flowchart TB
    subgraph IA["🤖 Intelligenza artificiale"]
        subgraph ML["📚 Machine learning: impara dagli esempi"]
            subgraph DL["🕸️ Deep learning: reti neurali con tanti strati"]
                CV["👁️ Visione artificiale<br/>(capire foto e video)<br/>⭐ YOLO è qui"]
            end
        end
    end
```

| Parola | Cosa vuol dire |
|---|---|
| **Intelligenza artificiale (IA)** | l'insieme di tutte le tecniche che fanno fare ai computer cose che sembrano «intelligenti» |
| **Machine learning** | le tecniche in cui il computer *impara dagli esempi* invece di seguire regole scritte a mano |
| **Deep learning** | machine learning fatto con **reti neurali profonde**, cioè con tanti strati di calcolo |
| **Visione artificiale** | insegnare ai computer a «vedere» e a capire immagini e video |
| **YOLO** | una famiglia di reti neurali per la visione artificiale: è quella che useremo noi |

### E dentro un modello, cosa c'è?

Un modello come YOLO non contiene regole scritte da nessuno: contiene **milioni di numeri**, chiamati **pesi**, disposti in strati che trasformano la foto passo dopo passo fino a ottenere una risposta.

Immagina un enorme **mixer audio con circa 2,4 milioni di manopole**: l'allenamento serve a trovare la posizione giusta di *ognuna*. Nessuno le gira a mano: lo fa il computer, un pochino alla volta, migliaia di volte.

> ⚠️ **Attenzione alle parole.** In questo laboratorio useremo due termini diversi che in inglese si somigliano:
> - **pesi** (*weights*, o «parametri del modello»): le manopole *interne* del modello, regolate dall'allenamento;
> - **parametri dell'allenamento** (*hyperparameters*): le impostazioni che scegli **tu** prima di far partire lo studio (quante epoche, quanto grandi i passi…). Li incontreremo nella Tappa 9.

✅ **Checkpoint** — prima di andare avanti dovresti saper spiegare con parole tue:

- [ ] perché è difficile scrivere a mano le regole per riconoscere un gatto;
- [ ] che cosa vuol dire «imparare dagli esempi»;
- [ ] che cosa sono i **pesi** di un modello e chi li regola.

---

<a id="tappa-2"></a>
## 2. 🏷️ Imparare con un maestro: l'apprendimento supervisionato

⏱️ *30 minuti*

Una macchina può imparare in modi diversi. Noi ne useremo uno solo, ma conviene conoscerli tutti:

```mermaid
mindmap
  root((Machine Learning))
    Supervisionato ⭐
      Impara da esempi con la risposta giusta
      Es. foto di cibo con il nome del cibo
      È quello che facciamo noi
    Non supervisionato
      Trova gruppi da solo senza risposte
      Es. raggruppare canzoni simili
    Per rinforzo
      Prova sbaglia e riceve premi o penalità
      Es. un robot che impara a camminare
```

### Perché si chiama «supervisionato»?

*Supervisionare* vuol dire guidare, controllare. Nell'apprendimento supervisionato c'è un **maestro** (cioè delle persone) che ha preparato in anticipo la **risposta giusta per ogni esempio**. È come un quaderno di esercizi **con le soluzioni in fondo**: lo studente prova, poi controlla, poi corregge.

Un insieme di esempi con le loro risposte si chiama **dataset etichettato**:

| 📷 Foto | 🏷️ Etichetta (scritta da una persona) |
|---|---|
| un tavolo con una pizza | «pizza» + un riquadro disegnato intorno alla pizza |
| un cesto di frutta | «apple», «apple», «banana» + un riquadro per ognuno |
| un salotto | «potted plant», «couch», «tv»… + un riquadro per ognuno |

L'etichetta risponde a due domande: **COSA** c'è nella foto? e **DOVE** si trova? Un modello che risponde a entrambe fa **object detection** (rilevamento di oggetti), ed è quello che farà YOLO.

### Il ciclo dello studio

```mermaid
flowchart TD
    A["🖼️ 1. Mostro al modello<br/>una foto di esempio"] --> B["🔮 2. Il modello prova a rispondere<br/>(all'inizio sbaglia quasi sempre!)"]
    B --> C{"⚖️ 3. Confronto con l'etichetta<br/>fatta da una persona<br/>= calcolo l'ERRORE (loss)"}
    E["🏷️ Etichetta umana<br/>(la risposta giusta)"] --> C
    C --> D["🔧 4. Correggo un pochino i pesi<br/>nella direzione che riduce l'errore"]
    D --> A
    classDef es fill:#fef9c3,stroke:#ca8a04,color:#0f172a;
    class E es;
```

Questo giro si ripete **migliaia di volte**. Ogni giro, il modello sbaglia un po' meno.

> 💡 **Idea chiave:** la parte «supervisionata» è il punto 3. L'errore viene misurato **rispetto alle etichette fatte dalle persone**. Senza etichette non c'è confronto, senza confronto non c'è correzione, senza correzione non c'è apprendimento.

### Il piccolo vocabolario

| Parola | Cosa significa | Esempio nel laboratorio |
|---|---|---|
| **Dataset** | una raccolta di esempi | 128 foto di COCO |
| **Etichetta** (*label*) | la risposta giusta, scritta da una persona | «qui c'è una pizza, dentro questo riquadro» |
| **Modello** | il «cervello» che alla fine sa fare il compito: è un file pieno di numeri | `best.pt` |
| **Allenamento** (*training*) | il momento in cui il modello studia gli esempi | `modello.train(...)` |
| **Predizione** (*inference*) | usare il modello su una foto nuova | `modello(foto)` |
| **Errore** (*loss*) | un numero che dice quanto la risposta è lontana da quella giusta | 4.2 → 1.1 |
| **Epoca** | un ripasso completo di *tutte* le foto del dataset | 30 epoche = 30 ripassi |

> 🎲 **Gioco: sii tu l'IA** (5 minuti, in coppie, carta e penna)
> 1. Il giocatore A disegna 8 oggetti semplici (frutta, piante, animali) e scrive sotto ognuno il nome. È il **dataset etichettato**.
> 2. Il giocatore B (il «modello») li studia per un minuto, poi A gira i fogli.
> 3. A mostra altri disegni **nuovi** degli stessi oggetti: B dice i nomi. Quanti ne indovina? Questa è la **verifica**.
> 4. Infine A mostra un oggetto che B **non ha mai visto**. Cosa risponde B? Quasi sempre il nome di *qualcosa di simile che conosce*. 😉 Ricordatelo: ci servirà nella Tappa 10!

✅ **Checkpoint**

- [ ] So spiegare cos'è un **dataset etichettato** e chi scrive le etichette.
- [ ] So descrivere il ciclo: *prova → confronto con l'etichetta → errore → correzione*.
- [ ] So dire la differenza tra **modello**, **allenamento** e **predizione**.

---

<a id="tappa-3"></a>
## 3. 🎯 Il nostro strumento: YOLO

⏱️ *15 minuti*

**YOLO** significa *You Only Look Once*: «guardi una volta sola». I metodi più vecchi facevano scorrere sulla foto migliaia di finestrelle chiedendosi, per ognuna, «qui c'è un gatto?». YOLO invece **guarda tutta la foto in un colpo solo** e risponde subito, per ogni oggetto, con tre informazioni:

| Cosa restituisce | Significato | Esempio |
|---|---|---|
| 🟩 **Riquadro** (*bounding box*) | **dove** si trova l'oggetto | un rettangolo intorno alla pizza |
| 🏷️ **Classe** | **che cos'è** | `pizza` |
| 📈 **Confidenza** | **quanto è sicuro** il modello, da 0 a 1 | `0.91` (91%) |

```mermaid
flowchart LR
    F["📷 Foto"] --> OCCHI["👀 Occhi<br/>trovano linee, colori,<br/>forme, texture"]
    OCCHI --> COLLO["🔗 Collo<br/>mette insieme<br/>dettagli piccoli e grandi"]
    COLLO --> TESTA["🧮 Testa<br/>decide dove sono<br/>gli oggetti e cosa sono"]
    TESTA --> R["🟩 Riquadri<br/>🏷️ Classi<br/>📈 Confidenze"]
    classDef p fill:#dcfce7,stroke:#16a34a,color:#0f172a;
    class OCCHI,COLLO,TESTA p;
```

### Cosa sa fare la famiglia YOLO

| Compito | Domanda a cui risponde | Lo facciamo? |
|---|---|:---:|
| Classificazione | «che cosa c'è in questa foto?» | |
| **Rilevamento (detection)** | **«cosa c'è e dove?»**, con i riquadri | ✅ |
| Segmentazione | «qual è il contorno preciso di ogni oggetto?» | |
| Stima della posa | «dove sono braccia, gambe, testa?» | |

### Una famiglia di taglie

Il modello esiste in cinque taglie, dalla più piccola alla più grande: **n** (*nano*), **s**, **m**, **l**, **x**. Più è grande, più è preciso, ma più è lento e più «manopole» ha.

![Confronto tra le taglie dei modelli YOLO26: parametri, precisione e velocità](img/modelli_yolo.png)

| Taglia | Parametri (pesi) | Precisione* | Tempo per foto (GPU T4) |
|:---:|---:|---:|---:|
| **n** (nano) ⭐ | 2,4 milioni | 40,9 | 1,7 ms |
| s | 9,5 milioni | 48,6 | 2,5 ms |
| m | 20,4 milioni | 53,1 | 4,7 ms |
| l | 24,8 milioni | 55,0 | 6,2 ms |
| x | 55,7 milioni | 57,5 | 11,8 ms |

<sub>*mAP50-95 sul dataset COCO: più è alto, meglio è. Cosa significa lo scopriremo nella Tappa 8. Dati dalla documentazione Ultralytics di YOLO26.</sub>

Noi useremo **YOLO26n**, la taglia **nano**: è così piccola che gira su un telefono, e così veloce che l'allenamento sta comodamente dentro il Colab gratuito.

> [!NOTE]
> I nomi dei modelli cambiano in fretta (YOLOv8, YOLO11, YOLO26…). Le idee che impari qui restano valide e il codice cambia di una sola parola: basta sostituire `yolo26n` con il nome del modello più nuovo.

✅ **Checkpoint**

- [ ] So dire cosa restituisce YOLO per ogni oggetto (riquadro, classe, confidenza).
- [ ] So perché usiamo la taglia **nano**.

---
<a id="tappa-4"></a>
## 4. 💻 Prepariamo il laboratorio: Google Colab

⏱️ *15 minuti*

**Google Colab** è un quaderno che vive nel browser: ci scrivi dentro codice Python e lo fai eseguire a un computer di Google, **gratis** e perfino con una **GPU** (una scheda grafica, velocissima nei calcoli dell'IA). Non devi installare niente.

### 4.1 Apri un quaderno nuovo

1. Vai su 👉 **<https://colab.research.google.com>** e accedi con il tuo account Google.
2. Scegli **File → Nuovo blocco note** (in inglese: *File → New notebook*).
3. Clicca sul titolo in alto (`Untitled0.ipynb`) e dagli un nome, per esempio `laboratorio_yolo`.

### 4.2 Accendi la GPU

**Runtime → Cambia tipo di runtime** (in inglese: *Runtime → Change runtime type*) → scegli **T4 GPU** → **Salva**.

> [!TIP]
> Senza GPU tutto funziona lo stesso, ma l'allenamento diventa molto più lento.

### 4.3 Come si usa un quaderno

- Un quaderno è fatto di **celle**. Le celle di codice hanno un pulsante **▶** a sinistra.
- Per eseguire una cella: clicca ▶ oppure premi **Shift + Invio**. Aspetta che compaia il segno di spunta ✅.
- Per creare una cella nuova: **+ Codice** (*+ Code*) in alto.
- Le righe che iniziano con `!` non sono Python: sono comandi per il «terminale» del computer di Google.
- Le righe che iniziano con `#` sono **commenti**: servono a noi umani, il computer li ignora.

> [!IMPORTANT]
> Esegui le celle **nell'ordine in cui compaiono**: ognuna usa ciò che hanno preparato quelle prima. Se ti perdi: **Runtime → Riavvia sessione** e riparti dalla prima cella.

### 4.4 Le prime celle

Copia ogni blocco grigio in una cella diversa ed eseguilo.

**Cella 1 · C'è la GPU?**

```python
!nvidia-smi
```

Deve comparire una tabella con scritto **Tesla T4** (o un'altra GPU). Se compare un errore, torna al punto 4.2.

**Cella 2 · Installiamo YOLO** (ci mette circa un minuto)

```python
!pip install -q -U ultralytics
```

**Cella 3 · Controlliamo che sia tutto a posto**

```python
import ultralytics
ultralytics.checks()
```

Alla fine deve comparire **Setup complete ✅** insieme al nome della GPU.

**Cella 4 · Gli attrezzi del laboratorio** (le «librerie» che useremo, e due funzioni per fare ordine)

```python
# 🧰 Importiamo gli attrezzi che ci servono
from pathlib import Path
import random, shutil, json, time
from io import BytesIO

import cv2
import requests
import yaml
import pandas as pd
import matplotlib.pyplot as plt
from PIL import Image
from IPython.display import display, Image as MostraImmagine

from ultralytics import YOLO
```

✅ **Checkpoint:** le quattro celle sono diventate verdi ✅ e hai letto «Setup complete».

---

<a id="tappa-5"></a>
## 5. 🗂️ Il dataset: COCO e le sue etichette

⏱️ *40 minuti*

### 5.1 Che cos'è COCO

**COCO** (*Common Objects in Context*) è uno dei dataset più famosi della visione artificiale: oltre **200.000 foto etichettate**, circa **1,5 milioni di oggetti** e **80 categorie**. Le foto mostrano scene di vita reale (cucine, strade, salotti, parchi…) e ogni oggetto è stato **circondato da un riquadro e nominato da una persona**.

Per l'allenamento di YOLO si usano circa 118.000 foto (*train*) e 5.000 foto di verifica (*val*).

```mermaid
pie showData title Le 80 categorie di COCO, per «famiglia»
    "Animali" : 10
    "Cibo" : 10
    "Sport" : 10
    "Veicoli" : 8
    "Cucina" : 7
    "Oggetti di casa e ufficio" : 7
    "Mobili (inclusa la pianta in vaso)" : 6
    "Elettronica" : 6
    "Strada e all'aperto" : 5
    "Accessori" : 5
    "Elettrodomestici" : 5
    "Persone" : 1
```

> 🤔 **Pensaci:** tra le 80 categorie ci sono **10 cibi** (banana, apple, sandwich, orange, broccoli, carrot, hot dog, pizza, donut, cake) e **una sola pianta**: la `potted plant` (pianta in vaso). Cosa succederà quando chiederemo al modello di riconoscere una rosa, un albero o un pomodoro? Tienilo a mente: lo scopriremo nella Tappa 10.

### 5.2 Un assaggio: COCO128

Allenare un modello su 118.000 foto richiede giorni di calcolo. Noi usiamo **COCO128**: le **prime 128 foto** di COCO, in un file da 7 MB. Abbastanza per vedere come funziona tutto, abbastanza poche per finire in pochi minuti.

**Cella 5 · Scarichiamo il dataset e guardiamoci dentro**

```python
from ultralytics.data.utils import check_det_dataset

info = check_det_dataset("coco128.yaml")   # scarica COCO128 (7 MB) e legge la sua «carta d'identità»
dati = Path(info["path"])                  # la cartella dove si trova il dataset
nomi = info["names"]                       # un dizionario: numero → nome della classe

print("Cartella del dataset:", dati)
print("Quante categorie ci sono:", len(nomi))
print("Le prime dieci:", [nomi[i] for i in range(10)])

foto = sorted((dati / "images" / "train2017").glob("*.jpg"))
print("Quante foto:", len(foto))
```

Il dataset è organizzato così: una cartella per le **foto** e una per le **etichette**, con lo stesso nome file.

```text
coco128/
├── images/
│   └── train2017/    ← le 128 foto  (000000000009.jpg, 000000000025.jpg, …)
└── labels/
    └── train2017/    ← le 128 «soluzioni» (000000000009.txt, 000000000025.txt, …)
```

### 5.3 Come è scritta un'etichetta

**Cella 6 · Leggiamo il file di etichette della prima foto**

```python
etichetta = dati / "labels" / "train2017" / (foto[0].stem + ".txt")
print(etichetta.read_text())
```

Vedrai righe di numeri, per esempio `45 0.479492 0.688771 0.955609 0.5955`. Ogni riga è **un oggetto**:

![Come si legge una riga di etichetta: classe, centro, larghezza e altezza del riquadro](img/anatomia_etichetta.png)

Le cinque cifre sono: **classe**, **x del centro**, **y del centro**, **larghezza**, **altezza**. Le ultime quattro sono divise per le dimensioni della foto, così stanno sempre tra 0 e 1.

> 🧪 **Prova tu.** Una foto è larga 1000 pixel e alta 800. Il riquadro va dall'angolo (100, 200) all'angolo (400, 600). Quanto valgono x centro, y centro, larghezza e altezza **normalizzate**?
>
> <details>
> <summary>👀 Soluzione</summary>
>
> - x centro = (100 + 400) ÷ 2 ÷ 1000 = **0,25**
> - y centro = (200 + 600) ÷ 2 ÷ 800 = **0,5**
> - larghezza = (400 − 100) ÷ 1000 = **0,3**
> - altezza = (600 − 200) ÷ 800 = **0,5**
>
> </details>

### 5.4 Guardiamo le foto con le loro «soluzioni»

Scriviamo una funzione che legge il file di etichette e **disegna i riquadri** sopra la foto. Ecco cosa «vede» il modello quando studia.

**Cella 7 · La funzione che disegna le etichette**

```python
def mostra_con_etichette(percorso_foto, ax=None):
    """Disegna sulla foto i riquadri scritti nel suo file di etichette."""
    img = cv2.cvtColor(cv2.imread(str(percorso_foto)), cv2.COLOR_BGR2RGB)
    h, w = img.shape[:2]
    percorso_txt = Path(str(percorso_foto).replace("/images/", "/labels/")).with_suffix(".txt")
    for riga in percorso_txt.read_text().splitlines():
        classe, xc, yc, bw, bh = riga.split()
        xc, bw = float(xc) * w, float(bw) * w      # da «0-1» a pixel
        yc, bh = float(yc) * h, float(bh) * h
        x1, y1 = int(xc - bw / 2), int(yc - bh / 2)
        x2, y2 = int(xc + bw / 2), int(yc + bh / 2)
        cv2.rectangle(img, (x1, y1), (x2, y2), (0, 255, 0), 3)
        cv2.putText(img, nomi[int(classe)], (x1 + 4, y1 + 28),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.9, (255, 255, 0), 2)
    if ax is None:
        plt.figure(figsize=(7, 5))
        plt.imshow(img)
        plt.axis("off")
        plt.show()
    else:
        ax.imshow(img)
        ax.axis("off")


# Mostriamo le prime 6 foto del dataset
fig, assi = plt.subplots(2, 3, figsize=(15, 8))
for ax, f in zip(assi.ravel(), foto[:6]):
    mostra_con_etichette(f, ax)
plt.show()
```

> 🤔 **Pensaci:** i riquadri sono perfetti? Ce n'è qualcuno che secondo te è sbagliato o mancante? Le etichette le hanno fatte **persone**, e le persone si stancano, hanno fretta, non sono sempre d'accordo. Anche i dataset «ufficiali» hanno errori.

### 5.5 Cosa c'è (e cosa non c'è) nel dataset

**Cella 8 · Contiamo gli oggetti per categoria**

```python
from collections import Counter

conteggio = Counter()
for txt in (dati / "labels" / "train2017").glob("*.txt"):
    for riga in txt.read_text().splitlines():
        conteggio[nomi[int(riga.split()[0])]] += 1

piu_frequenti = conteggio.most_common(12)
plt.figure(figsize=(9, 5))
plt.barh([n for n, _ in piu_frequenti][::-1], [c for _, c in piu_frequenti][::-1], color="#2563eb")
plt.title("Gli oggetti più frequenti in COCO128")
plt.xlabel("quanti riquadri etichettati")
plt.show()

print("Categorie che compaiono almeno una volta:", len(conteggio), "su", len(nomi))
```

> 🤔 **Pensaci:** quale categoria domina? Cosa succede, secondo te, se un modello vede **tantissime** foto di persone e **poche** di altre cose? Sarà ugualmente bravo con tutte? *(Spoiler: no. Si chiama **sbilanciamento** del dataset ed è una delle cause più comuni di errori.)*

### 5.6 Allenamento, verifica e test: tre gruppi di foto

Prima di allenare dobbiamo dividere le foto in gruppi. Funziona come a scuola:

```mermaid
pie showData title Come si dividono di solito le foto (esempio)
    "Allenamento (train)" : 70
    "Verifica (validation)" : 20
    "Test finale" : 10
```

| Gruppo | Come a scuola | A cosa serve | Il modello lo studia? |
|---|---|---|:---:|
| 📘 **Allenamento** (*train*) | gli esercizi a casa, con le soluzioni | il modello **impara** da queste foto | ✅ sì |
| 📝 **Verifica** (*validation*) | la verifica di prova per capire come stai andando | controllare i progressi **durante** lo studio e scegliere i parametri | ❌ no, serve solo a misurare |
| 🏁 **Test** | il compito in classe finale | valutare il modello **una volta sola, alla fine** | ❌ mai visto prima |

> ⚠️ **Regola d'oro:** le foto di verifica e di test **non devono mai finire nell'allenamento**. Se il modello ha già visto le risposte, il suo voto non vale niente: è come copiare il compito.

Nel COCO128 originale le foto di verifica sono *le stesse* dell'allenamento (serve solo a controllare che il programma giri). Noi invece **dividiamo davvero**: 80% allenamento, 20% verifica. Come foto di **test** useremo, più avanti, foto nuove di COCO e foto scattate da noi.

**Cella 9 · Dividiamo il dataset (80% / 20%)**

```python
def dividi_dataset(cartella_foto, cartella_etichette, destinazione, quota_val=0.2, seme=42):
    """Copia foto ed etichette in destinazione/images/{train,val} e destinazione/labels/{train,val}."""
    cartella_foto, cartella_etichette = Path(cartella_foto), Path(cartella_etichette)
    destinazione = Path(destinazione)
    if destinazione.exists():
        shutil.rmtree(destinazione)           # ripartiamo da zero se esiste già

    tutte = sorted(p for p in cartella_foto.iterdir() if p.suffix.lower() in {".jpg", ".jpeg", ".png"})
    random.Random(seme).shuffle(tutte)        # il «seme» rende il mescolamento ripetibile
    n_val = max(1, int(len(tutte) * quota_val))

    for i, foto_path in enumerate(tutte):
        parte = "val" if i < n_val else "train"
        for cartella in ("images", "labels"):
            (destinazione / cartella / parte).mkdir(parents=True, exist_ok=True)
        shutil.copy(foto_path, destinazione / "images" / parte / foto_path.name)
        txt = cartella_etichette / (foto_path.stem + ".txt")
        if txt.exists():
            shutil.copy(txt, destinazione / "labels" / parte / txt.name)

    for parte in ("train", "val"):
        print(f"{parte:5s}: {len(list((destinazione / 'images' / parte).iterdir()))} foto")
    return destinazione


diviso = dividi_dataset(dati / "images" / "train2017", dati / "labels" / "train2017",
                        "/content/coco128_diviso")
```

Ora scriviamo la «carta d'identità» del dataset, un piccolo file YAML che dice a YOLO dove trovare le foto e come si chiamano le classi.

**Cella 10 · Il file che descrive il dataset**

```python
file_yaml = "/content/coco128_diviso.yaml"

descrizione = {
    "path": str(diviso),        # dove si trova il dataset
    "train": "images/train",    # le foto con cui studia
    "val": "images/val",        # le foto con cui si verifica
    "names": nomi,              # numero → nome della classe
}
with open(file_yaml, "w") as f:
    yaml.dump(descrizione, f, allow_unicode=True, sort_keys=False)

print(Path(file_yaml).read_text()[:250], "...")
```

✅ **Checkpoint**

- [ ] So leggere una riga di etichetta (classe, centro, larghezza, altezza).
- [ ] So perché le foto di verifica non devono mai essere usate per allenare.
- [ ] Ho visto che nel dataset ci sono categorie molto più frequenti di altre.

---

<a id="tappa-6"></a>
## 6. 🔭 Prova generale: un modello già allenato

⏱️ *25 minuti*

Prima di allenare il nostro, vediamo **cosa sa fare un modello che ha già studiato**. YOLO26n è stato allenato dai suoi creatori su tutto COCO (118.000 foto): lo chiameremo il modello **«già allenato»**.

### 6.1 Prima predizione

**Cella 11 · Carichiamo il modello e lo usiamo su una foto**

```python
modello = YOLO("yolo26n.pt")     # scarica i «pesi» già pronti (pochi MB)

risultati = modello("https://ultralytics.com/images/bus.jpg")
r = risultati[0]                 # un risultato per ogni foto: noi ne abbiamo data una sola
```

Sotto la cella compare una riga tipo `640x480 4 persons, 1 bus, …`: è la lista di quello che ha trovato, e quanti millisecondi ci ha messo.

**Cella 12 · Due funzioni per scaricare e mostrare le foto**

```python
_gia_scaricate = {}


def scarica(url):
    """Scarica una foto da internet (se l'hai già scaricata la riusa)."""
    if url not in _gia_scaricate:
        risposta = requests.get(url, timeout=30)
        _gia_scaricate[url] = Image.open(BytesIO(risposta.content)).convert("RGB")
    return _gia_scaricate[url]


def mostra(r, titolo=""):
    """Mostra la foto con i riquadri disegnati dal modello."""
    plt.figure(figsize=(8, 6))
    plt.imshow(r.plot()[:, :, ::-1])   # plot() dà i colori in ordine BGR: li giriamo in RGB
    plt.axis("off")
    plt.title(titolo)
    plt.show()


mostra(r, "Cosa vede il modello già allenato")
```

### 6.2 Cosa c'è dentro il risultato

**Cella 13 · Leggiamo i numeri, non solo il disegno**

```python
for box in r.boxes:
    nome = r.names[int(box.cls[0])]
    confidenza = float(box.conf[0])
    x1, y1, x2, y2 = box.xyxy[0].tolist()
    print(f"{nome:12s} sicurezza {confidenza:4.0%}   riquadro da ({x1:.0f}, {y1:.0f}) a ({x2:.0f}, {y2:.0f})")

print()
print("Primo riquadro nel formato delle ETICHETTE di allenamento")
print("(x centro, y centro, larghezza, altezza, tutti tra 0 e 1):")
print(r.boxes.xywhn[0])
```

L'ultimo numero è proprio il formato che hai imparato a leggere nella Tappa 5: **il modello risponde con lo stesso «linguaggio» delle etichette con cui è stato allenato**.

### 6.3 Una foto di COCO

**Cella 14 · Due gatti sul divano (una foto di COCO mai vista dal modello)**

```python
gatti = scarica("http://images.cocodataset.org/val2017/000000039769.jpg")
mostra(modello(gatti, verbose=False)[0], "Foto di COCO val2017")
```

### 6.4 La soglia di confidenza

Il modello propone tanti riquadri candidati, ognuno con la sua **confidenza**. Con il parametro `conf` decidi **da che livello di sicurezza in su** mostrarli.

![Cosa cambia alzando la soglia di confidenza: precisione e richiamo](img/soglia_confidenza.png)

**Cella 15 · 🧪 Esperimento: cambia la soglia**

```python
for soglia in (0.05, 0.25, 0.60, 0.90):
    r = modello(gatti, conf=soglia, verbose=False)[0]
    trovati = [r.names[int(c)] for c in r.boxes.cls]
    print(f"conf = {soglia:4.2f} → {len(trovati)} riquadri: {trovati}")
    mostra(r, f"conf = {soglia}")
```

> 🤔 **Pensaci:** con una soglia molto bassa compaiono riquadri «strani»; con una molto alta spariscono anche quelli giusti. Qual è il valore migliore? Dipende da cosa è peggio: **perdere** un oggetto o **inventarne** uno che non c'è? (Per un'auto che frena davanti a un pedone, meglio un falso allarme che un pedone non visto!)

### 6.5 Attenzione: il modello ha già visto queste foto

Mettiamo alla prova il modello già allenato sulle **nostre foto di verifica** (le 25 messe da parte nella Tappa 5):

**Cella 16 · Il voto del modello già allenato**

```python
voti = modello.val(data=file_yaml, verbose=False)
print("mAP50 sulle nostre foto di verifica:", round(voti.results_dict["metrics/mAP50(B)"], 3))
```

Il numero è piuttosto alto. Ma c'è un **trucco**: le 128 foto di COCO128 sono le prime 128 di COCO *train*, e il modello già allenato **ci ha già studiato sopra** durante la sua preparazione. È come fare un compito in classe con gli stessi esercizi che hai già risolto a casa.

> 💡 **Idea chiave:** un voto è onesto solo se è preso su foto **che il modello non ha mai visto**. Per questo, nei test finali (Tappa 10), useremo foto di COCO *val* (escluse dall'allenamento) e foto scattate da noi.

✅ **Checkpoint**

- [ ] So cosa restituisce il modello per ogni oggetto e come si legge.
- [ ] So cosa fa il parametro `conf` e perché non esiste un valore «giusto per sempre».
- [ ] So spiegare perché il voto sulle foto già viste è «truccato».

---
<a id="tappa-7"></a>
## 7. 🏋️ L'allenamento

⏱️ *40 minuti*

### 7.1 Come studia un modello

Ricordi il ciclo della Tappa 2? Ora lo vediamo con i nomi veri. Tre parole da conoscere:

| Parola | Cosa significa | Nel nostro caso |
|---|---|---|
| **Batch** | un gruppo di foto guardate insieme | 16 foto alla volta |
| **Iterazione** | un giro del ciclo su un batch: provo, confronto, correggo | 103 foto ÷ 16 = 7 batch per epoca |
| **Epoca** | un ripasso completo di *tutte* le foto di allenamento | 30 epoche = 30 ripassi = circa 210 iterazioni |

```mermaid
flowchart TD
    S(["▶️ Inizio dell'allenamento"]) --> E{"🔁 Ci sono ancora<br/>epoche da fare?"}
    E -->|"sì"| B["📦 Prendi un gruppo di foto (batch)"]
    B --> F["🔮 Il modello prova a rispondere"]
    F --> L["⚖️ Confronta con le etichette<br/>e calcola l'errore (loss)"]
    L --> W["🔧 Corregge i pesi<br/>(passi lunghi quanto il learning rate)"]
    W --> N{"Altri gruppi<br/>in questa epoca?"}
    N -->|"sì"| B
    N -->|"no"| V["📝 Verifica sulle foto di validazione<br/>(precisione, richiamo, mAP)"]
    V --> SV["💾 Salva i pesi:<br/>last.pt sempre, best.pt se è il migliore"]
    SV --> E
    E -->|"no"| Z(["🏁 Fine: il modello è pronto"])
    classDef fine fill:#dcfce7,stroke:#16a34a,color:#0f172a;
    class Z fine;
```

### 7.2 Un cervello vuoto

Un file `.yaml` descrive solo il **progetto** della rete (quanti strati, come sono collegati). I pesi, invece, sono numeri **a caso**: è un cervello che non ha mai studiato.

**Cella 17 · Un modello che non sa niente**

```python
cervello_vuoto = YOLO("yolo26n.yaml")      # .yaml = solo il progetto della rete: pesi casuali
cervello_vuoto.info()                       # riassunto: quanti strati e quanti pesi (parametri)

r = cervello_vuoto(gatti, verbose=False)[0]
print("Riquadri trovati da un modello che non ha mai studiato:", len(r.boxes))
```

Guarda la riga del riassunto: ci sono **milioni di parametri** (i pesi): sono le manopole che l'allenamento dovrà regolare, una per una.

### 7.3 Primo allenamento: da zero

> 🧪 **Prima di premere ▶, scrivi la tua previsione.** Dopo 30 epoche su un centinaio di foto, il modello «da zero» riconoscerà le persone? E gli autobus? Il suo voto **mAP50** sarà vicino a 0 o vicino a 1?

**Cella 18 · Allenamento da zero** (2-5 minuti)

```python
da_zero = YOLO("yolo26n.yaml")

da_zero.train(
    data=file_yaml,       # 📂 il dataset etichettato (diviso 80% / 20%)
    epochs=30,            # 🔁 quanti ripassi completi
    imgsz=640,            # 🔍 risoluzione a cui guarda le foto (pixel sul lato lungo)
    batch=16,             # 📦 quante foto guarda insieme
    name="da_zero",       # 🏷️ nome della cartella dove salva i risultati
)

cartella_da_zero = da_zero.trainer.save_dir      # dove ha salvato tutto
print("Risultati in:", cartella_da_zero)
```

Mentre gira, guarda le righe che scorrono: ogni epoca ne stampa due.

```text
      Epoch    GPU_mem   box_loss   cls_loss    l1_loss  Instances       Size
       1/30      2.4G      3.912      5.217     0.0151        176        640: 100% ━━━━━━━━━━ 7/7
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100% ━━━━━━━━━━ 1/1
                   all         25        188          0          0          0          0
```

<sub>(Numeri inventati: servono solo a mostrarti com'è fatto l'output. I tuoi saranno diversi.)</sub>

La prima riga è lo **studio** (errori sulle foto di allenamento), la seconda è la **verifica** (voti sulle foto messe da parte). Le leggeremo bene nella Tappa 8.

> [!NOTE]
> Se nel tuo output la terza colonna di errori si chiama `dfl_loss` invece di `l1_loss`, stai usando un modello della generazione precedente: è la stessa idea (precisione sui bordi dei riquadri).

### 7.4 Secondo allenamento: partendo da un modello esperto

Ora facciamo lo stesso, ma **senza ricominciare da zero**: partiamo dal modello già allenato e lo «ripassiamo» sulle nostre foto. Si chiama **trasferimento di conoscenza** (*transfer learning*) o **affinamento** (*fine-tuning*): è come uno studente che ha già un'ottima base e si prepara per una verifica specifica.

**Cella 19 · Allenamento partendo dal modello già allenato** (2-5 minuti)

```python
mio_modello = YOLO("yolo26n.pt")      # .pt = pesi già allenati: partiamo da qui

mio_modello.train(
    data=file_yaml,
    epochs=30,
    imgsz=640,
    batch=16,
    name="con_conoscenze",
)

cartella_ft = mio_modello.trainer.save_dir      # «ft» sta per fine-tuning
print("Risultati in:", cartella_ft)
```

Questa volta i voti sono alti **fin dalla prima epoca**. (Ricordi il «trucco» della Tappa 6.5? Il modello di partenza ha già studiato queste foto, quindi non stupirti.)

### 7.5 Dove sono finiti i file?

**Cella 20 · Guardiamo nella cartella dei risultati**

```python
print([p.name for p in sorted(cartella_ft.iterdir())])
print([p.name for p in sorted((cartella_ft / "weights").iterdir())])
```

| File | Cos'è |
|---|---|
| `weights/best.pt` | **il modello** nel suo momento migliore: è questo che si usa e si condivide |
| `weights/last.pt` | il modello all'ultima epoca |
| `results.csv` | la tabella con errori e voti, epoca per epoca |
| `results.png` | i grafici di quella tabella |
| `confusion_matrix.png` | la «pagella» degli errori, classe per classe |
| `*_curve.png` | le curve di precisione, richiamo ed F1 |
| `train_batch0.jpg` | le foto che il modello ha *davvero* studiato (con le etichette disegnate) |
| `val_batch0_labels.jpg` e `val_batch0_pred.jpg` | foto di verifica: le **soluzioni** e le **risposte del modello**, da confrontare |
| `args.yaml` | tutti i parametri usati: la «ricetta» dell'esperimento |

> 💾 **Non perdere il tuo modello!** Colab cancella i file quando la sessione finisce. Per tenerlo, scaricalo sul computer:
>
> ```python
> from google.colab import files
> files.download(str(cartella_ft / "weights" / "best.pt"))
> ```

✅ **Checkpoint**

- [ ] So spiegare la differenza tra **batch**, **iterazione** ed **epoca**.
- [ ] So perché il modello «da zero» parte da zero e quello «con conoscenze» no.
- [ ] So dove si trova `best.pt` e a cosa serve.

---

<a id="tappa-8"></a>
## 8. 📊 Leggere i risultati

⏱️ *40 minuti*

Un allenamento produce **numeri**. Imparare a leggerli è la competenza più importante di chi lavora con l'IA.

### 8.1 I grafici dell'allenamento

**Cella 21 · Disegniamo gli errori e i voti, epoca per epoca**

```python
def grafico_allenamento(cartella, titolo=""):
    """Disegna errori e «voti» epoca per epoca, leggendo results.csv."""
    df = pd.read_csv(Path(cartella) / "results.csv")
    df.columns = df.columns.str.strip()           # toglie gli spazi dai nomi delle colonne

    fig, assi = plt.subplots(1, 3, figsize=(17, 4.6))

    for col in [c for c in df.columns if c.startswith("train/") and c.endswith("_loss")]:
        assi[0].plot(df["epoch"], df[col], label=col.replace("train/", ""))
    assi[0].set_title("Errori sulle foto di ALLENAMENTO\n(meglio se scendono ↓)")

    for col in [c for c in df.columns if c.startswith("val/") and c.endswith("_loss")]:
        assi[1].plot(df["epoch"], df[col], label=col.replace("val/", ""))
    assi[1].set_title("Errori sulle foto di VERIFICA\n(meglio se scendono ↓)")

    assi[2].plot(df["epoch"], df["metrics/mAP50(B)"], label="mAP50 (voto complessivo)")
    assi[2].plot(df["epoch"], df["metrics/precision(B)"], label="precisione")
    assi[2].plot(df["epoch"], df["metrics/recall(B)"], label="richiamo")
    assi[2].set_ylim(0, 1)
    assi[2].set_title("«Voti» sulle foto di VERIFICA\n(meglio se salgono ↑)")

    for ax in assi:
        ax.set_xlabel("epoca")
        ax.grid(alpha=0.3)
        ax.legend()
    fig.suptitle(titolo, fontsize=14, fontweight="bold")
    plt.tight_layout(rect=[0, 0, 1, 0.93])
    plt.show()
    return df


grafico_allenamento(cartella_da_zero, "Modello allenato DA ZERO");
grafico_allenamento(cartella_ft, "Modello allenato CON CONOSCENZE");
```

Confronta i due grafici. Cosa noti?

- Nel modello **da zero** gli errori partono molto in alto e scendono lentamente; i voti restano bassi.
- Nel modello **con conoscenze** gli errori partono già bassi e i voti sono alti fin dall'inizio.

**Cella 22 · I grafici «ufficiali» di YOLO e la pagella degli errori**

```python
def mostra_file(cartella, *schemi, larghezza=900):
    """Mostra i file immagine della cartella dei risultati che corrispondono agli schemi (es. 'results.png')."""
    for schema in schemi:
        for percorso in sorted(Path(cartella).glob(schema))[:1]:
            print("📄", percorso.name)
            display(MostraImmagine(filename=str(percorso), width=larghezza))


mostra_file(cartella_ft, "results.png", "confusion_matrix_normalized.png", "*PR_curve.png")
```

### 8.2 Come si legge un grafico degli errori (loss)

| Cosa vedi | Cosa vuol dire |
|---|---|
| gli errori **scendono** | il modello sta imparando 👍 |
| gli errori sono **piatti** e alti | sta imparando troppo poco: più epoche o parametri migliori |
| errori di allenamento che **scendono** ma di verifica che **risalgono** | ⚠️ **overfitting**: sta imparando le foto a memoria |
| errori che **saltano** su e giù o diventano enormi | passi troppo grandi (learning rate troppo alto) |

![Poco studio, studio giusto, troppo studio a memoria: i tre casi dell'underfitting e dell'overfitting](img/under_over_fitting.png)

> 💡 **Idea chiave:** non conta quanto bene il modello va **sulle foto che ha studiato**, ma quanto bene va su **foto nuove**. Per questo guardiamo sempre la verifica. Quando l'errore di verifica smette di scendere, conviene fermarsi: si chiama **early stopping**, e in YOLO lo controlla il parametro `patience`.

### 8.3 I «voti»: precisione, richiamo, mAP

Per dare un voto bisogna decidere quando un riquadro del modello è **giusto**. Si usa l'**IoU** (*Intersection over Union*): quanto il riquadro del modello si sovrappone a quello disegnato dalla persona.

![L'IoU: sovrapposizione tra riquadro vero e riquadro previsto](img/iou.png)

Un riquadro è **giusto** se ha la classe giusta **e** un IoU abbastanza alto (di solito almeno 0,5). Da qui nascono i voti:

| Voto | Domanda a cui risponde | Come si calcola | Esempio con le pizze 🍕 |
|---|---|---|---|
| **Precisione** (*precision*) | «Quando dice *pizza*, ha ragione?» | giusti ÷ (giusti + sbagliati) | dice «pizza» 10 volte, 8 sono vere → **80%** |
| **Richiamo** (*recall*) | «Di tutte le pizze che ci sono, quante ne trova?» | giusti ÷ (giusti + dimenticati) | ci sono 16 pizze, ne trova 8 → **50%** |
| **mAP50** | voto complessivo (media su tutte le classi) contando «giusti» i riquadri con IoU ≥ 0,50 | si guarda come cambiano precisione e richiamo al variare della soglia `conf` | più vicino a **1**, meglio è |
| **mAP50-95** | come mAP50 ma più severo: media con IoU da 0,50 a 0,95 | | premia i riquadri **molto precisi** |

> 🤔 **Pensaci:** un modello che dice «pizza» **soltanto** quando è sicurissimo ha precisione alta e richiamo basso. Uno che dice «pizza» **a ogni foto** ha richiamo alto e precisione bassissima. Perché serve un voto che tenga insieme i due (mAP)?

### 8.4 La pagella degli errori: la matrice di confusione

**Cella 22** ti ha mostrato `confusion_matrix_normalized.png`. Leggila così:

- su un asse ci sono le classi **vere** (quelle scritte dalle persone), sull'altro quelle **previste** dal modello (controlla l'etichetta degli assi: dice quale è quale);
- la **diagonale** contiene le risposte giuste: più è scura, meglio è;
- fuori dalla diagonale ci sono le **confusioni** (ha detto *apple* ma era *orange*);
- la riga/colonna **background** (sfondo) mostra gli oggetti che ha *dimenticato* (erano veri ma ha detto «sfondo») e quelli che ha *inventato* (ha detto «oggetto» dove c'era solo sfondo).

### 8.5 Il confronto con la «soluzione»

**Cella 23 · Le risposte giuste accanto a quelle del modello**

```python
mostra_file(cartella_ft, "val_batch0_labels.jpg", "val_batch0_pred.jpg", larghezza=800)
```

Sopra: le **etichette vere** (fatte da persone). Sotto: le **predizioni** del modello sulle stesse foto. Dove sono diverse?

E guarda anche cosa ha studiato davvero il modello:

```python
mostra_file(cartella_ft, "train_batch0.jpg", larghezza=800)
```

Quei collage di foto diverse si chiamano **mosaico**: YOLO incolla insieme più foto, ritagliate e a volte specchiate, per dare al modello esempi sempre diversi. Ne riparliamo nella Tappa 9.

### 8.6 Il confronto finale tra i due modelli

**Cella 24 · Voti e predizioni dei due modelli, uno accanto all'altro**

```python
colonne_voti = ["metrics/precision(B)", "metrics/recall(B)", "metrics/mAP50(B)", "metrics/mAP50-95(B)"]

def ultimi_voti(cartella):
    df = pd.read_csv(Path(cartella) / "results.csv")
    df.columns = df.columns.str.strip()
    return df[colonne_voti].iloc[-1].values          # i voti all'ultima epoca

confronto = pd.DataFrame(
    {"da zero": ultimi_voti(cartella_da_zero), "con conoscenze": ultimi_voti(cartella_ft)},
    index=["precisione", "richiamo", "mAP50", "mAP50-95"],
).round(3)
display(confronto)

for nome, cartella in [("DA ZERO", cartella_da_zero), ("CON CONOSCENZE", cartella_ft)]:
    m = YOLO(cartella / "weights" / "best.pt")
    r = m(gatti, verbose=False)[0]
    mostra(r, f"Modello {nome}: {len(r.boxes)} riquadri trovati")
```

> 💡 **Idea chiave:** *stessa* rete, *stesso* dataset, *stessi* parametri. L'unica differenza è **da dove parte lo studio**. Un modello non è «il programma»: è **il programma + i dati + lo studio che ha fatto**. Il modello già allenato ha visto 118.000 foto e ci ha studiato sopra a lungo; il nostro «da zero» ne ha viste un centinaio per un attimo.

✅ **Checkpoint**

- [ ] So leggere un grafico degli errori e riconoscere un **overfitting**.
- [ ] So spiegare con un esempio la differenza tra **precisione** e **richiamo**.
- [ ] So cos'è l'**IoU** e perché serve per dare un voto.

---

<a id="tappa-9"></a>
## 9. 🎛️ Le manopole dell'allenamento (i parametri)

⏱️ *60 minuti*

L'allenamento ha le sue **manopole**: le impostazioni che scegli **tu** *prima* di far partire lo studio. Si chiamano **parametri dell'allenamento** (in inglese *hyperparameters*). Hai già usato `epochs`, `imgsz` e `batch`. Ecco quelle più importanti, con un'analogia scolastica:

| Parametro | 🎒 Come a scuola | Valore standard | Se lo **alzi**… | Se lo **abbassi**… |
|---|---|:---:|---|---|
| `epochs` | quante volte ripassi tutto il libro | 100 | più studio, ma dopo un po' impari a memoria | studi troppo poco |
| `batch` | quanti esercizi svolgi insieme | 16 | più veloce, ma serve più memoria della GPU | meno memoria, più lento |
| `imgsz` | quanto da vicino guardi le foto (risoluzione) | 640 | vedi più dettagli (anche gli oggetti piccoli), ma è più lento | veloce, ma perdi i dettagli |
| `lr0` | quanto è lungo ogni passo di correzione (**learning rate**) | 0,01 (con SGD) | passi grandi: rischi di «saltare» oltre la meta | passi piccoli: ci metti una vita |
| `lrf` | quanto rimpiccioliscono i passi alla fine (lr finale = `lr0` × `lrf`) | 0,01 | alla fine fai ancora passi grandi | alla fine rifinisci con cura |
| `optimizer` | il tuo metodo di studio (SGD, AdamW…) | `auto` | | |
| `patience` | quante epoche aspetti senza progressi prima di fermarti (*early stopping*) | 100 | più pazienza | ti fermi prima |
| `warmup_epochs` | il riscaldamento: all'inizio passi molto piccoli che poi crescono | 3 | | |
| `weight_decay` | un «freno alla presunzione»: evita che i pesi diventino enormi | 0,0005 | | |
| `freeze` | blocchi i primi *N* strati: non si possono più modificare | nessuno | studi meno cose (più veloce) | |
| `seed` | il «seme» del caso: stesso seme = risultati ripetibili | 0 | | |

E poi ci sono i parametri dell'**augmentation**, che *moltiplicano gli esempi* senza bisogno di altre foto.

### 9.1 Il learning rate: la lunghezza dei passi

Immagina di scendere **al buio** da una collina per raggiungere il punto più basso (l'errore minimo). Non vedi la meta: sai solo se stai scendendo o salendo. Il **learning rate** è la **lunghezza dei tuoi passi**.

![Learning rate troppo basso, giusto e troppo alto: tre modi di scendere la collina](img/learning_rate.png)

- **Troppo basso:** arrivi, ma ci metti una vita (e un allenamento costa tempo e corrente).
- **Giusto:** pochi passi e sei in fondo.
- **Troppo alto:** salti da una parte all'altra e ti allontani. In un modello già allenato è ancora peggio: i passi enormi gli fanno **dimenticare** quello che sapeva.

### 9.2 L'augmentation: moltiplicare le foto

Se hai poche foto, puoi crearne di nuove **modificando quelle che hai**: specchiate, più scure, ruotate, ingrandite… Per il modello sono esempi diversi, ma l'etichetta (il riquadro) si sposta di conseguenza. In YOLO succede **in automatico, ogni volta che una foto viene pescata**.

![La stessa foto con le trasformazioni di augmentation di YOLO: specchio, colori, luminosità, rotazione, zoom, spostamento, mosaico](img/augmentation.png)

Sotto ogni foto c'è il nome del parametro che la controlla (`fliplr`, `hsv_v`, `degrees`, `scale`, `mosaic`…). Ognuno ha una **probabilità** o un **intervallo** di forza; mettendolo a 0 lo spegni.

### 9.3 Il parametro che inganna: `optimizer="auto"`

> ⚠️ **Attenzione.** Se non scegli l'ottimizzatore (`optimizer="auto"`, il valore predefinito), YOLO decide **da solo** quale usare e **ignora il tuo `lr0`**. Negli allenamenti brevi usa AdamW con un learning rate calcolato da lui (circa 0,0001 quando le classi sono 80).
>
> Per questo, negli esperimenti che seguono, scriviamo **noi** `optimizer="SGD"`: così `lr0` conta davvero.
>
> **Lezione da scienziati:** prima di trarre conclusioni, controlla sempre che la manopola che stai girando stia davvero collegata a qualcosa!

### 9.4 🧪 Il laboratorio degli esperimenti

Facciamo gli scienziati. Partiamo da una ricetta **BASE** e ripetiamo l'allenamento cambiando **una sola manopola per volta**. Così, se i risultati cambiano, sappiamo *perché*.

**Cella 25 · La ricetta base e la funzione che fa gli esperimenti**

```python
BASE = dict(
    epochs=10,          # ripassi (pochi, per finire presto)
    imgsz=640,          # risoluzione
    batch=16,           # foto per gruppo
    optimizer="SGD",    # lo scegliamo noi, così lr0 conta davvero
    lr0=0.01,           # lunghezza dei passi
    nbs=16,             # corregge i pesi dopo ogni gruppo di 16 foto (con poche foto conviene correggere spesso)
)

tabella = []            # qui raccogliamo i risultati di tutti gli esperimenti


def esperimento(nome, partenza="yolo26n.pt", **cambi):
    """Allena con la ricetta BASE cambiando SOLO ciò che scrivi in `cambi`, e annota i risultati."""
    parametri = {**BASE, **cambi}
    inizio = time.time()

    m = YOLO(partenza)
    risultato = m.train(data=file_yaml, name=nome, plots=False, verbose=False, **parametri)
    voti = risultato.results_dict

    log = pd.read_csv(m.trainer.save_dir / "results.csv")
    log.columns = log.columns.str.strip()
    errore_finale = sum(log[c].iloc[-1] for c in log.columns if c.startswith("train/") and c.endswith("_loss"))

    tabella.append({
        "esperimento": nome,
        "cosa cambia": ", ".join(f"{k}={v}" for k, v in cambi.items()) or "nulla (base)",
        "mAP50": round(voti["metrics/mAP50(B)"], 3),
        "precisione": round(voti["metrics/precision(B)"], 3),
        "richiamo": round(voti["metrics/recall(B)"], 3),
        "errore finale": round(float(errore_finale), 2),
        "minuti": round((time.time() - inizio) / 60, 1),
    })
    return pd.DataFrame(tabella)
```

**Prima di lanciare gli esperimenti, compila la colonna «previsione»** (👍 meglio della base · 👎 peggio · 🟰 uguale):

| | Esperimento | Cosa cambia rispetto alla base | La mia previsione | Cosa è successo davvero | Perché? |
|:---:|---|---|:---:|---|---|
| A | `base` | niente | — | | |
| B | `poche_epoche` | `epochs=1` (un solo ripasso) | | | |
| C | `lr_alto` | `lr0=0.1` (passi 10 volte più lunghi) | | | |
| D | `lr_basso` | `lr0=0.0001` (passi 100 volte più corti) | | | |
| E | `foto_piccole` | `imgsz=160` (foto a bassa risoluzione) | | | |
| F | `da_zero` | parte da un cervello vuoto (`yolo26n.yaml`) | | | |

**Cella 26 · Lancia gli esperimenti** (6-10 minuti in tutto: ottimo momento per compilare la tabella!)

```python
esperimento("base")                                     # A · la ricetta di partenza
esperimento("poche_epoche", epochs=1)                   # B · pochissimo studio
esperimento("lr_alto", lr0=0.1)                         # C · passi enormi
esperimento("lr_basso", lr0=0.0001)                     # D · passi minuscoli
esperimento("foto_piccole", imgsz=160)                  # E · foto a bassa risoluzione
esperimento("da_zero", partenza="yolo26n.yaml")         # F · cervello vuoto
```

**Cella 27 · Il verdetto: tabella e grafico**

```python
risultati = pd.DataFrame(tabella)
display(risultati)

risultati.plot(x="esperimento", y=["mAP50", "precisione", "richiamo"], kind="bar", figsize=(11, 5), rot=15)
plt.title("Chi ha preso il voto migliore?")
plt.ylabel("punteggio (0 = pessimo, 1 = perfetto)")
plt.grid(axis="y", alpha=0.3)
plt.show()
```

**Come leggere i risultati**

- Con la tabella delle previsioni davanti: dove avevi ragione? Dove ti ha sorpreso?
- Di solito **`lr_alto`** peggiora i voti: i passi enormi fanno «dimenticare» al modello ciò che sapeva.
- Di solito **`foto_piccole`** fa calare la precisione ma l'allenamento è più veloce (guarda la colonna `minuti`).
- **`da_zero`** parte da zero e in 10 epoche non va lontano: voti vicini a 0.
- Con **`lr_basso`** e **`poche_epoche`** il modello cambia pochissimo, quindi i voti restano vicini a quelli di partenza.
- ⚠️ C'è sempre un po' di **casualità**. Se due esperimenti differiscono di pochissimo (per esempio 0,01), probabilmente *non è una vera differenza*. Fidati delle differenze **grandi**, e se un risultato ti sembra strano **ripeti l'esperimento**.

<details>
<summary>🔎 Per i curiosi: cos'è <code>nbs</code>?</summary>

&nbsp;

YOLO non corregge i pesi dopo ogni gruppo di foto: ne **accumula** abbastanza per arrivare a un gruppo «nominale» di 64 foto (`nbs=64`) e solo allora fa un passo. Con soli ~100 foto di allenamento, in 10 epoche i passi sarebbero pochissimi, quindi abbiamo messo `nbs=16`: un passo ogni gruppo di 16 foto. È un esempio di parametro «nascosto» che cambia il comportamento dell'allenamento!

</details>

### 9.5 🚀 Sfide extra

Aggiungi nuovi esperimenti (uno alla volta!) e fai crescere la tabella. Poi rilancia la **Cella 27**.

| Sfida | Codice | Cosa osservare |
|---|---|---|
| **Congelare gli strati** | `esperimento("congelato", freeze=10)` | tempo e voti: è più veloce? perde qualcosa? |
| **Spegnere l'augmentation** | `esperimento("senza_augment", mosaic=0.0, fliplr=0.0, hsv_h=0.0, hsv_s=0.0, hsv_v=0.0)` | cosa cambia nei voti? e nell'errore finale? |
| **Gruppi più piccoli** | `esperimento("batch_piccolo", batch=4)` | cambiano i voti? cambia il tempo? |
| **Un altro ottimizzatore** | `esperimento("adamw", optimizer="AdamW", lr0=0.0005)` | meglio o peggio di SGD? |
| **Fermarsi in tempo** | `esperimento("paziente", epochs=40, patience=5)` | si ferma prima delle 40 epoche? i voti sono peggiori? |
| **Un modello più grande** | `esperimento("taglia_s", partenza="yolo26s.pt")` | quanto guadagni in precisione? quanto perdi in tempo? |

> 🤔 **Domande per riflettere**
> 1. Qual è la manopola che ha cambiato di più i risultati? Era quella che ti aspettavi?
> 2. In un progetto vero, con migliaia di foto e giorni di calcolo, perché non puoi provare «a caso» tutte le combinazioni?
> 3. Se il tuo amico ottiene un risultato migliore del tuo, cosa devi controllare per essere sicuro che sia davvero merito dei suoi parametri?

✅ **Checkpoint**

- [ ] So spiegare con un'analogia cosa fanno `epochs`, `batch`, `imgsz` e `lr0`.
- [ ] So perché negli esperimenti si cambia **una sola** manopola alla volta.
- [ ] So perché un learning rate troppo alto o troppo basso è un problema.
- [ ] So cos'è l'augmentation e perché aiuta quando le foto sono poche.

---
<a id="tappa-10"></a>
## 10. 🍕🪴🐶 Il test finale: cibi, piante e animali

⏱️ *50 minuti*

È il momento della verità: **foto nuove, mai viste dal modello**. Un buon test non serve a ottenere un bel voto: serve a **scoprire dove il modello sbaglia e perché**.

### 10.1 Prima di tutto: cosa conosce il modello?

Il modello può riconoscere **soltanto le 80 categorie** con cui è stato allenato. Non esiste una categoria «pomodoro», non esiste «rosa». Ecco le categorie che ci interessano, con il numero con cui il modello le conosce:

**🍽️ Cibi: 10 categorie**

| | | | | |
|:---:|:---:|:---:|:---:|:---:|
| 🍌 `banana` · 46 | 🍎 `apple` · 47 | 🥪 `sandwich` · 48 | 🍊 `orange` · 49 | 🥦 `broccoli` · 50 |
| 🥕 `carrot` · 51 | 🌭 `hot dog` · 52 | 🍕 `pizza` · 53 | 🍩 `donut` · 54 | 🍰 `cake` · 55 |

**🪴 Piante: 1 sola categoria**

| |
|:---:|
| 🪴 `potted plant` · 58 (la pianta **in vaso**) |

**🐾 Animali: 10 categorie**

| | | | | |
|:---:|:---:|:---:|:---:|:---:|
| 🐦 `bird` · 14 | 🐱 `cat` · 15 | 🐶 `dog` · 16 | 🐴 `horse` · 17 | 🐑 `sheep` · 18 |
| 🐄 `cow` · 19 | 🐘 `elephant` · 20 | 🐻 `bear` · 21 | 🦓 `zebra` · 22 | 🦒 `giraffe` · 23 |

Tutto il resto, per il modello, **non esiste**: pasta, riso, gelato, sushi, fragole, pomodori, uva, insalata, rose, margherite, alberi, erba…

### 10.2 🔮 Il gioco delle previsioni

**Prima** di provare, compila la tabella. Segna con ✅ o ❌ se la cosa è tra le 80 categorie (controlla l'elenco qui sopra) e **scrivi cosa pensi che risponderà** il modello. Poi, a test fatto, annota cosa ha detto davvero.

| Cosa fotografo | È tra le 80? | Cosa penso che dirà | Cosa ha detto davvero |
|---|:---:|---|---|
| 🍕 una pizza | | | |
| 🍌 una banana | | | |
| 🍅 un pomodoro | | | |
| 🍓 una fragola | | | |
| 🍝 un piatto di spaghetti | | | |
| 🍦 un gelato | | | |
| 🥗 un'insalata | | | |
| 🌹 una rosa | | | |
| 🌳 un albero | | | |
| 🪴 una pianta di basilico in vaso | | | |

> 💡 **Idea chiave:** davanti a qualcosa che non conosce, il modello **non dice «non lo so»**. Sceglie tra le cose che conosce quella che gli somiglia di più, e a volte lo fa con molta sicurezza. Proprio come il tuo compagno nel gioco della Tappa 2!

### 10.3 Foto nuove da COCO (mai viste in allenamento)

COCO ha un'altra serie di foto, **val2017**, che i creatori del modello hanno tenuto **fuori** dall'allenamento. Sono perfette per un test onesto. Ci servono le loro «soluzioni», cioè un file con tutte le etichette in formato JSON.

**Cella 28 · Scarichiamo le soluzioni di COCO val** (241 MB, circa un minuto: noi ne estraiamo solo il pezzo che ci serve)

```python
!wget -q http://images.cocodataset.org/annotations/annotations_trainval2017.zip
!unzip -q -o -j annotations_trainval2017.zip annotations/instances_val2017.json -d coco_annotazioni
!rm annotations_trainval2017.zip
```

**Cella 29 · Apriamo il file e guardiamo com'è fatto**

```python
with open("coco_annotazioni/instances_val2017.json") as f:
    coco = json.load(f)

print("Contiene:", list(coco.keys()))
print("\nUna foto:        ", coco["images"][0])
print("\nUn'etichetta:    ", {k: coco["annotations"][0][k] for k in ("image_id", "category_id", "bbox")})
print("\nUna categoria:   ", coco["categories"][0])
```

Nota il `bbox`: è scritto come **[x, y, larghezza, altezza] in pixel**, con l'angolo in alto a sinistra. Il formato di YOLO era diverso (centro, normalizzato). **Stessa informazione, scritta in un altro modo**: nei dataset capita spessissimo.

**Cella 30 · Le funzioni per pescare foto e metterle alla prova**

```python
id_categoria = {c["name"]: c["id"] for c in coco["categories"]}
foto_per_id = {im["id"]: im for im in coco["images"]}


def foto_di(categoria, quante=6, seme=0):
    """Sceglie a caso `quante` foto di COCO val che contengono la categoria."""
    if categoria not in id_categoria:
        raise ValueError(f"«{categoria}» non è una categoria di COCO. Scrivila in inglese, per esempio: {sorted(id_categoria)[:8]}")
    ids = sorted({a["image_id"] for a in coco["annotations"] if a["category_id"] == id_categoria[categoria]})
    random.Random(seme).shuffle(ids)
    return [foto_per_id[i] for i in ids[:quante]]


def trova(modello, categoria, quante=6, seme=0, conf=0.25, disegna=True):
    """Prova il modello su `quante` foto che CONTENGONO la categoria.
    Ritorna la quota di foto in cui il modello la trova (1 = sempre)."""
    scelte = foto_di(categoria, quante, seme)
    colonne = 3
    righe = (len(scelte) + colonne - 1) // colonne
    if disegna:
        fig, assi = plt.subplots(righe, colonne, figsize=(5 * colonne, 4 * righe), squeeze=False)
        assi = assi.ravel()

    trovate = 0
    for i, scheda in enumerate(scelte):
        r = modello(scarica(scheda["coco_url"]), conf=conf, verbose=False)[0]
        classi = sorted({r.names[int(c)] for c in r.boxes.cls})
        ok = categoria in classi
        trovate += ok
        if disegna:
            assi[i].imshow(r.plot()[:, :, ::-1])
            assi[i].axis("off")
            assi[i].set_title(("✅ " if ok else "❌ ") + (", ".join(classi[:4]) or "niente"),
                              fontsize=10, color="green" if ok else "red")

    if disegna:
        for ax in assi[len(scelte):]:
            ax.axis("off")
        fig.suptitle(f"Cerco «{categoria}» in {len(scelte)} foto mai viste: trovata in {trovate}",
                     fontsize=14, fontweight="bold")
        plt.tight_layout(rect=[0, 0, 1, 0.95])
        plt.show()
    return trovate / max(len(scelte), 1)
```

### 10.4 Una categoria alla volta

**Cella 31 · 🍕 Cibi** (cambia il nome e riesegui: `banana`, `apple`, `orange`, `broccoli`, `carrot`, `donut`, `cake`, `sandwich`, `hot dog`)

```python
trova(modello, "pizza", quante=6)
```

**Cella 32 · 🪴 La pianta**

```python
trova(modello, "potted plant", quante=6)
```

**Cella 33 · 🐶 Un animale a scelta** (`dog`, `cat`, `horse`, `zebra`, `giraffe`…)

```python
trova(modello, "dog", quante=6)
```

Per ogni foto c'è un ✅ (la categoria cercata è stata trovata) o un ❌ (non trovata). Per i ❌ fai il **detective**: ci sono motivi precisi?

| Possibile causa | Come si riconosce |
|---|---|
| 🔬 oggetto **minuscolo** o lontano | occupa pochissimi pixel della foto |
| 🙈 oggetto **nascosto** a metà | è dietro a qualcos'altro o tagliato dal bordo |
| 🌑 **luce** difficile | foto scura, controluce, colori strani |
| 🔀 **scambiato** per qualcosa di simile | il titolo della foto mostra un'altra classe (per esempio *orange* al posto di *apple*) |
| 🏷️ **etichetta discutibile** | l'oggetto c'è, ma è così ambiguo che anche una persona esiterebbe |

### 10.5 Tutti contro tutti: i tre modelli a confronto

Mettiamo alla prova **tutti e tre** i modelli (quello già allenato e i due che hai allenato tu) su **10 foto per categoria**.

**Cella 34 · La gara** (circa 1-2 minuti)

```python
modelli = {
    "già allenato": modello,
    "mio, da zero": YOLO(cartella_da_zero / "weights" / "best.pt"),
    "mio, con conoscenze": YOLO(cartella_ft / "weights" / "best.pt"),
}

categorie = ["pizza", "banana", "apple", "orange", "broccoli", "carrot", "donut", "cake",
             "potted plant", "dog", "cat", "zebra"]

punteggi = {nome: [trova(m, c, quante=10, disegna=False) for c in categorie]
            for nome, m in modelli.items()}

tabella_test = pd.DataFrame(punteggi, index=categorie)
tabella_test.plot(kind="bar", figsize=(13, 5), rot=30, width=0.8)
plt.title("Su 10 foto mai viste, in quante il modello trova la cosa giusta?")
plt.ylabel("quota di foto (1 = tutte)")
plt.ylim(0, 1.05)
plt.grid(axis="y", alpha=0.3)
plt.show()
display(tabella_test.round(2))
```

> 🤔 **Pensaci**
> 1. Quale modello vince? Era prevedibile?
> 2. Quali categorie sono più difficili per *tutti* i modelli? Perché, secondo te?
> 3. Il modello «con conoscenze» è partito da quello «già allenato»: ha **migliorato**, **peggiorato** o è rimasto uguale su foto che non ha mai visto? Cosa significa?

### 10.6 Le tue foto

Finora le foto le ha scelte COCO. Ora tocca a **te**: fotografa cibi, piante e animali intorno a te (il pranzo, la frutta di casa, le piante sul balcone, il gatto del vicino…).

**Per scattare buone foto di test**

- 📸 Scatta **più foto dello stesso oggetto**: da vicino, da lontano, con luce diversa, da angolazioni diverse.
- 🧩 Prova anche foto con **più oggetti insieme** e con sfondi disordinati: è così nella vita vera.
- 🙅 Evita i volti: se in una foto ci sono delle **persone**, chiedi prima il permesso.

**Cella 35 · Carica le tue foto e guarda cosa vede il modello**

```python
from google.colab import files

caricate = files.upload()          # si apre una finestra: scegli una o più foto dal tuo computer

for nome_file in caricate:
    r = modello(nome_file, conf=0.25, verbose=False)[0]
    trovati = [f"{r.names[int(c)]} ({float(p):.0%})" for c, p in zip(r.boxes.cls, r.boxes.conf)]
    print(nome_file, "→", trovati if trovati else "nessun oggetto riconosciuto")
    mostra(r, nome_file)
```

> [!TIP]
> In alternativa trascina le foto nel pannello dei **File** (icona 📁 a sinistra) e scrivi il nome del file nella cella al posto di `nome_file`. Dal telefono, trasferisci prima le foto sul computer.

**La scheda di prova.** Per ogni foto annota:

| Foto | Cosa c'è davvero | Cosa ha detto il modello | Sicurezza | Giusto? | Perché secondo me? |
|---|---|---|:---:|:---:|---|
| | | | | | |
| | | | | | |
| | | | | | |

### 10.7 🕵️ Missione: metti in difficoltà l'IA

Un ricercatore bravo non cerca solo i successi: **cerca i punti deboli**. Prova a far sbagliare il modello (e poi spiega perché ha sbagliato):

- 🍌 una banana **di plastica**, **disegnata** o **sullo schermo** di un telefono;
- 🌑 un cibo fotografato **al buio** o in **controluce**;
- 🙈 un oggetto **coperto per metà**;
- 🧺 **tanti oggetti insieme**, vicinissimi;
- 🔭 lo stesso oggetto **da lontano** e da **vicinissimo**;
- 🍅 un cibo o una pianta **che non è tra le 80 categorie**: cosa risponde?

**Registro delle sfide**

| Cosa ho provato | Il modello ha sbagliato? | Perché secondo me |
|---|:---:|---|
| | | |
| | | |

✅ **Checkpoint**

- [ ] So dire quali cibi, piante e animali il modello conosce, e quali no.
- [ ] Ho confrontato più modelli sulle **stesse** foto di test.
- [ ] Ho fatto almeno una prova con foto scattate da me e ho analizzato gli errori.

---

<a id="tappa-11"></a>
## 11. ⚖️ Perché sbaglia? Limiti, pregiudizi e responsabilità

⏱️ *20 minuti*

### 11.1 Il modello non capisce: calcola

YOLO non sa cos'è una pizza. Non l'ha mai mangiata, non conosce il profumo del forno. Ha imparato che certe **combinazioni di colori, forme e texture** sono state spesso etichettate «pizza» dalle persone, e riproduce quella regolarità. Per questo:

- sbaglia con **sicurezza** quando qualcosa gli somiglia ma non lo è;
- non sa dire **«non lo so»** su ciò che è fuori dalle sue classi;
- è bravo solo **dove ha visto abbastanza esempi**.

### 11.2 Cosa fare quando sbaglia

```mermaid
flowchart TD
    Q{"🤔 Il modello sbaglia.<br/>Che tipo di errore è?"}
    Q -->|"Non riconosce una cosa<br/>che non è tra le sue classi"| A["📚 Conosce solo ciò che ha studiato:<br/>serve un dataset NUOVO con quell'etichetta"]
    Q -->|"Perde gli oggetti<br/>piccoli o lontani"| B["🔍 Aumenta imgsz e aggiungi foto<br/>con oggetti piccoli"]
    Q -->|"Vede cose che non ci sono"| C["🎚️ Alza la soglia conf<br/>e aggiungi foto senza quell'oggetto"]
    Q -->|"Benissimo in allenamento,<br/>male sulle foto nuove"| D["🧠 OVERFITTING:<br/>più foto, più augmentation,<br/>meno epoche, patience"]
    Q -->|"Male anche<br/>in allenamento"| E["📉 UNDERFITTING:<br/>più epoche, learning rate migliore,<br/>modello più grande"]
    Q -->|"Sbaglia sempre sullo stesso<br/>tipo di foto (buio, di lato…)"| F["⚖️ Il dataset non le rappresenta:<br/>aggiungi esempi di quel tipo"]
    classDef sol fill:#dcfce7,stroke:#16a34a,color:#0f172a;
    class A,B,C,D,E,F sol;
```

E il ciclo di vita completo di un progetto di IA, che non finisce mai davvero:

```mermaid
flowchart LR
    A["📸 Raccogli<br/>le foto"] --> B["🏷️ Etichetta"]
    B --> C["✂️ Dividi<br/>train / val / test"]
    C --> D["🏋️ Allena"]
    D --> E["📊 Valuta"]
    E --> F{"Va bene?"}
    F -->|"no"| G["🔧 Migliora dati<br/>e parametri"]
    G --> D
    F -->|"sì"| H["🚀 Usa il modello"]
    H --> I["👀 Controlla gli errori<br/>nel mondo reale"]
    I --> A
```

### 11.3 Chi ha scelto le foto?

Un dataset **riflette chi l'ha creato**: dove sono state scattate le foto, da chi, in che situazioni. COCO, per esempio, raccoglie foto prese da internet: mostra molto bene certi ambienti e certi oggetti, e molto meno altri. Se in un dataset quasi tutte le foto di «cena» mostrano lo stesso tipo di piatti, il modello farà fatica con una cena di un'altra cultura.

Questo problema si chiama **pregiudizio nei dati** (*bias*) ed è serissimo: alcune ricerche hanno mostrato che certi sistemi commerciali di riconoscimento dei volti sbagliavano molto di più con alcuni gruppi di persone, proprio perché nei dati di allenamento quei gruppi erano poco rappresentati.

> 🤔 **Per discutere insieme**
> - Se dovessi creare un dataset per riconoscere i piatti della **tua** famiglia, quali foto metteresti? Quali mancherebbero a un modello allenato su foto da tutto il mondo?
> - Chi decide cosa conta come «pizza» o come «pianta»?

### 11.4 Privacy, sicurezza, responsabilità

- 🔒 **Privacy:** una foto di una persona è un **dato personale**. Non caricarla né usarla senza il suo permesso, e ricorda che Colab è un servizio online.
- 🍄 **Non fidarti ciecamente:** un'IA che «riconosce» un fungo, una pianta o un cibo **può sbagliare**. Non mangiare mai qualcosa, e non prendere mai una decisione importante, solo perché lo dice un modello.
- 🧑‍⚖️ **Chi risponde degli errori?** Se un sistema sbaglia, la colpa non è «del computer»: è di chi l'ha progettato, allenato e deciso di usarlo.
- 🌍 **Energia:** allenare modelli giganti consuma molta energia; modelli piccoli come YOLO nano sono più sostenibili. Scegliere la taglia giusta è una scelta responsabile.
- 👩‍💻 **Dietro i dati ci sono persone:** qualcuno ha disegnato, uno a uno, milioni di riquadri.

✅ **Checkpoint**

- [ ] So spiegare perché il modello non dice mai «non lo so».
- [ ] So fare almeno due esempi di come i dati possono creare pregiudizi.
- [ ] So perché non basta fidarsi del voto di un modello per decidere cose importanti.

---

<a id="bonus"></a>
## 🚀 Missioni bonus

Hai ancora energia? Scegli la missione che ti incuriosisce di più.

### 🧑‍🏫 Missione A: insegna all'IA una cosa NUOVA (il vero apprendimento supervisionato)

Finora abbiamo usato etichette fatte da altri. Ora **sarai tu il maestro**: crei il tuo dataset, lo etichetti e alleni un modello che riconosce *qualcosa che COCO non conosce*, per esempio **pomodoro** e **basilico**, o due frutti, o due piante di casa tua.

```mermaid
flowchart LR
    A["1️⃣ Scegli<br/>2 oggetti nuovi"] --> B["2️⃣ Scatta<br/>almeno 30 foto<br/>per oggetto"]
    B --> C["3️⃣ Etichetta<br/>con makesense.ai"]
    C --> D["4️⃣ Carica su Colab<br/>e dividi train/val"]
    D --> E["5️⃣ Allena"]
    E --> F["6️⃣ Prova con<br/>foto nuove"]
    F -->|"non va bene?"| B
```

**1 · Come fare un buon dataset**

- **Varietà:** sfondi, luci, distanze e angolazioni diverse. Se le foto sono tutte uguali, il modello impara a riconoscere *lo sfondo*.
- **Quantità:** almeno 30 foto per oggetto (meglio 50-100). Più foto, modello migliore.
- **Etichette precise:** il riquadro deve stare **stretto** intorno all'oggetto e deve esserci **un riquadro per ogni oggetto** visibile.
- **Coerenza:** lo stesso oggetto ha sempre la stessa etichetta. Non cambiare idea a metà!

**2 · Etichetta le foto con makesense.ai**

[makesense.ai](https://www.makesense.ai/) è uno strumento gratuito che funziona **nel browser** (le foto restano sul tuo computer, non vengono inviate a un server). I nomi dei pulsanti possono cambiare un po', ma i passi sono questi:

1. Premi **Get Started** e trascina le tue foto nella finestra.
2. Scegli **Object Detection**.
3. Crea l'elenco delle etichette (per esempio `pomodoro`, `basilico`) e premi **Start project**. **Ricorda l'ordine**: il primo è la classe 0, il secondo la classe 1…
4. Per ogni foto, disegna un rettangolo intorno a ogni oggetto e scegli la sua etichetta nell'elenco a destra.
5. Alla fine: **Actions → Export Annotations**, scegli **A .zip package containing files in YOLO format** e premi **Export**.

Otterrai dei file `.txt` con lo stesso nome delle foto, **nello stesso formato che hai imparato a leggere nella Tappa 5**.

**3 · Metti tutto in due cartelle e caricale su Colab**

```text
mio_dataset_grezzo/
├── foto/        ← le tue foto (.jpg)
└── etichette/   ← i file .txt esportati (stesso nome delle foto)
```

Comprimi la cartella `mio_dataset_grezzo` in un file `.zip` e trascinalo nel pannello dei **File** di Colab.

**4 · Dividi, descrivi, allena**

```python
!unzip -q -o mio_dataset_grezzo.zip -d /content

mio = dividi_dataset("/content/mio_dataset_grezzo/foto",
                     "/content/mio_dataset_grezzo/etichette",
                     "/content/mio_dataset", quota_val=0.2)

mie_classi = ["pomodoro", "basilico"]      # ⚠️ nello STESSO ordine usato in makesense.ai

with open("/content/mio_dataset.yaml", "w") as f:
    yaml.dump({"path": str(mio), "train": "images/train", "val": "images/val",
               "names": {i: n for i, n in enumerate(mie_classi)}}, f, allow_unicode=True, sort_keys=False)

nuovo = YOLO("yolo26n.pt")
nuovo.train(data="/content/mio_dataset.yaml", epochs=50, imgsz=640, name="mio_primo_modello")
```

**5 · Provalo su foto nuove**

```python
mio_modello_nuovo = YOLO(nuovo.trainer.save_dir / "weights" / "best.pt")

caricate = files.upload()
for nome_file in caricate:
    mostra(mio_modello_nuovo(nome_file, verbose=False)[0], nome_file)
```

> 🤔 **Cosa osservare:** guarda `results.png` e la matrice di confusione del tuo modello. Quante foto servono per avere voti alti? Se fai il test con 10 foto per oggetto, poi con 30, poi con 60, cosa cambia? (Più dati → modello migliore: ora lo vedi con i tuoi occhi.)

### 📦 Missione B: non hai tempo di etichettare? Usa un dataset pronto

Ultralytics ha un piccolo dataset di **animali africani** (bufalo, elefante, rinoceronte, zebra: circa 1.500 foto già etichettate). Si scarica da solo:

```python
animali = YOLO("yolo26n.pt")
animali.train(data="african-wildlife.yaml", epochs=10, imgsz=640, name="animali_africani")
```

Poi confronta, su una foto di rinoceronte, il modello COCO e il tuo: il modello COCO conosce il **rinoceronte**? Cosa dice?

### 🎬 Missione C: un video

```python
video = files.upload()                      # scegli un breve video (10-20 secondi)
nome_video = next(iter(video))
modello.predict(nome_video, save=True, conf=0.3)
print("Video elaborato in:", modello.predictor.save_dir)   # scaricalo dal pannello dei File
```

### 🔢 Missione D: contare le cose

```python
r = modello("la_tua_foto.jpg", verbose=False)[0]
quante_mele = sum(1 for c in r.boxes.cls if r.names[int(c)] == "apple")
print("Mele trovate:", quante_mele)
```

Quanto è preciso il conteggio? Prova con 5, 10, 20 mele: da quale numero il modello comincia a perderne?

### 💾 Missione E: salva il tuo modello per sempre

```python
from google.colab import drive
drive.mount("/content/drive")
shutil.copy(cartella_ft / "weights" / "best.pt", "/content/drive/MyDrive/mio_modello.pt")
```

### 📏 Missione F: il confronto delle taglie

```python
for nome in ["yolo26n.pt", "yolo26s.pt", "yolo26m.pt"]:
    m = YOLO(nome)
    r = m(gatti, verbose=False)[0]
    print(f"{nome:12s} {len(r.boxes)} riquadri, {r.speed['inference']:.1f} ms")
```

Più grande vuol dire sempre migliore? Quando conviene scegliere la taglia piccola?

---
<a id="riepilogo"></a>
## 🧾 Cosa hai imparato: le 10 idee da portarti via

1. 🧠 Un modello **non contiene regole** scritte da qualcuno: contiene **pesi**, numeri regolati dagli esempi.
2. 🏷️ **Apprendimento supervisionato** = esempi **più** risposte giuste scritte da persone (le **etichette**).
3. 📍 Un'etichetta di rilevamento risponde a due domande: **cosa** c'è e **dove** (classe + riquadro).
4. ✂️ Le foto si dividono in **allenamento**, **verifica** e **test**, e quelle di verifica e test **non si toccano mai** durante lo studio. Altrimenti il voto è truccato.
5. 🔁 Allenare vuol dire ripetere migliaia di volte: *provo → misuro l'errore → correggo un pochino i pesi*.
6. 📚 Più **dati** e più **studio** danno un modello migliore; partire da un modello già esperto (**transfer learning**) aiuta moltissimo.
7. 🎛️ I **parametri dell'allenamento** sono manopole: cambiane **una per volta**, **prevedi** prima e **misura** dopo.
8. 📊 Si legge un allenamento dai grafici: errori (**loss**), **precisione**, **richiamo**, **mAP**. Se l'errore di verifica risale, è **overfitting**.
9. 🚧 Il modello conosce **solo ciò che ha visto**: fuori dalle sue classi sbaglia, e spesso con sicurezza.
10. ⚖️ Chi crea e usa un'IA è **responsabile**: dei dati, della privacy, degli errori e delle conseguenze.

---

## 📖 Glossario

| Parola | Significato |
|---|---|
| **Augmentation** | modificare automaticamente le foto di allenamento (specchio, luce, zoom…) per creare esempi nuovi |
| **Batch** | gruppo di foto elaborate insieme in un'iterazione |
| **Bounding box (riquadro)** | il rettangolo che circonda un oggetto: dice *dove* si trova |
| **Classe** | la categoria di un oggetto (`pizza`, `dog`, `potted plant`…) |
| **Confidenza** (*confidence*) | quanto il modello è sicuro di una predizione, da 0 a 1 |
| **Matrice di confusione** | tabella che mostra, classe per classe, cosa il modello ha detto rispetto a cosa c'era davvero |
| **Dataset** | raccolta di esempi (qui: foto con le loro etichette) |
| **Deep learning** | machine learning fatto con reti neurali a molti strati |
| **Early stopping** | fermare l'allenamento quando non migliora più (`patience` in YOLO) |
| **Epoca** | un ripasso completo di tutte le foto di allenamento |
| **Etichetta** (*label*) | la risposta giusta, scritta da una persona, per una foto |
| **Fine-tuning / transfer learning** | partire da un modello già allenato e continuare lo studio sui propri dati |
| **GPU** | scheda grafica, velocissima nei calcoli che servono all'IA |
| **Parametri dell'allenamento** (*hyperparameters*) | le impostazioni scelte *prima* dell'allenamento (epoche, learning rate…) |
| **IoU** | sovrapposizione tra riquadro previsto e riquadro vero, da 0 a 1 |
| **Learning rate** | la lunghezza dei passi con cui il modello corregge i pesi |
| **Loss (errore)** | numero che misura quanto le risposte del modello sono lontane da quelle giuste |
| **mAP** | voto complessivo di un modello di rilevamento (*mean Average Precision*); mAP50 usa IoU ≥ 0,5, mAP50-95 è più severo |
| **Modello** | il «cervello» addestrato: un insieme di pesi salvato in un file (`best.pt`) |
| **NMS** | *non-maximum suppression*: elimina i riquadri doppi sullo stesso oggetto (in YOLO26 non serve più) |
| **Overfitting** | il modello impara le foto a memoria e va male su quelle nuove |
| **Pesi** (*weights*) | i numeri interni del modello, regolati dall'allenamento |
| **Precisione** | quando il modello dice «c'è X», quante volte ha ragione |
| **Richiamo** (*recall*) | di tutte le X che ci sono, quante ne trova il modello |
| **Soglia** (`conf`) | il livello minimo di confidenza per mostrare un riquadro |
| **Train / Validation / Test** | foto per studiare / per controllare i progressi / per il giudizio finale |
| **Underfitting** | il modello ha studiato troppo poco e sbaglia anche sulle foto di allenamento |
| **YOLO** | *You Only Look Once*: famiglia di modelli veloci per il rilevamento di oggetti |

---

## 🛠️ Problemi comuni

| Problema | Perché succede | Cosa fare |
|---|---|---|
| `nvidia-smi` dà errore | non hai attivato la GPU (oppure il limite gratuito è finito) | **Runtime → Cambia tipo di runtime → T4 GPU**; se non è disponibile riprova più tardi |
| `ModuleNotFoundError: No module named 'ultralytics'` | la sessione si è riavviata | riesegui la Cella 2 (installazione) e la Cella 4 (importazioni) |
| `NameError: name '…' is not defined` | hai saltato una cella o la sessione si è riavviata | riesegui le celle **in ordine**, dall'inizio |
| `CUDA out of memory` | stai usando troppa memoria della GPU | riduci `batch` (8 o 4) o `imgsz` (480 o 320) e **riavvia la sessione** |
| «Ho perso tutti i file!» | Colab cancella i file quando la sessione finisce | scarica `best.pt` o salvalo su Google Drive (Missione E) |
| Il download delle soluzioni di COCO fallisce | connessione lenta o interrotta | riesegui la cella; se continua, riprova tra qualche minuto |
| I voti sono 0 (o quasi) | è normale per un modello «da zero» con poche foto | confronta con il modello «con conoscenze». Se è 0 anche lì, controlla i percorsi nel file YAML |
| Messaggi gialli (`Warning`) | avvisi, di solito non bloccanti | leggi con attenzione solo quelli che contengono `Error` |
| `FileNotFoundError: … results.csv` | l'allenamento non è finito o la cartella ha un altro nome | usa `modello.trainer.save_dir` per sapere dov'è davvero |
| `Dataset '…yaml' images not found` | un percorso nel file YAML è sbagliato | controlla `path`, `train` e `val`; il percorso `path` deve essere quello giusto in Colab |
| L'allenamento è lentissimo | niente GPU, oppure troppe epoche | controlla la GPU, riduci `epochs` o `imgsz` |

---

## 🔗 Risorse per andare avanti

| Cosa | Dove |
|---|---|
| 📘 Documentazione di Ultralytics YOLO | <https://docs.ultralytics.com/> |
| 🎛️ Tutti i parametri dell'allenamento | <https://docs.ultralytics.com/modes/train/> |
| 🆕 Il modello YOLO26 | <https://docs.ultralytics.com/models/yolo26/> |
| 🖼️ Il dataset COCO | <https://cocodataset.org/> |
| 💻 Google Colab | <https://colab.research.google.com/> |
| 🧑‍🏫 **Teachable Machine**: allena un modello con la webcam, senza codice | <https://teachablemachine.withgoogle.com/> |
| 🎒 **Machine Learning for Kids**: progetti di IA con Scratch e Python | <https://machinelearningforkids.co.uk/> |
| 🏷️ Etichettare foto nel browser | <https://www.makesense.ai/> |
| 🌌 Tantissimi dataset già etichettati | <https://universe.roboflow.com/> |
| ✏️ **Quick, Draw!**: un dataset costruito con milioni di disegni di persone | <https://quickdraw.withgoogle.com/data> |

---

## 📜 Crediti e licenze

- **YOLO e Ultralytics:** libreria open source con licenza **AGPL-3.0** (<https://github.com/ultralytics/ultralytics>). I dati sulle taglie del modello YOLO26 vengono dalla documentazione di Ultralytics.
- **COCO:** Lin et al., *Microsoft COCO: Common Objects in Context*, 2014 (<https://arxiv.org/abs/1405.0312>). Le etichette di COCO sono rilasciate con licenza **CC BY 4.0**; le foto appartengono ai rispettivi autori e vanno usate nel rispetto dei loro termini. **Le foto di COCO non sono incluse in questo repository**: Colab le scarica dai server di COCO.
- **COCO128, immagine `bus.jpg` e dataset African Wildlife:** forniti da Ultralytics.
- **Grafici nella cartella `img/`:** schemi didattici creati per questo laboratorio con Python e Matplotlib. Le fotografie di esempio dentro `augmentation.png` (gatto, tazza di caffè, razzo, campo profondo di Hubble) provengono dai dati di esempio della libreria scikit-image (pubblico dominio / CC0).

---

<p align="center"><b>Ora hai gli strumenti per allenare la tua prima IA.<br>La prossima domanda è: <i>cosa vuoi insegnarle?</i> 🚀</b></p>

<p align="center"><a href="#inizio">⬆️ Torna all'inizio</a></p>
