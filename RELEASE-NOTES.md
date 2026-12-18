## Questlio 0.40.1

- **Safe minimize-to-tray & close:** Hiding the window to the tray (`UserClosing`) no longer flushes pending "Undo" deletions early, OS shutdown no longer hangs waiting on WebView2, and closing the game details sheet clears its draft so older edits can no longer overwrite subsequent status changes on exit.
- **Resilient Steam covers:** Fixed a cancellation-token disposal race when toggling cover downloads, stopped caching caller-cancelled requests, and required three consecutive network/timeout failures before switching the cover cache offline.
- **Cleaner validation & UI feedback:** Separated command validation errors (`errorAction` / `storageError`) from storage failures so non-save errors do not mark storage unavailable or roll back unrelated deletes; prevented the add-game submit button from staying stuck busy on empty titles.
- **Safety, localization & performance:** Added `UnauthorizedAccessException`/`NotSupportedException` guards in running-process enumeration, 80-char ROM name clamping for auto-created emulator entries, strict Base64 escaping for legacy icons, missing English translations (`play days`, `configured`, `By day`, launch notices, natural-case dates), and `WeakMap` memoization for statistics day totals.

### Windows downloads

- **Questlio-0.40.1-Setup.exe** — installs for the current user, adds a Start menu shortcut and includes an uninstaller in the application folder and Windows Installed apps.
- **Questlio-0.40.1-win-x64-portable.zip** — extract the entire archive and run Questlio.exe.
- **SHA256SUMS.txt** — checksums for both downloads.

Windows 10/11 x64, Microsoft Edge WebView2 Runtime. The .NET runtime is included; no .NET SDK is required. Exit Questlio from its tray menu before installing or uninstalling. Uninstall preserves the library, backups and preferences under `%LOCALAPPDATA%/Questlio`.

### По-русски

- **Безопасное сворачивание в трей и сохранение карточки:** при скрытии окна в трей больше не сбрасывается окно отмены удаления («Отменить»), завершение работы Windows не блокируется WebView2, а старый черновик карточки игры больше не перезаписывает сделанные позже изменения при выходе.
- **Устойчивая загрузка обложек Steam:** устранена гонка освобождения токена отмены, отменённые запросы не застревают в кэше, а одиночный таймаут больше не отключает загрузку всех обложек.
- **Корректная обработка ошибок и локализация:** ошибки валидации не отключают хранилище и не откатывают чужие удаления, добавлены недостающие английские переводы в статистике/эмуляторах/уведомлениях, ускорен подсчёт статистики за день (`WeakMap`) и усилена проверка иконок, процессов и имён ROM.
