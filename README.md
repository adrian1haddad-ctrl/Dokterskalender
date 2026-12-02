# Dokterskalender

Persoonlijke agenda voor diensten, studie en vrije tijd. Het is een installeerbare web-app (PWA): je zet hem op je beginscherm en hij werkt ook offline.

## Online zetten met GitHub en Vercel

1. **GitHub.** Maak op github.com een nieuwe repository, bijvoorbeeld `dokterskalender`. Een privé-repository mag ook. Klik op *uploading an existing file* en sleep alle bestanden uit deze map erin. Klik daarna op *Commit changes*.
2. **Vercel.** Log in op vercel.com met je GitHub-account. Kies *Add New… → Project*, kies de repository `dokterskalender` en klik op *Deploy*. Je hoeft niets in te stellen: het is een statische site zonder build.
3. Na ongeveer 30 seconden krijg je een adres, zoals `dokterskalender.vercel.app`.

Elke keer dat je later een bestand op GitHub vervangt, zet Vercel de nieuwe versie automatisch online.

## Op je telefoon installeren

- **iPhone (Safari):** open het adres, tik op de deelknop en kies *Zet op beginscherm*.
- **Android (Chrome):** open het adres, tik op ⋮ en kies *App installeren*.

De app opent daarna schermvullend, met een eigen icoon, en werkt ook zonder internet.

## Goed om te weten

- Je agenda wordt gesynchroniseerd via Supabase. Elk toestel krijgt een koppelcode (**Gegevens → Synchroniseren**). Vul op je tweede toestel dezelfde code in, dan zie je overal dezelfde agenda. Zonder internet werkt de app gewoon door; wijzigingen gaan mee zodra je weer online bent.
- Google Agenda-synchronisatie en de AI bij inspreken werken alleen in de claude.ai-versie. Hier begrijpt inspreken gewone zinnen met een ingebouwde lezer, bijvoorbeeld "vrijdag van 8 tot 17 huisarts".
- Een agenda uit Google, Outlook of Apple importeer je via **Gegevens → Agenda importeren (.ics)**.
