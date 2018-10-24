# Редирект после авторизации на Фейсбуке

Адрес этой функции нужно передавать в качестве параметр **next** в функцию [Facebook Init](Facebook-Init)

Входные параметры приходят в командной строке (GET запрос).

## Входные параметры

* **first_name** - имя пользователя
* **last_name** - фамилия пользователя
* **email** - email пользователя
* **token** - token авторизации

### Пример

Параметр **next**

`https://romashka.com/redirect`

Редирект на адрес:

`https://romashka.com/redirect?first_name=Romashka&last_name=Romashkina&email=anna%40romashka.com&token=123456789012345`

