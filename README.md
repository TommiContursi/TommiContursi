# 👋 Hi, I'm Tommi Contursi

I lead digital development and IT at [Nordic Business Forum](https://www.nbforum.com/), where I've worked since 2017. Outside work, I'm into climbing, mountain biking, gravel and road cycling, paddling and trail running. Lately, I've also spent a fairly ridiculous amount of time building [Polku](https://polkumap.com/), a free outdoor map and route planner that works worldwide.

<a href="https://polkumap.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/polku-alps.jpg">
    <img src="images/polku-en.gif" width="100%" alt="Polku. One map for everything outdoors. The same route through the Swiss Alps on aerial imagery, terrain, slope and night maps.">
  </picture>
</a>

[**Open the map**](https://polkumap.com/) · [**All features**](https://polkumap.com/en/features/) · [English](https://polkumap.com/en/) · [Suomeksi](https://polkumap.com/fi/) · [GitHub](https://github.com/TommiContursi/Polkumap)

## What can you do with Polku?

I can use the same map to find mountain bike trails I've never ridden here in Jyväskylä, check the depth of a lake in Canada, see which hiking trails are closed in the Swiss Alps and work out which train I can catch back after a hike in Norway.

You can plan [a single trip over several days][alps] and mix and match **nine sports** along the way. Cycle to a lake, paddle across it and continue on foot. Polku works out when you'll get there, what the waves might be like when you cross and even whether you've remembered to go back for your bike and kayak.

| [Three rides from hundreds of possibilities][rides] | [New trails from your Strava or Garmin history][history] |
| --- | --- |
| [![Three mountain bike routes above Finale Ligure in Italy](images/polku-finale-ligure.webp)][rides] | [![A sample ride at Koli, with new trails in orange and familiar ones in blue](images/polku-koli-history.webp)][history] |
| Say you've got two hours and want to spend as much of it on trails as possible. Polku compares hundreds, sometimes thousands, of routes on your phone, penalises repeated stretches and shows you the three best distinct rides. | Import your activity history as a single ZIP file. You can ask Polku to favour trails you've never ridden and see what percentage of each suggested ride would be new to you. Your history stays on your device. |

| [How far can I get in two hours?][reach] | [Where could I actually see the stars tonight?][stars] |
| --- | --- |
| [![The roads and trails within reach light up around Jyväskylä](images/polku-reach.webp)][reach] | [![Stars visible in gaps between light pollution and cloud cover](images/polku-stars.webp)][stars] |
| The map lights up every road and trail you can reach and still get home in time, taking hills, surfaces and your pace into account. Try giving yourself another half an hour. | I particularly like this one. Pick a time tonight and Polku combines light pollution with the cloud forecast to show you where the sky should be both dark and clear. |

### What happens if I leave an hour later?

By the time the afternoon rain reaches home, I might be 80 km away on my road bike. What I'd quite like to know is whether it'll be raining there as well. [Move the departure time][weather] and you can see how much of the ride you're likely to spend in the rain. If a headwind slows you down, Polku checks the forecast again for your new arrival times along the route.

On a lake, the same wind can leave you paddling in perfectly calm water behind an island and give you quite a surprise when you come around the corner. [Polku estimates wave heights][waves] from the wind forecast for the time you reach the crossing and the distance the wind can blow across open water. Even the warnings depend on whether you're in a sea kayak, a canoe or on a paddleboard.

### What's on the map?

Click any picture to open that part of the world in Polku.

| [Official topographic maps of 14 countries][fuji] | [Marked trails, closures and diversions][trails] |
| --- | --- |
| [![Mount Fuji on Japan's national topographic map](images/polku-fuji.webp)][fuji] | [![Marked routes around Grindelwald in Switzerland](images/polku-trails.webp)][trails] |
| Choose **National map** in Layers to see Japan's map of Mount Fuji. Cross from France into Switzerland and you'll see the two national maps side by side. | In Switzerland and Liechtenstein you can follow official hiking, cycling and mountain biking routes and see where a trail is closed or has a diversion. |

| [Depth contours for thousands of lakes][ontario] | [Nautical charts and live ship traffic][lofoten] |
| --- | --- |
| [![Depth contours on Canoe Lake in Ontario](images/polku-ontario.webp)][ontario] | [![Fairways and navigation marks off Svolvær in Lofoten](images/polku-lofoten.webp)][lofoten] |
| I live in Finland, where you can look up depths for about 1,900 lakes. In Ontario alone you can do the same for about 3,500. | Follow the fairways and buoys off the Norwegian coast. In the northern Baltic you can also tap a ship to see where it's going and how fast. |

| [Live trains and the journey home][trains] | [Wildfires and river levels in the US][live] |
| --- | --- |
| [![A train to Bergen running eleven minutes late](images/polku-bergen.webp)][trains] | [![Wildfire and river gauge layers in the White Mountains](images/polku-live.webp)][live] |
| In Finland and Norway, tap a station on your hike. Polku finds the first direct train back towards your starting point after you expect to arrive. That train to Bergen was eleven minutes late, by the way. | See the latest mapped extent of wildfires. If you're planning a paddle, Polku lists nearby river gauges in the order you'll pass them, with recent water levels and flow measurements. |

| [Avalanche forecasts and steep slopes][avalanche] | [Ski runs, lifts and cross-country tracks][pistes] |
| --- | --- |
| [![Regional avalanche danger in Tyrol, Austria](images/polku-avalanche.webp)][avalanche] | [![Ski runs by difficulty and lifts at Whistler Blackcomb in Canada](images/polku-pistes.webp)][pistes] |
| In Europe you can see the day's regional avalanche forecasts where available. Worldwide you can highlight slopes estimated to be 30 degrees or steeper. | Switch to the winter map to see ski runs by difficulty, lifts, cross-country tracks and mountain huts. On a hike, snow on the ground also affects your estimated walking time. |

There are more than 130 entries in the [full feature list](https://polkumap.com/en/features/), including [offline routing](https://polkumap.com/en/features/#offline), [turn-by-turn directions](https://polkumap.com/en/features/#following) and [more than 60 kinds of route alerts and notices](https://polkumap.com/en/features/#alerts). Polku can even check whether an island is closed for nesting season on the day you're planning to paddle there.

## Why I built Polku

I've always been fascinated by maps. As a kid, I could spend hours studying them and drawing maps of my own in a squared notebook. The places I drew had quite a bit more in common with Middle-earth than with Finland.

I still remember how incredible it was to be able to explore the entire planet in Google Earth. And then there was [OpenStreetMap](https://www.openstreetmap.org/), where I could actually do something about a trail missing from the map. I started contributing in 2010. Back then, entire neighbourhoods in Espoo were still missing. I'd go out on my mountain bike, record the ride and draw in the trails when I got home.

The idea for Polku came from planning my own mountain bike rides, road rides, paddling trips and trail runs. I was already using several excellent services, but I kept wondering why I couldn't see the trails, water depths, fairways and weather on the same map. And once I had all that on the map, why couldn't I plan the entire trip on it as well?

### Why it's free

One of the things I liked about mapping trails for OpenStreetMap was that once I'd done the work, anyone could use them. I feel much the same way about Polku. I develop it in my spare time and cover the costs myself. I've happily paid for several mapping services over the years, but I'd hate for someone's ability to take a map into the backcountry without a signal to depend on whether they could afford a subscription.

[Polku](https://polkumap.com/) is free, including offline maps, route planning and sending routes to your watch. You don't need an account.

[Explore all features](https://polkumap.com/en/features/) · [Watch the original Tampere flyover](images/polku.gif) · [Map sources and credits](https://polkumap.com/en/credits/)

[alps]: https://polkumap.com/?v=1&r=scb%7CGgjro%40fgCbkLnoQsoAju%40kmIksFgvM&m=waaa&a=hike&s=pgmh
[rides]: https://polkumap.com/en/#loops-h
[history]: https://polkumap.com/en/#been-h
[reach]: https://polkumap.com/en/#reach-h
[stars]: https://polkumap.com/en/#stars-h
[weather]: https://polkumap.com/en/#leave-h
[waves]: https://polkumap.com/en/#waves-h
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

## A bit about me

I made my first computer games in 1999, at the age of twelve, and had my first job as a graphic designer at fifteen. Since then, I've worked in media, graphic design, web development and digital product development, and earned a master's degree in economics and business administration, specialising in information systems at the University of Jyväskylä.

One of the things I've enjoyed most about working with AI coding agents is that I've got back into building my own products. Polku has taken me much further into geospatial engineering than I expected, from processing national datasets and generating vector tiles to running [BRouter](https://brouter.de/) in the browser with WebAssembly.

For instance, when you drag a route across the map, your phone can work out the new route as you move your finger. Once you've downloaded the routing data for the area, you can do the same thing without a connection. [Here's how the routing works](https://polkumap.com/en/routing/).

I want to contribute more to the wider geospatial ecosystem over time, whether through better map data, mapping tools, reusable algorithms or contributions to existing open-source projects.

### Other projects

**[MTB TrailMap JOSM Style](https://github.com/TommiContursi/MTB-TrailMap-JOSM-Style)** · A map style for the JOSM editor that visualises mountain biking difficulty, uphill grades, trail width, visibility, surface quality and missing mapping information.

**[polku-osm-data](https://github.com/TommiContursi/polku-osm-data)** · The automated geospatial data infrastructure behind Polku, processing and distributing map data, terrain models, routing datasets and other geographic information.

---

[LinkedIn](https://fi.linkedin.com/in/tommicontursi/) · [Polku](https://polkumap.com)
