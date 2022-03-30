Альфа-тест

## Подготовка к запуску

Скачать и установить [Docker](https://docs.docker.com/get-docker/)

Пока что запуск для каждой системы выполняется индивидуальной командой. Связано с тем, что блокчейн на каждой системе хранится в разных папках. И этот путь надо указывать в параметрах запуска. Внутрь docker контейнера блокчейн сохранять не правильно. Если найду способ сделать универсально, обновлю.

## Запуск в Windows

```
docker run --rm -it -v %AppData%\karbowanec:/root/.karbowanec karboduck/karbo-miner /home/karbowanecd --mining-spend-key 1111 --mining-view-key 2222 --mining-threads 1 --log-hashrate
```

## Запуск в Linux

```
docker run --rm -it -v ~/.karbowanec:/root/.karbowanec karboduck/karbo-miner /home/karbowanecd --mining-spend-key 1111 --mining-view-key 2222 --mining-threads 1 --log-hashrate
```

## Запуск в Macos

```
docker run --rm -it -v ~/Library/Application\ support/karbowanec:/root/.karbowanec karboduck/karbo-miner /home/karbowanecd --mining-spend-key 1111 --mining-view-key 2222 --mining-threads 1 --log-hashrate
```

## Параметры

Вам обязательно нужно поменять три параметра.

`--mining-spend-key 1111` замените `1111` на свой mining spend key

`--mining-view-key 2222` замените `2222` на свой mining view key

`--mining-threads 1` вместо `1` укажите сколько потоков процессора вы хотите использовать для майнинга. Если у вас 8 потоков, и вы хотите использовать все 8, то укажите `--mining-threads 8`