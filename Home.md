Welcome to the TestCrud wiki!
# Documentazione
***
## READ
**POST**	/api/product/read.php

Restituisce tutti gli utenti del database

***
## CREATE
**POST**	/api/product/create.php
`

	{
		"username": "…",
		"nome": "…",
		"cognome": "…",
		"email": "…"
	}

`
Permette la creazione di un nuovo utente. Dati necessari saranno username, nome, cognome ed email.

***
## READ ONE
**GET**	/api/product/read_one.php?id={$ID}

Permette l'estrazione di un determinato utente conoscendo già l'ID corrispondente.

***
## UPDATE

**POST**	/api/product/update.php
`

	{
		“id”: $ID,
		“username”: “…”,
		“nome” : “…”,
		“cognome”: “…”,
		“email”: “…”
	}

`
Permette l'aggiornamento dell'utente a partire dal suo ID.

***
## DELETE
**POST**	/api/product/delete.php
`

	{
		“id”: $ID
	}

`
Permette la cancellazione di una risorsa specificando il suo ID.

***
## SEARCH
**GET**	/api/product/search.php?s=Luca

Permette una ricerca generica in tutti i campi della tabella utente di una determinata stringa.