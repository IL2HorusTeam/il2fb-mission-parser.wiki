***
**Respawn time objects in seconds.**

***
**_The format of the description in the mission file:_**
```
[MDS]
  MDS_Radar_SetRadarToAdvanceMode 0
  MDS_Radar_DisableVectoring 1
  MDS_Radar_ShipRadar_MaxRange 100
  MDS_Radar_ShipRadar_MinHeight 100
  MDS_Radar_ShipRadar_MaxHeight 5000
  MDS_Radar_ShipSmallRadar_MaxRange 25
  MDS_Radar_ShipSmallRadar_MinHeight 0
  MDS_Radar_ShipSmallRadar_MaxHeight 2000
  MDS_Radar_ScoutsAsRadar 0
  MDS_Radar_ScoutRadar_MaxRange 2
  MDS_Misc_DisableAIRadioChatter 1
  MDS_Misc_DespawnAIPlanesAfterLanding 1
  MDS_Misc_HidePlayersCountOnHomeBase 0
  MDS_Misc_BombsCat1_CratersVisibilityMultiplier 1.0
  MDS_Misc_BombsCat2_CratersVisibilityMultiplier 1.0
  MDS_Misc_BombsCat3_CratersVisibilityMultiplier 1.0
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
            'big': 1800,
            'small': 1800,
        },
        'balloon': 1800,
        'artillery': 1800,
        'searchlight': 1800,
    },
}
```