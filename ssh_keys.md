* xxx_rsa.ppk - private key (приватный ключ)
* xxx_rsa.pub - public key (публичный ключ)

# GitHub
## Создание ключа через puttygen.exe
* Запускаем puttygen.exe и выбираем настройки:
    * SSH-2 RSA
    * Numbers of bits in a generated key: 4096
* Жмём Generate
* Водим мышью для генерации ключа
* Жмём Save public key и сохронияем публичный ключ d:\Work\_ssh_keys\github_rsa.pub
* Жмём Save private key и сохронияем приватный ключ d:\Work\_ssh_keys\github_rsa.ppk
* Под фразой "Public key for passing into OpenSSH authrized_keys file" копируем текст (сам public key) для последующего
использования его в Github.
* Заходим в свой аккаунт github.
* переходим Personal Settings/SSH and GPG keys/New SSH key
* вставляем скопированый public key
* Всё.
* Запускаем TortoriseGit
* Выбираем клонировать репозиторий + Load Putty key: d:\Work\_ssh_keys\github_rsa.ppk
* При первом клонировании приходи запрос: что то там про безопасность. (жмем ДА)
