# Questionario unico

Pagina pubblica: **https://davidemcb.github.io/che-postura/questionario-unico/**

Un solo questionario per tutto il percorso: la parte posturale e clinica serve a Davide per la valutazione, la parte su stile di vita e allenamento serve a Morena per costruire il programma. Il cliente preme "Invia su WhatsApp" e le risposte arrivano tutte a Davide, che gira a Morena quello che le serve. Il sito non salva nulla.

È il solo questionario di Che Postura!: tutti i link del sito (menu, pulsante "Compila il questionario", blog, piè di pagina) puntano qui. Il vecchio indirizzo `questionario/` (il questionario di Morena) è rimasto online solo come rimando automatico a questa pagina, così i link e i QR già distribuiti continuano a funzionare.

Il questionario di Davide per Kinesiologia Studio è un'altra pagina, separata: https://davidemcb.github.io/kinesiologia-studio/questionario/

## Cambiare le domande (senza programmare)

Le domande stanno nel file **`domande.txt`** di questa cartella. Per modificarle:

1. Apri https://github.com/davidemcb/che-postura/edit/main/questionario-unico/domande.txt (serve un account GitHub con accesso al progetto).
2. Modifica il testo come in un blocco note.
3. In alto a destra premi **Commit changes**, poi ancora **Commit changes** nella finestra che si apre.
4. Dopo 1-2 minuti la pagina online è aggiornata.

### Regole del file

- Le righe che iniziano con `#` sono appunti e non si vedono.
- Una sezione inizia con `== Titolo`. Una riga sotto che inizia con `>` è la frase di spiegazione.
- Ogni domanda sta su una riga: `Domanda | tipo | dettagli`
  - tipi: `testo` (una riga), `testo lungo` (più righe), `una scelta`, `più scelte`
  - per le scelte, nei dettagli vanno le voci separate da virgola
  - per i testi, nei dettagli si può mettere un esempio in grigio (facoltativo)
  - un `*` alla fine della domanda la rende obbligatoria
- In alto: `titolo =`, `intro =` e `destinatario = Nome | numero WhatsApp` (il primo destinatario è quello predefinito). Nell'`intro`, `{nome}` viene sostituito dal nome del destinatario.

Se una riga è scritta male, la pagina la ignora e mostra il resto.

## Privacy

Le risposte contengono dati sulla salute: il cliente deve spuntare la casella di consenso prima dell'invio, e il testo del consenso rimanda a `privacy.html`. Se cambia chi riceve le risposte (il `destinatario`), va aggiornata anche l'informativa, che oggi dice che arrivano a Davide e che Morena riceve da lui la parte su movimento e allenamento.
