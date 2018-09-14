# Оплата тренировки кредитной картой

Функция возвращает данные для создания кнопки для оплаты тренировки системой Liqpay

## Обязательный входной параметр

* **visit** - цифровой идентификатор посещения

## Функция возвращает HTTP Status

* **200** - данные сформированы в виду словаре {'data': data, 'signature': signature}
* **400** - не удалось создать данные

## Кнопка на сайте

`<form method="post" action="https://www.liqpay.com/api/checkout/" accept-charset="utf-8">`

  `<div class="modal-window v3">`

  `<input type="hidden" name="data" value="{{data}}"/>`

  `<input type="hidden" name="signature" value="{{signature}}"/>`

  `<input type="submit" value="Оплатить кредитной картой" />`

`</form>`

## Пример использования

`POST https://instasport.co/club/romashka/api/v1/client/pay/visit/liqpay/`

Параметр передается в теле запроса (form-data)