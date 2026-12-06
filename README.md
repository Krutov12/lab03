# lab03 — Nmap: свой хост и scanme.nmap.org

![Nmap](https://img.shields.io/badge/Nmap-7.99-4682B4)
![macOS](https://img.shields.io/badge/macOS-ARM64-111111?logo=apple&logoColor=white)
![scope](https://img.shields.io/badge/scope-localhost%20%2B%20scanme-2E7D32)

Сканировался только этот Mac и учебный хост `scanme.nmap.org`, который для этого и опубликован. Чужие подсети и маршруты VPN не сканировались.

Результаты лежат в `nmapres.txt` и `nmapres_new.txt` с правами `600` и в git не попадают.

## Состав

```text
lab03
├── exmp_targets.txt
├── nmapres.txt          # локально, в .gitignore
├── nmapres_new.txt      # локально, в .gitignore
└── README.md
```

## Что запускать заново

```bash
nmap -sV --version-light -p 22,80,443,5000,5432,6379,7000,8888 localhost
nmap -Pn -p 22,80,443,9929,31337 scanme.nmap.org
```

## Обвязка

В корне: `LICENSE` (MIT, 2026, Крутов Алексей), `NOTICE`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`.

## Проверка

```bash
git check-ignore -v nmapres.txt
```
