# Technical Journal

Il sito Django dove tengo le note tecniche e, soprattutto, le decisioni: che cosa ho scelto, che cosa mi farebbe cambiare idea e com'è andata a finire.

*In English: a Django site for engineering notes and design decisions. For each decision you write what would change your mind and, later on, how it turned out.*

Le note si scrivono in Markdown, restano in bozza finché vuoi e possono uscire a una data stabilita. Chi legge trova l'indice, la ricerca, gli argomenti, il tema scuro e il feed RSS; il testo si legge anche senza JavaScript. A una nota puoi collegare una decisione con una data in cui riguardarla: quando arriva, aggiungi che cosa è successo e da dove lo sai.

Si scrive solo dall'area di amministrazione. L'HTML dentro le note e le immagini prese da altri siti non funzionano, per scelta.

## Avvio

Serve Python 3.12 o successivo. Sotto ci sono Django 5.2 LTS e SQLite.

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
export DJANGO_SECRET_KEY="$(.venv/bin/python -c 'import secrets; print(secrets.token_urlsafe(64))')"
export DJANGO_DEBUG=1
.venv/bin/python manage.py migrate
.venv/bin/python manage.py createsuperuser
.venv/bin/python manage.py runserver 127.0.0.1:8000
```

Le note si scrivono su `/admin/`. Diventano visibili quando lo stato è `published` e la data è passata; prima non compaiono da nessuna parte, nemmeno nella ricerca.

Per registrare una decisione, aprire una nota salvata e scegliere **Registra la decisione**. **Apri decisione e riesami** aggiunge gli esiti successivi.

## Test

```bash
.venv/bin/python manage.py test
.venv/bin/python manage.py check
```

## Messa in linea

`runserver` va bene per provare. Per metterlo in linea servono un server WSGI, un proxy HTTPS che freni i tentativi di accesso, le copie di sicurezza e queste variabili:

| Variabile | Valore |
|---|---|
| `DJANGO_SECRET_KEY` | Una chiave casuale, diversa per ogni installazione. |
| `DJANGO_ALLOWED_HOSTS` | I domini del sito. |
| `DJANGO_SECURE_COOKIES` | `1` |

Dopo ogni aggiornamento eseguire `manage.py migrate` e `manage.py collectstatic --noinput`.

## Struttura

| Cartella | Contenuto |
|---|---|
| `journal/` | Impostazioni e indirizzi del sito. |
| `notes/` | Modelli, pagine, amministrazione, RSS e test. |
| `templates/notes/` | Pagine HTML. |

## Licenza

Il codice è qui per essere letto. Per usarlo, copiarlo o partire da qui per altro, [chiedimi prima](LICENSE).
