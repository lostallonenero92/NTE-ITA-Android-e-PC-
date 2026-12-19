[GUIDA] Come installare la traduzione italiana di Neverness to Everness (NTE) su Android!!

Ciao a tutti! Dopo diversi tentativi sono riuscito a far funzionare la traduzione italiana completa anche sulla versione Android di Neverness to Everness, senza bisogno di root o PC, combinando i file di struttura di HeroesBlack con il pacchetto aggiornato alla v1.5 di Sici29.

Ecco la procedura completa per chiunque voglia giocare in italiano su smartphone/tablet:

1. Dove scaricare i file necessari

Per far funzionare la mod su Android servono 3 file specifici (tutti appartenenti al chunk 999). Potete scaricarli gratuitamente dalle rispettive pagine GitHub degli autori:

• Dalla repository GitHub di HeroesBlack (https://github.com/HeroesBlack/nte-IT):

	• pakchunk999-Windows_999_P.ucas
	• pakchunk999-Windows_999_P.utoc

(Nota: qualsiasi file (.ucas) e (.utoc) presente nella cartella del gioco funziona, basta fare una copia di ognuno e rinominarlo in: (pakchunk999-Windows_999_P.ucas)(pakchunk999-Windows_999_P.utoc))

• Dalla repository GitHub di Sici29 (https://github.com/Sici29/NTE-Italian-Translation, cartella payload della release v1.5):

	• pakchunk999-Windows_999_P.pak (sostituisce eventuale .pak più vecchio con la versione aggiornata a tutte le 121.528 stringhe tradotte)

Pacchetto unico zip: https://drive.google.com/file/d/1GqL4KlNdhpGkrJpXr9YqZWPFunJxc9st/view

2. App richieste su Android

• Shizuku e ZArchiver (entrambi gratuiti sul Play Store), indispensabili per accedere alla cartella protetta Android/data su Android 13, 14, 15+.

3. Procedura di installazione

1. Sblocca l'accesso ad Android/data:
	• Avvia Shizuku tramite il Debug Wireless dalle Opzioni sviluppatore del telefono.
	• Apri ZArchiver, vai in Impostazioni -> Root -> Tipo di accesso Root e imposta Shizuku.

Su PC si ha l'accesso alla cartella data di android e non c'è bisogno di utilizzare shizuku e ZArchiver!

2. Vai nella cartella delle patch del gioco:
	• Apri il percorso:
Memoria interna/Android/data/com.hottagames.nte/files/HT/Content/PatchPaks/

3. Inserisci tutti e 3 i file:
	• Copia i 2 file di HeroesBlack (.ucas, .utoc) insieme al file pakchunk999-Windows_999_P.pak (v1.5) di Sici29 direttamente dentro PatchPaks, 

si possono anche rinominare:

pakchunk999-Android_ASTC_999_P.pak pakchunk999-Android_ASTC_999_P.ucas pakchunk999-Android_ASTC_999_P.utoc

4. Avvia il gioco:
	• Chiudi completamente Neverness to Everness se era rimasto aperto in background e riavvialo.
	• Assicurati che nelle impostazioni interne del gioco la lingua sia impostata su English (su cui la mod va a sovrascriversi).

Crediti e avvertenze

• Crediti: Un enorme grazie a Sici29 per la traduzione completa aggiornata alla v1.5 e a HeroesBlack per i file IoStore/firma indispensabili per il montaggio su mobile.

• Aggiornamenti: Conservate una copia di backup di questi 3 file su una cartella separata, nel caso in cui una futura patch ufficiale del gioco ripulisca PatchPaks.

• Disclaimer: Trattandosi di una modifica ai file locali di un gioco online, usatela a vostra discrezione.

Buon divertimento a Hethereau in italiano!