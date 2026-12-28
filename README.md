# 👋 Hi, I'm Tommi Contursi

I live in Jyväskylä, Finland, and lead digital development and IT at [Nordic Business Forum](https://www.nbforum.com/). I've been with the company since 2017. Most of the year I work on our digital products, business systems, automation and information security. During our event in Helsinki, you'll also find me producing the live stream.

I made my first computer games in 1999 when I was twelve and got my first job as a graphic designer at fifteen. I've since worked in media, graphic design, web development and digital product development, and earned a master's degree in economics and business administration, specialising in information systems at the University of Jyväskylä.

Outside work, I'm into climbing, mountain biking, gravel and road cycling, paddling and trail running. Working with AI coding agents has got me back into building my own products, which is how I've ended up spending a fairly ridiculous amount of my spare time developing [Polku](https://polkumap.com/), a free outdoor map and route planner.

## [Polku](https://polkumap.com/) · One map for everything outdoors

<a href="https://polkumap.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/polku-alps.jpg">
    <img src="images/polku-en.gif" width="100%" alt="Polku. One map for everything outdoors. The same route through the Swiss Alps on aerial imagery, terrain, slope and night maps.">
  </picture>
</a>

[**Open the map**](https://polkumap.com/) · [**All features**](https://polkumap.com/en/features/) · [English](https://polkumap.com/en/) · [Suomeksi](https://polkumap.com/fi/) · [GitHub](https://github.com/TommiContursi/Polkumap)

I've always been fascinated by maps. As a kid, I could spend hours studying them and drawing my own in a squared notebook. The places I drew had quite a bit more in common with Middle-earth than with Finland.

I still remember how incredible Google Earth was when I first got my hands on it. What I loved about [OpenStreetMap](https://www.openstreetmap.org/) was that if a trail was missing, I could go out and add it myself. When I started contributing in 2010, entire neighbourhoods in Espoo were still missing from the map. I'd go out on my mountain bike, record my ride and draw in the trails when I got home.

Back then I was trying to get all the trails I'd ridden onto a map. These days I'm building a map that can [find me the ones I haven't ridden yet][history].

### Why I built Polku and made it free

Over the years I've used quite a few excellent services to plan my mountain bike rides, road rides, paddling trips and trail runs. I often had several of them open at the same time just to plan a single trip. And if I wanted to cycle to a lake, spend a couple of days paddling and go for a trail run along the way, why on earth would I have to plan those separately?

That's where [Polku](https://polkumap.com/) started. Today it works worldwide, and I can combine nine sports in [one trip][alps], including the time spent changing from one to another, stopping for lunch and staying overnight. One of the more amusing problems I've had to solve is how to point out to someone that their otherwise perfectly reasonable itinerary leaves their bike on the other side of a lake.

I develop Polku in my spare time and pay for it myself. I've happily paid for several outdoor apps over the years, but I don't particularly like the idea that your ability to take a decent map with you into an area without mobile coverage should depend on whether you can afford a subscription. Polku is free, including offline maps, route planning and sending routes to your watch. You don't need an account.

### What keeps me busy

A surprisingly large part of the project comes down to questions like how difficult it is to ride a particular trail uphill. Someone may have mapped the trail beautifully in OpenStreetMap, right down to its width, surface and technical difficulty, without ever mentioning the climb. How much can I work out from the elevation data? And how do I make it obvious on the map which parts somebody has actually surveyed and which parts I've estimated?

I've also become rather particular about how quickly a route should change when I drag it with my finger. Polku runs [BRouter](https://brouter.de/) in the browser using WebAssembly, so the phone can recalculate the route as I move my finger. Once the [routing data](https://polkumap.com/en/routing/) for the area is on the device, it works offline as well.

From a design point of view, the challenge is that I'd quite happily spend an entire evening planning a ride, checking which stretches of a gravel route are actually on tarmac, where I can fill my water bottles and how much of the ride I'll be doing in the dark. Someone who just wants to go for a walk shouldn't have to figure out how any of that works.

### A few of the things I've built into Polku

The [full feature list](https://polkumap.com/en/features/) now runs to more than 130 entries. The first four pictures link to interactive examples. The others open the places shown on the map.

| [Three rides from hundreds of possibilities][rides] | [New trails from your Strava or Garmin history][history] |
| --- | --- |
| [![Three mountain bike routes above Finale Ligure in Italy](images/polku-finale-ligure.webp)][rides] | [![A sample ride at Koli, with new trails in orange and familiar ones in blue](images/polku-koli-history.webp)][history] |
| For a two-hour mountain bike ride, Polku can compare hundreds of routes on your phone. Ask for as much trail riding as possible and it picks the three best distinct rides, taking into account how much ground you'd cover twice. | Polku can use a Strava or Garmin export to favour trails you've never ridden. Each suggestion shows how much of the ride would be new to you. The data stays on your device. |

| [How far can I get in two hours?][reach] | [Where could I see the stars tonight?][stars] |
| --- | --- |
| [![The roads and trails within reach light up around Jyväskylä](images/polku-reach.webp)][reach] | [![Stars visible in gaps between light pollution and cloud cover](images/polku-stars.webp)][stars] |
| The roads and trails you can reach and still get home in time light up. A hill on the way back can make quite a difference. | Combining the cloud forecast with light pollution shows where the sky should be both dark and clear at a given time. |

| [Official topographic maps of 14 countries][fuji] | [Marked trails, closures and diversions][trails] |
| --- | --- |
| [![Mount Fuji on Japan's national topographic map](images/polku-fuji.webp)][fuji] | [![Marked routes around Grindelwald in Switzerland](images/polku-trails.webp)][trails] |
| This is Japan's national map of Mount Fuji. On the French-Swiss border you can see both national maps side by side. | Official hiking, cycling and mountain biking routes in Switzerland and Liechtenstein include reported closures and diversions. |

| [Depth contours for thousands of lakes][ontario] | [Nautical charts and live ship traffic][lofoten] |
| --- | --- |
| [![Depth contours on Canoe Lake in Ontario](images/polku-ontario.webp)][ontario] | [![Fairways and navigation marks off Svolvær in Lofoten](images/polku-lofoten.webp)][lofoten] |
| Polku has depth data for about 1,900 lakes in Finland and 3,500 in Ontario alone. | The chart shows fairways and buoys in Lofoten. In the northern Baltic you can also follow ships and see their speed and destination. |

| [Live trains and the journey home][trains] | [Wildfires and river levels in the US][live] |
| --- | --- |
| [![A train to Bergen running eleven minutes late](images/polku-bergen.webp)][trains] | [![Wildfire and river gauge layers in the White Mountains](images/polku-live.webp)][live] |
| In Finland and Norway, Polku can work out which direct train you could catch back based on when you'd reach the station on foot. | Along a paddling route, US river gauges appear in the order you'd pass them. The map also shows the latest reported wildfire boundaries. |

| [Avalanche forecasts and steep slopes][avalanche] | [Ski runs, lifts and cross-country tracks][pistes] |
| --- | --- |
| [![Regional avalanche danger in Tyrol, Austria](images/polku-avalanche.webp)][avalanche] | [![Ski runs by difficulty and lifts at Whistler Blackcomb in Canada](images/polku-pistes.webp)][pistes] |
| Regional avalanche forecasts in Europe and a worldwide map of slopes estimated to be 30 degrees or steeper. | Ski runs by difficulty, lifts, cross-country tracks and mountain huts. Snow cover also affects hiking time estimates. |

### OpenStreetMap, open data and open source

There's something quite wonderful about being able to sit at home in Jyväskylä and look up the depth of a lake in Ontario. Somebody has gone to the trouble of surveying that lake, digitising the results and making them available for people like me to build things with. And somewhere in Espoo, somebody might be following a trail I added to OpenStreetMap back in 2010.

A fair amount of my work on Polku involves processing [data from different countries](https://polkumap.com/en/credits/), combining it with OpenStreetMap, generating vector tiles and keeping it all up to date. I'd like to make more of that work useful to other people building maps as well, whether that's through better data in OpenStreetMap, tools they can reuse or contributions to the open source projects I rely on.

[Explore all features](https://polkumap.com/en/features/) · [Watch the original Tampere flyover](images/polku.gif) · [Map sources and credits](https://polkumap.com/en/credits/)

[alps]: https://polkumap.com/?v=1&r=scb%7CGgjro%40fgCbkLnoQsoAju%40kmIksFgvM&m=waaa&a=hike&s=pgmh
[rides]: https://polkumap.com/en/#loops-h
[history]: https://polkumap.com/en/#been-h
[reach]: https://polkumap.com/en/#reach-h
[stars]: https://polkumap.com/en/#stars-h
[fuji]: https://polkumap.com/?sport=hike#11.4/35.365/138.735/-10/62
[trails]: https://polkumap.com/?sport=hike&layers=lipasRoutes#12.1/46.655/8.04/170/52
[ontario]: https://polkumap.com/?sport=paddle&layers=depthContours#12.5/45.55/-78.715/20/52
[lofoten]: https://polkumap.com/?sport=paddle&layers=depthAreas,depthContours,nautical#12.1/68.226/14.585/-35/58
[trains]: https://polkumap.com/?sport=hike&layers=trains#11.6/60.44/5.62/25/56
[live]: https://polkumap.com/?sport=hike&layers=firesUs,flowUs#10.9/44.36/-71.0/10/52
[avalanche]: https://polkumap.com/?sport=hike&layers=avalanche#8.9/47.0/11.35/0/50
[pistes]: https://polkumap.com/?sport=hike&layers=pistes,huts#12.5/50.085/-122.92/150/58

<details>
<summary>More pictures from Polku</summary>

- [A paddle, a ride and a hike in the Swiss Alps](images/polku-grindelwald.webp)
- [Reine in Lofoten](images/polku-lofoten-3d.webp) and [Saana in Kilpisjärvi](images/polku-saana-3d.webp)
- [The mountain bike trails in Kauppi](images/polku-kauppi-mtb.webp) and [Helsinki Central Park after dark](images/polku-keskuspuisto-night.webp)
- [Paddling to Suomenlinna](images/polku-suomenlinna-nautical.webp) and [the weather on a trip to Viikinsaari](images/polku-viikinsaari-weather.webp)
- The same ridge in Koli on [a topographic map](images/polku-koli-3d.webp) and [an aerial photo](images/polku-koli-aerial-3d.webp)

</details>

## Other projects

**[MTB TrailMap JOSM Style](https://github.com/TommiContursi/MTB-TrailMap-JOSM-Style)** · A map style for the JOSM editor that visualises mountain biking difficulty, uphill grades, trail width, visibility, surface quality and missing mapping information.

**[polku-osm-data](https://github.com/TommiContursi/polku-osm-data)** · The tools I use to process and distribute map data, terrain models and routing data for Polku.

---

[LinkedIn](https://fi.linkedin.com/in/tommicontursi/) · [Polku](https://polkumap.com)
