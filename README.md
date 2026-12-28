# 👋 Hi, I'm Tommi Contursi

I live in Jyväskylä, Finland, and work as Head of Digital Development and IT at [Nordic Business Forum](https://www.nbforum.com/). Outside work, I'm into climbing, mountain biking, gravel and road cycling, paddling, trail running, maps and pretty much anything involving technology. In my spare time I develop [Polku](https://polkumap.com/), a free outdoor map and route planner that works worldwide.

I made my first computer games in 1999 when I was twelve and got my first job as a graphic designer at fifteen. Looking back, I've somehow managed to make a career out of several of the things I enjoyed doing as a kid. I studied audiovisual communication, information technology and industrial engineering before eventually finding my way to Information Systems Science at the University of Jyväskylä, where I completed my master's degree in economics and business administration in 2018. Alongside my studies I worked as a freelance graphic designer and web developer and later took a full-time job building websites, web applications and online stores. I also helped develop an ERP system.

I joined Nordic Business Forum in 2017 as a Design and Development Specialist and moved into my current position in 2020. I'm still very much involved in the actual design and development work. I build new features on top of Salesforce, develop our websites and online stores, automate business processes, integrate the various systems we use and look after information security. During our annual event in Helsinki, you'll also find me producing the live stream.

## [Polku](https://polkumap.com/) · One map for everything outdoors

<a href="https://polkumap.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/polku-alps.jpg">
    <img src="images/polku-en.gif" width="100%" alt="Polku. One map for everything outdoors. The same route through the Swiss Alps on aerial imagery, terrain, slope and night maps.">
  </picture>
</a>

[**Open Polku**](https://polkumap.com/) · [Try the Alpine route][alps] · [All features](https://polkumap.com/en/features/) · [How routing works](https://polkumap.com/en/routing/) · [About the project](https://polkumap.com/en/about/) · [Suomeksi](https://polkumap.com/fi/)

As a kid I could spend hours studying maps. I also used to draw my own in a squared notebook, although the places I drew looked a lot more like Middle-earth than Finland. I still remember how excited I was when I first tried Google Earth. Then I discovered [OpenStreetMap](https://www.openstreetmap.org/) and realised that if a trail was missing from the map, I could add it myself.

When I started contributing in 2010, entire neighbourhoods in Espoo were still missing from the map. I'd go out on my mountain bike, record my ride and draw in the trails when I got home. Back then I was trying to get all the trails I'd ridden onto a map. These days I'm building a map that can [find me the ones I haven't ridden yet][history].

I started developing Polku in October 2026 because I wanted to plan my mountain bike rides, road rides, paddling trips and trail runs on the same map. Over the years I've used several excellent services to do that, often all at once to plan a single trip. I also wanted to be able to plan [something like the trip in the animation][alps]. If I paddle across a lake, cycle up a valley and continue on foot, as far as I'm concerned I'm still on the same trip.

I'd like to build one of the best outdoor maps and route planners in the world. As much as I've enjoyed figuring out how to plan a trip like that in Polku, I'd be very happy if someone used it just for mountain biking because they thought it was the best app they'd found for planning their rides. And I think it would be great if someone else felt exactly the same way about planning their paddling trips without necessarily even knowing they could use Polku for mountain biking.

With Polku I've noticed that by the time I have a working version of a feature, I'm usually just getting to the part I find most interesting. For example, it didn't take me very long to get Polku to suggest three mountain bike rides of roughly the distance I'd asked for. What I've spent considerably more time on is figuring out how to pick those three out of hundreds, sometimes thousands, of alternatives based on what I'd like to ride that day. Ideally, I'd have a hard time deciding which one to go for because I'd want to ride all three.

### How much of your next ride could be new to you?

One of the things I've wanted to do with my own Strava and Garmin history is find trails close to home that I've somehow managed to miss despite having ridden in the area for years. I'd happily go a little out of my way to try one of them, but how far I'd be willing to go would depend on how much of the ride would be new to me. In Polku you can import your activities and decide how much of a detour you're willing to make. Your previous rides then become part of the routing calculation, and the history itself stays on your device.

To find out how much extra distance it would take to explore unfamiliar trails, I tested **60 routes of 4–12 km around Tampere** with a simulated history of 150 activities. I compared the percentage of each route that was unfamiliar with and without **New to me** and measured the extra distance. For mountain biking, the share of unfamiliar roads and trails went from about a fifth of the ride to more than four fifths.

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

I also tried 60 different starting points in Europe and the US and asked Polku for a 20 km mountain bike ride from each of them. I wanted to know how much of the ride I'd actually spend on paths and tracks. After I changed how Polku generates and ranks the alternatives, the median share in the three best suggestions doubled from **27% to 54%**. I also moved some of the work into the background while you choose a starting point, bringing the median search time down from **350 to 222 ms**.

### Routing on water and forecasting conditions along the way

When I'm planning a paddling trip, I might well go the long way around an island if it means I can spend most of the time sheltered from the wind. I wanted Polku to take that into account along with things like rocks, shallow water, rapids and fairway crossings. I ended up building a separate A* routing engine for paddling and swimming that works with cells roughly five metres across at Finland's latitude. If you have to carry your kayak from one lake to another, it can also look for a way around buildings and other obstacles.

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

I've spent an unreasonable amount of time optimising what happens when I move my finger a few millimetres across the screen of my phone. As long as the route follows my finger, I doubt anyone gives much thought to how often the phone is recalculating it. What I wanted to measure was how many of those routes actually made it onto the screen while I was still dragging the route, so I [recorded the same movements and compared the results](https://polkumap.com/en/routing/#speed-h).

**Routing on a phone.** Polku runs [BRouter](https://brouter.de/) in the browser using WebAssembly. It prepares the local road and trail network in the background so it can use a faster search while you're dragging a point. On my Samsung Galaxy S26 Ultra, once the network was ready, the delay between moving a point and seeing the updated preview was **9–10 ms in Jyväskylä and 17 ms in Helsinki**. BRouter checks the final route. You can also download the [routing data](https://polkumap.com/en/routing/) and plan offline.

**Rendering the map.** I use [MapLibre GL JS](https://maplibre.org/) and WebGL for the map and 3D terrain. Take the [map that shows how far you can go and still get home in time][reach]. Polku works out the travel times and sends them to the GPU along with the road and trail geometry. As you drag the time slider, changing a single number in a WebGL shader is enough to light up every road and trail within reach.

**168.5 million departures in 1.11 MB.** I wanted to see how little space the bus and tram timetables for the whole of Finland could take up on my phone. The build from 26 December 2026 fits 168.5 million scheduled departures from **67,495 stops** into 1.11 MB, including the stop names. The timetable format reuses stop sequences, travel times between stops and service calendars. An independent check compared the result with 306.6 million departures across the original GTFS feeds and found no discrepancies.

**Water data for the whole world.** I use Python to combine OpenStreetMap water geometry with features such as reedbeds, locks, dams and portages. I split the work of building the world's water tiles across 20 jobs and package the results as PMTiles.

### Testing and performance

In December 2026, a full test run covered **over 4,200 Node.js tests and 468 browser checks**. I run the relevant checks on each pull request and test the changes together before release. Some of the things I've ended up testing would never have occurred to me when I started. A trail once disappeared from the reachability map because it curved into view while both ends were outside the screen. I checked the fix against **13,500 randomly chosen map views** around Hammerfest in Norway.

A faster paddling router wouldn't be much of an achievement if it started picking worse routes. I compared the optimised search with Dijkstra's algorithm on **117,000 randomly generated test maps**. The optimised search never returned a route with a higher cost than Dijkstra's in those tests. I also benchmarked 7,359 paddling legs across ten areas. The chart and weather timings below are approximate and come from separate tests.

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

Working with Claude Code and Codex has made it possible for me to take on a much bigger project in my spare time than I'd have attempted on my own. I've spent hundreds of hours comparing routing algorithms, processing geographic data from around the world and trying to get as much of this as possible to run on a phone. For the first time in years I have a feeling that my technical capabilities are starting to catch up with my imagination.

### Why I'm building Polku and why it's free

I like the idea that someone I've never met might still be riding a trail I added to OpenStreetMap in 2010. I can sit at home in Jyväskylä and look up the [depth of a lake in Ontario][ontario] because someone else took the trouble to survey it and make the data available. It still amazes me how much geographic and environmental data volunteers, researchers and public institutions have made available to all of us. One of the things I enjoy most about developing Polku is figuring out what I could do with it that would be useful to someone planning a trip.

I've paid for several mapping, route planning and weather services over the years. Having studied economics and business administration and spent much of my career developing digital services, I have some idea of what it costs to build and maintain a service like this. I have occasionally wondered how many separate subscriptions I need to plan a single trip, though. It seems a little odd to me that I can study a perfectly good topographic map at home for free and might have to pay a monthly subscription to take it with me into the forest, where I'm considerably more likely to need it.

I don't think your income should determine whether you can explore the outdoors, find your way and get home safely. For me, developing Polku is a hobby, much like contributing to OpenStreetMap. I spend my spare time on it and pay for the servers, domain names and other running costs myself. All of Polku is free to use and you don't need an account. I want to make sure you'll always be able to plan a trip and take the maps and routes with you offline for free.

### How much of this needs to be on a phone screen?

If you're planning your first hike and have a couple of hours to spare, you should be able to open the map and see which of the nearby shelters you could walk to and still get back in time. I'd like it to be obvious how to do that even if you've never used a route planner before. As a graphic designer, I find it fascinating how much work can go into making something that looks fairly simple to use.

I'd also like to be able to sit down and plan an entire week in the mountains, go through individual trails, work out how far I'd get each day and find somewhere to spend each night. I can easily spend a whole evening doing that. On other days I just want to go for an hour's walk and the last thing I want to do is figure out all the settings I've spent my evenings adding to Polku.

## OpenStreetMap, open data and open source

I doubt I'd have thought of adding live train positions to an outdoor map when I started working on Polku. Once I could calculate when I'd reach a railway station on foot, though, I was interested in knowing which train I could catch back. You can now tap a station along your route in Finland or Norway and Polku will look up the first direct train back towards your starting point after you expect to arrive. Looking through the [list of data sources and credits](https://polkumap.com/en/credits/) still gives me ideas for other things I'd like to try.

One of the things I've learnt a lot about while building Polku is what happens between someone adding a trail to OpenStreetMap and that trail showing up on my phone. These days I'm also the one generating the vector tiles for the map and working out how to get the route planner to take me down that trail if it's the sort of thing I enjoy riding. I've built tools to automate much of the work involved in processing the data for entire countries, combining it with national and local datasets and keeping it up to date.

A couple of years ago I made **MTB TrailMap**, a map style for the OpenStreetMap editor [JOSM](https://josm.openstreetmap.de/). When I'm mapping mountain bike trails, I like being able to see at a glance what's already been recorded about their technical difficulty, uphill grades, width, visibility and surface. Just as useful is being able to spot the trails where that information is still missing. I'd like to spend more time improving the map itself and contributing to some of the open source projects I use in Polku. I'd also be very happy if some of the tools and algorithms I've developed along the way turned out to be useful to other people working with maps.

## Where I'd like to take Polku

I sometimes wonder how many interesting places I've cycled past dozens of times simply because I had no idea what was a few hundred metres down a side road. I'd like Polku to tell me about them while I'm still at the junction, preferably with some idea of how much longer it would take me to get home if I decided to go and have a look.

I'd love to be able to use Polku all the way from discovering a place I'd like to visit to planning the trip, finding my way there, recording where I went and looking back at it years later. A surprising amount of that is already possible. Once I've downloaded the map and routing data for an area, I can plan a new route without a connection, follow it on my phone and see the track afterwards on my own heatmap alongside rides imported from Garmin or Strava. At the moment I do have to keep the screen on to record the whole ride, which is one of the reasons I'm interested in building native mobile apps.

One of the things I'd like to explore further is how much I could learn from my own activity history. I can already see my usual time up a climb I've ridden several times, even when it's part of a route I've never done before. I'd be interested to see how accurately I could estimate the duration of a ride somewhere I've never been based on how fast I ride similar trails at home, particularly if I also knew what the conditions were like on those days.

Polku started in Finland and now works worldwide. I've particularly enjoyed finding out what each country has mapped in detail, whether it's hiking trails in Switzerland, lakes in Canada or ski tracks in Finland. I'd like to make more of that information available offline, add support for more languages and winter sports and make it easier to use Polku with Garmin, Strava and other services. For paddling, I'm curious to see how much difference tides and currents would make to the route I'd choose and when I'd want to set off.

Polku already does considerably more than I had in mind when I started, as you can probably tell from the length of the [feature list](https://polkumap.com/en/features/). There's still a lot to build, which is exactly what makes this project so much fun.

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
