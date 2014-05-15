***
**Respawn time objects in seconds.**

***
**_The format of the description in the mission file:_**
```
[RespawnTime]
  Bigship 1000000
  Ship 1000000
  Aeroanchored 1000000
  Artillery 1000000
  Searchlight 1000000
```
***
**_Description of the parameters:_**
* **Bigship** - Respawn time big ships
* **Ship** - Raspawn time small ships
* **Aeroanchored** - Respawn time balloon
* **Artillery** - Respawn time artillery
* **Searchlight** - Respawn time searchlight

***
**_The result of the evaluation section:_**
```
dict{
    'respawn_time': {
        'ship': {
            'big': 1000000,
            'small': 1000000,
        },
        'balloon': 1000000,
        'artillery': 1000000,
        'searchlight': 1000000,
    },
}
```