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

## Header.php

## Chatbox.php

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

## Includes > Header.php

## Includes > Db_connect.php

## Includes > Functions.php

## Js > Chatbot.js

## Js > Validate.js