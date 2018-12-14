Welcome to the TestCrud wiki!
# Documentazione
***
## READ
**POST**	/api/product/read.php

Restituisce tutti gli utenti del database
* Succes Response

   Status: 200

   Return: $users_arr array di tutti gli utenti.

* Error Response
   
   Status: 404
   
   Return: array("message" => "No users found.").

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

* Succes Response

   Status: 201

   Return: array("message" => "User was created.").

* Unavailable Response

   Status: 503

   Return: array("message" => "Unable to create user.") 

* Error Response
   
   Status: 400
   
   Return: array("message" => "Unable to create user. Data is incomplete.").

***
## READ ONE
**GET**	/api/product/read_one.php?id={$ID}

Permette l'estrazione di un determinato utente conoscendo già l'ID corrispondente.

* Succes Response

   Status: 200

   Return: $user_arr l'array con i dati dell'utente richiesto.

* Error Response
   
   Status: 400
   
   Return: array("message" => "User dose not exist.").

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

* Succes Response

   Status: 200

   Return: array("message" => "User was updated.").

* Unavailable Response

   Status: 503

   Return: array("message" => "Unable to update user.") 

***
## DELETE
**POST**	/api/product/delete.php
`

	{
		“id”: $ID
	}

`
Permette la cancellazione di una risorsa specificando il suo ID.

* Succes Response

   Status: 200

   Return: array("message" => "User was deleted.").

* Error Response
   
   Status: 503
   
   Return: array("message" => "Unable to delete user.").

***
## SEARCH
**GET**	/api/product/search.php?s=Luca

Permette una ricerca generica in tutti i campi della tabella utente di una determinata stringa.

* Succes Response

   Status: 200

   Return: $users_arr array degli utenti trovati con il sovracitato metodo di ricerca.

* Error Response
   
   Status: 400
   
   Return: array("message" => "No users found.").