There are lots of ways you can configure Posterr, but outside of effects and themes, there are two approaches:
* Lots of on-demand titles, but fewer views of what is playing.
* Less on-demand titles, and more frequent views of what is playing.
* Depending on your Sonarr titles, you can show every scheduled release or just season premieres
* With Radarr, you can set it as far ahead as you want.

These are the relevant settings that I run on mine:
```json
{
    "password": "matt",
    "slideDuration": 12,
    "playThemes": "true",
    "genericThemes": "true",
    "fade": "true",
    "onDemandLibraries": "movies,tv shows",
    "numberOnDemand": 10,
    "onDemandRefresh": 15,
    "sonarrURL": "http://192.168.1.135:8989",
    "sonarrCalDays": 30,
    "sonarrPremieres": "true",
    "radarrCalDays": 30,
    "hasArt": "true",
    "shuffleSlides": "true"
}
```




