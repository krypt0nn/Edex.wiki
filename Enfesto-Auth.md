`Enfesto Auth 2.0` - это система локальной авторизации пользователей и очень важный компонент проекта `Edex Messenger`

На основе Enfesto Auth 2.0 в Edex реализовано хранение переписок пользователей и информации о размере перенаправленного трафика

Enfesto Auth 2.0 представляет из себя 2 файла:
- `EnfestoAuth.jar`
- `scripts/EnfestoAuth.api.php`

Первый файл - сам клиент, написанный на `DevelNext`. Второй файл - это API для работы с этим клиентом

Упрощённое обращение к API происходит в файле `scripts/Edex.API.php` в функции `void eaRequest ([bool $n = false])` ($n - вроде как сокращение от $new, но это - не точно)

Работа с информацией в Enfesto Auth происходит в функциях `array getMessages ([$userLink = false])` и `void sendMessage ($message, [string $type = "message"])`