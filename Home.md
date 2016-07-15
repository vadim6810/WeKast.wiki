# WeKast Server

## Минимальные требования
php 5.5, composer, etc

## API requests

Все запросы выполняются методом POST

### Регистрация

POST /register

params: [login, email] 

answer: [login, email, password]

### Загрузка презентаций на сервер

POST /upload

params: [login, password, file] 

answer: [id, file]

### Получение списка презентаций

POST /list

params: [login, password]

answer: [array[id, name]]

### Скачивание презентации

POST /download/{id}

params: [login, password]

answer: file_content
answer-headers: Content-Disposition

## Ошибки

answer: [err, num]

А актуальный список ошибок в файле app/Exceptions/WeKastAPIException.php

*         0 => 'Error',
*         1 => 'Duplicate login',
*         2 => 'Duplicate email',
*         3 => 'Error email format',
*         4 => 'Min 6 symbols in login',
*         5 => 'User not found with this password',
*         6 => 'Bad password',
*         7 => 'Bad file', 
*         8 => 'Presentation not belongs this user',
*         9 => 'Presentation not found',