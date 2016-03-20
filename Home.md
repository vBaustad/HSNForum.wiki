# Eksamensoppgave i Web og databaser
En webapplikasjon skrevet med HTML/PHP/Javascript/CSS med bruk av MYSQL

## Forum for HSN studenter
Litt om applikasjonen

### 

### Struktur
*  ***Index.php*** Inneholder standard ___head links___, en liten snutt jQuery, og resten av hovedskjelettet. <br>
*  ***Chatbox.php*** Er en del av Header.php. Chatbox.php er ikke kodet ferdig enda.<br>
*  ***Registrer.php*** Tar seg av registrering i PHP med MYSQL kode.<br>
*  ***Login.php*** Tar seg av innlogging i PHP og MYSQL kode ___Ikke kodet ferdig.___<br>
*  ***Bekreftbruker.php*** Brukes for å aktivere bruker etter registrering i PHP.<br><br>
*  ***Includes/Header.php*** Tar seg av logo, chatbox og html-struktur for registrering og innlogging.<br>
*  ***Includes/Header.php*** ___Ikke kodet ferdig enda___<br>
*  ***Includes/db_connect.php*** Kobler appen til databasen.<br>
* ***Includes/functions*** Appens diverse funksjoner. Bruker til blant annet å validere skjemaer. <br><br>
* ***js/chatbox.js*** Text<br>
* ***js/validate.js*** Text<br>

### Font Awesome
Litt om dette og hva den gjør...

## Chatbox.php
### Inkluderte Filer

### Mål

### Teknisk Beskrivelse

## Registrer.php
### Inkluderte filer
* includes/functions.php
* includes/db_connect.php
* index.php
* includes/header.php

### Mål
Hente informasjon fra header.php, validere informasjonen på PHP nivå og sende informasjonen (hvis den er godkjent) videre til databasen. Skal også kunne gi konkrete feilmeldinger hvis noe skulle gå galt i prosessen. 

### Teknisk Beskrivelse
Valideringen blir gjort med bruk av funksjonen preg_match og regex. 
Funksjoner blir opprettet til å validere de forskjellige entries vi forventer (navn, epost, passord)
``````````````````function valNavn($verdi) { return preg_match("/^[a-zA-Z]+$/", $verdi); }``````````````````

Informasjon blir hentet inn med bruk av mysqli_real_escape_string, og deretter validerer vi en etter en. Skulle en feile, vil ikke PHP skriptet fortsette, og en feilmelding vil vises med bruk av jQuery's funksjon show().

Skulle en feil oppstå etter bruker har sendt inn informasjon og valideringen er OK, vil en feilmelding bli produsert i ett nytt vindu. Feilmeldingen ber bruker om å prøve igjen og det følger også med en feilkode (1-4).
Dette er de mulige feilkodene:<br>
``````````````````    -- Feilkoder --``````````````````<br>
``````````````````    1: Eposten ble ikke sendt - Mest sansynlig feil på klient side.``````````````````<br>
``````````````````    2: Informasjon ble ikke sendt ordentlig til funksjonen send_email``````````````````<br>
``````````````````    3: Klarte ikke legge til bruker i tabellen "bekreft"``````````````````<br>
``````````````````    4: Klarte ikke legge til bruker i tabellen "bruker"``````````````````<br>

## Login.php

## Bekreftbruker.php
### Inkluderte Filer
* includes/db_connect.php
* includes/functions.php
* index.php

### Mål
Ta imot en link som bruker fikk tilsendt på epost for å aktivere brukerkonto. 

### Teknisk Beskrivelse
PHP skriptet sjekker først om $_GET epost og nøkkel er tom. Hvis dette er tilfelle blir hendelsen avbrutt.
Skulle skriptet finne noe informasjon fra $_GET, blir neste steg å verifisere dataene. Eposten og nøkkelen blir først oversatt via mysqli_real_escape_string. 

Vi kjører dataene gjennom en query og sjekker om vi fikk noe resultat. Får vi èn rad som svar er alt i orden og vi kan fortsette. Vi kjører to queries til. En for å oppdatere brukeren med bruker_aktiv 1 i tabellen "bruker", og en til for å slette brukeren i tabellen "bekreft". 

Går disse spørringene gjennom uten problemer blir ett vindu med en bekreftelse vist. Den vises med bruk av jQuery's funksjon show(). Skulle det oppstå en feil, blir bruker bedt om å prøve igjen, eller kontakte administrator.

## Includes > Header.php

## Includes > Db_connect.php

## Includes > Functions.php

## Js > Chatbot.js

## Js > Validate.js