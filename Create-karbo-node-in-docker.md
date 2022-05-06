Как на чистом (только что установленном) Linux одной командой запустить ноду Карбо.

```
sudo apt -y update && sudo apt -y install docker.io && docker run -it --restart always --pull always --name karbo-node -v krbn:/krb -p 32347:32347 karboduck/karbo-node
```
### Объяснение команды.
Выше три разные команды объединены с помощью &&. Разобьем все на 3 части для упрощения.

```
sudo apt -y update
sudo apt -y install docker.io
docker run -it --restart always --pull always --name karbo-node -v krbn:/krb -p 32347:32347 karboduck/karbo-node
```

1. `sudo apt -y update`

Смотрит какие программы (и версии) доступны в репозитории. Необходимо выполнить на чистом Linux, иначе он не сможет выполнить следующую команду по установке docker, так как не будет знать о его наличии в репозитории.

2. `sudo apt -y install docker.io`

Самый простой способ поставить docker на Linux. Опция `-y` используется для того, чтобы Linux не переспрашивал "Вы точно хотите установить эту программу?", а делал все автоматом.

3. `docker run -it --restart always --pull always --name karbo-node -v krbn:/krb -p 32347:32347 karboduck/karbo-node`

Эту команду тоже разобьем на части:

`docker run` Команда для запуска контейнера

`-it` Сокращение команд `--interactive` и `--tty`