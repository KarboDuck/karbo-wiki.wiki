###  **!!Альфа версия!!**

# Подготовка к запуску

Скачать и установить [Docker](https://docs.docker.com/get-docker/)

Запуск для каждой системы (Windows, Linux, Mac) выполняется индивидуальной командой. Связано с тем, что блокчейн на каждой системе хранится по разному пути, и его надо указывать в параметрах запуска. Внутрь docker images засовывать такой большой файл не правильно. Если найду способ сделать универсальный запуск, обновлю.

## Запуск в Windows

```
docker run --rm -it -v %AppData%\karbowanec:/root/.karbowanec karboduck/karbo-miner /root/karbowanecd --mining-spend-key 1111 --mining-view-key 2222 --mining-threads 1 --log-hashrate
```

## Запуск в Linux

```
docker run --rm -it -v ~/.karbowanec:/root/.karbowanec karboduck/karbo-miner /root/karbowanecd --mining-spend-key 1111 --mining-view-key 2222 --mining-threads 1 --log-hashrate
```

## Запуск в Macos

```
docker run --rm -it -v ~/Library/Application\ support/karbowanec:/root/.karbowanec karboduck/karbo-miner /root/karbowanecd --mining-spend-key 1111 --mining-view-key 2222 --mining-threads 1 --log-hashrate
```

На M1 майнер запускается, но работает приблизительно в 5-10 раз медленее чем нативный майнер. Связано с тем что для докера приходится использовать Ubuntu amd64, а не arm64. Ubunutu arm64 работалf бы быстрее, но для нее нет arm64 бинарников karbowanecd.

## Параметры

Вам обязательно нужно поменять три параметра.

`--mining-spend-key 1111` замените `1111` на свой mining spend key

`--mining-view-key 2222` замените `2222` на свой mining view key

[Как получить ключи для майнинга](https://github.com/KarboDuck/karbo-wiki/wiki/How-to-get-keys-for-mining)

`--mining-threads 1` вместо `1` укажите сколько потоков процессора вы хотите использовать для майнинга. Если у вас 8 потоков, и вы хотите использовать все 8, то укажите `--mining-threads 8`

Чтобы упростить запуск, можно сохранить эту команду в .bat файл для Windows, или .sh файл для Linux и Mac.