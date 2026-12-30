# Technical Journal

Un sito Django per pubblicare note tecniche e tenere traccia delle decisioni di progetto: che cosa è stato deciso, quale condizione farebbe cambiare idea e com'è andata a finire.

> **In English:** a Django publishing site for engineering notes and a decision log. Each decision records what would change it and, later, how it turned out.

## Funzioni

- **Note:** bozze private, pubblicazione programmata, Markdown con indice, tabelle e codice, anteprima prima di pubblicare.
- **Lettura:** ricerca, filtro per argomento, feed RSS, tempo di lettura e tema notturno. Il testo si legge anche senza JavaScript.
- **Decisioni:** conclusione, condizione che la cambierebbe e data di riesame. A ogni riesame si aggiungono esito, osservazione e fonte.
- **Sicurezza:** si scrive solo dall'area di amministrazione. L'HTML nelle note e le immagini esterne sono disattivati.

## Avvio

Servono Python 3.12 o successivo. Il sito usa Django 5.2 LTS e SQLite.

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
export DJANGO_SECRET_KEY="$(.venv/bin/python -c 'import secrets; print(secrets.token_urlsafe(64))')"
export DJANGO_DEBUG=1
.venv/bin/python manage.py migrate
.venv/bin/python manage.py createsuperuser
.venv/bin/python manage.py runserver 127.0.0.1:8000
```

Le note si creano su `/admin/`. Una nota è pubblica quando il suo stato è `published` e la data di pubblicazione è passata: bozze e note future non compaiono in ricerca, pagine e RSS.

Per registrare una decisione, aprire una nota salvata e scegliere **Registra la decisione**. **Apri decisione e riesami** aggiunge gli esiti successivi.

## Test

```bash
.venv/bin/python manage.py test
.venv/bin/python manage.py check
```

## Messa in linea

`runserver` serve solo per lo sviluppo. In produzione occorrono un server WSGI, un proxy HTTPS che limiti i tentativi di accesso, copie di sicurezza e queste impostazioni:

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
