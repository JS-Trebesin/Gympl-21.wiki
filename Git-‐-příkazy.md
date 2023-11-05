# Git - příkazy 🔀😺

### Instalace a nastavení ⚙️🔧

| | |
| --- | --- |
| git --version | ověření instalace a verze Gitu |
| git config --global user.name "jméno" | nastavení uživatelského jména |
| git config --global user.email "email@trebesin.cz” | nastavení emailové adresy. |

### Tvorba a klonování repozitáře 🆕🐑

| | |
| --- | --- |
| git init | Inicializace (vytvoření) nového Git repozitáře |
| git branch -m master main | Přejmenuje hlavní větev z master na main (Github používá main pro hlavní větev) |
| git clone <adresa> | Naklonuje repozitář z internetu |

### Informace o repozitáři ℹ️🔍

| | |
| --- | --- |
| git status | Vypíše informace o našem repozitáři a souborech |
| git log | Zobrazí historii commitů |
| git diff | Zobrazí rozdíly mezi soubory |

### Práce se soubory (Staging area - přípravná fáze) 🗂️✅

| | |
| --- | --- |
| git add <název_souboru> | Přidá soubor (nebo složku) do staging area |
| git add . | Přidá všechny soubory do staging area |
| git commit -m "zpráva” | Commitne (provede a uloží) změny se zprávou |
| git commit -am “zpráva” | Kombinace příkazů git add. + git commit -m → vše přidá a commitne |
| git restore --staged <název_souboru> | Odstraní soubor ze staging area |

### Větvení (branching) 🌳🍴

| | |
| --- | --- |
| git branch | Seznam všech větví (branches) |
| git branch <název_větve> | Vytvoří novou větev (branch) |
| git switch <název_větve> | Přepne se na jinou větev (branch) |
| git merge <název_větve> | Sloučí změny ze zadané větve do aktuální větve - lze sloučit změny i ze vzdálené větve na internetu |
| git restore <název_souboru> | Vrátí změny z posledního commitu |

### Vzdálené repozitáře 🌍☁️

| | |
| --- | --- |
| git remote add <název> <URL> | Přidá nový vzdálený repozitář a pojmenuje jej (v 99% případů používáme pro název slovo origin) |
| git remote -v  | Zobrazí seznam vzdálených repozitářů |
| git push <vzdálený_repo> <větev> | Pošle změny do vzdáleného repozitáře - v 99% git push origin <větev> |
| git fetch <vzdálený_repo> | Stáhne změny ze vzdáleného repozitáře - v 99% git fetch origin <větev> |
| git pull <vzdálený_repo> <větev> | Stáhne a sloučí změny ze vzdáleného repozitáře - pull je kombinace fetch + merge - v 99% git pull origin <větev> |

### Pokročitelejší příkazy 🧙‍♂️🚀

| | |
| --- | --- |
| git stash | Dočasně uloží změny do stashe “tajné skrýše” |
| git stash pop  | Obnoví změny ze stashe |
| git commit --amend | Upraví poslední commit |
| git revert <hash_commitu> | Vytvoří nový commit, který obnoví změny ze zadaného commitu |
| git checkout | Git checkout je kombinací switch a restore - zvládá funkce obou těchto příkazů |
| git checkout <větev> | Funguje stejně jako switch, přepne se na danou větev |
| git checkout -- <název_souboru> | Funguje jako restore - vrátí změny z posledního commitu |
| git checkout <hash_commitu> | Umožní zobrazit stav souboru v době daného commitu |
