# Lekcja 1: usługi, procesy, użytkownicy

- `systemctl stop` zatrzymuje **teraz**, `disable` wyłącza **autostart**. `disable --now` robi oba.
- `enable` włącza autostart, `start` uruchamia teraz. `enable --now` robi oba.
- `ps -fp <PID>` pokazuje szczegóły procesu (m.in. czyj jest i jaką komendą działa).
- `sudo userdel -r <user>` usuwa użytkownika razem z katalogiem domowym. Nie da się cofnąć.
- `.service` mówi **co** uruchomić, `.timer` mówi **kiedy**.
