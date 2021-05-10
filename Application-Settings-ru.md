### Настройки приложения
Это общие настройки приложения. __Примечание__ Числовые параметры можно изменить либо с помощью ползунка, либо путем нажатием на число, чтобы напрямую ввести значение.

- English
  - Если этот параметр включен, приложение будет использовать английский язык вместо языка системы Android.
- Тема
  - Оигинальная или AJDM тема. Необходимо перезапустить приложение, чтобы применить это изменение.
- Темная тема
  - Позволяет установить темный режим, светлый режим или использовать настройки телефона
- Улучшеные проценты
  - Если этот параметр включен, Wheellog будет рассчитывать оставшийся процент заряда батареи на основе данных своей улучшенной формулы. В противном случае Wheellog будет просто использовать процент заряда батареи, предоставленный колесом. Многие EUC не пытаются точно рассчитать оставшийся заряд батареи, а просто отображают напряжение батареи в процентах.
- Использовать мили
  - Использование миль, миль/ч и т.д. Вместо км, км/ч и т.д.

**Главный экран**

Эти настройки влияют на основной вид панели управления приложения.
- Блоки под спидометром
  - Выберите информационные блоки, которые будут отображаться на главном экране.
  - Порядок блоков можно изменять при их настройке.
  - Размер текста информационных блоков будет автоматически изменяться по мере отображения большего или меньшего количества блоков.
- Кнопки в уведомлениях
  - Во время работы Wheellog отображается постоянное уведомление, предотвращающее остановку приложения ОС Android. Используйте этот параметр, чтобы выбрать, какие кнопки (Подключить/отключить, Начать/Остановить логирование, Вкл/Выкл часов, Звуковой сигнал, Переключатель фары, Mi Band)
- Веррхняя граница внешней шкалы
  - Внешняя/главная шкала - это либо скорость (км/ч или миль/ч), либо ток (амперы) (см. Следующую настройку). Этот параметр выбирает максимальное значение этого индикатора.
- Ток на шлавной шкале
  - Если включено, отобразить ток (в амперах) на главной шкале. В противном случае показывается скорость (км/ч или миль/ч)
- Короткое отображение PWM
  - Если этот параметр включен, индикатор ШИМ (0% - 100%) отображается под спедометром. В противном случае показываются единицы измерения спедометра (км/ч или миль/ч).
- Страница событий
  - Если этот параметр включен, отображается страница журнала событий приложения. Это полезно для отладки. Проведите пальцем влево / вправо для переключения между страницами.
- Страница поездок
  - Если этот параметр включен, отображается страница "Поездки". Эта страница содержит список всех ваших записанных треков. Проведите пальцем влево / вправо для переключения между страницами.
- Звук подключения колеса
  - Включение / отключение звука при подключении к колесу
- Периодические оповещения в случае потери связи
  - Как часто подавать звуковой сигнал при потере связи с колесом. Требуется включить "Звук подключения колеса". 0 сек = отключить.
- Выключение звука
  - Не воспроизводить звуки на скорости ниже 3,5 км/ч (2,2 миль в час). На телефое общая громкость снижается до 0.
- Показать Bluetooth без имени
  - Это полезно, если ваш EUC отображается как устройство только с MAC адресом.
- Реконнект
  - Автоматически переподключаться к колесу, если подключение есть, а данные от колеса не изменяются. Полезно если в Вашем телефоне зависает блютуз модуль.

**Гудок**

Эти настройки предназначены для работы со звуковым сигналом.
- Гудок при одиночном тапе
  - При однократном нажатии на главный экран воспроизводится звуковой сигнал.
- Гудок на кнопки громкости
  - Нажатие клавиш регулировки громкости раздаст звуковой сигнал. Это так же не позволит изменять громкость клавишами громкости.
- Гудок колесов
  - Проигрывание нудка через динамики колеса. В наличии на колесах с bluetooth-динамиками. В Inmotion V5/V8/V10 проигрывается один из стандартных звуков. В противном случае используйте динамики телефона.
- Выбрать файл гудка
  - Выбрать файл для использования гудка.

***

TODO:
### Log Settings
- Auto Log
  - Logging will start automatically on connect
- Upload to electro.club
  - Automatically upload logs to electro.club for visualization. "Log Location" must be enabled.
- Use GPS for location
  - Use GPS for accurate location. Otherwise use location provided by network provider. Using GPS requires more power.
- Write Raw data
  - Generates a separate CSV file with the raw data received from the wheel.

### Alarm Settings
- Enable Alarms
  - Choose whether or not to enable the alarm functionality
- Disable Phone Vibration
  - Disable the Phone vibrations. If disabled, the phone will vibrate when an alarm is exceeded. This setting does not affect a connected watch. 
- Disable Phone Beep
  - Disable the Phone beeps. If disabled, the phone will plan alert sounds when an alarm is exceeded. This setting does not affect a connected watch.
- Altered Alarms
  - Enable advanced alarms based on battery voltage and wheel capabilities. This setting requires calibration using the free-spin speed of the wheel. Otherwise use alarms based on Speed and remaining Battery Percentage.

#### Standard Alarms
3 Speed alarms, 1 current alarm, and 1 temperature alarm are available. 

**Speed Alarms**
Speed alarms are activated  by exceeding the set speed  as long as the battery is at or below the set battery voltage. Speed Alarm 3 is the highest priority speed alarm.

Example
Speed 1 at 25km/h and 100%. Speed 2 at 30km/h and 100%. Speed 3 at 20km/h and 30%.
With this configuration, an alarm is always played when exceeding 25km/h. A higher priority alarm is played when exceeding 30km/h. And the highest priority alarm is played when exceeding 20km/h if the battery is at or below 30%.

**Current Alarm**
This is the current that triggers the alarm

**Temperature**
This is the temperature that triggers the alarm

#### Altered Alarms
Altered alarms are based on wheel PWM output. A PWM of 100% means the wheel is giving full power and hitting any minor bump or dip will result in a fall.
- Rotation Speed
  - Enter the speed your wheel rotates when lifted off the ground. This is required to calibrate the Altered Alarms
- Rotation voltage
  - Enter the voltage at which the rotation speed was measured. This is required to calibrate the Altered Alarms
- Power factor
  - Defaults to 90%. Do not adjust unless you understand the implications.
- First alarm PWM
  - This is the speed at which the first PWM alarm should occur. Defaults to 80%
- Second (and third) alarm PWM
  - Set the Second PWM alarm higher than the first and the Third PWM alarm higher than the second. These are higher priority alarms.
- Advanced warning Speed
  - Set a Speed for an advanced warning alert. 0 is off.
- Advanced warning PWM
  - Set a PWM for advanced warning. 0 is off.
- Frequency of Warnings
  - Set a period in seconds for how often advanced warnings should alert
- Current
  - Current that triggers the alarm; this is the same as the Current setting when using Standard alarms
- Temperature     
  - Temperature that triggers the alarm; this is the same as the Temperature setting when using Standard alarms

### Watch Preferences
These are settings for the Pebble and Garmin Watches
- Horn Mode
  - Pressing the button on the watch will activate the horn. Choose between Disabled, On-board horn (only on KingSong wheels), or horn via bluetooth audio
- Garmin ConnectIQ
  - Enable to connect to Garmin watch
  
### Wheel Settings
_Note_ Some of these settings are dependent on your wheel

- Light Mode
  - Adjust the headlight mode of the wheel (On, Off, Strobe)
- Alarm Mode
  - On Begode (Gotway) wheels, this setting allows disabling of the wheel's internal beep alarms at the first and second speed limit. The beep at 80% PWM cannot be disabled. Please see your owners manual for the speed and pattern (2 beeps/second, 3 beeps/second, etc) at which these alarms occur. This is unrelated to the Alarm section of the Wheellog settings.
- Pedals Mode
  - On Begode (Gotway) wheels, this provides Hard, Medium, and Soft pedal mode. This setting adjusts how quickly the wheel attempts to respond to road conditions and rider input. With Hard pedal mode, the wheel will respond as quickly as possible to keep the pedals flat. With Soft pedal mode, the wheel will take longer to correct tilt of the pedals caused by rider input and road conditions. The benefit is soft mode consumes slightly less battery.
- Wheel speed limit
  - This is the speed at which Tilt back will occur
- Wheel Calibration
  - Tap to start wheel calibration. Use this to adjust the angle of the pedals when riding.
- My Wheel is a Gotway MCM
  - Enable this setting to fix the speed, distance, and other parameters if you have a Gotway MCM and these values are incorrect
- Battery Voltage
  - Set the maximum battery voltage of your wheel.
- Negative current and speed mode
  - If current and speed are negative, enable this setting to invert the values so they show as positive in the app and logs
- Sound of connection
  - If enabled, the wheel will beep when Wheellog connects
- Battery Capacity
  - Enter the manufacturer specified capacity of the battery pack in Watt-hours.
- Charging power
  - Enter the maximum charge rate of the charger in Amps
- Edit Profile Name
  - Name the wheel you're connected to. This shows at the top of the Main dashboard screen
- MAC address
  - This is the bluetooth address of the connected wheel. You can't change this value

### Trip Settings
These options affect the logs stored in the wheel itself
- Reset top speed and PWM
  - Clear the lifetime max top speed and max PWM values saved in the wheel.
- Reset battery sag
  - Clear the lifetime minimum battery voltage value saved in the wheel
- Reset user distance
  - Clear the wheel's internal odometer.