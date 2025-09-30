sequenceDiagram
    participant Client as Клиент
    participant UI as tpos-ui/tpos-uisrv (Frontend)
    participant Scanner as tpos-scannersrv
    participant DeviceMgr as tpos-device_manager
    participant Scales as tpos-scalesrv
    participant Labeler as Этикетировщик (zebra)
    participant Exch as tpos-exch
    participant Log as tpos-logsrv
    participant IP as tpos-ip_broadcaster
    participant SSS as tpos-ss_screensaver

    Note over UI: Electron WebView (/opt/tpos-ui, uisrv.conf)
    UI->>SSS: Показ слайд-шоу (index.html)

    Note over Exch: tpos-import.timer синхронизирует /opt/tpos-exch/import/<TT>/
    Exch->>Exch: Проверка import.sum, распаковка import.zip
    Exch->>DeviceMgr: Копирование product-list.json, buttons.json
    Exch->>Exch: Обработка import.txt (триггер import.upd)
    DeviceMgr->>Log: Лог синхронизации (/var/log/tpos-device_manager/device-manager.log)

    alt Клиент сканирует товар
        Client->>Scanner: USB-HID события (EAN13/ЧЗ)
        Scanner->>Scanner: Сбор, regex-проверка (scannersrv.conf)
        Scanner->>Scanner: Определение типа (EAN13, ЧЗ)
        alt Совпадение (ЧЗ)
            Scanner->>Scanner: Парсинг ЧЗ
        end
        Scanner->>UI: Структурированное сообщение
        UI->>Exch: Проверка pbarcode
        Exch-->>UI: Данные товара (pname: "Бананы", pprice: "100.00")
    else Клиент выбирает в UI
        Client->>UI: Выбор категории (buttons.json)
        UI->>UI: Открытие каталога
        Client->>UI: Выбор товара
        UI->>Exch: Запрос данных
        Exch-->>UI: Данные товара (pname: "Бананы", pprice: "100.00")
    end

    Client->>UI: Нажимает "Обнулить"
    UI->>DeviceMgr: POST /scales/set-zero?uid=028ce3c4-...
    DeviceMgr->>Scales: Обнуление веса
    Scales-->>DeviceMgr: {"code": "OK"}
    DeviceMgr->>UI: Успех
    UI->>UI: Показ "Значение на весах успешно обнулено"

    alt Клиент настраивает тару
        Client->>UI: Нажимает "Тара" (0.02 кг)
        UI->>DeviceMgr: POST /scales/set-tare-value?value=0.02&uid=028ce3c4-...
        DeviceMgr->>Scales: Установка тары
        Scales-->>DeviceMgr: {"code": "OK"}
        DeviceMgr->>UI: Успех
    end

    Client->>UI: Кладёт товар на весы
    UI->>UI: Показ "Положите товар на весы"
    UI->>DeviceMgr: GET /device-manager/scales/getall
    DeviceMgr->>IP: GET /ip-broadcaster/smartscale/get_ip?id=88
    IP-->>DeviceMgr: {"code": "OK", "ip": "192.165.50.155", "uid": "88"}
    DeviceMgr-->>UI: {"code": "OK", "data": ["028ce3c4-1c2c-7167-80bc-e3300015ef40"]}
    UI->>DeviceMgr: GET /device-manager/scales/get-instant-weight?uid=028ce3c4-...
    DeviceMgr->>Scales: Запрос веса (RS-232/USB)
    Note right of Scales: tpos-scalesrv
    Scales-->>DeviceMgr: {"uid": "028ce3c4-...", "code": "OK", "data": ["78.2527", "72.8732", "false"]}
    alt Если вес стабилен ("false" отсутствует)
        DeviceMgr->>UI: Вес + данные (pnetto: "0.240 kg")
        Client->>UI: Нажимает "Печать"
        UI->>DeviceMgr: POST /label-printer/commands/print-scales-60x80 {"pname": "Бананы", "pprice": "100.00", "pbarcode": "123456789012", "pnetto": "0.240 kg"}
        DeviceMgr->>Labeler: Печать этикетки (zebra, 60x80 мм)
        Labeler-->>DeviceMgr: {"code": "ok", "uid": "", "data": null}
        DeviceMgr->>Log: Лог печати (/var/log/tpos-ui/SCALES/scale.log)
        UI->>UI: Показ "Спасибо за покупку" (after-sell.png)
    else Ошибка (вес нестабилен)
        UI->>UI: Показ "Касса сломалась" (not-ready.png)
        UI->>Log: Лог ошибки (/var/log/tpos-ui/SCALES/scale.log)
        UI->>UI: Показ "Повторить"
    end
    Note over UI: Сброс сеанса через 15 сек бездействия
    UI->>UI: Показ "Сеанс сброшен"
    UI->>Scales: Очистка веса