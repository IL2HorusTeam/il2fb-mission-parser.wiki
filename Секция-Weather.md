    **Note**: `English version <http://il-2-missions-parser.readthedocs.org/en/latest/parsers/weather.html>`_

Класс ``il2fb.parsers.mission.parsers.WeatherParser` отвечает за разбор секции ``WEATHER``. Она описывает дополнительные погодные условия в миссии и содержит пары ключ-значение, каждая на отдельной строке.

Пример секции::

    [WEATHER]
      WindDirection 120.0
      WindSpeed 3.0
      Gust 0
      Turbulence 4

Пример разбора:

.. code-block:: python

    {
        'weather': {
            'wind': {
                'direction': 120.0,
                'speed': 3.0,
            },
            'gust': <constant 'Gust.none'>,
            'turbulence': <constant 'Turbulence.very_strong'>,
        },
    }

**Описание**:

WindDirection
  Направление ветра в градусах.

  :Путь: ``weather.wind.direction``
  :Тип: ``float``
  :Значение: исходное значение, преобразованное в вещественное число

WindSpeed
  Скорость ветра в м/с.

  :Путь: ``weather.wind.speed``
  :Тип: ``float``
  :Значение: исходное значение, преобразованное в вещественное число

Gust
  Целое число в диапазоне ``[0-3]``, которое определяет интенсивность порывов ветра.

  :Путь: ``weather.gust``
  :Тип: сложная константа `gust`_

Turbulence
  Целое число в диапазоне ``[0-4]``, которое определяет турбулентность.

  :Путь: ``weather.turbulence``
  :Тип: сложная константа `turbulence`_

.. _gust: https://github.com/IL2HorusTeam/il2fb-commons/blob/master/il2fb/commons/weather.py#L20
.. _turbulence: https://github.com/IL2HorusTeam/il2fb-commons/blob/master/il2fb/commons/weather.py#L27