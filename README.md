# GEN Wide

Експериментальна повноширинна картка для окремої вкладки **Panel** у Home Assistant. У центрі розташована розподільча шафа **RSHA**, будинок стоїть біля дороги, а мережевий інвертор представлений моделлю **Solis S5-GC**. Світлові точки на шести проводах двоколової лінії змінюють напрям залежно від імпорту чи віддачі в мережу.

Індикатор на шафі зелений за наявності напруги, червоний при відключенні та сірий, якщо стан мережі невідомий. Під час відключення з’являються автовишка й червоний хрестик. За доступної ширини менш ніж **650 пікселів** картка автоматично переходить до компактного вигляду.

| GEN Wide · День | GEN Wide · Ніч і відключення |
| --- | --- |
| ![Денна панель із шафою RSHA, Solis S5-GC та двоколовою лінією](docs/images/gen-wide-day.webp) | ![Нічна панель із червоним індикатором RSHA та ремонтною бригадою](docs/images/gen-wide-night.webp) |

### Встановлення GEN Wide для тесту

1. У Home Assistant додайте до ресурсів дашборду **JavaScript Module** за адресою нижче. Ця адреса завантажує тестову збірку з GitHub через jsDelivr. Якщо ви вже додавали ресурс GEN Wide, замініть саме його адресу. Ресурс компактної картки `deye-lcd-gen` продовжує працювати поруч із GEN Wide.
2. Перезавантажте сторінку Home Assistant. Створіть вкладку типу **Panel** і додайте одну картку **GEN Wide**.
3. Скопіюйте налаштування сенсорів зі своєї картки GEN та змініть `type` на `custom:deye-lcd-gen-wide`. Нижче наведено приклад для YAML.

```text
https://cdn.jsdelivr.net/gh/poligor84/Generate-lcd-home@gen-wide-v0.1.0/deye-lcd-gen-wide.js
```

```yaml
views:
  - title: GEN Wide
    path: gen-wide
    type: panel
    cards:
      - type: custom:deye-lcd-gen-wide
        pv_power: sensor.solar_power
        grid_power: sensor.grid_power
        hybrid_inverter_power: sensor.hybrid_output_power
        grid_inverter_power: sensor.grid_inverter_output_power
```

Підставте власні ID сутностей. Акумулятор, контролер, мікроінвертор і мережеві сенсори налаштовуються тими самими полями, що й у звичайній картці GEN. [Документація Home Assistant](https://www.home-assistant.io/dashboards/panel/)

Для локального встановлення скопіюйте з архіву `deye-lcd-gen-wide.js` й усі `2d-gen-*.webp` та `3d-*.webp` до `/config/www/gen-wide/`. Додайте ресурс `/local/gen-wide/deye-lcd-gen-wide.js` як **JavaScript Module**. [ZIP тестової збірки](https://github.com/poligor84/Generate-lcd-home/archive/refs/tags/gen-wide-v0.1.0.zip)

## Походження та ліцензія

GEN Wide розвивається на основі компактної картки Gen-lcd-home з проєкту Deye LCD ТЕХНіКА. Для GEN Wide додано повноширинну сцену, окремий модуль і власну назву картки у Home Assistant. [Gen-lcd-home](https://github.com/poligor84/Generate-lcd-home) · [ТЕХНіКА](https://github.com/hrudkaav/deye-lcd-tehnika)

[CC BY-NC-SA 4.0](LICENSE)
