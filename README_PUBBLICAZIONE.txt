INVITO GIULIA & ALESSANDRO — PACCHETTO FINALE CONFIGURATO
==========================================================

STATO COMPLETATO
- Progetto Supabase collegato.
- Tabella RSVP e regole di sicurezza create.
- Utente amministratore creato.
- Modulo RSVP e pannello admin pronti.

PUBBLICAZIONE SU GITHUB PAGES
1. Apri GitHub e crea un nuovo repository pubblico, ad esempio:
   invito-matrimonio
2. Apri lo ZIP e carica nella radice del repository TUTTI i file contenuti.
   Non caricare lo ZIP come unico file.
3. Nel repository vai su Settings > Pages.
4. In Source scegli Deploy from a branch.
5. Seleziona branch main e cartella /(root), quindi Save.
6. Attendi che GitHub mostri il link pubblico.

LINK
- Invito: https://NOME-UTENTE.github.io/NOME-REPOSITORY/
- Pannello: https://NOME-UTENTE.github.io/NOME-REPOSITORY/admin.html

CONTROLLO FINALE
- Apri il link dell'invito e invia una risposta di prova.
- Apri /admin.html e accedi con l'utente creato in Supabase.
- Verifica che la risposta compaia correttamente.
- Prova l'esportazione CSV.
- Elimina la risposta di prova.

SICUREZZA
La chiave pubblicabile contenuta in config.js può stare nel sito.
Non inserire mai service_role key, password del database o password admin nei file pubblici.
