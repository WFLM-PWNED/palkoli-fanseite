# WFLM PWNED – Fanseite

Offizielle Fanseite und Content-Creator-Hub von **WFLM PWNED** rund um League of Legends, Livestreams auf Twitch sowie Kurzvideos auf YouTube, TikTok und Instagram.

**Live-Website:** [wflm-pwned.github.io/palkoli-fanseite](https://wflm-pwned.github.io/palkoli-fanseite/)

## Inhalte der Website

- **Twitch-Livestatus & 2-Klick-Player:** Automatische Status-Prüfung mit datenschutzkonformer 2-Klick-Einbettung im Live-Betrieb.
- **Summoner Profil & Season-Ziel:** Aktueller Ranked-Solo/Duo-Rang, Winrate, Formkurve, Fortschritt Richtung Diamond 4, Top-Mastery-Champions und Season-Erfolge.
- **Interaktiver LP-Verlauf:** Aufzeichnung der Rang- und LP-Entwicklung mit interaktiver Sparkline.
- **Match-Historie:** Die letzten 5 Ranked-Partien mit aufklappbarem Team-Vergleich und Objectives.
- **Highlight Clips:** Automatisch aktualisierte YouTube Shorts im 9:16-Format.
- **Creator-Profil, Setup & Kanäle:** Vorstellung, Hardware-/Software-Setup, Porofessor-Scouting-Hinweis sowie Links zu allen Plattformen.

## Automatisierung (GitHub Actions)

Die Seite wird statisch über **GitHub Pages** gehostet. Drei Workflows aktualisieren die JSON-Datenbanken automatisch im Hintergrund (nur bei tatsächlichen Änderungen):

| Workflow | Aufgabe | Zieldateien |
|---|---|---|
| `update-stream-status.yml` | Prüft den Twitch-Livestatus | `status.json` |
| `update-riot-profile.yml` | Aktualisiert Rang, Matches, Mastery, Challenges & Verlauf | `profile.json`, `rank-history.json` |
| `auto-update-clips.yml` | Lädt neue YouTube Shorts | `clips.json` |

## Kanäle

- **Twitch:** [twitch.tv/palkoli](https://twitch.tv/palkoli)
- **YouTube:** [youtube.com/@WFLMPwned](https://www.youtube.com/@WFLMPwned)
- **TikTok:** [tiktok.com/@wflmpwned](https://www.tiktok.com/@wflmpwned)
- **Instagram:** [instagram.com/wflm_pwned](https://www.instagram.com/wflm_pwned)

## Rechtlicher Hinweis

WFLM PWNED wird nicht von Riot Games unterstützt und spiegelt nicht die Ansichten oder Meinungen von Riot Games wider. League of Legends und Riot Games sind Marken von Riot Games, Inc.
