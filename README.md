# Lucy Care — Privacy Policy / Informativa sulla Privacy

**Published page / Pagina pubblicata:** https://dnviti.github.io/lucy-care-privacy/

This repository hosts the privacy policy for the **Lucy Care** mobile app
(Android package `com.danieleviti.lucycare`). The canonical, formatted version
is the GitHub Pages link above — use that URL in the Google Play Console.

_Last updated: 18 June 2026 · Contact: dnviti@gmail.com_

---

## 🇬🇧 English

Lucy Care is a work-tracking app for care and assistance workers, developed by
**Daniele Viti** ("the developer").

### In short
- Your work records, the people you assist, your GPS routes, your clients and
  your settings are stored **only on your phone**. The developer never receives them.
- The only data that leaves your device is the minimum needed to run the optional
  Lucy Care account and subscription: a device identifier, your operator name and
  home address, and your subscription status — handled through Google Firebase and Stripe.
- The app shows **no ads**, uses **no advertising or analytics trackers**, and
  **never sells** your data.

### 1. Who is responsible
The data controller is **Daniele Viti**, an individual developer. For any privacy
request, write to dnviti@gmail.com.

### 2. Data that stays only on your device
Stored exclusively on your phone and **never transmitted** to the developer or any third party:
- **Work records / interventions:** start and end times, durations, type (work,
  holiday, leave), notes, municipality, kilometres.
- **The names and details of the people you assist.**
- **Location / GPS data** recorded while you track a care session (see §4).
- **Your clients ("committenti"),** including any icons you add.
- **App settings and preferences:** language, theme, work schedule, tracking preferences.
- **PDF reports and backup files** you generate.

This data is removed when you delete the records, clear the app's data, or
uninstall the app. Backups and PDFs only leave your device if **you** share or
save them through your phone's share menu.

### 3. Data the developer does *not* collect
- No advertising and no advertising identifiers.
- No analytics, tracking, profiling or crash-reporting SDKs (no Google Analytics,
  Firebase Analytics, Crashlytics, Sentry, etc.).
- No selling or sharing of your data for marketing.

### 4. Location data
When you start a care session and tracking is enabled, the app records GPS points
in the foreground and, if you allow it, in the **background** (a persistent
notification is shown; tracking stops when you finish the session, and you can
disable it in Settings). These coordinates are used **only on your device** — to
draw your route on a map and calculate distance travelled. They are stored in the
local database and are **never uploaded** to the developer, Firebase, or any other server.

### 5. Data processed in the cloud (optional account & subscription)
Lucy Care includes an optional subscription and an in-app "caresses" credit system
to unlock monthly reports. When these account features are active, the following
limited data is sent over secure (HTTPS/TLS) connections to **Google Firebase**
(Firestore, Cloud Functions and Authentication; servers in the EU, region
`europe-west8`) and associated with your account:
- **A device identifier** (Android `ANDROID_ID` or the iOS identifier-for-vendor),
  used to create and re-link your account without an email/password login.
- **Your operator profile** — first name, last name and home address (*domicilio*) —
  but only if you fill these fields in Settings; synced so the account works and can
  be restored on reinstall or a new phone.
- **Account and subscription data:** an account ID and recovery code, subscription
  status, "caresses" balance, unlocked report months, and the total worked minutes
  used to calculate credits.

Payments are processed by **Stripe**. The developer never sees or stores your card
or payment details.

**Important:** no work details, GPS coordinates, client names, or data about the
people you assist are *ever* sent to the cloud. Only the account data above leaves your device.

### 6. Third-party services
- **Google Firebase** — account, authentication and subscription state (EU region).
- **Stripe** — payment processing.
- **Photon (by Komoot, OpenStreetMap data)** — municipality-name autocomplete
  receives only the text you type (plus a language/country hint).
- **OpenStreetMap tile servers & Leaflet (via the unpkg CDN)** — draw the route map
  on your device; they receive standard tile requests, not your account data.

As with any internet request, these servers necessarily see your device's IP address.

### 7. App permissions
- **Location (incl. background) & foreground service** — to record your route during
  an active care session (stored locally only; a notification is shown while tracking).
- **Notifications** — tracking status and reminders.
- **Run after restart** — restore the tracking notification/service after a reboot.

### 8. Data retention and deletion
- **On-device data** — kept until you delete it, clear the app's data, or uninstall.
- **Cloud account data** — kept while your device-linked account exists. To request
  deletion, email dnviti@gmail.com. You can cancel a subscription anytime via the
  in-app billing portal.

### 9. Your rights (GDPR / EU)
You have the right to access, rectify, erase, restrict or object to processing, and
to data portability. Because your work and care data never reach the developer, these
rights apply mainly to the limited cloud account data in §5. Email dnviti@gmail.com to
exercise them. You may also complain to your data protection authority (in Italy, the
*Garante per la protezione dei dati personali*).

### 10. Children
Lucy Care is intended for professional, adult use and is not directed at children.

### 11. Changes
This policy may be updated; the "last updated" date will change and the current
version is always at the URL above.

### 12. Contact
Daniele Viti — dnviti@gmail.com

---

## 🇮🇹 Italiano

Lucy Care è un'app per la registrazione del lavoro di operatori di cura e
assistenza, sviluppata da **Daniele Viti** ("lo sviluppatore").

### In breve
- I tuoi interventi di lavoro, le persone che assisti, i tuoi percorsi GPS, i tuoi
  committenti e le tue impostazioni sono salvati **solo sul tuo telefono**. Lo
  sviluppatore non li riceve mai.
- Gli unici dati che lasciano il dispositivo sono il minimo necessario per il sistema
  di account e abbonamento opzionale di Lucy Care: un identificativo del dispositivo,
  il tuo nome operatore e domicilio, e lo stato dell'abbonamento — gestiti tramite
  Google Firebase e Stripe.
- L'app **non mostra pubblicità**, **non usa tracker** pubblicitari o di analisi e
  **non vende mai** i tuoi dati.

### 1. Titolare del trattamento
Il titolare del trattamento è **Daniele Viti**, sviluppatore individuale. Per qualsiasi
richiesta in materia di privacy scrivi a dnviti@gmail.com.

### 2. Dati che restano solo sul tuo dispositivo
Conservati esclusivamente sul tuo telefono e **mai trasmessi** allo sviluppatore né ad alcun terzo:
- **Interventi / registrazioni di lavoro:** orari di inizio e fine, durate, tipo
  (lavoro, ferie, permesso), note, comune, chilometri.
- **I nomi e i dati delle persone che assisti.**
- **Dati di posizione / GPS** registrati durante il tracciamento di una sessione (vedi §4).
- **I tuoi committenti,** incluse eventuali icone aggiunte.
- **Impostazioni e preferenze dell'app:** lingua, tema, orario di lavoro, preferenze di tracciamento.
- **Report PDF e file di backup** che generi.

Questi dati vengono rimossi quando elimini le voci, cancelli i dati dell'app o
disinstalli l'app. Backup e PDF lasciano il dispositivo solo se **sei tu** a
condividerli o salvarli tramite il menu di condivisione del telefono.

### 3. Dati che lo sviluppatore *non* raccoglie
- Nessuna pubblicità e nessun identificativo pubblicitario.
- Nessun SDK di analisi, tracciamento, profilazione o segnalazione di crash (niente
  Google Analytics, Firebase Analytics, Crashlytics, Sentry, ecc.).
- Nessuna vendita o condivisione dei tuoi dati per finalità di marketing.

### 4. Dati di posizione
Quando avvii una sessione di lavoro e il tracciamento è attivo, l'app registra punti
GPS in primo piano e, se lo consenti, anche in **background** (viene mostrata una
notifica permanente; il tracciamento si interrompe quando concludi la sessione e puoi
disattivarlo dalle Impostazioni). Queste coordinate sono usate **solo sul tuo
dispositivo** — per disegnare il percorso su una mappa e calcolare la distanza
percorsa. Sono salvate nel database locale e **non vengono mai inviate** allo
sviluppatore, a Firebase o ad altri server.

### 5. Dati trattati nel cloud (account e abbonamento opzionali)
Lucy Care include un abbonamento opzionale e un sistema di crediti "carezze" per
sbloccare i report mensili. Quando queste funzioni di account sono attive, i seguenti
dati limitati vengono inviati tramite connessioni sicure (HTTPS/TLS) a **Google
Firebase** (Firestore, Cloud Functions e Authentication; server nell'UE, regione
`europe-west8`) e associati al tuo account:
- **Un identificativo del dispositivo** (Android `ANDROID_ID` o l'identificatore per
  fornitore di iOS), per creare e ricollegare l'account senza login con email/password.
- **Il tuo profilo operatore** — nome, cognome e domicilio — ma solo se compili questi
  campi nelle Impostazioni; sincronizzato affinché l'account funzioni e possa essere
  ripristinato dopo reinstallazione o cambio telefono.
- **Dati di account e abbonamento:** un ID account e un codice di recupero, lo stato
  dell'abbonamento, il saldo delle "carezze", i mesi di report sbloccati e il totale
  dei minuti lavorati usati per calcolare i crediti.

I pagamenti sono gestiti da **Stripe**. Lo sviluppatore non vede né conserva i dati
della tua carta o di pagamento.

**Importante:** nessun dettaglio di lavoro, coordinata GPS, nome di committente o dato
sulle persone che assisti viene *mai* inviato al cloud. Solo i dati di account sopra
elencati lasciano il dispositivo.

### 6. Servizi di terze parti
- **Google Firebase** — account, autenticazione e stato dell'abbonamento (regione UE).
- **Stripe** — elaborazione dei pagamenti.
- **Photon (di Komoot, dati OpenStreetMap)** — il completamento automatico dei comuni
  riceve solo il testo che digiti (più un'indicazione di lingua/paese).
- **Server di tile OpenStreetMap e Leaflet (tramite CDN unpkg)** — disegnano la mappa
  del percorso sul dispositivo; ricevono normali richieste di tile, non i dati dell'account.

Come per qualsiasi richiesta internet, questi server vedono necessariamente l'indirizzo IP del dispositivo.

### 7. Autorizzazioni dell'app
- **Posizione (anche in background) e servizio in primo piano** — per registrare il
  percorso durante una sessione attiva (salvata solo localmente; notifica mostrata durante il tracciamento).
- **Notifiche** — stato del tracciamento e promemoria.
- **Avvio dopo il riavvio** — ripristinare la notifica/servizio di tracciamento dopo il riavvio.

### 8. Conservazione e cancellazione dei dati
- **Dati sul dispositivo** — conservati finché non li elimini, cancelli i dati dell'app o disinstalli.
- **Dati di account nel cloud** — conservati finché esiste il tuo account collegato al
  dispositivo. Per richiederne la cancellazione scrivi a dnviti@gmail.com. Puoi annullare
  l'abbonamento in qualsiasi momento dal portale di fatturazione integrato.

### 9. I tuoi diritti (GDPR / UE)
Hai il diritto di accedere, rettificare, cancellare, limitare od opporti al trattamento
e alla portabilità dei dati. Poiché i dati di lavoro e di assistenza non raggiungono mai
lo sviluppatore, questi diritti riguardano principalmente i dati di account nel cloud
descritti al §5. Scrivi a dnviti@gmail.com per esercitarli. Puoi inoltre proporre reclamo
all'autorità per la protezione dei dati (in Italia, il *Garante per la protezione dei
dati personali*).

### 10. Minori
Lucy Care è destinata a un uso professionale e adulto e non è rivolta ai minori.

### 11. Modifiche
Questa informativa può essere aggiornata; la data di "ultimo aggiornamento" verrà
modificata e la versione corrente è sempre all'indirizzo sopra.

### 12. Contatti
Daniele Viti — dnviti@gmail.com
