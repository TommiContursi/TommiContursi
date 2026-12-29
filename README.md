# Hi, I'm Tommi Contursi

I made my first computer games in 1999 when I was twelve and got my first job as a graphic designer at fifteen. Looking back, I've somehow managed to make a career out of several of the things I enjoyed doing as a kid. I studied audiovisual communication, information technology and industrial engineering before eventually settling on information systems at the University of Jyväskylä. I graduated in 2018 with a master's degree in economics and business administration.

Alongside my studies I worked as a freelance graphic designer and web developer. I later took a full-time job building websites, web applications and online stores, and also got involved in developing an ERP system. In 2017 I joined [Nordic Business Forum](https://www.nbforum.com/) as a Design and Development Specialist, and I've been Head of Digital Development and IT since 2020.

I still do quite a bit of the design and development myself. Much of my work involves building new features in Salesforce, developing our websites and online stores and figuring out how to get all these systems to work together. I also work on automating our business processes and look after information security. During our annual event in Helsinki, you'll find me producing the live stream.

I live in Jyväskylä, Finland. Outside work I'm into climbing, mountain biking, gravel and road cycling, paddling and trail running. I've always been interested in maps and pretty much anything to do with technology, and these days I spend a good part of my spare time working on [Polku](https://polkumap.com/), a free outdoor map and route planner that works worldwide.

## [Polku](https://polkumap.com/) · One map for everything outdoors

<a href="https://polkumap.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/polku-alps.jpg">
    <img src="images/polku-en.gif" width="100%" alt="Polku. One map for everything outdoors. The same route through the Swiss Alps on aerial imagery, terrain, slope and night maps.">
  </picture>
</a>

[**Open Polku**](https://polkumap.com/) · [Try the Alpine route][alps] · [All features](https://polkumap.com/en/features/) · [How routing works](https://polkumap.com/en/routing/) · [About the project](https://polkumap.com/en/about/) · [Suomeksi](https://polkumap.com/fi/)

As a kid I could spend hours studying maps. I used to draw my own in a squared notebook, although the places I drew looked a lot more like Middle-earth than Finland. I remember how excited I was when I first tried Google Earth. I still occasionally spend an entire evening looking at the terrain somewhere I have no intention of visiting.

What I liked about [OpenStreetMap](https://www.openstreetmap.org/) was that I could do something about the bits that were missing. When I started contributing in 2010, that still included entire neighbourhoods in Espoo. I'd go out on my mountain bike, record my ride with a GPS and spend the evening drawing in the trails I'd ridden.

I started working on Polku in October 2026 because I wanted to plan my mountain bike rides, road rides, paddling trips and trail runs on the same map. I've used some excellent apps for all of those, often several of them for a single trip. I also wanted to be able to plan [a trip like the one above][alps] in one go. If I paddle across a lake, carry on by bike and walk the last stretch up a mountain, as far as I'm concerned I'm still on the same trip.

I'd like to build one of the best outdoor maps and route planners in the world. Given how many sports I've already included in Polku, I've probably made this a rather time-consuming hobby for myself. I want the paddling route planner, for instance, to be good enough to compete with the best services developed specifically for paddling. I could quite happily spend the next few years working on that alone.

### Routing on water

Originally I just wanted to see the depth contours and shipping lanes on the same map as my paddling route. I've since managed to build a routing engine that uses the depth measurements to find a way around shallow water. In Finland it can even take me around individual rocks that someone has mapped below the waterline.

In Finland alone that involves combining shorelines from OpenStreetMap, submerged rocks from the National Land Survey's maps, lake depth surveys by the Finnish Environment Institute and nautical chart data from Traficom. In Norway I also use depth measurements from Kartverket. Of course, knowing the depth at two points still tells me very little about what's between them.

What I particularly enjoyed working on was how to account for the shelter provided by islands. On one side of an island the wind might have had twenty kilometres of open water to build up waves. On the other side it might have had a few hundred metres. I can calculate that distance from the shoreline data if I know which way the wind is blowing. Of course, the forecast I need depends on what time I get there, and what time I get there depends on the wind.

The paddling and swimming router runs in the browser and uses A* on a grid with cells about five metres across at Finland's latitude. I'd go a lot further out of my way to avoid an exposed crossing on a paddleboard than I would in a sea kayak, so the cost of crossing the same cells depends on what I'm paddling. The search can even continue over land and follow a path around the houses if I need to carry my kayak between two lakes.

| [Paddling to Suomenlinna, Helsinki][water] | [Waves and rain over the Gulf of Bothnia][weather] |
| --- | --- |
| [![A paddling route to Suomenlinna with charted depths and a fairway crossing](images/polku-suomenlinna-nautical.webp)](images/polku-suomenlinna-nautical.webp) | [![Polku's weather map showing wave patterns in the Gulf of Bothnia and the rain forecast over Finland](images/polku-bothnia-weather.webp)](images/polku-bothnia-weather.webp) |
| On lakes, Polku estimates wave heights roughly every 100 metres along the route, looking up to 50 km upwind. On the open sea in Europe it uses marine forecasts that also account for swell. | When a headwind slows me down, Polku recalculates my arrival times and looks up the forecast again for the rest of the trip. |

### Generating mountain bike routes on a phone

Getting Polku to suggest three mountain bike rides of roughly 20 km didn't take me very long. Getting three I'd have a hard time choosing between has kept me busy ever since. If they all go round the same lake with minor variations, I've really only got one suggestion. If they go off in different directions but two of them are mostly on tarmac, I haven't got much of a choice either.

I tried asking for a 20 km ride at 60 starting points in Europe and the US. For each of the top three suggestions I measured the proportion of the ride on paths and tracks. The median was **27%**.

Polku can now go through hundreds, sometimes thousands, of possible routes on my phone. After I changed how it generates and ranks them, the median share of paths and tracks in the same test went up to **54%**. I could also do some of the work in the background while I was still choosing a starting point, which brought the median search time down from **350 to 222 ms**.

| [Comparing mountain bike routes][rides] | [Your own history on the map][history] |
| --- | --- |
| [![Three mountain bike routes above Finale Ligure in Italy](images/polku-finale-ligure.webp)][rides] | [![New trails in orange and familiar ones in blue at Koli, Finland](images/polku-koli-history.webp)][history] |
| These are the three rides Polku suggested above Finale Ligure in Italy. I can compare their elevation profiles and drag part of any of them onto another trail. | I used a simulated activity history for this example at Koli, Finland. Orange marks the sections that would be new to the rider and blue the ones they'd ridden before. |

### Using Strava and Garmin history to plan a route

I'd happily cycle to the other side of Jyväskylä to ride a whole network of trails I haven't ridden before. I wouldn't make the same detour for a hundred metres of unfamiliar road. Once I started [using my Strava and Garmin history to plan rides][history], I was curious to see how much further I'd actually have to ride to spend most of the day on new trails.

In Polku you can set a limit on how far you're willing to go out of your way, and your history stays on your device. For the comparison below I used a simulated history of 150 activities and calculated 60 routes around Tampere with and without **New to me**. The routes were between 4 and 12 km long. On a mountain bike, an extra 8% in distance was enough to increase the share of unfamiliar roads and trails from 21% to 82%.

| Sport | Unfamiliar roads and trails by default | With "New to me" | Extra distance |
| --- | ---: | ---: | ---: |
| Gravel cycling | 21% | **77%** | 1% |
| Road cycling | 26% | **78%** | 7% |
| Mountain biking | 21% | **82%** | 8% |
| Hiking | 29% | **86%** | 9% |

### Combining maps, timetables and forecasts

I can sit at home in Jyväskylä and look up the [depth of a lake in Ontario][ontario], see which trails are closed in Switzerland or follow a train on its way to Bergen. The train timetable becomes a lot more useful once I know when I'm likely to reach the station on foot. Adding half an hour to a hike can add several hours to my day if I miss a train as a result. In Finland and Norway I can tap a station on my route and Polku will look up the first direct train back towards my starting point after I expect to get there.

| [Travel times for a return trip][reach] | [Light pollution and cloud forecasts][stars] |
| --- | --- |
| [![Reachable roads and trails around Jyväskylä](images/polku-reach.webp)][reach] | [![Cloud cover and light pollution on the same map](images/polku-stars.webp)][stars] |
| The [travel time map][reach] shows which roads and trails I can reach and still get back in time. Coming down a hill on the way out means allowing for the climb on the way home. | I can combine the hourly cloud forecast with a map of light pollution to see where the sky is likely to be both dark and clear. |

| [National topographic maps and 3D terrain][fuji] | [Live trains in Finland and Norway][trains] |
| --- | --- |
| [![Mount Fuji on Japan's national topographic map](images/polku-fuji.webp)][fuji] | [![A train to Bergen running eleven minutes late](images/polku-bergen.webp)][trains] |
| That's Mount Fuji on Japan's national map. On the border between France and Switzerland you can see both countries' official maps side by side in 3D. | I can also see where the trains are and how late they're running. This one was eleven minutes late on its way to Bergen. |

[**Explore all features**](https://polkumap.com/en/features/) · [Map sources and credits](https://polkumap.com/en/credits/)

### Routing, rendering and offline data

I've spent an unreasonable amount of time optimising what happens when I move my finger a few millimetres across my phone screen. I was timing how long it took to calculate a route between two points, but what I really wanted to know was how many of those routes I'd get to see while I was still dragging one of the points across the map.

I use WebAssembly to run [BRouter](https://brouter.de/) in the browser, which also means I can [download the routing data](https://polkumap.com/en/routing/) and plan a trip offline. To speed up the preview, I prepare the local road and trail network in the background and use a faster search while I'm dragging a point. BRouter checks the final route once I let go.

To see how much difference the faster search made, I [recorded the movements and replayed them](https://polkumap.com/en/routing/#speed-h), counting how many of the routes actually made it onto the screen. On my Samsung Galaxy S26 Ultra, once the local network was ready, the delay between moving the point and seeing the updated preview was **9 to 10 ms in Jyväskylä and 17 ms in Helsinki**.

I could do something much simpler with the [travel time map][reach]. I already had the travel times for the roads and trails, so I sent them to the GPU along with the geometry I was drawing with [MapLibre GL JS](https://maplibre.org/) and WebGL. Now when I move the slider to see how much further I could get in another half hour, all I have to change is one number in a shader.

I also got a little carried away trying to see how little space the bus and tram timetables for the whole of Finland would take up on my phone. The same buses call at the same stops in the same order, often with the same travel times between stops. By reusing the stop sequences, travel times and service calendars in the data from 26 December 2026, I got **168.5 million scheduled departures at 67,495 stops into 1.11 MB**, including the stop names. An independent check against 306.6 million departures in the original GTFS feeds found no discrepancies.

### Testing the routing engine and measuring performance

I wanted to be sure I hadn't made the paddling route planner faster by having it settle for a worse route. I compared the optimised search with Dijkstra's algorithm on **117,000 randomly generated maps**. Since there can be several equally good routes across the same map, I compared the cost of the routes each algorithm found. In those tests the optimised search never returned a route with a higher cost.

What I can't tell from those 117,000 tests is whether I've put a sensible cost on crossing a shipping lane in the first place. If I get that wrong, both algorithms will quite happily send me on the same unnecessary detour.

I ran a separate comparison of the old and new versions of my routing engine on **7,359 paddling legs in ten areas**. With the map data already on the computer, the number of searches taking at least two seconds fell from 393 to 181. The elevation profile and weather map figures below come from separate tests.

| What I measured | Before | After |
| --- | ---: | ---: |
| 95th percentile search time across 7,359 paddling legs | 2,065 ms | 1,477 ms |
| Slowest search in the same run | 8,171 ms | 3,834 ms |
| Moving the crosshair on a 404 km route, chart only | 87 ms | 3.7 ms |
| Drawing the next hour of wind, rain, clouds and temperature | 38 ms | 13 ms |

<details>
<summary>How I measured this and what made the difference</summary>

I used cached map data for the paddling tests. I measured the elevation profile in Chrome at 390 × 844 with 4× CPU throttling, and the weather map at 1440 × 900 on an M1 Pro. The Mac was busy during both of those tests, so I'd treat the chart and weather timings as approximate.

- **Paddling.** I replaced the binary heap with cost buckets and cut down the number of neighbouring cells the search had to check. On 1,095 legs the distance changed by more than 20 metres or the carry by more than five metres. I checked the routing costs again on those legs. The largest increase was 0.72%.
- **Elevation profiles.** I was redrawing all 15,581 elevation samples on a route from Helsinki to Jyväskylä via Tampere every time I moved the crosshair. Giving the crosshair a layer of its own brought the total time per move, including the work on the map, down from 106 to 27 ms.
- **Weather.** Moving the forecast forward an hour used to rebuild the whole map style just to move the sun. I was also encoding the weather data as a PNG for MapLibre to decode again. Once I started updating the lighting directly and reading the pixels from the canvas, only 5 of the roughly 200 frames in the test took longer than 34 ms to draw. Previously it was 69.

</details>

A full test run in December 2026 covered **over 4,200 Node.js tests and 468 browser checks**. One of my favourite bugs involved a trail that disappeared from the travel time map. Both ends of the trail were outside the screen, but the bit in the middle curved back into view. I checked the fix against **13,500 randomly chosen map views** around Hammerfest in Norway.

I doubt I'd have taken on a project of this size in my spare time without Claude Code and Codex. I've spent hundreds of hours comparing routing algorithms, processing map data for entire countries and trying to get as much of this as possible to run on a phone. For the first time in years I have a feeling that my technical capabilities are starting to catch up with my imagination.

### Why I'm building Polku and why it's free

I've paid for quite a few mapping services myself over the years. It's actually quite funny when you think about it, as some of the trails on those maps are ones I've added to OpenStreetMap myself. There are people all over the world who spend their spare time doing much the same thing. A lot of the other data comes from national mapping agencies, so in many cases we've already paid for it through our taxes. Companies then put all of this together and sell us a subscription.

Having studied economics and business administration and spent much of my career developing digital services, I have some idea of what it costs to build and maintain one. What I still find a bit odd, though, is that I can look at a perfectly good topographic map at home for free and may then have to pay a monthly subscription to take it with me into the forest, where I'm far more likely to need it.

I think of Polku much the same way I think of contributing to OpenStreetMap. Once I've spent an evening mapping a trail or worked out how to route a kayak through an archipelago, I'm quite happy for anyone else to use the result. It's a hobby and I pay for the servers, domain names and other running costs myself. I don't think your income should determine whether you can find your way outdoors and get home safely. You can use all of Polku for free without an account, and I want to make sure you'll always be able to plan a trip and take your maps and routes with you offline for free.

## OpenStreetMap, open data and open source

A couple of years ago I made **MTB TrailMap**, a map style for the OpenStreetMap editor [JOSM](https://josm.openstreetmap.de/). When I'm out mapping mountain bike trails, I like to know which ones are still missing information about their width, surface, visibility or technical difficulty. One detail I find particularly useful is that you can give a trail a separate difficulty rating for riding it uphill. Some of the trails I most enjoy riding down are ones I'd have to push my bike up.

I used to look at a trail like that and wonder whether anyone had recorded how difficult it was to ride uphill. Now I also have to decide what to do with that information. I'd happily take a longer route up a gravel road if it meant I could ride the trail downhill. Working out how much further I'd be willing to ride is the part that gets interesting when you're writing a routing algorithm.

I've also ended up writing the tools that process OpenStreetMap data for entire countries, combine it with [national and local datasets](https://polkumap.com/en/credits/) and generate the vector tiles Polku uses. For the water maps I use Python to combine shorelines with information about reedbeds, locks, dams and portages. I split the work of generating the world's water tiles across 20 jobs and package the results as PMTiles.

I'd like to share some of the tools and algorithms I've developed and contribute to the open source projects I use in Polku. I'd also like to spend more time on OpenStreetMap itself, particularly mapping trails, natural features and outdoor facilities. One of the nice things about adding an uphill rating to OpenStreetMap is that anyone else working on a route planner gets to use it too.

## Where I'd like to take Polku

If I were planning a week of mountain biking in the Alps, I'd like to use Polku to find places to ride and plan each day's route. I'd use it to navigate and record the rides, and years later I'd still have the whole trip on the same map. I can already do quite a bit of that in the browser. I'd also like to build native mobile apps, make more national maps available offline and add support for more languages and winter sports.

One of the reasons I'd like to do more with Garmin and Strava is that I've got years of data on how fast I ride different types of trails around Jyväskylä. Polku can already recognise a climb I've ridden before and tell me how long it usually takes me. What I'd love to find out is how accurately I could estimate my riding time in the Alps based on the riding I've done here in Finland. I could look for stretches of trail with a similar gradient, surface and technical difficulty and even take the weather into account. The trouble with Jyväskylä is that I'm a bit short of data on how fast I ride in the second hour of a climb.

With paddling, I can already plan a route and ask Polku what time I should leave. I'd like to see what happens if I let the routing engine work out both at the same time, particularly once I can take tides and currents into account. If I lose half an hour paddling into a headwind, I could reach a narrow strait just as the current turns against me. I'd quite like to know before I set off whether it's worth leaving half an hour earlier or whether I'd be better off paddling round the other side of the island.

As a graphic designer, I'm just as interested in how much of that I could show on a phone. I'd like to be able to move my thumb along a timeline and see which way I'd paddle if I left an hour later, what the waves would be like along the way and when I'd get there. And of course I'd want the route to update just as quickly as it does now when I drag a point on the map.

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
