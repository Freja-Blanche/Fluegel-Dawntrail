# 🪶 FFXIV Dawntrail – Flügel-Tracker

Eine Webanwendung für Raid-Gruppen und Stammgruppen (Statics), um den Besitzstand der **Dawntrail Extreme-Reittiere („Flügel“)** gemeinsam zu verwalten.

## ✨ Funktionen
- **Automatische IP-Erkennung:** Neue Besucher legen einmalig ein Profil mit Vor- und Nachname an. Beim nächsten Besuch erkennt die Seite die IP-Adresse automatisch und lädt das zugehörige Profil.
- **Schieberegler-Interface:** Jeder Spieler kann seine eigenen Flügel (*Valigarmanda, Zoraal Ja, Ewige Königin, Zelenia, Necron, Phantomzug, EX7*) per Schieberegler abhaken.
- **Gruppen-Übersicht:** Zeigt alle Mitglieder in einer übersichtlichen Tabelle inklusive Live-Berechnung, **wie viele Flügel pro Raid noch benötigt werden**.

---

## 🚀 In 5 Minuten kostenlos auf GitHub Pages veröffentlichen

Damit alle aus deiner Gruppe über eine gemeinsame Webadresse darauf zugreifen können, benötigst du ein kostenloses **GitHub-Konto** (für das Hosting) und ein kostenloses **Supabase-Konto** (für die gemeinsame Datenbank).

### Schritt 1: Kostenlose Datenbank bei Supabase anlegen
1. Gehe auf [supabase.com](https://supabase.com/) und erstelle ein kostenloses Projekt.
2. Öffne im linken Menü den **SQL Editor** und führe folgenden Befehl aus, um die Tabelle anzulegen:

```sql
create table wing_users (
  id text primary key,
  first_name text not null,
  last_name text not null,
  ip_address text,
  wings jsonb not null default '{}'::jsonb,
  created_at timestamptz default now()
);

alter table wing_users enable row level security;

create policy "Jeder darf lesen und schreiben"
  on wing_users for all
  using (true)
  with check (true);
```

3. Gehe in Supabase auf **Project Settings → API** und kopiere dir:
   - **Project URL**
   - **anon public Key**

### Schritt 2: Zugangsdaten in `index.html` eintragen
Öffne die Datei `index.html` mit einem Texteditor und trage deine beiden Werte ganz oben im `<script>`-Bereich ein (ca. Zeile 232):

```javascript
const DEFAULT_SUPABASE_URL = "https://DEIN-PROJEKT.supabase.co";
const DEFAULT_SUPABASE_KEY = "DEIN-ANON-PUBLIC-KEY";
```
*(Alternativ lassen sich die Daten auch direkt auf der Webseite über das Zahnrad-Symbol oben rechts eintragen.)*

### Schritt 3: Auf GitHub hochladen & Webadresse aktivieren
1. Erstelle auf [github.com](https://github.com/) ein neues **Public Repository** (z. B. `dawntrail-fluegel`).
2. Lade die Dateien `index.html` und `README.md` in dieses Repository hoch.
3. Gehe im Repository oben auf **Settings → Pages**.
4. Wähle unter **Branch** `main` (Ordner `/ (root)`) aus und klicke auf **Save**.
5. Nach ca. 1 Minute erscheint oben deine fertige Webadresse (z. B. `https://dein-name.github.io/dawntrail-fluegel/`), die du direkt im Discord teilen kannst!
