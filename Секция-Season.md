    **Note**: `English version <http://il-2-missions-parser.readthedocs.org/en/latest/parsers/season.html>`_

***
**Параметры секции определяют дату миссии.**

***
**_Формат описания параметров в файле миссии:_**
```
[SEASON]
  Year 1942
  Month 8
  Day 25
```
***
**_Описание параметров:_**
* _Year_ - Год проведения миссии;
* _Month_ - Месяц проведения миссии;
* _Day_ - День проведения миссии;

***
**_Результат работы парсера секции:_**
```
dict{
    'date': datetime.date(1942, 8, 25),
}
```