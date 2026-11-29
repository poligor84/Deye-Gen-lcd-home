# Gen-lcd-home

Картка `deye-lcd-gen` для Home Assistant. Показує сонячну генерацію, мережу, гібридний інвертор зліва й мережевий справа. Тема GEN 3D має денну та нічну сцени.

## Встановлення через HACS

1. Відкрийте **HACS → ⋮ → Custom repositories**.
2. Вставте URL цього репозиторію, виберіть категорію **Dashboard** і натисніть **Add**.
3. Відкрийте **deye-lcd-gen**, натисніть **Download** і перезавантажте сторінку Home Assistant.
4. У редакторі дашборду додайте картку **deye-lcd-gen** та виберіть сенсори.

Якщо раніше підключали картку вручну, після встановлення через HACS приберіть попередній запис її JS зі списку **Ресурси**.

```yaml
type: custom:deye-lcd-gen
pv_power: sensor.solar_power
grid_power: sensor.grid_power
hybrid_inverter_power: sensor.hybrid_output_power
battery_power: sensor.battery_power
battery_soc: sensor.battery_soc
grid_inverter_power: sensor.grid_inverter_output_power
inverter_status: sensor.grid_inverter_status
```

Підставте власні ID сутностей. Картка приймає покази потужності у Вт і кВт. Сенсор стану для центральної кнопки необов'язковий. Якщо сенсор мережі показує імпорт від'ємним числом, додайте `invert_grid: true`.

Акумулятор розташований під кружечком стану, між двома інверторами. За замовчуванням додатна потужність АКБ означає розряд (рух угору), від’ємна — заряд (рух униз). Якщо сенсор має зворотний знак, додайте `invert_battery: true`. Без показу потужності або коли потік нижче 5 Вт лінія стоїть. Для `battery_soc` можна вибрати сенсор заряду у відсотках або сенсор напруги у вольтах. Картка визначає формат за одиницею сенсора.

Для ручного встановлення скопіюйте JS і всі `3d-*.webp` в одну папку `/config/www/deye-lcd-gen/` та додайте `/local/deye-lcd-gen/deye-lcd-gen.js` як ресурс **JavaScript Module**.

## Авторство й ліцензія

Адаптація [Deye · LCD ТЕХНіКА](https://github.com/hrudkaav/deye-lcd-tehnika) від каналу [«ТЕХНіКА»](https://www.youtube.com/@TEXHiKA2024). У цій версії додано два інвертори, окремі сенсори та денну й нічну 3D-сцени GEN. Ліцензія [CC BY-NC-SA 4.0](LICENSE).
