# Smart Energy Agent (SEA)

[Deutsch](#deutsch) · [English](#english)

## Deutsch

Energiemanager als Home-Assistant-App. SEA plant den Tag aus PV-Prognose,
Tarif und Verbrauch und steuert danach die Geräte im Haus.

### Was SEA macht

- **PV-Überschuss nutzen:** Batterie, Wallbox, Heizstab, Wärmepumpe und
  schaltbare Verbraucher nach Vorrang.
- **Tarife:** fester Preis, HT/NT oder dynamischer Preis aus einer HA-Entität;
  Laden und Verbrauch in die günstigen Stunden legen.
- **Batterie:** eine oder mehrere, nach Plan geladen und entladen.
- **Wallbox:** Überschussladen, Mindest-Ladestand, Abfahrtszeit.
- **Maschinen:** Waschmaschine & Co. starten im günstigsten Fenster bis zur Frist.
- **Heizung:** Heizkurve nach den Räumen, Sollwert-Anhebung bei Überschuss,
  Absenkung bei Abwesenheit und Urlaub, Zirkulation nach Zapfzeiten.
- **Netz:** Einspeise-Begrenzung, negative Börsenpreise, §14a-Dimmung.
- **Auswertung:** Verlauf, Ersparnis gegenüber einem Haus ohne Steuerung, Analysen.

### Voraussetzungen

- Home Assistant OS oder Supervised (aarch64, amd64)
- Die Messwerte und Stellgrößen der Geräte als Entitäten in Home Assistant
- Eine Lizenz; die ersten 30 Tage laufen ohne

### Installation

1. Einstellungen → Apps → App-Store → ⋮ → Repositories:
   `https://github.com/dneprojects/SEA_App`
2. „Smart Energy Agent“ installieren und starten.
3. In der Seitenleiste öffnen; die Einrichtung führt durch die Anlage.

Die vollständige Anleitung steht in der App unter „Dokumentation“.

### App-Optionen

| Option | Vorgabe | Bedeutung |
|---|---|---|
| `log_level` | `info` | Ausführlichkeit des Protokolls |
| `history_db_path` | `/config/smart_energy_agent.db` | Ort der Verlaufsdatenbank |
| `history_retention_days` | `90` | Aufbewahrung der Rohdaten in Tagen |
| `expert` | `false` | Experten-Einstellungen in der App freigeben |

### Daten

SEA läuft lokal. Die einzige Verbindung nach außen sind die Börsenpreise von
aWATTar (Vergleichstarif und Börsentarif).

## English

Energy manager as a Home Assistant app. SEA plans the day from the PV
forecast, the tariff and the consumption, and controls the devices in the
house by that plan. The app's pages are in German.

### What SEA does

- **Use PV surplus:** battery, wallbox, immersion heater, heat pump and
  switchable loads by priority.
- **Tariffs:** fixed price, peak/off-peak or a dynamic price from an HA entity;
  charging and consumption moved to the cheap hours.
- **Battery:** one or several, charged and discharged by the plan.
- **Wallbox:** surplus charging, minimum state of charge, departure time.
- **Appliances:** washing machine & co. start in the cheapest window before
  their deadline.
- **Heating:** heating curve guided by the rooms, setpoint raise on surplus,
  setback for absence and holiday, hot-water circulation by draw times.
- **Grid:** feed-in limit, negative exchange prices, §14a dimming.
- **Insight:** history, savings compared with a house without control, analyses.

### Requirements

- Home Assistant OS or Supervised (aarch64, amd64)
- The devices' readings and controls as entities in Home Assistant
- A license; the first 30 days run without one

### Installation

1. Settings → Apps → App store → ⋮ → Repositories:
   `https://github.com/dneprojects/SEA_App`
2. Install and start "Smart Energy Agent".
3. Open it from the sidebar; the setup guides you through the installation.

The full guide is in the app under "Dokumentation".

### App options

| Option | Default | Meaning |
|---|---|---|
| `log_level` | `info` | Log verbosity |
| `history_db_path` | `/config/smart_energy_agent.db` | Location of the history database |
| `history_retention_days` | `90` | Raw data retention in days |
| `expert` | `false` | Allow the expert settings in the app |

### Data

SEA runs locally. Its only outside connection is the exchange prices from
aWATTar (comparison tariff and exchange tariff).
