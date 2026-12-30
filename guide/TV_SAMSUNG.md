# Installare CineFresh su una TV Samsung

> [!IMPORTANT]
> **Solo per TV Samsung con Tizen 6 o successivo.** Non funziona su Android TV, Google TV, Fire TV e LG.

Samsung accetta app fuori dal suo negozio solo se firmate per una TV precisa, con l'account di chi la usa. Per questo la prima volta servono un po' di pazienza e un PC. Poi, per gli aggiornamenti, basta un pulsante in CineFresh.

**Servono:** PC e TV nella stessa rete, un account Samsung, il file `CineFresh_TV_Samsung_Tizen_….zip`.

## 1. Tizen Studio sul PC
1. Installalo seguendo la [guida di Samsung](https://developer.samsung.com/smarttv/develop/getting-started/setting-up-sdk/installing-tv-sdk.html), nella cartella proposta (`C:\tizen-studio`).
2. Apri **Package Manager** › **Extension SDK** e installa **Samsung Certificate Extension** (2.0.73 o successiva) e **TV Extensions**.

## 2. Modalità sviluppatore sulla TV
1. Sul PC apri il Prompt dei comandi, scrivi `ipconfig` e segna l'«Indirizzo IPv4».
2. Sulla TV apri **App**, poi le impostazioni delle app, e premi **1 2 3 4 5**.
3. Metti **Developer mode** su **On**, scrivi l'indirizzo del PC e conferma.
4. Tieni premuto il tasto di accensione finché la TV si riavvia.

## 3. Certificato (una volta sola)
1. Trova l'indirizzo della TV: **Impostazioni › Connessione › Rete › Stato della rete › Impostazioni IP**.
2. In Tizen Studio apri **Tools › Device Manager**, aggiungi la TV con il suo indirizzo e la porta `26101`, e collegala.
3. Apri **Tools › Certificate Manager**, premi **+**, scegli **Samsung** e poi **TV**.
4. Chiama il profilo `MyCinema`: è il nome che il programma cerca, rimasto dal vecchio nome.
5. Crea i due certificati accedendo con il tuo account Samsung.

Conserva una copia dei certificati e della password: con un certificato diverso la TV non accetta gli aggiornamenti.

## 4. Installazione
1. Estrai tutto lo zip in una cartella.
2. Fai doppio clic su `INSTALLA.cmd` e scrivi l'indirizzo della TV.

## 5. Collegamento
1. Sul PC accendi l'uso dagli altri dispositivi in **Impostazioni › Telefono e TV**.
2. Apri CineFresh sulla TV: trova il PC da sola e mostra un codice.
3. Se sul PC compare lo stesso codice, premi **Consenti**.
