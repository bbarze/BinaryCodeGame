# 🎱 BinaryCodeGame

Un piccolo gioco educativo per imparare a **contare in binario**, scritto in un unico file HTML con CSS e JavaScript puro, senza dipendenze.

## Come si gioca

In alto c'è un contenitore con **16 palline mescolate**, ognuna con un numero da **0 a 15**. Un imbuto le porta all'ingresso di un percorso a canali che si biforca quattro volte e termina in **16 caselle numerate da 0 a 15**.

1. Guarda il numero della prossima pallina (quella con il bordo arancione).
2. Imposta le **4 leve** sul lato sinistro per far arrivare la pallina nella casella giusta.
3. Premi **▶ Lascia scendere la pallina**.
4. Se la pallina finisce nella casella con il suo stesso numero guadagni **1 punto**, altrimenti **0**.
5. Dopo la sedicesima pallina vedi il punteggio finale su 16.

Il pulsante **↺ Reset** azzera i punti, svuota il registro delle prove, rimescola le palline e le rimette tutte nel contenitore. Le leve restano come le hai lasciate.

## La logica binaria

Ogni leva comanda tutte le **porte scorrevoli** di un livello del percorso. Una porta è una barra orizzontale che chiude o la strada di sinistra o quella di destra.

- Leva a **sinistra** = bit `0` (si chiude la strada di destra)
- Leva a **destra** = bit `1` (si chiude la strada di sinistra)

Le leve sono numerate come gli esponenti delle potenze di 2, dall'alto verso il basso:

| Leva | Peso |
|------|------|
| Leva 3 | 2³ = 8 |
| Leva 2 | 2² = 4 |
| Leva 1 | 2¹ = 2 |
| Leva 0 | 2⁰ = 1 |

La casella di arrivo è la somma dei pesi delle leve a destra. Per esempio, per far arrivare la pallina 11 (`1011`) servono le leve 3, 1 e 0 a destra e la leva 2 a sinistra.

Le caselle sono colorate a gruppi di quattro (0–3, 4–7, 8–11, 12–15).

## Difficoltà progressiva

Aiuti e informazioni cambiano durante la partita:

| Palline | Cosa cambia |
|---------|-------------|
| 1–5 | Sotto la tavola compare il numero binario delle leve e la casella di arrivo è evidenziata |
| 6–7 | Il numero binario non c'è più, restano visibili i pesi delle leve |
| dalla 8ª in poi | Le leve mostrano solo "Leva n", senza il peso |
| 12–16 | Un pannello copre il percorso e la pallina non si vede mentre scende: bisogna ragionare solo in binario |

Alla fine della partita il pannello viene tolto, così puoi rivedere il percorso.

## Come eseguirlo

Non serve installare nulla. Scarica il file e aprilo in un browser

## Dettagli tecnici

- Grafica in **SVG** generata da JavaScript, senza librerie esterne.
- I canali sono curve di Bézier; la pallina si muove campionando il percorso con `requestAnimationFrame`.
- Le porte scorrevoli sono posizionate allo spigolo inferiore di ogni bivio, calcolato in base alla distanza tra i due canali.
- Tema chiaro e scuro automatico tramite `prefers-color-scheme`.
- Layout adattabile a schermi piccoli.
