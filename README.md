# Hi, I'm Tommi Contursi

I made my first computer games in 1999 when I was twelve and got my first job as a graphic designer at fifteen. Looking back, I've somehow managed to make a career out of several of the things I enjoyed doing as a kid. I studied audiovisual communication, information technology and industrial engineering before I settled on information systems at the University of Jyväskylä. I finished my master's degree in economics and business administration in 2018.

While I was studying, I worked as a freelance graphic designer and web developer. I later took a full-time job building websites, web applications and online stores, and helped develop an ERP system. I joined [Nordic Business Forum](https://www.nbforum.com/) in 2017 as a Design and Development Specialist. I've been Head of Digital Development and IT since 2020.

I still do a lot of the design and development myself. I work on our websites and online stores, develop new features in Salesforce, integrate our systems and automate business processes. I also look after information security. During our annual event in Helsinki, you'll find me producing the live stream.

I live in Jyväskylä, Finland. Outside work, I'm into climbing, mountain biking, gravel and road cycling, paddling, trail running, maps and pretty much anything involving technology. In my spare time I work on [Polku](https://polkumap.com/), a free outdoor map and route planner you can use anywhere in the world.

## [Polku](https://polkumap.com/) · One map for everything outdoors

<a href="https://polkumap.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/polku-alps.jpg">
    <img src="images/polku-en.gif" width="100%" alt="Polku. One map for everything outdoors. The same route through the Swiss Alps on aerial imagery, terrain, slope and night maps.">
  </picture>
</a>

[**Open Polku**](https://polkumap.com/) · [Try the Alpine route][alps] · [All features](https://polkumap.com/en/features/) · [How routing works](https://polkumap.com/en/routing/) · [About the project](https://polkumap.com/en/about/) · [Suomeksi](https://polkumap.com/fi/)

As a kid I could spend hours looking at maps. I used to draw my own in a squared notebook, although the places I drew looked a lot more like Middle-earth than Finland. I remember how excited I was when I first tried Google Earth. I can still spend an entire evening looking at places I have no plans to visit.

What got me interested in [OpenStreetMap](https://www.openstreetmap.org/) was that I could add things to the map myself. When I started in 2010, entire neighbourhoods in Espoo were still missing. I was mostly interested in the mountain bike trails, many of which were missing too.

I started working on Polku in October 2026. I'd been using some excellent apps to plan my mountain bike rides, road rides, paddling trips and trail runs. I often needed several of them to plan a single trip. I wanted to plan [a trip like the one above][alps] on a single map. If I paddle across a lake, get on my bike and walk the last few kilometres up a mountain, as far as I'm concerned I'm still on the same trip.

I'd like to build one of the best outdoor maps and route planners in the world. For each sport, I want Polku to hold its own against the best apps built specifically for that sport. I suspect I've made this a fairly time-consuming hobby for myself. I could quite happily spend the next few years working on the paddling route planner alone.

### Building a routing engine for paddling and swimming

When I started working on Polku, I wanted to see my paddling route, depth contours and shipping lanes on the same map. I've since built a route planner that can use those depth measurements to find a way around shallow water. In Finland it can even take me around individual rocks that someone has mapped below the waterline.

In Finland I use the shorelines in OpenStreetMap, the rocks on the National Land Survey's maps, lake depth surveys by the Finnish Environment Institute and nautical chart data from Traficom. In Norway I also use depth measurements from Kartverket. A gap between two islands can look like a perfectly good shortcut until you see how shallow the water is between them.

On one side of an island the wind might have twenty kilometres of open water to build up waves. On the other side it might have a few hundred metres. That's why I wanted to work out how far the wind can blow across a lake before it reaches each point on my route. For that I need to know which way the wind will be blowing when I get there. And of course, how long it takes me to get there depends partly on the wind.

I built a separate routing engine for paddling and swimming. It runs in the browser and uses A* to find a route across a grid. In Finland each cell is about five metres across. Polku gives waves more weight when I'm on a paddleboard than when I'm in a sea kayak. Just changing that one setting can give me a longer route in the shelter of the islands. If I have to carry my kayak between two lakes, the same search can take me along a path and around the houses in between.

| [Paddling to Suomenlinna, Helsinki][water] | [The weather on a trip to Viikinsaari, Tampere][weather] |
| --- | --- |
| [![A paddling route to Suomenlinna with charted depths and a fairway crossing](images/polku-suomenlinna-nautical.webp)](images/polku-suomenlinna-nautical.webp) | [![A trip to Viikinsaari with the forecast along the route](images/polku-viikinsaari-weather.webp)](images/polku-viikinsaari-weather.webp) |
| On lakes, Polku estimates wave heights roughly every 100 metres along the route. It measures up to 50 km of open water upwind. On the open sea in Europe it uses marine forecasts that also account for swell. | If a headwind slows you down, Polku works out when you'll reach the next crossing and checks the forecast again for that time. |

### Generating mountain bike routes on a phone

It didn't take me long to get Polku to suggest three mountain bike rides of roughly 20 km. I've spent a lot more time trying to get it to suggest three I'd want to ride. I asked for a 20 km ride at 60 starting points in Europe and the US and checked how much of each suggested ride I'd spend on paths and tracks. The median for the top three suggestions was **27%**.

My phone can go through hundreds, sometimes thousands, of possible routes before it shows me three. I changed how Polku comes up with those routes and how it ranks them. In the same test, the share of paths and tracks doubled to **54%**. I also moved some of the work into the background while I choose a starting point. That cut the median search time from **350 to 222 ms**.

| [Comparing mountain bike routes][rides] | [Your own history on the map][history] |
| --- | --- |
| [![Three mountain bike routes above Finale Ligure in Italy](images/polku-finale-ligure.webp)][rides] | [![New trails in orange and familiar ones in blue at Koli, Finland](images/polku-koli-history.webp)][history] |
| These are the three rides Polku suggested above Finale Ligure in Italy. You can compare the elevation profiles and drag part of a route onto another trail. | I used a simulated activity history for this example at Koli, Finland. Orange marks the sections the rider hasn't ridden before and blue the ones they have. |

### Finding new trails with my Strava and Garmin history

I spent years adding the trails I'd ridden to a map. These days I'm trying to get a map to [find me the ones I haven't ridden][history]. I'd happily ride an extra couple of kilometres to spend an afternoon on unfamiliar trails. I wouldn't make the same detour for a hundred metres of road I hadn't seen before.

You can import your Strava or Garmin history into Polku and decide how far you're willing to go out of your way. Polku uses that history to plan the route and keeps it on your device. I tested this on 60 routes around Tampere, each between 4 and 12 km long, using a simulated history of 150 activities. On the mountain bike routes, switching on **New to me** increased the share of unfamiliar roads and trails from 21% to 82%. The rides were 8% longer.

| Sport | Unfamiliar sections by default | Unfamiliar sections with "New to me" | Extra distance |
| --- | ---: | ---: | ---: |
| Gravel cycling | 21% | **77%** | 1% |
| Road cycling | 26% | **78%** | 7% |
| Mountain biking | 21% | **82%** | 8% |
| Hiking | 29% | **86%** | 9% |

### Combining maps, timetables and forecasts

I can sit at home in Jyväskylä and look up the [depth of a lake in Ontario][ontario], see which trails are closed in Switzerland or follow a train on its way to Bergen. If I add half an hour to a hike in Norway and miss a train as a result, I may well have added several hours to my day. Polku already works out when I'll reach each point along the route. In Finland and Norway I can tap a station on the map and Polku will look up the first direct train back towards my starting point after I expect to get there.

| [Travel times for a return trip][reach] | [Light pollution and cloud forecasts][stars] |
| --- | --- |
| [![Reachable roads and trails around Jyväskylä](images/polku-reach.webp)][reach] | [![Cloud cover and light pollution on the same map](images/polku-stars.webp)][stars] |
| Set the time you have for a run and Polku highlights the roads and trails you can reach and still get back in time. It allows for the climb back up, too. | You can check the hourly cloud forecast against a map of light pollution to see where the sky is likely to be both dark and clear. |

| [National topographic maps and 3D terrain][fuji] | [Live trains and the journey home][trains] |
| --- | --- |
| [![Mount Fuji on Japan's national topographic map](images/polku-fuji.webp)][fuji] | [![A train to Bergen running eleven minutes late](images/polku-bergen.webp)][trains] |
| The picture shows Mount Fuji on Japan's national map. On the border between France and Switzerland you can see both countries' official maps side by side in 3D. | You can follow trains on the map in Finland and Norway. This one is running eleven minutes late on its way to Bergen. |

[**Explore all features**](https://polkumap.com/en/features/) · [Map sources and credits](https://polkumap.com/en/credits/)

### The engineering behind Polku

I've spent an unreasonable amount of time on what happens when I move my finger a few millimetres across my phone screen. My phone recalculates the route as I drag a point across the map. I wanted to know how many of those routes I'd see before I lifted my finger. I [recorded myself dragging a point on the map](https://polkumap.com/en/routing/#speed-h) so I could replay the same movements with each version of the route planner.

**Routing on a phone.** I use WebAssembly to run [BRouter](https://brouter.de/) in the browser. Polku prepares the local road and trail network in the background so it can use a faster search while I drag a point. Once the network was ready, I measured the delay between moving the point and seeing the updated route on my Samsung Galaxy S26 Ultra. It took **9 to 10 ms in Jyväskylä and 17 ms in Helsinki**. BRouter checks the final route. You can also download the [routing data](https://polkumap.com/en/routing/) and plan offline.

**Drawing the map.** I use [MapLibre GL JS](https://maplibre.org/) and WebGL for the map and 3D terrain. On the [travel time map][reach], for example, Polku calculates how long it takes to get to each point and sends those times to the GPU along with the roads and trails. Once that's done, I only need to change one number in a WebGL shader as you move the slider. You can see which trails you could reach in an extra half hour without waiting for the phone to calculate any new routes.

**Offline timetables.** I wanted to see how little space the bus and tram timetables for the whole of Finland could take up on my phone. A bus can stop at the same places in the same order dozens of times a day. I only need to store that sequence once. I can also reuse the travel times between stops and the calendars that say which days the bus runs. On 26 December 2026, **168.5 million scheduled departures at 67,495 stops fit into 1.11 MB**, including the stop names. An independent check against 306.6 million departures in the original GTFS feeds found no discrepancies.

**Water maps.** I use Python to combine the outlines of lakes, rivers and coastlines in OpenStreetMap with the locations of reedbeds, locks, dams and portages. I split the work of generating the world's water tiles across 20 jobs and package the results as PMTiles.

### Testing and performance

I tested the faster version of my paddling route planner against Dijkstra's algorithm on **117,000 randomly generated maps**. The two can find different routes across the same map, so I compared how each route scored against the same set of preferences. In those tests, the faster search never returned a route with a higher cost. That tells me how well the search works. Whether I've given the right amount of weight to a fairway crossing or a stretch of exposed water is a separate question.

I also compared the old and new versions of my own routing engine on **7,359 paddling legs in ten areas**. With the map data already on the computer, 181 searches took two seconds or more, down from 393. I measured the elevation profile and weather map separately.

| What I measured | Before | After |
| --- | ---: | ---: |
| 95th percentile search time across 7,359 paddling legs | 2,065 ms | 1,477 ms |
| Slowest search in the same run | 8,171 ms | 3,834 ms |
| Moving the crosshair on a 404 km route, chart only | 87 ms | 3.7 ms |
| Drawing the next hour of wind, rain, clouds and temperature | 38 ms | 13 ms |

<details>
<summary>How I measured this and what made the difference</summary>

The paddling test used cached data. I tested the elevation profile in Chrome at 390 × 844 with 4× CPU throttling and the weather map at 1440 × 900 on an M1 Pro. The Mac was busy during both tests, so the timings for the chart and weather map are approximate.

- **Paddling.** I replaced the binary heap with cost buckets and reduced the number of neighbouring cells the search had to check. I compared the routing costs again on all 1,095 legs where the distance changed by more than 20 metres or the carry changed by more than five metres. The largest increase in routing cost was 0.72%.
- **Elevation profiles.** The route I used for the test had 15,581 elevation samples between Helsinki and Jyväskylä via Tampere. Every time I moved the crosshair, Polku redrew the entire profile. I put the crosshair on a layer of its own. That cut the total time per move, including the work on the map, from 106 to 27 ms.
- **Weather.** Every time I moved the forecast forward an hour, Polku rebuilt the map style to move the sun. It also encoded the weather data as a PNG for MapLibre to decode again. I changed the lighting directly and read the pixels from the canvas. Of the roughly 200 frames in the test, 5 took longer than 34 ms to draw, down from 69.

</details>

A full test run in December 2026 covered **over 4,200 Node.js tests and 468 browser checks**. One of my favourite bugs was a trail that disappeared from the travel time map. Both ends of the trail were outside the screen, but the bit in the middle curved back into view. I checked the fix against **13,500 randomly chosen map views** around Hammerfest in Norway.

I doubt I'd have taken on a project this size in my spare time without Claude Code and Codex. I've spent hundreds of hours comparing routing algorithms, processing map data for entire countries and trying to get as much of this as I can to run on a phone. For the first time in years I have a feeling that my technical capabilities are starting to catch up with my imagination.

### Why I'm building Polku and why it's free

I've paid for maps I helped make. I'd go out on my mountain bike, record the trails with my GPS and add them to OpenStreetMap when I got home. I figured someone else might enjoy riding them too.

Volunteers all over the world spend their spare time doing much the same thing. A lot of the other map data comes from public agencies, so in many cases we've already paid for it through our taxes. Companies take all that data, build some very good services around it and sell us subscriptions. I've had quite a few of those subscriptions myself.

I studied economics and business administration and I've spent much of my career developing digital services, so I have a fairly good idea of what it costs to keep one running. What I still find a little odd is that I can look at a perfectly good topographic map at home for free. To take it with me into the forest, where I'm considerably more likely to need it, I might have to pay a monthly subscription.

For me, working on Polku is much like contributing to OpenStreetMap. I used to spend my evenings drawing trails on a map. These days I spend them figuring out how to get a route planner to find me a decent mountain bike ride. Either way, once I've done the work, I'm happy for anyone else to use it.

I pay for the servers, domain names and other running costs myself. I don't think your income should determine whether you can find your way outdoors and get home safely. You can use all of Polku for free without an account, and I intend to keep route planning and offline maps free.

## OpenStreetMap, open data and open source

I particularly enjoy mapping mountain bike trails, natural features and outdoor facilities in OpenStreetMap. A couple of years ago I made **MTB TrailMap**, a map style for the OpenStreetMap editor [JOSM](https://josm.openstreetmap.de/). It shows me what people have recorded about a trail's width, visibility, surface and technical difficulty, including how hard it is to ride uphill. When I'm deciding where to go mapping next, the gaps are often the most useful part.

A trail I enjoy riding downhill can be a pain to ride up. If I've taken the trouble to put that information on the map, I'd quite like my route planner to use it when choosing which way round to send me. I write the tools that process OpenStreetMap data for entire countries, combine it with [national and local datasets](https://polkumap.com/en/credits/) and generate the vector tiles. I also work on the algorithms that choose the route.

I'd like to contribute to some of the open source projects I use in Polku and share the tools and algorithms that would be useful to other people working with maps. In some cases I suspect the most useful thing I can do is still to get on my bike and fill in the gaps.

## Where I'd like to take Polku

Polku can already recognise a climb I've ridden before and show me how long it usually takes me. I'm more interested in how accurately I could estimate the time for a climb I've never ridden. I've got years of rides around Jyväskylä to work with. I want to see how well I could plan a week of riding in the Alps using my times on similar trails at home, taking the gradient, surface, technical difficulty and weather into account.

For paddling, I'd like to work out how tides and currents affect the route I'd choose. If I left an hour later, I could have the current with me through one strait and against me by the time I reached the next one. I'd like to be able to compare several routes and departure times together.

Eventually I'd like to use Polku for the whole trip. That includes finding places to visit, planning how to get there, navigating, recording the trip and looking back at it years later. Some of that already works. I also want to build native mobile apps, make more national maps available offline, add languages and winter sports and improve how Polku works with Garmin, Strava and other services.

As a graphic designer, I'm still trying to figure out how much of this anyone needs to see on a phone screen at any one time. I can spend an entire evening going through individual trails when I'm planning a trip. On other days I just want to go for an hour's walk and the last thing I want to do is figure out all the settings I've spent my evenings adding to Polku.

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
