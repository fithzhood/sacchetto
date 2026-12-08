# DESIGN.md — Sacchetto (prototipo)

## Soggetto e persone
Per Luca, sul Galaxy A25 in verticale, un pollice, nei ritagli di tempo.
Una partita di 30 piani dura circa un'ora e si può lasciare a metà (si salva a ogni mossa).
Deve sentire il sacchetto come una cosa sua: ogni piano lo mette alla prova.

## Regole (verificate dai banchi in `Documenti\app\sacchetto-test`)
- Plancia 4x4. A ogni mossa nasce una tessera **pescata dal sacchetto** (senza
  reinserimento; vuoto → si riempie e si rimescola).
- I punti vengono solo dalle fusioni (vale la tessera che nasce) e dalle pietre che si sbloccano.
- Sacchetto iniziale (v3, scelta di Luca): un 8, quattro 4, dieci 2.
- **Un solo obiettivo** (v3), chiamato "Obiettivo": 420+15·i punti in 50 mosse, più 40 dopo ogni boss
  (v8: 30 piani, boss ai piani 3, 6, 9… 30; piano 30 = 1215 punti). Tarata a occhio
  con un bot avido in JS (8/12/2026): col sacchetto nuovo fa p10 408, mediana 456, p90 496;
  col vecchio sacchetto p10 308, mediana 400. Niente più scelta del piano.
- Fra un piano e l'altro: tre carte (dal piano 2) e il mercato.
- Carte gratis (v7): tre carte che **aggiungono una tessera** al sacchetto, pescate con pesi
  (2: 1, 4: 4, 8: 1,5, jolly: 1, pietra: 1,2, tessera già sigillata: 1,5). Il Togli è al mercato.
- **Pietra** (v3): dopo 8 mosse diventa un 8 e dà 8 punti, 1 moneta, 10 di energia (`CONFIG.pietraPremio`).
  **v10**: il premio cresce dentro il piano, la n-esima pietra sbloccata dà n volte tanto (8, 16, 24… punti);
  il conto riparte a ogni piano. Il premio sale dalla casella come numero dorato.
- **Tessere gratis che salgono** (v13): se nel sacchetto i valori più bassi sono finiti, le tessere gratis
  (anche sigillate) salgono di tanti livelli quanti sono i valori spariti: senza 2, il 2 diventa 4, il 4 diventa 8,
  l'8 diventa 16; senza 2 né 4, due livelli; fino a 128. Jolly e pietra non cambiano. Codici delle basi alte:
  x = 16, y = 32, z = 64, w = 128 (un carattere, come le altre). Una riga dorata nella tappa lo dice.
- **Avvio del piano** (v11): delle due tessere iniziali almeno una non è una pietra, se il sacchetto ne ha.
  Plancia senza mosse = Game Over subito, anche all'avvio, anche con Martello o Indietro pronti (v12, scelta di Luca).
- **Monete e globi** (v2): ogni tanto compaiono su una casella vuota e restano 3 mosse; si
  prendono solo se una mossa fa **finire** una tessera su quella casella. Le tessere nuove non
  nascono sopra di loro. Le monete pagano il mercato, i globi riempiono l'energia (max 100).
- **Sigilli** (v3) su **qualunque** tessera del sacchetto (2, 4, 8, jolly, pietra), uno per
  tessera: chi lo compra sceglie fra tre tessere a caso del sacchetto (come Balatro). Sulla
  plancia **restano sulla tessera nata dalla fusione**: rosso = punti doppi; oro = 1 moneta a
  fusione; blu = 6 di energia a fusione. **Al rimescolo dentro il piano la tessera torna nel
  sacchetto senza sigillo; al piano dopo lo ritrova.** Mettere un sigillo su una tessera che hai
  si fa solo al mercato ed è caro (rosso 14, oro 10, blu 10).
- **Mosse speciali** (v2): al massimo 3, si comprano al mercato, costano energia (le deboli
  poco, le forti molto). Non contano come mossa e non fanno nascere tessere.
- **Mercato** (v7): nel bivio, dal piano 2: una mossa speciale, due amuleti, un sigillo, il Togli
  (4 monete, si sceglie la tessera). **Rinnova** rifà le offerte (non il Togli): costa 2, +1 a ogni
  uso, torna a 2 al mercato dopo. Monete ed energia restano da un piano all'altro.
- **Amuleti** (v7, le passive alla Balatro; "jolly" è già la tessera 8|16): al massimo 3, elenco in
  `AMULETI` (Ingordo, Catena, Angolo, Scorta, Salvadanaio, Fortuna, Pazienza, Scalpellino,
  Risparmio, Sconto, Dinamo).
- **Boss** (v8) ogni 3 piani; si rivede un boss solo dopo averli visti tutti: Ingombro (tessera bianca indistruttibile),
  Fulmine (casella accesa che distrugge alla mossa dopo; poi una mossa di pausa), Carestia (niente
  monete né globi), Labirinto (2 muri al centro), Gelo (ogni 5 mosse una tessera gela 3 mosse),
  Silenzio (niente mosse speciali), Valanga (due tessere a mossa), Specchio (destra/sinistra
  invertite). **v10, altri 5 (13 in tutto, così nei 10 boss di una partita nessuno si ripete; estratti a
  caso fra quelli non visti):** Nebbia (sacchetto nascosto), Ruggine (ogni 10 mosse la tessera più alta
  si dimezza), Gabbia (due angoli opposti murati), Vortice (ogni 10 mosse la plancia ruota in senso
  orario, monete comprese), Pedaggio (mossa senza fusioni = −1 moneta). I boss a tempo (Gelo, Ruggine,
  Vortice) mostrano nella riga in gioco un tondo con le mosse che mancano, rosso acceso all'ultima.
  Stessa quota dei piani normali: non tarata.

## Colori (ruoli)
- Ardesia #15171B — fondo
- Feltro #22252C — plancia; casella vuota #2B2F37
- Rampa delle tessere, dal freddo al caldo, perché il valore si legga dal colore:
  2 #9FB4C7 · 4 #7FA7A0 · 8 #8DB255 · 16 #D4B33F · 32 #E08A3C · 64 #D2543F · 128 #A8336B · 256+ #5B3F9E
- Pietra #5A5D63 (grigia, numero = mosse che mancano)
- Sigilli, dischi nell'angolo della tessera: rosso #C8282E, oro #E8B923, blu #3A7BD5
- Moneta #E8B923 (disco dorato col valore); Energia #49C6FF (globo, barra e slot pronti)
- Blu #5B8CFF — azione primaria (bottoni, scelta selezionata)
- Boss: rosso spento #7A2A2E (cornice), #F07B7F (nome), casella accesa #5A1E22 + #E0484E
- Amuleti: viola #2C2640 / #D9CCFF (pillole e icona); tessera bianca #F2F3F5; gelo #9FE3FF

## Tipografia
Carattere di sistema (Roboto sul telefono). Tessere in grassetto pesante con cifre
tabulari; il corpo si adatta alla casella e alla scala dei caratteri del telefono (1,3).

## Un dettaglio caratterizzante
Sotto la plancia si vede cosa resta nel sacchetto prima del rimescolo: il giocatore conta
le pescate come si contano le carte.

## Glossario
partita (mai "run"), piano, mossa, quota, sacchetto, tessera, pietra, jolly, sigillo
rosso / d'oro / blu, carta, rimescolo, moneta, globo, energia, mossa speciale, mercato,
Rinnova, amuleto, obiettivo. Termini di genere in inglese: Game Over, Boss.

## Tono per momento
Piano superato: "Piano superato" + il dato. Sconfitta: "Game Over" + quanto mancava.
Input rifiutato (mossa che non sposta niente): la plancia trema, nessun testo.

## Stati
Titolo (con "Continua la partita" se c'è un salvataggio), bivio, piano, piano superato,
Game Over, partita vinta.

**Il bivio sono tre tappe in fila** (v9), una schermata ciascuna, ognuna con un compito e un solo
pulsante principale (largo, a destra; il secondario è stretto, a sinistra):
1. **Tessera gratis**: niente monete a schermo, perché qui non si spende. Tre tessere grandi, il
   nome breve sotto, l'effetto intero nel riquadro sotto quando ne tocchi una; sotto, il sacchetto
   con la tessera già dentro. "Salta" / "Aggiungi la tessera".
2. **Mercato**: le monete in alto a destra. Righe da bottega (icona, nome e effetto, prezzo in una
   pillola dorata); se le monete non bastano la riga si spegne e la pillola diventa grigia.
   Sezioni: Mosse speciali, Amuleti, Per il sacchetto, poi Rinnova, poi "Cosa hai" con Scarta.
3. **Prossimo piano**: l'obiettivo è il numero più grande della schermata; il boss in una scheda
   rossa scura (la stessa della riga in gioco); sacchetto e dotazione. "Mercato" per tornare
   indietro / "Entra nel piano N".
La tessera gratis si sceglie una volta sola: tornando dal piano al mercato non riappare.
La finestra di scelta della tessera (sigillo, Togli) si apre sopra il mercato.
In gioco la fila delle mosse speciali compare solo dalla prima mossa comprata.

## Default
Nessuna carta preselezionata; il primo piano offerto non è preselezionato.

## Presentazione
Titolo che insegna l'input ("Scorri sulla plancia"). Tessere che scivolano (110 ms),
fusione che pulsa, tessera nuova che cresce. Nessun suono (regola della casa: tutto
spento di serie). `prefers-reduced-motion` toglie le animazioni.

**Icone** (v10): disegnate a tratto in SVG 24×24 (`ICONE` in `sacchetto.js`), una per mossa, amuleto e
boss. La forma dice la famiglia: amuleti in medaglie tonde viola, mosse speciali in tasti quadrati
blu-energia, boss in quadrati rossi. Il costo in energia è una pillola azzurra con il fulmine, il prezzo
in monete una pillola dorata: mai confonderli.
**Mercato con i posti pieni**: l'effetto resta leggibile, sotto compare in ambra "Hai già 3 …: scartane
uno in fondo" e il prezzo diventa grigio.
**Monete sulla plancia**: bordo zigrinato, cerchio inciso, spessore sotto; ogni tanto girano su se stesse
e un riflesso le attraversa. **Globi**: plasma che vortica dentro, scintille e un arco elettrico che
gli corrono intorno, alone che pulsa. Intorno a entrambi un anello a spicchi dice quante mosse restano;
all'ultima mossa lampeggiano. In gioco, toccare un amuleto ne mostra l'effetto per 3 secondi.
