Блокчейн Карбо по умолчанию хранится на ПК в таких папках:

### Windows
`C:\users\[имя пользователя]\AppData\Roaming\karbowanec`

[Как быстро открыть папку в Windows](https://github.com/KarboDuck/karbo-wiki/wiki/Open-Blockchain-Folder).

### Linux
`/home/[имя пользователя]/.karbowanec` 

### Mac
`~/Library/Application support/karbowanec`

### Android
`.karbo` - скрытая папка в корне (необходимо включить отображение скрытых файлов и папок в проводнике)

## Перенос блокчейна в другую папку

Для того, чтобы перенести БЧ на другой диск или в другую папку и использовать его уже из этой папки необходимо использовать параметр `--data-dir=c:\example folder`

Не забудьте, что папка по прописанному пути должна существовать на диске, так что создайте ее перед запуском кошелька, или будете получать ошибку.

### Windows

В свойствах ярлыка добавляем параметр `--data-dir=c:\karbo\data` как показано на скриншоте.

Пример полной строки (важны кавычки) `"C:\Program Files\Karbowanec\KarbowanecWallet.exe" --data-dir=с:\karbo\data`

![explorer_lfEfztoe0V](https://user-images.githubusercontent.com/53382906/108682984-af338500-74f9-11eb-89b2-5faa596799bb.png)

### Linux и Mac

При запуске через терминал добавляем параметр `--data-dir=/path/to/folder`

Не забудьте перед запуском кошелька с новым параметром предварительно создать папку по указанному пути.

### Bootstrap

По ссылке [bootstrap.karbo.io](https://bootstrap.karbo.io/) можно скачать свежий архив блокчейна. Если вы не знаете для чего это, лучше синхронизируйте кошелек стандартным способом.