# WeKast Server

## Минимальные требования
php 5.5, composer, etc

## API requests

Все запросы выполняются методом POST

Структура ответа:

[status, answer|error]

Если _status_ равен нулю, то ответ расположен в секции _answer_, в противном случае текст ошибки расположен в секции _error_

**Важно:** Запрос на скачивание файла, в отличии от всех других не содержит ответа в формате JSON. Вместо этого он содержит тело файла. Вся дополнительная информация о файле содержится в заголовках. [Подробнее](#%D0%A1%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D1%80%D0%B5%D0%B7%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D0%B8)

### Регистрация

POST /register

params: [login, email] 

answer: [login, email, password]

login - 7-15 чисел
email - электронная почта

В дебаг режиме ноль (0) в начале логина отключает проверку на формат и отсылку писем и смс

### Загрузка презентаций на сервер

POST /upload

params: [login, password, file] 

answer: [id, file, hash, replace]

id - номер презентации
file - имя презентации
hash - хеш презентации
replace - была ли заменена предыдущая презентация с таким же именем

### Получение списка презентаций

POST /list/{page} 

params: [login, password]

answer: [array[id, name, hash]]

Список презентаций, разделенный по страницам. Страницы начинаются от нуля. Можно опустить

### Удаление презентации

POST /delete/{id}

params: [login, password]

answer: [id]


### Удаление презентации

POST /delete/{id}

params: [login, password]

answer: [id]

### Запрос настроек wifi

POST /settings

params: [login, password]

answer: [sid, pass]

### Сохранение настроек wifi

POST /settings/set

params: [login, password, sid, pass]

answer: [true]


### Подтверждение телефона

POST /code

params: [login, code]

answer: [true]

### Запрос повторной SMS

POST /request

params: [login]

answer: ["OK"]

### Скачивание презентации

POST /download/{id}

params: [login, password]

**Важно:** статус ответа необходимо смотреть по HTTP статусу в отличии от всех остальных запросов. 200 - OK, 404 - Ошибка. При удачном ответе, возвращается содержимое файла, а имя файла в заголовках. При ошибке возвращается JSON ответ как обычно, но HTTP 404.

ответ: file_content
answer-headers: Content-Disposition

### Скачивание превью

POST /preview/{id}

params: [login, password]

**Важно:** статус и ответ аналогичен скачиванию саомго файла

ответ: file_content
answer-headers: Content-Disposition


### Восстановление пароля

POST /reset

params: [email]

answer: text

При выключенной отладке, ответ может содержать ошибку: не найден email либо email не подтвержден. 
При выключенной отладке, ответ всегда "OK". 
Это сделано, что бы нельзя перебором определить какие почтовые ящики зарегистрированы в системе.

## Ошибки

error: "error text"

номер ошибки можно посмотреть в поле _status_

**Внимание:** Теперь ошибки с номером ноль(Неизвестная ошибка) не существует. Ноль это ответ успешного запроса. Неизвестная ошибка теперь под номером _10_

А актуальный список статусов в файле app/Exceptions/WeKastAPIException.php

*         0 => 'No error',
*         1 => 'Duplicate login',
*         2 => 'Duplicate email',
*         3 => 'Error email format',
*         4 => 'Min 6 symbols in login',
*         5 => 'User not found with this password',
*         6 => 'Bad password',
*         7 => 'Bad file',
*         8 => 'Presentation not belongs this user',
*         9 => 'Presentation not found',
*         10 => 'Unknown error',
*         11 => 'Internal storage error',
*         12 => 'User not found with this email',
*         13 => 'Phone number not confirmed',
*         14 => 'Phone number not found',
*         15 => 'Bad code',
*         16 => 'Phone already confirmed',