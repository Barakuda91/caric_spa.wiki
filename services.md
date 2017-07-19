                                            getDefaultSettingParamsValues
### Синтаксис 

Возвращаем массив параметров **settingParams** по умолчанию.

`Service.getDefaultSettingParamsValues([settingParams][, defaultValues][, useSettingParams])`

### Аргументы

> **settingParams** [array] - Обязательный параметр, массив settingParams

> **defaultValues** [array] - массив установок по умолчанию. Если есть элемент в данном массиве, то в результат будет возвращён он, в противном случае будет возвращено значение, указаное в **settingParams**

> **useSettingParams** [boolean = true]  - если false то НЕ используем значения массива **settingParams**   

***

                                            modal

Создает или удаляет модальное окно.

### Синтаксис
`Service.modal($rootScope[, options])`

### Аргументы
**$rootScope** - обязательный параметр
**options** - объект настроек. Если этот объект не передан - модальное окно будет закрыто.

> **options.template** [string] - шаблон, который будет помещён в тело модально окна. /templates/modals/[options.template].html

> **options.crossButton** [boolean] - если true то будет показана кнопка крестик в верхнем правом углу, которая закрывает модальное окно 

> **options.header** [string] - алиас перевода заголовка или текст заголовка

> **options.okButton** [boolean] - если true то в низу окна будет кнопка "ОК", которая будет закрывать окно.

> **options.size** [string] - "lg" - большое окно. "sm" - маленькое окно 

> **options.delay** [number] - задержка в мс, по истечению которой будет закрыто модальное окно.

> **options.status** [string] - "success" - будет отображена иконка зелёного цвета, символизирующая успех действия "error" - будет отображена иконка красного цвета, которая говорит о возникшей ошибки 

***
