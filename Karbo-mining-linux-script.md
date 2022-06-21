Linux bash скрипт для майнінгу Карбо. Дозволяє максимально швидко запустити майнінг Карбо.

### Запуск.

1. Завантажити скрипт [krb.zip](https://github.com/KarboDuck/karbo-wiki/files/8950668/krb.zip).
2. Розпакувати, та відредагувати скрипт додавши свої ключи для майнінгу.

Ключи потрібно вказувати всередині лапок.

mining_spend_key=""

mining_view_key=""

Як отримати ключи для майнінгу дивіться [тут](https://github.com/KarboDuck/karbo-wiki/wiki/How-to-get-keys-for-mining).

3. Запуск

* Зробити файл виконуваним з допомогою `chmod +x krb.sh`. Запустити файл командою `./krb.sh`
* Альтернативно можна запускати файл за допомогою команди `bash krb.sh`. Таким чином його не потрібно попередньо робити виконуваним.

### Деталі:
* Під час першого запуску скрипт завантажує блокчейн, що може зайняти кілька годин. В подальшому запуск відбувається швидше.
* Скрипт завжди завантажує останню версію майнеру під час запуску.
* По замовчуванню скрипт використовує всі логічні ядра процесору. Якщо ви хочете вказати їх кількість самостійно, то запускайте скрипт як `./krb.sh 4` (буде використовуватись 4 логічних ядра)

Повний код скрипта:
```
#!/bin/bash
mining_spend_key=""
mining_view_key=""
threads=${1:-$(nproc --all)}

[ -d ~/karbo-miner ] && rm -rf ~/karbo-miner/* || mkdir ~/karbo-miner
cd ~/karbo-miner

path=$(curl -L https://github.com/seredat/karbowanec/releases/latest/ | grep -o "/seredat.*Karbo-cli-ubuntu20.*.tar.gz")

wget "https://github.com"$path
tar -xzf Karbo*.tar.gz
rm Karbo*.tar.gz

~/karbo-miner/karbowanecd "--mining-spend-key" $mining_spend_key "--mining-view-key" $mining_view_key "--mining-thread" $threads --print-hashrate #--log-hashrate
```