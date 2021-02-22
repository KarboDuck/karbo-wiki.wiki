Блокчейн Карбо хранится на ПК в таких папках:

### Windows
`C:\users\[имя пользователя]\AppData\Roaming\karbowanec`

### Linux
`/home/[имя пользователя]/.karbowanec`

### Mac
`~/Library/Application support/karbowanec`

## Перенос блокчейна в другую папку

Для того, чтобы перенести БЧ на другой диск или в другую папку и использовать его уже из этой папки необходимо использовать параметр `--data-dir=c:\example folder`

### Windows

В свойствах ярлыка добавляем параметр `--data-dir=c:\path\to\folder` как показано на скриншоте.

![explorer_lfEfztoe0V](https://user-images.githubusercontent.com/53382906/108682984-af338500-74f9-11eb-89b2-5faa596799bb.png)

### Linux и Mac

При запуске через терминал добавляем параметр `--data-dir=/path/to/folder`

Не забудьте перед запуском кошелька с новым параметром предварительно создать папку по указанному пути.