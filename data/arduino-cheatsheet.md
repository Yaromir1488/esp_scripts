# Шпаргалка Arduino C++ — ESP32 и «ИнтроСат»

## Что вспомнить за минуту

| Задача | Код |
| --- | --- |
| Настроить выход | `pinMode(pin, OUTPUT);` |
| Включить или выключить выход | `digitalWrite(pin, HIGH);` или `digitalWrite(pin, LOW);` |
| Настроить кнопку между GPIO и GND | `pinMode(pin, INPUT_PULLUP);` |
| Проверить нажатие такой кнопки | `digitalRead(pin) == LOW` |
| Прочитать аналоговый вход | `analogRead(pin)` |
| Узнать время с запуска в мс | `millis()` |
| Открыть последовательный порт | `Serial.begin(115200);` |
| Вывести значение и перейти на новую строку | `Serial.println(value);` |
| Проверить, есть ли входные байты | `Serial.available() > 0` |
| Прочитать один байт | `const int command = Serial.read();` |

`setup()` выполняется один раз при запуске. `loop()` повторяется. Номера GPIO бери из схемы конкретной платы.

## Готовый скетч для тренировки на ESP32

Поставь вместо `-1` GPIO из своего проекта с кнопкой. С `-1` скетч можно проверить без кнопки: он напечатает `-1` в последнем столбце. Кнопка в этом примере подключается между GPIO и GND.

```cpp
constexpr int buttonPin = -1;
constexpr unsigned long periodMs = 500;

unsigned long lastSampleMs = 0;
unsigned long packet = 0;
bool streaming = true;

void setup() {
  Serial.begin(115200);
  if (buttonPin >= 0) {
    pinMode(buttonPin, INPUT_PULLUP);
  }
  Serial.println("packet,time_ms,pressed");
}

void loop() {
  if (Serial.available() > 0) {
    const int command = Serial.read();
    if (command == 's') {
      streaming = false;
    } else if (command == 'r') {
      streaming = true;
    }
  }

  const unsigned long now = millis();
  if (streaming && now - lastSampleMs >= periodMs) {
    lastSampleMs = now;
    const int pressed = buttonPin >= 0 ? (digitalRead(buttonPin) == LOW) : -1;
    Serial.print(packet++);
    Serial.print(',');
    Serial.print(now);
    Serial.print(',');
    Serial.println(pressed);
  }
}
```

Монитор порта: **115200**. Команда `s` ставит вывод на паузу, `r` возобновляет. Нажатая кнопка даёт `1`, отпущенная — `0`. Условие `now - lastSampleMs >= periodMs` позволяет проверять команды между отправками и корректно работает при переполнении счётчика `millis()`.

## Если выдали STM32 «ИнтроСат»

1. Сверь модель платы, способ загрузки и пины по инструкции комплекта. Если для вашей платы указан ST-Link, подключи его по схеме SWD и выбери указанный способ загрузки в Arduino IDE.
2. Собери и загрузи пример для одного датчика. Проверь, что показание меняется при воздействии.
3. Перенеси в рабочий пример таймер из скетча выше. Используй объект порта и скорость из примера для выданной платы. Затем проверь, что данные доходят до принимающей стороны.

| Симптом | Что проверить первым |
| --- | --- |
| Ошибка компиляции | Первая ошибка в журнале, модель платы, установлена ли библиотека |
| `Target not found` | Питание платы и подключение ST-Link по схеме |
| Прошивка загрузилась, данных нет | Какой UART использует скетч, какой порт открыт, совпадает ли скорость |
| Данные есть, но показание не меняется | Схема подключения датчика и пример для его версии |
