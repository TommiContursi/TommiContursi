# 👋 Hi, I'm Tommi Contursi

I live in Jyväskylä, Finland, and work as Head of Digital Development and IT at [Nordic Business Forum](https://www.nbforum.com/).

I made my first computer games back in 1999 when I was twelve and got my first job as a graphic designer at fifteen. Since then, I've managed to make a career out of quite a few of the things I enjoyed doing as a kid.

My educational background is a bit of a mixture of audiovisual communication, information technology, industrial engineering and business. I eventually found my way into Information Systems Science at the University of Jyväskylä, where I completed my master's degree in economics and business administration in 2018. I wrote my master's thesis on digital piracy and the factors influencing the adoption of paid streaming services.

During my university studies, I worked as a freelance graphic designer and web developer and later as a full-time web developer at Online Solutions, where I designed and developed websites, web applications and online stores for various businesses. I was also involved in developing the company's own ERP software, OnlineBusiness.

I joined Nordic Business Forum in 2017 as a Design and Development Specialist and moved into my current position in 2020. My responsibilities have grown quite a bit over the years, but I'm still very much involved in the actual design and development work.

On any given day, I might be developing something on top of Salesforce, working on our websites and online stores, automating business processes, integrating different systems, looking into information security or figuring out with our sales and customer service teams how we could do something considerably better. During our annual event in Helsinki, you'll also find me producing the live stream.

I've always enjoyed being involved in the entire process, from understanding why something needs to be done in the first place to designing it, developing it and seeing how people actually end up using it. Having a background in graphic design, software development and business has turned out to be a rather useful combination in that regard.

Outside work, I'm into climbing, mountain biking, gravel and road cycling, paddling, trail running, maps and pretty much anything involving technology.

## What I've been spending my evenings and weekends on lately

I think I've learned more about technology and software development in the past few months than I have in the previous several years put together.

A considerable amount of that has to do with [Polku](https://polkumap.com/), an outdoor map and route planner I've been developing in my spare time since October 2026. I've spent hundreds of hours on the project so far, working on everything from routing algorithms, geospatial databases, terrain modelling and weather data to server infrastructure, performance optimisation, automated testing and user interface design. Quite a few of these are areas I would probably never have had the time or reason to look into in my day job.

What's made the whole experience particularly interesting to me is working with AI coding agents, primarily Claude Code and Codex, and seeing how much of a software development team I can effectively put together and manage on my own. In practice, I've ended up being the product owner, project manager, designer, technical lead and QA team for my own little software company.

I've had to learn how to organise the work of several agents working on the same codebase, manage dependencies between different parts of the application, evaluate alternative technical approaches and make sure that fixing one thing doesn't break five others. I've had an agent spend hours implementing something, testing it and documenting how well it works, only for me to open the application and realise within five seconds that it doesn't.

One thing I learned quite quickly is that AI is very good at doing what you ask it to do. It's considerably worse at telling you that you're asking it to do the wrong thing.

I think that's where having a technical background, an understanding of the bigger picture and a bit of common sense come in quite handy. I've become increasingly interested in the product side of software development as a result. When you can build pretty much anything, deciding what's actually worth building becomes a far more interesting question. Who would use this? How often? Would anyone miss it if it wasn't there? And can I introduce it without making the application unnecessarily complicated for everyone else?

For the first time in a very long time, I have a feeling that my technical capabilities are starting to catch up with my imagination. Which, considering the number of ideas I have for Polku, is probably rather unfortunate for my sleeping habits.

## [Polku](https://polkumap.com/) · One map for everything outdoors

<a href="https://polkumap.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/polku-alps.jpg">
    <img src="images/polku-en.gif" width="100%" alt="Polku. One map for everything outdoors. The same route through the Swiss Alps on aerial imagery, terrain, slope and night maps.">
  </picture>
</a>

[**Open the map**](https://polkumap.com/) · [Try the trip shown above][alps] · [All features](https://polkumap.com/en/features/) · [Suomeksi](https://polkumap.com/fi/) · [GitHub](https://github.com/TommiContursi/Polkumap)

I've always been fascinated by maps. As a kid, I could spend hours studying them and drawing my own in a squared notebook. Admittedly, the places I drew had quite a bit more in common with Middle-earth than with Finland.

When I started contributing to [OpenStreetMap](https://www.openstreetmap.org/) in 2010, entire neighbourhoods in Espoo were still missing from the map. I'd go out on my mountain bike, record my ride and draw in the trails when I got home. I thought it was absolutely brilliant that the next person going for a ride in the same forest would then have those trails on their map as well.

Back then I was trying to get all the trails I'd ridden onto a map. These days I'm building a map that can [find me the ones I haven't ridden yet][history].

If I gave you my entire Strava history, I have a feeling you'd be able to predict fairly accurately where I'll go mountain biking next Saturday. What I'd actually like to know is how much new ground I could cover in two hours starting from my front door in Jyväskylä.

You can import your entire activity history from Strava or Garmin, choose **New to me** and tell Polku how far or how long you'd like to ride. You can even decide how far you're willing to go out of your way to find new trails. Your phone compares hundreds or sometimes thousands of possible routes and suggests three genuinely different rides, showing how much of each would be new to you. Your activity history stays on your device.

### Should I ride clockwise or anticlockwise?

You'd think a quick look at the wind forecast would answer that question. On a five-hour ride, however, the wind may well have changed direction by the time I'm heading home. And if a headwind slows me down enough to get to a particular stretch of road an hour later than planned, I'm now looking at the wrong forecast for that stretch of road.

So Polku works out when I'm likely to reach each part of the route, checks the forecast for that particular place and time, adjusts my cycling time accordingly and goes back to check the forecast again. I can then reverse the route or change my departure time and see what difference it actually makes.

### Why I wanted all of this in one place

Over the years I've happily paid for quite a few excellent outdoor apps. What I found a bit frustrating was how many of them I often had open at the same time just to plan a single trip.

Take the [trip through the Swiss Alps][alps] in the animation above. It starts with a paddle across Lake Brienz, continues by gravel bike and mountain bike up to Kleine Scheidegg and finishes on foot in Grindelwald. I can plan the whole thing in one go, including the time it takes to change from one activity to another, stop for lunch or spend the night somewhere along the way.

Polku runs [BRouter](https://brouter.de/) in the browser using WebAssembly, so once you've downloaded the maps and [routing data](https://polkumap.com/en/routing/) for the area, you can quite happily change your plans halfway through the trip without an internet connection.

I cover the costs of running Polku myself. I've never particularly liked the idea that your ability to take a decent map with you on a hike somewhere without mobile coverage should depend on whether you can afford a subscription. Polku is free, including offline maps and route planning, and you don't need an account.

### A few things you can try

| [Find me a two-hour mountain bike ride][rides] | [Show me the trails I haven't ridden][history] |
| --- | --- |
| [![Three mountain bike routes above Finale Ligure in Italy](images/polku-finale-ligure.webp)][rides] | [![A sample ride at Koli, with new trails in orange and familiar ones in blue](images/polku-koli-history.webp)][history] |
| Compare three rides above Finale Ligure in Italy. | See which parts of a ride at Koli in Finland would be new to you. |

| [How far can I get and still be home in two hours?][reach] | [Where could I see the stars tonight?][stars] |
| --- | --- |
| [![The roads and trails within reach light up around Jyväskylä](images/polku-reach.webp)][reach] | [![Stars visible in gaps between light pollution and cloud cover](images/polku-stars.webp)][stars] |
| Try it around Jyväskylä. A long downhill on the way out can be a bit misleading. | Combine light pollution data with the cloud forecast to find somewhere both dark and clear. |

| [Mount Fuji on Japan's national topographic map][fuji] | [Nautical charts in Lofoten, Norway][lofoten] |
| --- | --- |
| [![Mount Fuji on Japan's national topographic map](images/polku-fuji.webp)][fuji] | [![Fairways and navigation marks off Svolvær in Lofoten](images/polku-lofoten.webp)][lofoten] |

<details>
<summary>Explore a few more places in Polku</summary>

- [Marked trails, closures and diversions around Grindelwald, Switzerland][trails]
- [Depth contours on Canoe Lake in Ontario, Canada][ontario]
- [Live trains around Bergen, Norway][trains]
- [Wildfires and river levels in the White Mountains, US][live]
- [Avalanche forecasts and steep slopes in Tyrol, Austria][avalanche]
- [Ski runs and lifts at Whistler Blackcomb, Canada][pistes]

</details>

[**Explore all features**](https://polkumap.com/en/features/) · [Map sources and credits](https://polkumap.com/en/credits/)

### Where I'd like to take Polku

Eventually I'd like to use Polku for everything from discovering places and planning trips to navigating, recording my activities and looking back at where I've been. I'm particularly curious about the places I've cycled past dozens of times without ever realising there was something worth seeing a few hundred metres down a side road. I'd quite like Polku to tell me about those while I'm still at the junction.

## OpenStreetMap, open data and open source

There's something quite wonderful about being able to sit at home in Jyväskylä and look up the depth of a lake in Ontario. Somebody has gone to the trouble of surveying that lake, digitising the results and making them available for people like me to build things with. And somewhere in Espoo, somebody might be following a trail I added to OpenStreetMap back in 2010.

I'd like to make more of the work I've done on Polku useful to other people building maps as well. Here are a couple of projects you can already find on my GitHub.

**[MTB TrailMap JOSM Style](https://github.com/TommiContursi/MTB-TrailMap-JOSM-Style)** helps me see what we know about a trail and what's still missing while editing OpenStreetMap, including riding difficulty, uphill grades, width, visibility and surface quality.

**[polku-osm-data](https://github.com/TommiContursi/polku-osm-data)** contains the tools I use to process and distribute map data, terrain models and routing data for Polku.

---

[Personal website](https://www.tommicontursi.com/) · [LinkedIn](https://fi.linkedin.com/in/tommicontursi/) · [Polku](https://polkumap.com/)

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
