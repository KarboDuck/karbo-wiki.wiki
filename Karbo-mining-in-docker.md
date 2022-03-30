Альфа-тест

## Установка Docker

Скачать и установить [Docker](https://docs.docker.com/get-docker/)

## Запуск karbo-miner

Пока что запуск для каждой системы по отдельной команде. Связано с тем, что блокчейн на каждой системе хранится в разных папках. Внутрь docker контейнера его его сохранять не стоит. Если найду способ сделать универсально, обновлю.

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