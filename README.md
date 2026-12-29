# 👋 Hi, I'm Tommi Contursi

I made my first computer games in 1999 when I was twelve and got my first job as a graphic designer at fifteen. Looking back, I've somehow managed to make a career out of several of the things I enjoyed doing as a kid. I studied audiovisual communication, information technology and industrial engineering before eventually finding my way to Information Systems Science at the University of Jyväskylä, where I completed my master's degree in economics and business administration in 2018. Alongside my studies I worked as a freelance graphic designer and web developer and later took a full-time job building websites, web applications and online stores. I also helped develop an ERP system.

I joined [Nordic Business Forum](https://www.nbforum.com/) in 2017 as a Design and Development Specialist and have been Head of Digital Development and IT since 2020. I'm still very much involved in the actual design and development work. I build new features on top of Salesforce, develop our websites and online stores, automate business processes, integrate the various systems we use and look after information security. During our annual event in Helsinki, you'll also find me producing the live stream.

I live in Jyväskylä, Finland. Outside work, I'm into climbing, mountain biking, gravel and road cycling, paddling, trail running, maps and pretty much anything involving technology. In my spare time I develop [Polku](https://polkumap.com/), a free outdoor map and route planner that works worldwide.

## [Polku](https://polkumap.com/) · One map for everything outdoors

<a href="https://polkumap.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/polku-alps.jpg">
    <img src="images/polku-en.gif" width="100%" alt="Polku. One map for everything outdoors. The same route through the Swiss Alps on aerial imagery, terrain, slope and night maps.">
  </picture>
</a>

[**Open Polku**](https://polkumap.com/) · [Try the Alpine route][alps] · [All features](https://polkumap.com/en/features/) · [How routing works](https://polkumap.com/en/routing/) · [About the project](https://polkumap.com/en/about/) · [Suomeksi](https://polkumap.com/fi/)

As a kid I could spend hours studying maps. I also used to draw my own in a squared notebook, although the places I drew looked a lot more like Middle-earth than Finland. I still remember how excited I was when I first tried Google Earth. With [OpenStreetMap](https://www.openstreetmap.org/) I could actually do something about what was on the map. When I started contributing in 2010, entire neighbourhoods in Espoo were still missing. I'd go out on my mountain bike, record my ride and draw in the trails when I got home.

I started developing Polku in October 2026. Over the years I've used quite a few excellent services to plan my mountain bike rides, road rides, paddling trips and trail runs. Quite often I've needed several of them to plan a single trip, particularly if I wanted to do [something like the trip in the animation][alps]. I'd like to be able to plan the whole thing on the same map, right down to which side of an island I'd prefer to paddle past and which of the trails coming down a mountain I'd actually enjoy riding.

I'd like to build one of the best outdoor maps and route planners in the world. Given the length of the [feature list](https://polkumap.com/en/features/), I can appreciate that it might look as though I'm trying to get there by adding as many features as I possibly can. I have a fairly simple way of looking at it myself. If the only thing you ever used Polku for was planning sea kayaking trips, how would it compare with the best service developed specifically for that purpose? I'd like to be able to ask the same question about each of the sports in Polku and be quite happy with the answer.

### Building a routing engine for paddling and swimming

One of the things I'm particularly pleased with is that I've managed to build a paddling route planner that takes into account quite a bit of what's under the surface as well. A gap between two islands can look like an excellent shortcut until you add the submerged rocks and shallow water to the map. In Finland alone, Polku can combine the shorelines in OpenStreetMap with information about submerged rocks from the National Land Survey, lake depth surveys from the Finnish Environment Institute and nautical chart data from Traficom. In Norway it can use depth measurements from Kartverket.

I might quite happily paddle past an island on one side in the morning and prefer to go round the other side on my way back in the afternoon. Even at exactly the same wind speed, a change in direction can mean that the wind has had twenty kilometres of open water to build up waves instead of a few hundred metres. On lakes, Polku works out that distance at intervals along the route, taking the surrounding islands and shoreline into account. To do that I need the wind forecast for the time I expect to get there, which in turn depends partly on how much the wind slows me down.

I ended up building a separate A* routing engine that runs in the browser. At Finland's latitude it works with cells roughly five metres across. The cost of crossing a stretch of exposed water depends on whether I'm in a sea kayak, in a canoe, on a paddleboard or swimming. Where the data is available, the search also takes shallow water, rocks, fairways and rapids into account. If I need to carry a kayak between two lakes, the same search can take me along a path and around the houses in between.

| [Paddling to Suomenlinna, Helsinki][water] | [The weather on a trip to Viikinsaari, Tampere][weather] |
| --- | --- |
| [![A paddling route to Suomenlinna with charted depths and a fairway crossing](images/polku-suomenlinna-nautical.webp)](images/polku-suomenlinna-nautical.webp) | [![A trip to Viikinsaari with the forecast along the route](images/polku-viikinsaari-weather.webp)](images/polku-viikinsaari-weather.webp) |

| On lakes, Polku samples the route roughly every 100 metres and looks up to 50 km upwind for open water. On the open sea in Europe it uses marine forecasts that also account for swell. | A headwind can change both your arrival time and the forecast for the rest of the trip. Polku recalculates the times and looks up the weather again. |

### Generating mountain bike routes on a phone

Getting Polku to suggest three mountain bike rides of roughly 20 km took surprisingly little time. I've since spent considerably more time trying to get it to suggest three rides I'd actually have a hard time choosing between. When I first tested the suggestions from **60 starting points in Europe and the US**, the median share of paths and tracks in the three best suggestions was **27%**.

Polku can evaluate hundreds, sometimes thousands, of possibilities on the phone. Changing how it generates and ranks them brought the share of paths and tracks up to **54%** in the same test. I also moved some of the work into the background while you're choosing a starting point, which brought the median search time down from **350 to 222 ms**.

| [Three rides out of thousands][rides] | [Your own history on the map][history] |
| --- | --- |
| [![Three mountain bike routes above Finale Ligure in Italy](images/polku-finale-ligure.webp)][rides] | [![New trails in orange and familiar ones in blue at Koli, Finland](images/polku-koli-history.webp)][history] |

| The three routes Polku picked for a mountain bike ride above Finale Ligure in Italy. You can compare the elevation profiles and drag individual sections onto other trails. | An example with a simulated activity history at Koli, Finland. Orange marks the sections that would be new to the rider and blue the ones already ridden. |

### Using Strava and Garmin history in the routing calculation

Having spent years trying to get all the trails I'd ridden onto a map, I've now spent quite a bit of time trying to get a map to [find me the ones I haven't ridden][history]. The interesting part for me was how much further I'd have to ride to cover a substantial amount of unfamiliar ground. I'd happily add a couple of kilometres to a ride if it meant spending most of the afternoon on new trails. I'd be considerably less enthusiastic about the same detour for a hundred metres of unfamiliar road.

You can import your Strava or Garmin history, choose how much of a detour you're willing to make and have Polku use your previous rides when calculating a new route. The history stays on your device. I tried this on **60 routes of 4–12 km around Tampere** with a simulated history of 150 activities. On the mountain bike routes, switching on **New to me** increased the share of unfamiliar roads and trails from 21% to 82% while adding 8% to the distance.

| Sport | New ground with usual routing | New ground with "New to me" | Extra distance |
| --- | ---: | ---: | ---: |
| Gravel cycling | 21% | **77%** | 1% |
| Road cycling | 26% | **78%** | 7% |
| Mountain biking | 21% | **82%** | 8% |
| Hiking | 29% | **86%** | 9% |

### Combining maps, timetables and forecasts

From Jyväskylä I can look up the [depth of a lake in Ontario][ontario], check which hiking trails are closed in Switzerland or follow a train on its way to Bergen. What makes the train timetable interesting to me as a developer is that the time I'd like to catch a train depends on the route I'm still in the process of planning. If I add another climb to a hike I'm planning in Norway, I'd quite like to know whether I've just added half an hour to my day or missed the last train home.

| [Travel times for a return trip][reach] | [Light pollution and cloud forecasts][stars] |
| --- | --- |
| [![Reachable roads and trails around Jyväskylä](images/polku-reach.webp)][reach] | [![Cloud cover and light pollution on the same map](images/polku-stars.webp)][stars] |
| Set the time you have for a run and Polku highlights the roads and trails you could reach and still get back in time. The climb back counts too. | The light pollution map and the hourly cloud forecast together show where the sky is likely to be both dark and clear. |

| [National topographic maps and 3D terrain][fuji] | [Live trains and the journey home][trains] |
| --- | --- |
| [![Mount Fuji on Japan's national topographic map](images/polku-fuji.webp)][fuji] | [![A train to Bergen running eleven minutes late](images/polku-bergen.webp)][trains] |
| That's Mount Fuji on Japan's national map. On the French-Swiss border you can see both countries' official maps side by side, draped over the terrain. | End a hike near a station in Finland or Norway and Polku can work out which direct train you could catch back, based on when you're likely to arrive on foot. |

[**Explore all features**](https://polkumap.com/en/features/) · [Map sources and credits](https://polkumap.com/en/credits/)

### The engineering behind Polku

I've spent an unreasonable amount of time optimising what happens when I move my finger a few millimetres across the screen of my phone. I was interested in how many of the routes Polku calculated would actually make it onto the screen while I was still dragging the route. To compare different ways of doing it I [recorded the movements and replayed the same ones](https://polkumap.com/en/routing/#speed-h) in each test.

**Routing on a phone.** Polku runs [BRouter](https://brouter.de/) in the browser using WebAssembly. It prepares the local road and trail network in the background so it can use a faster search while you're dragging a point. On my Samsung Galaxy S26 Ultra, once the network was ready, the delay between moving a point and seeing the updated preview was **9–10 ms in Jyväskylä and 17 ms in Helsinki**. BRouter checks the final route. You can also download the [routing data](https://polkumap.com/en/routing/) and plan offline.

**Rendering the map.** I use [MapLibre GL JS](https://maplibre.org/) and WebGL for the map and 3D terrain. Take the [map that shows how far you can go and still get home in time][reach]. Polku works out the travel times and sends them to the GPU along with the road and trail geometry. As you drag the time slider, changing a single number in a WebGL shader is enough to light up every road and trail within reach.

**168.5 million departures in 1.11 MB.** I wanted to see how little space the bus and tram timetables for the whole of Finland could take up on my phone. The build from 26 December 2026 fits 168.5 million scheduled departures from **67,495 stops** into 1.11 MB, including the stop names. The timetable format reuses stop sequences, travel times between stops and service calendars. An independent check compared the result with 306.6 million departures across the original GTFS feeds and found no discrepancies.

**Water data for the whole world.** I use Python to combine OpenStreetMap water geometry with features such as reedbeds, locks, dams and portages. I split the work of building the world's water tiles across 20 jobs and package the results as PMTiles.

### Testing and performance

I compared the optimised paddling search with Dijkstra's algorithm on **117,000 randomly generated test maps**. The two algorithms can find quite different ways across the same map, so I compared what each route cost according to the same set of routing preferences. In those tests the optimised search never returned a more expensive route. Whether I'd actually want to paddle the route is of course a rather different question, and one that running the test another hundred thousand times wouldn't answer.

I also ran a separate comparison of the old and new versions of the paddling router on **7,359 legs across ten areas**. With the map data already on the computer, the number of searches taking at least two seconds fell from 393 to 181. The chart and weather timings below are approximate and come from separate tests.

| What I measured | Before | After |
| --- | ---: | ---: |
| 95th percentile search time across 7,359 paddling legs | 2,065 ms | 1,477 ms |
| Slowest search in the same run | 8,171 ms | 3,834 ms |
| Crosshair update on a 404 km route (chart only) | 87 ms | 3.7 ms |
| Drawing the next hour of wind, rain, clouds and temperature | 38 ms | 13 ms |

<details>
<summary>How I measured this and what made the difference</summary>

The paddling test used cached data. The profile test used Chrome at 390 × 844 with 4× CPU throttling, and the weather test ran at 1440 × 900 on an M1 Pro. The Mac was busy during both UI tests, so the timings are approximate.

- **Paddling.** I replaced the binary heap with cost buckets and reduced the number of neighbouring cells the search had to consider. I then compared the routing costs again for all 1,095 legs where the distance changed by more than 20 metres or the carry by more than five. The largest increase in routing cost was 0.72%.
- **Elevation profiles.** The test route from Helsinki through Tampere to Jyväskylä had 15,581 samples. Moving the crosshair used to redraw the entire profile. Giving the crosshair its own layer brought the page's total work per move, including the map, down from 106 to 27 ms.
- **Weather.** Every time you moved forward an hour, the app rebuilt the map style to move the sun and encoded the weather as a PNG for MapLibre to decode again. Updating the lighting directly and reading the pixels from the canvas cut the number of frames taking over 34 ms from 69 to 5 in roughly 200 frames.

</details>

In December 2026 a full test run covered **over 4,200 Node.js tests and 468 browser checks**. Some of my favourite tests have come out of fairly obscure bugs. A trail once disappeared from the travel time map because it curved into view while both ends were outside the screen. I checked the fix against **13,500 randomly chosen map views** around Hammerfest in Norway.

Working with Claude Code and Codex has made it possible for me to take on a much bigger project in my spare time than I'd have attempted on my own. I've spent hundreds of hours comparing routing algorithms, processing geographic data from around the world and trying to get as much of this as possible to run on a phone. For the first time in years I have a feeling that my technical capabilities are starting to catch up with my imagination.

### Why I'm building Polku and why it's free

I've occasionally found myself in the slightly amusing position of paying for access to a map containing trails I've spent my own weekends surveying and adding to OpenStreetMap. A considerable amount of the geographic data used by commercial outdoor services has been collected and maintained by volunteers around the world. Much of the rest has been produced by public institutions and paid for through taxes. Companies then package that data into services and sell subscriptions to, among others, the very people who helped make it available in the first place.

Having studied economics and business administration and spent much of my career developing digital services, I have a fairly good idea of what it costs to build and maintain one. Developing Polku has certainly given me an even greater appreciation of the work involved. I still find it a little odd, though, that I can study a perfectly good topographic map at home for free and might have to pay a monthly subscription to take it with me into the forest, where I'm considerably more likely to need it.

What I've always liked about OpenStreetMap is that once I've taken the trouble to map a trail, anyone else can make use of the work I've done. I think of Polku in much the same way. I develop it in my spare time and pay for the servers, domain names and other running costs myself. I don't think your income should determine whether you can explore the outdoors, find your way and get home safely. All of Polku is free to use without an account, and I intend to make sure you'll always be able to plan a trip and take the maps and routes with you offline for free.

## OpenStreetMap, open data and open source

I've been particularly interested in mapping outdoor infrastructure, natural features and mountain biking trails. A couple of years ago I made **MTB TrailMap**, a map style for the OpenStreetMap editor [JOSM](https://josm.openstreetmap.de/). It lets me see at a glance what other people have already recorded about the technical difficulty, uphill grade, width, visibility and surface of a trail. Just as useful when I'm out mapping is being able to see which of those things nobody has recorded yet.

I now get to use much of that information at the other end as well. If I've taken the trouble to record how difficult a trail is to ride uphill, I'd quite like the route planner to make use of that information when it suggests which way round I should ride. Building Polku has taken me much further into geospatial engineering than I originally anticipated, from generating vector tiles and developing routing algorithms to building automated pipelines that process OpenStreetMap data for entire countries and combine it with [national and local datasets](https://polkumap.com/en/credits/).

I'd like to contribute more of this work back to the wider mapping community. In some cases that's probably still best done by getting on my bike and improving the map itself. In others I think some of the tools and algorithms I've developed along the way could be useful to people working on similar problems, and I'd like to contribute to some of the open source projects I use in Polku as well.

## Where I'd like to take Polku

One of the things I'd be particularly interested in finding out is how accurately I could estimate the duration of a mountain bike ride somewhere I've never been. Polku can already recognise a climb I've ridden several times and show me how long it usually takes me, even when it's part of a new route. What I'd like to know is how well that translates to climbs I've never ridden. How accurately could I plan a week of riding in the Alps if I took the gradient, surface, technical difficulty and weather on my rides at home into account? With paddling I'd like to go a step further and see how a change in departure time would affect the choice of route in areas with strong tidal currents.

My ambition is to be able to use Polku for everything from discovering a place I'd like to visit to planning the trip, navigating, recording it and looking back at it years later. Quite a bit of that already works. I'd like to develop native mobile apps, make more of the national datasets available offline, add support for more languages and winter sports and improve the integration with Garmin, Strava and other services.

As a graphic designer I suspect one of the more interesting challenges will be deciding how much of all this anyone needs to see at any one time. I can quite happily spend an entire evening going through individual trails and planning a trip. On other days I just want to go for an hour's walk and the last thing I want to do is figure out all the settings I've spent my evenings adding to Polku. There's still a lot to build, which is exactly what makes this project so much fun.

[Polku in English](https://polkumap.com/en/) · [Suomeksi](https://polkumap.com/fi/)

---

[Personal website](https://www.tommicontursi.com/) · [LinkedIn](https://fi.linkedin.com/in/tommicontursi/) · [Polku](https://polkumap.com/)

[alps]: https://polkumap.com/?v=1&r=scb%7CGgjro%40fgCbkLnoQsoAju%40kmIksFgvM&m=waaa&a=hike&s=pgmh
[rides]: https://polkumap.com/en/#loops-h
[history]: https://polkumap.com/en/#been-h
[reach]: https://polkumap.com/en/#reach-h
[stars]: https://polkumap.com/en/#stars-h
[fuji]: https://polkumap.com/?sport=hike#11.4/35.365/138.735/-10/62
[ontario]: https://polkumap.com/?sport=paddle&layers=depthContours#12.5/45.55/-78.715/20/52
[trains]: https://polkumap.com/?sport=hike&layers=trains#11.6/60.44/5.62/25/56
[water]: https://polkumap.com/en/guides/paddling-route/
[weather]: https://polkumap.com/en/guides/route-weather/
