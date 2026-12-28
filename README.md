# Aplikacje Home Assistant: OurMatters

Repozytorium aplikacji (dawniej „dodatków”) dla Home Assistant OS i Supervised.

| Aplikacja | Opis |
| --- | --- |
| OurMatters | Serwer wspólnych list zakupów i zadań dla domowników: aplikacja web, API dla Androida i serwer MCP |

## Instalacja

1. W Home Assistant otwórz **Ustawienia → Aplikacje → Zainstaluj aplikację → ⋮ → Repozytoria**.
2. Dodaj adres `https://github.com/mstachyra/ourmatters-ha-apps`.
3. Znajdź **OurMatters** na liście i kliknij **Zainstaluj**.

Aplikacja pojawi się na liście razem z pierwszym wydaniem. Obraz serwera jest na razie dostępny tylko dla zaproszonych osób: przed instalacją dodaj w **⋮ → Rejestry** rejestr `ghcr.io` z loginem GitHub i tokenem z prawem `read:packages`.

Encje i kartę dashboardu daje osobna [integracja OurMatters](https://github.com/mstachyra/ourmatters-home-assistant).

Pliki w tym repozytorium publikuje automat przy wydaniu, więc zmiany wprowadzone tutaj ręcznie zostaną nadpisane.
