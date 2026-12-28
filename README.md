# 👋 Hi, I'm Tommi Contursi

I live in Jyväskylä, Finland, and work as Head of Digital Development and IT at [Nordic Business Forum](https://www.nbforum.com/). Outside work, I'm into climbing, mountain biking, gravel and road cycling, paddling, trail running, maps and pretty much anything involving technology. In my spare time I develop [Polku](https://polkumap.com/), a free outdoor map and route planner that works worldwide.

I made my first computer games back in 1999 when I was twelve and got my first job as a graphic designer at fifteen. Since then, I've managed to make a career out of quite a few of the things I enjoyed doing as a kid. I studied audiovisual communication, information technology and industrial engineering before eventually finding my way into Information Systems Science at the University of Jyväskylä, where I completed my master's degree in economics and business administration in 2018. I worked as a freelance graphic designer and web developer alongside my studies and later took a full-time web development job. I built websites, web applications and online stores and helped develop an ERP system.

I joined Nordic Business Forum in 2017 as a Design and Development Specialist and moved into my current position in 2020. I'm still very much involved in the actual design and development work. I build new features on top of Salesforce, develop our websites and online stores, automate business processes, integrate the various systems we use and look after information security. During our annual event in Helsinki, you'll also find me producing the live stream.

## [Polku](https://polkumap.com/) · One map for everything outdoors

<a href="https://polkumap.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/polku-alps.jpg">
    <img src="images/polku-en.gif" width="100%" alt="Polku. One map for everything outdoors. The same route through the Swiss Alps on aerial imagery, terrain, slope and night maps.">
  </picture>
</a>

[**Open Polku**](https://polkumap.com/) · [Try the Alpine route][alps] · [All features](https://polkumap.com/en/features/) · [How routing works](https://polkumap.com/en/routing/) · [About the project](https://polkumap.com/en/about/) · [Suomeksi](https://polkumap.com/fi/)

I've always been fascinated by maps. As a kid, I could spend hours studying them and drawing my own in a squared notebook. Admittedly, the places I drew had quite a bit more in common with Middle-earth than with Finland. I still remember how incredible it was to be able to explore the entire planet in Google Earth. What I particularly liked about [OpenStreetMap](https://www.openstreetmap.org/) was that if a trail was missing, I could add it myself.

When I started contributing in 2010, entire neighbourhoods in Espoo were still missing from the map. I'd go out on my mountain bike, record my ride and draw in the trails when I got home. Back then I was trying to get all the trails I'd ridden onto a map. These days I'm building a map that can [find me the ones I haven't ridden yet][history].

I started developing Polku in October 2026 because I wanted to plan my mountain bike rides, road rides, paddling trips and trail runs on the same map. I'd been using several excellent services for years and quite often had half of them open at the same time to plan a single trip. I also wanted to be able to plan [a trip like the one in the animation][alps], which involves paddling across a lake in Switzerland, riding up the valley on a gravel bike, switching to a mountain bike and continuing on foot.

I'd like to build one of the best outdoor maps and route planners in the world. Given how much time I've spent figuring out how to combine different sports in a single trip, it might sound slightly odd that I'd be absolutely delighted if someone used Polku for years to plan their paddling trips and had no idea you could even plan a bike ride with it. If I only ever went mountain biking, the fact that Polku could get me across a lake in a kayak would be of very little consolation if another app consistently found me better trails.

I have a slight problem with software development in that the bit I enjoy most usually starts around the time I could reasonably consider a feature finished. It didn't take me particularly long to get Polku to suggest three mountain bike rides of roughly the distance I had in mind. Would I actually want to ride any of them? Could I get it to suggest three rides I'd have a genuinely hard time choosing between? And could I get my phone to go through hundreds, sometimes thousands, of possibilities quickly enough for me to change my mind about what sort of ride I fancied and try again?

### How much of your next ride could be new to you?

One of my favourite things about Polku is what you can do with years' worth of activities sitting in Strava or Garmin. Once you've imported them, how familiar you are with a particular road or trail becomes part of the routing calculation itself. You can decide how far you're willing to go out of your way to find somewhere new. Your activity history stays on your device. I wanted to know how much difference favouring unfamiliar trails actually made, so I tested **60 routes of 4–12 km around Tampere** with a simulated history of 150 activities. Here's the share of unfamiliar roads and trails with and without **New to me**.

| Activity | Usual routing | New to me | Extra distance |
| --- | ---: | ---: | ---: |
| Gravel cycling | 21% | **77%** | 1% |
| Road cycling | 26% | **78%** | 7% |
| Mountain biking | 21% | **82%** | 8% |
| Hiking | 29% | **86%** | 9% |

| [Three rides out of thousands][rides] | [Your own history on the map][history] |
| --- | --- |
| [![Three mountain bike routes above Finale Ligure in Italy](images/polku-finale-ligure.webp)][rides] | [![New trails in orange and familiar ones in blue at Koli, Finland](images/polku-koli-history.webp)][history] |
| Polku can compare thousands of routes on your phone. These are the three it picked for a mountain bike ride above Finale Ligure in Italy. | At Koli in Finland, orange shows the new trails and blue the familiar ones. You can also see your previous times on a climb and use your own pace to estimate arrival times. |

I tried asking Polku for a 20 km mountain bike ride from 60 different starting points in Europe and the US to see how much of each ride I'd actually spend on trails. After I changed the way Polku generates and ranks the alternatives, the median share of paths and tracks in the top three suggestions doubled from **27% to 54%**. I was particularly pleased that the search also got faster. With some of the work now running in the background while you choose a starting point, the median search time dropped from **350 to 222 ms**.

### Routing on water and forecasting conditions along the way

I built a separate A* routing engine for paddling and swimming. At Finland's latitude it works with cells roughly five metres across. It weighs wind exposure, rocks, shallow water, rapids and fairway crossings. If you need to carry your kayak between two lakes, it can look for a way around buildings and other obstacles. When I combine a paddle with a bike ride or a hike, each leg has its own routing and pace, and the schedule includes stops, changeovers and overnight stays.

| [Paddling to Suomenlinna, Helsinki][water] | [The weather on a trip to Viikinsaari, Tampere][weather] |
| --- | --- |
| [![A paddling route to Suomenlinna with charted depths and a fairway crossing](images/polku-suomenlinna-nautical.webp)](images/polku-suomenlinna-nautical.webp) | [![A trip to Viikinsaari with the forecast along the route](images/polku-viikinsaari-weather.webp)](images/polku-viikinsaari-weather.webp) |
| On lakes, Polku estimates wave heights roughly every 100 metres along the route. It checks the wind forecast for when you'll be there and measures up to 50 km of open water upwind, accounting for shelter from islands and shorelines. | If a headwind slows you down, Polku recalculates your arrival times and checks the forecasts again. Change your departure time and you can see which stretches you'd cover in rain, in a headwind or after dark. |

### What else can you work out from a map?

| [How far can I get and still be home in two hours?][reach] | [Where could I see the stars tonight?][stars] |
| --- | --- |
| [![Reachable roads and trails around Jyväskylä](images/polku-reach.webp)][reach] | [![Cloud cover and light pollution on the same map](images/polku-stars.webp)][stars] |
| The roads and trails you can reach light up as you move the slider. The calculation includes the climb back home. Tap any lit path to plan a trip there and back. | Combine light pollution data with the cloud forecast to find places where the sky should be both dark and clear at a given time. |

| [National topographic maps and 3D terrain][fuji] | [Live trains and the journey home][trains] |
| --- | --- |
| [![Mount Fuji on Japan's national topographic map](images/polku-fuji.webp)][fuji] | [![A train to Bergen running eleven minutes late](images/polku-bergen.webp)][trains] |
| That's Mount Fuji on Japan's national map. On the French-Swiss border you can see both countries' official maps side by side, draped over the terrain. | End a hike near a station in Finland or Norway and Polku can work out which direct train you could catch back, based on when you're likely to arrive on foot. |

[**Explore all features**](https://polkumap.com/en/features/) · [Map sources and credits](https://polkumap.com/en/credits/)

### The engineering behind Polku

I've spent a fairly ridiculous amount of time optimising what happens between moving my finger on the screen and seeing the route move with it. If the line follows my finger, I doubt anyone gives a second thought to how often the phone is working out a new route. Let the line fall even slightly behind and it's the first thing you notice. I find it quite amusing that the better I get this particular part of Polku to work, the less likely anyone is to notice it.

**Routing on a phone.** Polku runs [BRouter](https://brouter.de/) in the browser using WebAssembly. It prepares the local road and trail network in the background so it can use a faster search while you're dragging a point. On my Samsung Galaxy S26 Ultra, once the network was ready, the delay between moving a point and seeing the updated preview was **9–10 ms in Jyväskylä and 17 ms in Helsinki**. BRouter checks the final route. You can also download the [routing data](https://polkumap.com/en/routing/) and plan offline.

**Rendering the map.** I use [MapLibre GL JS](https://maplibre.org/) and WebGL for the map and 3D terrain. One of my favourite optimisations is in the [reachability map][reach]. Polku works out the travel times and sends them to the GPU along with the road and trail geometry. As you drag the time slider, changing a single number in a WebGL shader is enough to light up every road and trail within reach.

**168.5 million departures in 1.11 MB.** I'm quite pleased with how little data it takes to tell you when the next bus leaves. The 26 December 2026 build of Finland's bus and tram timetables fits 168.5 million scheduled departures from **67,495 stops** into 1.11 MB, including the stop names. The timetable format reuses stop sequences, travel times between stops and service calendars. An independent check compared the result with 306.6 million departures across the original GTFS feeds and found no discrepancies.

**Water data for the whole world.** I use Python to combine OpenStreetMap water geometry with features such as reedbeds, locks, dams and portages. I split the work of building the world's water tiles across 20 jobs and package the results as PMTiles.

### Testing and performance

In December 2026, a full test run covered **over 4,200 Node.js tests and 468 browser checks**. I run the relevant checks on each pull request and test the changes together before release. Two features can work perfectly well in isolation and still manage to break each other. One of the more obscure bugs I came across was a trail disappearing from the reachability map when it curved onto the screen while both ends were outside it. I checked the fix against **13,500 randomly chosen map views** around Hammerfest in Norway.

For the paddling router alone, I compared the optimised search with Dijkstra's algorithm on **117,000 randomly generated test maps**. In all those tests, the optimised search never returned a route with a higher cost than Dijkstra's. I also benchmarked 7,359 paddling legs across ten areas. The timings below come from separate development benchmarks. The last two measurements are approximate.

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

Working with Claude Code and Codex has allowed me to take on a considerably more ambitious project than I'd have attempted on my own. Hundreds of hours later, I find myself developing routing algorithms, processing geographic data from around the world and trying to get as much of it as possible to run on a phone. It's probably been the best learning experience I've had in years. For the first time in a very long time, I have a feeling that my technical capabilities are starting to catch up with my imagination.

### Why I'm building Polku and why it's free

When I started adding trails to OpenStreetMap, I was mostly interested in having a decent map of the places where I rode my bike. What I particularly liked was that once I'd gone to the trouble of mapping a trail, anyone else could use it too. I feel much the same way about Polku. Between the work of volunteers, researchers and public institutions around the world, there's an extraordinary amount of information available to anyone who has the time and inclination to do something with it. I like the idea that the work I put into making sense of it can be useful to someone else as well.

I've happily paid for several outdoor apps over the years. Even so, I find it quite absurd that your ability to take a decent topographic map with you on a hike somewhere without mobile coverage might depend on whether you can afford a monthly subscription. I develop Polku in my spare time and pay for the servers, domain names and other running costs myself. The essentials, including offline maps and route planning, will remain free and available without an account.

One of the things I find particularly interesting as a designer is that I'd quite happily spend an entire evening planning a ride, right down to checking which stretches of a gravel route are actually on tarmac, where I could refill my water bottles and how much of the ride I'd be doing in the dark. On other days I'd quite like to be out the door in a couple of minutes. The challenge is to make the same map work equally well for someone planning their first walk in a national park and someone working out the details of a two-week expedition.

## OpenStreetMap, open data and open source

I spend a fair amount of time getting map data from different parts of the world into a form I can use in [Polku](https://polkumap.com/). You can explore the [maps and data sources](https://polkumap.com/en/credits/) behind the project or take a look at the website and guides in [English](https://polkumap.com/en/) and [Finnish](https://polkumap.com/fi/).

I also developed **MTB TrailMap**, a map style for the OpenStreetMap editor [JOSM](https://josm.openstreetmap.de/). When I'm mapping mountain bike trails, I like being able to see at a glance what's already been recorded about their technical difficulty, uphill grades, width, visibility and surface. Just as useful is being able to spot the trails where that information is still missing.

There's something quite wonderful about being able to sit at home in Jyväskylä and look up the [depth of a lake in Ontario][ontario]. Somebody has gone to the trouble of surveying that lake, digitising the results and making them available for people like me to build things with. And somewhere in Espoo, somebody might be following a trail I added to OpenStreetMap back in 2010.

## Where I'd like to take Polku

Eventually I'd like to use Polku for everything from discovering somewhere worth visiting and planning how to get there to navigating, recording the trip and looking back at years of adventures afterwards. What interests me most is what I could do with all that history the next time I open the map. I've probably cycled past hundreds of interesting places without ever realising there was something worth seeing a few hundred metres down a side road. I'd quite like Polku to tell me about them while I'm still at the junction.

There's a great deal I'd still like to do with local maps in different parts of the world, tides and currents, winter sports and navigation. I'm also curious to see how much further I can take the calculations on an ordinary phone, particularly when there's no mobile coverage, and what I'd gain by building native mobile apps.

What I find rather amusing is that Polku can already do considerably more than I originally imagined. Yet the more I learn about the technology, the data available and the things people would like to do with a map, the more convinced I become that I'm only getting started.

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
