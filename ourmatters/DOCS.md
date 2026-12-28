# OurMatters

## Pierwsze uruchomienie

1. W zakładce **Konfiguracja** wpisz **Adres OurMatters**: ten, pod którym będziesz otwierać aplikację na wszystkich urządzeniach, np. `http://homeassistant.local:8128` albo `http://192.168.1.10:8128`. Logowanie działa tylko pod tym adresem.
2. Uruchom aplikację i kliknij **Otwórz interfejs**.
3. Załóż konto. Pierwsza osoba nie potrzebuje zaproszenia, kolejne dołączają z linku (Ustawienia przestrzeni → Zaproszenia).

W aplikacji Android podaj ten sam adres serwera.

## Listy w Home Assistant

Encje, akcje i kartę dashboardu daje osobna [integracja **OurMatters**](https://github.com/mstachyra/ourmatters-home-assistant) (HACS), której ta aplikacja nie instaluje. Po jej zainstalowaniu dodaj ją w Ustawienia → Urządzenia oraz usługi i podaj adres OurMatters.

Bez My Home Assistant wpisz też w konfiguracji **Adres Home Assistant**.

## Dostęp spoza domu i HTTPS

Aplikacja działa po HTTP. Dostęp z internetu i konektory w chmurze (np. Claude) wymagają domeny z HTTPS, czyli proxy albo tunelu przed portem 8128. Wtedy:

- **Adres OurMatters** ustaw na `https://…`,
- **Zaufane proxy** ustaw na adres lub sieć proxy; dla innej aplikacji Home Assistant to `172.30.33.0/24`. Bez tego wszyscy mają wspólny limit prób logowania.

Zmiana adresu wylogowuje wszystkie urządzenia, integrację i agentów AI.

## Kopie zapasowe

Dane są w kopiach Home Assistant. Na czas kopii aplikacja jest zatrzymywana. Przed aktualizacją zrób kopię: powrót do starszej wersji wymaga jej odtworzenia.

## Przeniesienie z innego serwera

1. Na starym serwerze (w tej samej lub starszej wersji) wykonaj eksport:

   ```
   docker compose exec api python -m app.cli export /data/ourmatters-export.zip
   docker compose cp api:/data/ourmatters-export.zip .
   ```

2. Zainstaluj aplikację, ale jej nie uruchamiaj.
3. Skopiuj plik do folderu tej aplikacji w `app_configs` (np. przez aplikację Samba share). Nazwa pliku musi zostać `ourmatters-export.zip`.
4. Wpisz **Adres OurMatters**. Ten sam co wcześniej zachowa logowania.
5. Uruchom aplikację i sprawdź w dzienniku wpis „Wczytano dane”.
6. Usuń plik z obu miejsc: zawiera klucze prywatne.

Istniejących danych import nigdy nie nadpisuje.
