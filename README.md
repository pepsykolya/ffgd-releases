# FFGD — FreeForGem Dashboard (releases)

Windows dashboard for the **FreeForGem (FFG)** GPU miner: your rigs, GPUs, miner settings, wallets and updates in one window, over an encrypted peer-to-peer link.
This repository contains **release packages only**.

- First install: download the Windows zip from **Releases**, unpack it and run `FFGD.exe`.
- Updates: FFGD finds new versions here by itself (also mirrored in the FreeForGem releases), checks the signature and installs them. Nothing to configure.
- Every package is signed; FFGD refuses a package without a valid signature.

**Usage statistics.** Once a day each installation of FFG, FFGD and ffgd-rigd sends an encrypted, anonymous summary — product and version, OS, GPU/CPU models, which coins it mined for how long on which public pools (own and private nodes appear only as "own-node"), third-party miners used, for FFGD the number of rigs, farms and teams, and crash counts — to our server and the BitTorrent DHT. No wallets, worker names, keys or IP addresses are included. This is part of the license and cannot be turned off. Details: `STATS.md` in every release zip (and in the FreeForGem releases).

Latest version: see **Releases** (test versions are marked *Pre-release*).

---

# FFGD — панель FreeForGem (релизы)

Панель для Windows к GPU-майнеру **FreeForGem (FFG)**: риги, видеокарты, настройки майнера, кошельки и обновления в одном окне, через шифрованное соединение напрямую с ригами.
Здесь лежат **только релизы**.

- Первая установка: скачайте zip для Windows в **Releases**, распакуйте и запустите `FFGD.exe`.
- Обновления: FFGD сам находит новые версии здесь (копия есть и в релизах FreeForGem), проверяет подпись и ставит их. Настраивать ничего не нужно.
- Каждый пакет подписан; пакет без верной подписи FFGD не установит.

**Статистика использования.** Раз в сутки каждая установка FFG, FFGD и ffgd-rigd отправляет зашифрованную анонимную сводку — продукт и версия, ОС, модели GPU/CPU, какие монеты сколько времени майнились на каких публичных пулах (свои и частные узлы — только как «own-node»), сторонние майнеры, для FFGD число ригов, ферм и команд, число сбоев — на наш сервер и в BitTorrent DHT. Кошельков, имён воркеров, ключей и IP-адресов в ней нет. Это часть лицензии, отключить нельзя. Подробно: `STATS.md` в zip каждого релиза (и в релизах FreeForGem).

Новейшая версия — в **Releases** (тестовые версии помечены *Pre-release*).
