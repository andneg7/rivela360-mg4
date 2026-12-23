[🇬🇧 English](README.md) | 🇮🇹 Italiano

<p align="center"><img src="immagini/rivela360-logo-horizontal-en.svg" alt="Rivela 360" width="520"></p>

# Rivela 360

<p align="center">
<a href="releases/update.json"><img alt="versione" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fandneg7%2Frivela360-mg4%2Fmain%2Freleases%2Fupdate.json&query=%24.channels.beta.versionName&label=versione&logo=github&color=1e6eeb"></a>
<a href="https://github.com/andneg7/rivela360-mg4/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/andneg7/rivela360-mg4?logo=github&style=flat"></a>
<img alt="Android" src="https://img.shields.io/badge/Android-9-3ddc84?logo=android&logoColor=white">
<img alt="MG4" src="https://img.shields.io/badge/MG4-Electric-e4002b">
<img alt="Beta sperimentale" src="https://img.shields.io/badge/STATO-BETA%20SPERIMENTALE-e8590c?style=flat">
<img alt="Freeware" src="https://img.shields.io/badge/Freeware-gratuito-2ea44f">
<a href="https://github.com/andneg7/rivela360-mg4/issues"><img alt="Issues" src="https://img.shields.io/github/issues/andneg7/rivela360-mg4?logo=github&label=segnalazioni"></a>
<a href="https://github.com/andneg7/rivela360-mg4/releases"><img alt="Download" src="https://img.shields.io/github/downloads/andneg7/rivela360-mg4/total?logo=github&label=download"></a>
</p>

<p align="center"><a href="https://t.me/+nQKWF_vDu9A3ZDZk"><img alt="Entra nel gruppo Telegram di Rivela 360" src="https://img.shields.io/badge/💬%20Entra%20nel%20gruppo-Telegram-26a5e4?logo=telegram&logoColor=white&style=for-the-badge"></a></p>

<p align="center"><a href="https://ko-fi.com/rivela360"><img alt="Offrimi un caffè su Ko-fi" src="https://img.shields.io/badge/☕%20Offrimi%20un%20caffè-Ko--fi-ff5e5b?logo=kofi&logoColor=white&style=for-the-badge"></a> <a href="https://www.paypal.me/anegri18"><img alt="Dona con PayPal" src="https://img.shields.io/badge/Dona-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge"></a><br><sub>Rivela 360 è gratuita e la faccio da solo, nel tempo libero. Se ti ha evitato un graffio, offrimi un caffè ☕</sub></p>

**Vista 360° alternativa per MG4 Electric.** Un progetto indipendente e gratuito che sostituisce la vista 360° di serie con una vista più chiara, il modello 3D dell'auto e molte funzioni in più.

> [!WARNING]
> **Versione beta.** Rivela 360 è un progetto amatoriale ancora in prova, usato finora su poche auto. Può contenere qualche errore o comportarsi in modo imprevisto, soprattutto dopo un aggiornamento. La 360 di serie si può ripristinare in qualsiasi momento dalle impostazioni.

> [!IMPORTANT]
> **È un aiuto alla guida, non la sostituisce.** Immagini, linee e distanze aiutano molto, ma possono essere imprecise o in ritardo: guarda sempre anche gli specchietti e fuori dal finestrino. La responsabilità della manovra resta di chi guida.
>
> L'app prende il posto di una funzione di serie e usa permessi di sistema: installazione e uso sono a tuo rischio e possono incidere sulla garanzia. Fai la prima prova da fermo, in P. I dettagli sono nelle [**Avvertenze e responsabilità**](DISCLAIMER.md), che accetti installandola.

> **Progetto personale, non ufficiale e non collegato a MG Motor né a SAIC.**
>
> 🔬 Provata soprattutto su **MG4 Electric Luxury MY23, unità FICM, firmware SWI68 R67 e SWI133, Android 9**.
>
> | Firmware | Stato |
> |---|---|
> | **SWI68 R67** | ✅ **Testato** |
> | **SWI133** | ✅ **Testato** (da un tester). Stessa base Android 9, stessa app 360 di serie, stessa firma di sistema |
> | Altri | ❓ Sconosciuto |

## Cosa fa
- **Vista 360° dall'alto** costruita dalle 4 telecamere, con l'auto disegnata al centro negli 8 colori MG4 (tetto nero o in tinta).
- **Vista 3D** con il modello dell'auto: si gira con un dito, ha luci, frecce e ruote che sterzano e girano (anche a passo lentissimo). Tre cerchi a scelta: X-Power, Luxury/Trophy 18″ e Luxury MY22 17″.
- **Linee dinamiche** che seguono il volante, in due stili (Classico e Moderno), con tacche a 1, 2 e 3 m.
- **Sensori di parcheggio** con la distanza in cm, **zoom automatico** sull'ostacolo e avviso di **traffico trasversale** in retromarcia.
- **Tende 3D dei sensori di parcheggio** nella telecamera posteriore e nella vista 3D: tende colorate vicino al paraurti, verdi, gialle o rosse secondo la distanza. Vedi a colpo d'occhio da che parte è l'ostacolo e quanto è vicino.
- **Auto trasparente** (prova): sotto l'auto si vede l'asfalto che le telecamere hanno ripreso un attimo prima, e l'auto diventa trasparente poco alla volta. Funziona fino a 8 km/h; un cursore sceglie quanto diventa trasparente. Dove l'asfalto non è ancora stato visto l'auto resta piena.
- **Vista ruote**: quattro finestre raddrizzate accanto alle ruote, con una linea rossa sul bordo dell'auto, per avvicinarsi ai marciapiedi senza toccare gomme e cerchi.
- **Modalità autolavaggio**: due fasce azzurre mostrano dove passeranno le ruote anteriori.
- **Vista della telecamera Originale o Panoramica**, scelta per ogni telecamera: la Panoramica ha linee dritte e niente angoli neri.
- **Novità in prova (canale Beta, 2.7.3)**, tutte spente di serie:
  - **Ripercorri**: in retromarcia mostra come rifare all'indietro la strada appena percorsa, con un volante animato.
  - **Angolo cieco sul quadro**: con la freccia, la telecamera laterale compare sul quadro strumenti.
  - **Distanze nei riquadri dei sensori**, in centimetri.
  - **Passaggi stretti**: le due telecamere laterali che guardano avanti, con due linee larghe quanto l'auto.
- **Apertura automatica** in retromarcia e con le frecce, con velocità di apertura e chiusura regolabili.
- **Rete di sicurezza**: se in retromarcia l'immagine non arriva entro 2,5 secondi, si apre la 360 di serie.
- **Foto, video e registrazione automatica delle manovre**, anche su chiavetta USB; i video hanno la scritta Rivela 360 e la velocità dell'auto.
- **Registro sulla chiavetta**: il registro eventi si salva sulla chiavetta USB (ultimi 14 giorni) e non viene mai inviato da solo.
- **Spiegazioni animate** nelle impostazioni (pulsante «i») e **aggiornamenti via rete** da questa pagina.
- **Compatibile con MG4-360-Camera-App** di jamakr4: quando Rivela apre le telecamere chiede all'altra app di lasciarle e gliele restituisce alla chiusura.
- **Videosorveglianza con [MG4 Control](https://github.com/SliDeeN/MG4Control)**: quando la sorveglianza di MG4 Control è attiva, Rivela registra le 4 telecamere sulla chiavetta USB, anche in **modalità parcheggio** (Time-lapse + eventi).
- **Sentinella** (prova): durante la sorveglianza, se una persona o un veicolo si avvicina all'auto, o se qualcuno urta l'auto, arriva sul telefono una foto delle 4 telecamere. Riconoscimento con intelligenza artificiale dentro l'auto, senza internet.
- **Avvisi sul telefono** con **Telegram** o **ntfy**, collegati con un codice QR sullo schermo dell'auto.
- Lingue: italiano, inglese, tedesco, francese, spagnolo e ceco.

## Come si usa
Un giro dell'app, nell'ordine in cui la si incontra in auto. Le immagini sono schermate vere dall'auto dell'autore, con la versione 2.70 beta 1.

### In retromarcia
Quando inserisci la retromarcia l'app si apre da sola. A sinistra c'è la **vista dall'alto**, ricostruita con le quattro telecamere e con l'auto disegnata al centro; a destra l'immagine della **telecamera posteriore**.

Girando il volante, le **linee** si muovono e mostrano dove andrà l'auto. Le tacche indicano 1, 2 e 3 metri dal paraurti.

![Retromarcia: vista dall'alto e telecamera posteriore con le linee e il sensore a 1,4 m](immagini/guida-retro-linee.jpg)

Vicino al paraurti compaiono le **barre dei sensori**, con la distanza dell'ostacolo in centimetri: verdi, poi gialle, poi rosse. Nell'immagine della telecamera posteriore le barre diventano **tende 3D**. Quando un ostacolo è vicino, la vista dall'alto **si ingrandisce da sola** in quel punto («Zoom automatico sull'ostacolo»).

![Retromarcia: ostacolo a 45 cm, zoom automatico sulla vista dall'alto](immagini/guida-sensori-zoom.jpg)

#### Tende 3D dei sensori di parcheggio
> [!TIP]
> Nella **telecamera posteriore** e nella **vista 3D** i sensori di parcheggio sono **tende 3D colorate** vicino al paraurti: **verdi** quando l'ostacolo è lontano, poi **gialle**, poi **rosse** quando è vicino. Senza bisogno di leggere i numeri, il colore e la posizione della tenda ti dicono subito **da che parte** è l'ostacolo e **quanto** manca.

#### Ripercorri (prova, 2.7.3 beta)
Utile quando devi uscire in retromarcia da dove sei entrato: un vicolo, un parcheggio, un cortile. L'app ricorda gli ultimi **50 m fatti in avanti** (sotto i 35 km/h), anche da chiusa. In retromarcia, sulla telecamera posteriore compare il pulsante **«↶ Ripercorri»**: la strada percorsa si vede in azzurro e un volante disegnato mostra di quanto girare. Si accende in *Impostazioni › Retromarcia*.

> [!CAUTION]
> La posizione è **stimata**: l'errore cresce con la distanza e gli ostacoli nuovi non vengono rilevati. L'app non muove il volante. Guarda sempre intorno all'auto.

#### Distanze nei riquadri dei sensori (prova, 2.7.3 beta)
In *Impostazioni › Retromarcia* si può scrivere la distanza in cm dentro ogni riquadro dei sensori. L'auto dà i centimetri precisi solo dell'ostacolo più vicino: negli altri riquadri il numero è indicativo e ha davanti il segno **~**.

### Cambiare vista
- **Telecamera:** tocca la zona intorno all'auto che vuoi vedere: davanti, dietro o uno dei lati.
- **Vista ampia:** il pulsante in basso a destra mostra più spazio intorno all'auto.
- **Lente:** il pulsante con la lente ingrandisce la zona che ti interessa.
- **Tocco sul tetto:** un tocco sul tetto dell'auto avvicina la vista a passi (vicina, molto vicina, poi di nuovo normale).

### Vista 3D
Il pulsante con il **cubo** apre la vista 3D: l'auto si vede da fuori e la giri con un dito per guardarla da ogni lato. Con due dita ti avvicini; da molto vicino l'auto diventa trasparente e si vede cosa c'è sotto.

Il modello mostra luci, frecce e ruote che sterzano. Anche qui ci sono le **tende 3D dei sensori**: giri l'auto e le vedi da ogni lato.

![Vista 3D in retromarcia: ostacolo a 30 cm, tende rosse e gialle](immagini/guida-3d-sensori.jpg)

Nelle impostazioni scegli il colore dell'auto e i cerchi, e il modello cambia subito:

![Vista 3D con l'auto arancione](immagini/guida-3d-colori.jpg)

### Auto trasparente (prova)
Normalmente sotto l'auto c'è una zona nera: nessuna telecamera la vede. Con l'**auto trasparente** l'app ricorda l'asfalto che le telecamere hanno visto un attimo prima e, mentre l'auto ci passa sopra, lo mostra sotto di lei. Così l'auto diventa trasparente poco alla volta e vedi le strisce, i tombini o il bordo del marciapiede anche quando sono sotto la scocca.

![Auto trasparente spenta e accesa (illustrazione): con la funzione accesa si vedono il tombino e le strisce sotto l'auto](immagini/auto-trasparente-illustrazione.png)

Funziona nella vista 360° e nella vista 3D. Si accende e si spegne con il pulsante sulla vista 360° (il terzo in alto a destra) oppure in Impostazioni › Vista 360° › Auto, dove la «i» la spiega con un'animazione. Va in pausa sopra gli 8 km/h e riprende sotto i 6. Nella stessa pagina un cursore sceglie quanto diventa trasparente l'auto (30–100%, di serie 70%).

Dalla 2.7.1 beta 1 l'auto diventa trasparente **solo dove c'è asfalto ricordato**: dove le telecamere non l'hanno ancora visto resta piena, con il bordo sfumato. A passo lentissimo, quando l'auto manda velocità 0 (sotto circa 0,3 km/h), l'asfalto continua a scorrere seguendo le telecamere.

> [!CAUTION]
> È un **ricordo, non un'immagine dal vivo**: se qualcosa finisce sotto l'auto dopo (un sasso, un animale), **non si vede**. Non fidarti solo di questa vista.

### Vista ruote
Il pulsante con il **cerchione** apre la vista ruote: immagini raddrizzate con una **linea rossa** lungo il bordo dell'auto. Serve per avvicinarsi al marciapiede senza toccare gomme e cerchi. Ogni finestra si chiude con la sua X; un tocco la **ingrandisce**, un altro la riporta piccola.

La vista può aprirsi anche **da sola** a bassa velocità, quando giri il volante quasi a fine corsa: comodo nei parcheggi in parallelo.

**Parcheggio in parallelo:** mentre ti infili nello spazio, le finestre mostrano il marciapiede accanto a ogni ruota e la linea rossa dice quanto manca. Un tocco ingrandisce la ruota che ti interessa.

![Parcheggio in parallelo: le quattro finestre della vista ruote, con il marciapiede e la linea rossa](immagini/guida-parallelo-ruote.jpg)

**Video (1 min 29 s):** il parcheggio in parallelo dall'inizio alla fine. Clicca l'immagine per vederlo su YouTube.

[![Video su YouTube: parcheggio in parallelo con la vista ruote](immagini/video-parcheggio-parallelo.jpg)](https://youtu.be/g0i7RoX5Mp8)

![Vista ruote: quattro finestre con la linea rossa sul bordo dell'auto](immagini/guida-vista-ruote.jpg)

### Autolavaggio
Per entrare nel tunnel di lavaggio c'è la **modalità autolavaggio**: due fasce azzurre mostrano dove passeranno le ruote anteriori e aiutano a centrare le guide.

![Modalità autolavaggio dentro il tunnel: le fasce azzurre sulle guide, con le tacche a 1, 2 e 3 m](immagini/guida-autolavaggio.jpg)

**Video (39 s):** l'ingresso nel tunnel di lavaggio con le fasce azzurre. Clicca l'immagine per vederlo su YouTube.

[![Video su YouTube: modalità autolavaggio](immagini/video-autolavaggio.jpg)](https://youtu.be/NuJO1H80DHk)

### In marcia avanti
Con la **freccia**, a bassa velocità, l'app mostra la telecamera di quel lato. Si può aprire anche a mano dall'icona, a qualsiasi velocità: con l'anteriore si vede bene davanti al muso.

![Telecamera anteriore in marcia avanti](immagini/guida-marcia-avanti.jpg)

#### Angolo cieco sul quadro (prova, 2.7.3 beta)
Con Rivela chiusa, quando metti la **freccia** il quadro strumenti mostra la telecamera laterale di quel lato, puntata sulla corsia accanto e specchiata come uno specchietto. Si accende in *Impostazioni › Marcia Avanti (D)*, dove si scelgono la velocità minima, la pagina del quadro (Navigazione, Media o entrambe) e la calibrazione (solo da fermi, in P). Mentre il riquadro è visibile, le dashcam che usano le stesse telecamere sono in pausa.

> [!CAUTION]
> È solo un aiuto: **non rileva i veicoli** e non sostituisce gli specchietti né il controllo diretto.

#### Passaggi stretti (prova, 2.7.3 beta)
Per sbarre dei parcheggi, cancelli e garage stretti. In D, sotto i 10 km/h, un pulsante sulla telecamera mostra le **due telecamere laterali che guardano avanti**, con la telecamera anteriore in una finestra al centro. Due linee gialle indicano quanto è larga l'auto con gli specchietti (più un margine a scelta), lungo la strada del volante. Si accende in *Impostazioni › Marcia Avanti (D)* e non si apre mai da sola.

### Videosorveglianza (MG4 Control)
La sorveglianza dell'auto parcheggiata si avvia da **[MG4 Control](https://github.com/SliDeeN/MG4Control)**, l'app di **Paul (SliDeeN)**: *Custode dell'auto › Telecamera di sorveglianza*. Mentre è attiva, Rivela registra le **4 telecamere in sottofondo** (lo schermo resta a MG4 Control), in un video diviso in quattro con data, ora, posizione GPS e il marchio Rivela 360, a pezzi da 5 minuti, nella cartella `MG4-360/surveillance` della chiavetta USB (con «Salvataggio solo su chiavetta USB», attivo di serie, senza chiavetta non registra; se lo spegni, senza chiavetta va nella memoria interna). In Rivela: *Impostazioni › Generali › Videosorveglianza* per accenderla o spegnerla, vedere l'ultima registrazione e aprire i video.

Dalla 2.70 beta 6 si sceglie la **qualità del video** (Bassa, Media, Alta) e i **fotogrammi al secondo** (10, 15, 25), con lo spazio che occupano; Rivela mostra lo spazio libero sulla chiavetta e le ore di registrazione che restano, e quando la chiavetta è piena si ferma (di serie) o **cancella i video più vecchi**, come una dashcam. In prova: **foto delle 4 telecamere sul tuo Telegram** e **diretta sul Wi-Fi di casa** (istruzioni nella [guida](GUIDA.md#foto-su-telegram-e-diretta-videosorveglianza)).

Novità della 2.7.1 beta 1 e beta 3, in *Impostazioni › Videosorveglianza*:
- **Sentinella (prova):** mentre MG4 Control sorveglia l'auto, Rivela guarda la zona intorno all'auto. Se un modello di intelligenza artificiale, che lavora dentro l'autoradio senza internet, riconosce una persona (o un veicolo, se scelto), arriva sul telefono una foto delle 4 telecamere con un riquadro arancione, il lato e l'ora. Gli oggetti fermi (auto parcheggiate, un camper davanti) vengono ignorati: una persona fa partire l'avviso dopo qualche secondo di movimento vero, un veicolo solo quando arriva e si ferma vicino all'auto. Si scelgono la distanza (1, 2 o 3 m), la sensibilità e cosa riconoscere (persone, oppure persone e veicoli); le foto degli avvisi si possono salvare anche sulla chiavetta. Spenta di serie. Il pulsante **«Prova Sentinella»** (solo in P) la attiva per 2 minuti, per controllare che l'avviso arrivi.
- **Rilevamento urti (prova, 2.7.1 beta 3):** durante la sorveglianza l'accelerometro dell'autoradio viene letto 50 volte al secondo. Un colpo sull'auto sopra la soglia manda sul telefono un avviso con la foto delle 4 telecamere e registra il video a fotogrammi pieni per 30 s. Tre livelli (Bassa, Media, Alta), spento di serie. Funziona solo mentre la sorveglianza tiene acceso l'autoradio.
- **Attesa prima degli avvisi (2.7.1 beta 3):** 30 s, 1 min (di serie), 2 o 5 min dall'avvio della sorveglianza, per la Sentinella e per gli urti: il tempo per chiudere l'auto e allontanarsi. Durante l'attesa il video si registra comunque, ma non parte nessun avviso. Il messaggio di avvio sul telefono dice dopo quanto partono gli avvisi.
- **Avvisi sul telefono:** **Telegram** (con il tuo bot) e **[ntfy](https://ntfy.sh)** (app gratuita e open source, senza bot), ognuno con il suo interruttore, più un interruttore generale **«Invio remoto»** (acceso di serie) che spegne tutto l'invio. Si collegano con un **codice QR** sullo schermo dell'auto: il file `telegram.txt` non serve più. Dal telefono si chiedono foto e stato. Con **«Solo con Wi-Fi»** non si usa la rete dell'auto (4G); un contatore mostra i dati usati.
- **Modalità parcheggio** Time-lapse + eventi: senza nessuno intorno si registra 1 fotogramma al secondo (molto meno spazio); quando l'IA vede una persona o un veicolo si torna ai fotogrammi pieni per 30 s. Spenta di serie.
- **Chiavetta da usare:** con più chiavette inserite si sceglie dove salvare foto, video e sorveglianza (*Impostazioni › Generali › Registrazioni*).
- **Dati usati:** una foto di avviso (le 4 telecamere in un'unica immagine) pesa circa **160 KB**: 100 avvisi usano circa 16 MB di dati dell'auto. La dimensione cambia un po' con la scena.

Impostazioni della Sentinella (*Impostazioni › Videosorveglianza*):

![Impostazioni Sentinella: sensori di movimento, rilevamento urti, attesa prima degli avvisi, distanza e cosa riconoscere](immagini/sentinella-impostazioni-it-1.png)

![Impostazioni Sentinella: salva le foto sulla chiavetta, prova Sentinella e avvisi sul telefono](immagini/sentinella-impostazioni-it-2.png)

> [!NOTE]
> La Sentinella è un aiuto, non un antifurto: può non vedere qualcuno (buio, pioggia, angoli ciechi) e può dare qualche avviso inutile.

### Impostazioni
Si aprono dall'**ingranaggio** in basso a sinistra e sono divise in nove schede. Le cose più utili:

- **Apertura e chiusura:** cosa si apre con la retromarcia e le frecce, **Rivela 360 o la 360 di serie**. Da qui si torna alla 360 di serie in qualsiasi momento. Se apri l'app a mano, può restare aperta finché la chiudi tu.
- **Retromarcia** e **Marcia avanti:** linee guida, stile delle linee (Classico o Moderno) e zoom automatico sull'ostacolo, con la distanza a cui parte. Qui ci sono anche le novità in prova (Ripercorri, distanze nei riquadri, passaggi stretti, angolo cieco).
- **Vista 360°** e **Vista 3D:** colore dell'auto e del tetto, cerchi, luci e luminosità del modello 3D. Nella vista dall'alto si possono anche nascondere le ruote disegnate sull'auto (2.7.3 beta).
- **Prove e avanzate:** prove da fermi (retromarcia, sensori, traffico trasversale simulati) e la vista di ogni telecamera, **Originale** o **Panoramica** (dalla 2.7.3 beta 3 anche **Ampia** per quella anteriore).
- **Aggiornamenti:** l'app si aggiorna via rete da questa pagina GitHub; qui si rileggono anche le novità di ogni versione.

Se hai un dubbio su una voce, tocca la **«i»** accanto: una breve animazione spiega cosa fa.

![Impostazioni: apertura e chiusura](immagini/impostazioni-apertura.jpg)
![Impostazioni: retromarcia](immagini/impostazioni-retromarcia.jpg)
![Impostazioni: vista 3D](immagini/impostazioni-vista-3d.jpg)
![Impostazioni: prove e avanzate](immagini/impostazioni-prove-avanzate.jpg)

> [!NOTE]
> Le funzioni segnate **«2.7.3 beta»** ci sono solo sul canale **Beta** (*Impostazioni › Aggiornamenti*). Sono nuove: provale prima con calma, in un posto libero.

## Installare
La guida passo passo, con il ritorno alla 360 di serie, è in [**GUIDA.md**](GUIDA.md). In breve:
1. Scarica l'APK della **versione consigliata** dalla pagina [**Release**](https://github.com/andneg7/rivela360-mg4/releases/latest) (sezione *Assets*). Le beta più nuove sono nella cartella [`releases/`](releases/).
2. Copialo su una chiavetta USB, aprilo dal gestore file dell'auto e tocca *Installa*.
3. Alla prima apertura, da fermo in P, leggi e accetta le avvertenze. Fai una prima prova da fermo prima di usarla in manovra.

> [!NOTE]
> **Dopo l'accensione dell'auto aspetta che l'infotainment abbia finito di avviarsi.** Rivela 360 è disponibile solo a avvio completato. Nel frattempo, in retromarcia, c'è la retrocamera rapida di serie (fast RVC), che è indipendente da Android e funziona anche durante l'avvio.

## Tornare alla 360 di serie
Prima di disinstallare l'app o di fare un aggiornamento firmware MG: *Impostazioni › Retromarcia e frecce aprono › La 360 di serie*. Tutti i dettagli sono nella [guida](GUIDA.md#tornare-alla-360-di-serie).

## Come funziona la vista 3D
La proiezione delle telecamere sulla «ciotola», le distorsioni e i limiti delle 4 camere sono spiegati in [**PROIEZIONE-3D.md**](PROIEZIONE-3D.md).

## Note tecniche
Come sono fatte le telecamere, il firmware, la 360 di serie, la retrocamera rapida e i dati dell'auto, con quello che abbiamo verificato in auto: [**NOTE-TECNICHE.md**](NOTE-TECNICHE.md).

## Beta testing
Vuoi aiutare a provarla? Le istruzioni, con l'elenco delle prove e il modulo per il risultato, sono in [**BETATEST.md**](BETATEST.md).

## Comunità
Domande, consigli e novità dagli altri possessori: entra nel gruppo Telegram **[Rivela 360 MG4 - Official Group](https://t.me/+nQKWF_vDu9A3ZDZk)**.

## Segnalare un problema
Impostazioni › *Prove e avanzate* › Diagnosi › *Salva e invia i log di diagnosi*: il file viene salvato in `Download/MG4-360-log`. Apri una [segnalazione (Issue) su GitHub](https://github.com/andneg7/rivela360-mg4/issues/new) e allega il file, indicando modello e anno dell'auto, firmware, versione dell'app e cosa stavi facendo. Le Issue sono pubbliche: niente dati personali.

## Aggiornamenti
L'app controlla gli aggiornamenti da questa repository (Impostazioni › Aggiornamenti). L'elenco delle versioni è in [`releases/`](releases/). I canali sono due: **Stabile** (predefinito) e **Beta**, che riceve per prima le versioni di prova. Dopo ogni aggiornamento l'app mostra una volta la finestra **Novità** con cosa è cambiato (si rilegge in Impostazioni › Aggiornamenti).

## Freeware e donazioni
**Rivela 360 è freeware**: si scarica e si usa gratis, senza pubblicità, senza funzioni a pagamento e senza registrazione. Non è open source (il codice non è pubblicato).
Se ti è utile e vuoi sostenere il lavoro, puoi **offrirmi un caffè** su Ko-fi (o con PayPal): è una donazione libera e facoltativa. Non dà diritto a nulla in più: nessuna funzione extra, nessun supporto garantito, nessuna priorità.
Dalla 2.70 beta 5 il riquadro «Offrimi un caffè» è anche nell'app (finestra delle novità e Impostazioni › Aggiornamenti), con un codice QR da inquadrare con il telefono.

<p align="center"><a href="https://ko-fi.com/rivela360"><img alt="Offrimi un caffè su Ko-fi" src="https://img.shields.io/badge/☕%20Offrimi%20un%20caffè-Ko--fi-ff5e5b?logo=kofi&logoColor=white&style=for-the-badge"></a> <a href="https://www.paypal.me/anegri18"><img alt="Dona con PayPal" src="https://img.shields.io/badge/Dona-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge"></a></p>

## Licenza e crediti
Testo completo delle condizioni: [**LICENSE**](LICENSE).

- **Rivela 360** è gratuita per uso personale e non commerciale. Il codice non è pubblicato. Non è consentito venderla né distribuirla a pagamento.
- **Modello 3D dell'auto**: «[2025 MG MG4 (GLB)(mgmotor.com.mx)](https://sketchfab.com/3d-models/2025-mg-mg4-glbmgmotorcommx-ee2e3b0e1a7b481cb2c08e6fc6d2ed9e)» di **MattDoesBlender** (Sketchfab), licenza [**CC BY-NC-SA 4.0**](https://creativecommons.org/licenses/by-nc-sa/4.0/). I file `car3d-pub-*.bin` sono versioni **modificate**: semplificate (da circa 1,1 milioni a circa 430.000–550.000 triangoli), divise in gruppi e riordinate per la scheda grafica, con la carrozzeria ricolorata, gli interni tolti e i loghi del costruttore e le targhe rimossi. I cerchi X-Power sono quelli del modello, con le pinze dei freni colorate; per Luxury/Trophy 18″ e Luxury MY22 17″ il cerchio è un'immagine applicata sul disco, con il coprimozzo senza logo e gomme in proporzione. Anche le immagini dell'auto vista dall'alto usate dall'app sono ricavate da questo modello. Sono distribuite con la stessa licenza: solo uso non commerciale, con questa attribuzione.
- **Vista ruote**: idea da [MG4-360-Camera-App](https://github.com/jamakr4/MG4-360-Camera-App) di **jamakr4**, con il suo permesso. Il codice è nostro. Anche la collaborazione tra le due app sulle telecamere (Release/Resume) è nata con lui.
- **Videosorveglianza**: avvio e arresto della registrazione da [MG4 Control](https://github.com/SliDeeN/MG4Control) di **Paul (SliDeeN)**, con i comandi che ha descritto per le app fotocamera compatibili. Il codice di Rivela è nostro.
- **Sentinella**: riconoscimento con [TensorFlow Lite](https://www.tensorflow.org/lite) e i modelli EfficientDet-Lite2 (MediaPipe) e SSD MobileNet v1, addestrati su COCO, tutti con licenza Apache 2.0. Codici QR con [QR Code generator](https://www.nayuki.io/page/qr-code-generator-library) di Nayuki (MIT).
- **Caratteri**: Exo 2, Chakra Petch e Orbitron, con licenza SIL Open Font License 1.1.
- L'app non contiene né usa immagini o testi dell'app di serie: auto vista dall'alto, icone e avvisi sono disegnati da noi. Legge dall'auto solo i dati che servono a funzionare (telecamere, marcia, sterzo, sensori, calibrazione).
- MG, MG4 e SAIC sono marchi dei rispettivi proprietari, citati solo per indicare la compatibilità.

## Uso dell'intelligenza artificiale
Parti del codice, della documentazione e della grafica di Rivela 360 sono state sviluppate con l'aiuto dell'intelligenza artificiale (**Claude** di Anthropic). Le scelte, le prove in auto e la responsabilità del progetto restano dello sviluppatore.
