# 👋 Hi, I'm Tommi Contursi

I made my first computer games in 1999, at the age of twelve, and had my first job as a graphic designer at fifteen. Since then, I've worked in media, graphic design, web development and digital product development, and earned a master's degree in economics and business administration, specialising in information systems at the University of Jyväskylä.

I've been working at [Nordic Business Forum](https://www.nbforum.com) since 2017, where I now lead digital development and IT. My work brings together technology, design, business systems, automation, information security and event technology.

Outside work, I'm into climbing, mountain biking, gravel and road cycling, exploring the outdoors, maps and technology. I've been contributing to [OpenStreetMap](https://www.openstreetmap.org/) since 2010.

[![Polku. One map for everything outdoors. A route through the Swiss Alps on different maps.](images/polku-alps.jpg)](https://polkumap.com/)

[**Open Polku**](https://polkumap.com/) · [English](https://polkumap.com/en/) · [Suomeksi](https://polkumap.com/fi/) · [GitHub](https://github.com/TommiContursi/Polkumap)

## Why I built Polku and made it free

I originally wanted a slightly better trail map for mountain biking. I'm still not entirely sure at what point that meant I also needed to know how late the train to Bergen was running.

When I started mapping in Espoo, entire neighbourhoods were missing from OpenStreetMap. I'd go out on my mountain bike, record the ride and draw in the trails when I got home. What I particularly liked was that once I'd done that, anyone could use them.

That's also one of the reasons I want [Polku](https://polkumap.com/en/about/) to be free. I build it in my spare time and pay for the servers and everything else myself. I've happily paid for several mapping services over the years, but I'd hate for someone's ability to take a map with them on a hike without phone reception to depend on whether they could afford a subscription.

### What if I went the other way round the island?

When planning a kayaking trip, I'd often have a map, a nautical chart and a weather forecast open at the same time. I wanted to know which way the wind would be blowing by the time I reached open water. And if I paddled round the other side of the island, how much of a difference would that actually make to the waves?

Then I started wondering why I'd have to plan the bike ride to the lake and the paddle as two separate trips in the first place.

[![A single route from Iseltwald across Lake Brienz, up to Kleine Scheidegg and down to Grindelwald](images/polku-grindelwald.webp)][alps]

[Open this example in Polku][alps]. It starts with a paddle across Lake Brienz, continues by gravel bike and mountain bike up to Kleine Scheidegg and finishes on foot in Grindelwald. Change the departure time and Polku works out when you'll reach each part of the route and what the weather should be like when you get there.

### A few things I particularly like

| [Finale Ligure, Italy](https://polkumap.com/en/#loops-h) | [Koli, Finland](https://polkumap.com/en/#been-h) |
| --- | --- |
| [![Three mountain bike routes above the Ligurian coast](images/polku-finale-ligure.webp)](https://polkumap.com/en/#loops-h) | [![A new route over previously ridden trails on the night map of Koli](images/polku-koli-history.webp)](https://polkumap.com/en/#been-h) |
| Tell Polku you've got two hours for a ride and would like to spend most of it on trails. It can compare hundreds of routes on your phone and pick the three that suit you best. | Import your Strava or Garmin history and ask Polku to find as many trails as possible that you've never ridden. It's a surprisingly good way to find somewhere new close to home. |

| [Mount Fuji, Japan][fuji] | [The Bergen Line, Norway][train] |
| --- | --- |
| [![Trails winding up Mount Fuji on Japan's topographic map](images/polku-fuji.webp)][fuji] | [![A Bergen-bound train beside a fjord, running eleven minutes late](images/polku-bergen.webp)][train] |
| Choose **National map** in Layers and zoom in on the paths up Mount Fuji. I often find myself exploring places like this without any plans to go there. | That train to Bergen was eleven minutes late. Tap a station in Norway or Finland and Polku can also find a train back after your hike. |

[Watch the original Tampere flyover](images/polku.gif) · [Explore all features](https://polkumap.com/en/features/) · [Map sources and credits](https://polkumap.com/en/credits/)

[alps]: https://polkumap.com/?v=1&r=scb%7CGgjro%40fgCbkLnoQsoAju%40kmIksFgvM&m=waaa&a=hike&s=pgmh
[fuji]: https://polkumap.com/?sport=hike#11.4/35.365/138.735/-10/62
[train]: https://polkumap.com/?sport=hike&layers=trains#11.6/60.44/5.62/25/56

<details>
<summary>More pictures from Finland and Norway</summary>

- [Reine in Lofoten](images/polku-lofoten-3d.webp) and [Saana in Kilpisjärvi](images/polku-saana-3d.webp)
- [The mountain bike trails in Kauppi](images/polku-kauppi-mtb.webp) and [Helsinki Central Park after dark](images/polku-keskuspuisto-night.webp)
- [Paddling to Suomenlinna](images/polku-suomenlinna-nautical.webp) and [the weather on a trip to Viikinsaari](images/polku-viikinsaari-weather.webp)
- The same ridge in Koli on [a topographic map](images/polku-koli-3d.webp) and [an aerial photo](images/polku-koli-aerial-3d.webp)

</details>

## OpenStreetMap, open data and open source

One of the things I've enjoyed most about working with AI coding agents is that I've got back into building my own products. Polku has taken me much further into geospatial engineering than I expected, from processing national datasets and generating vector tiles to running [BRouter](https://brouter.de/) in the browser with WebAssembly.

For instance, when you drag a route across the map, your phone can work out the new route as you move your finger. Once you've downloaded the routing data for the area, you can do the same thing without a connection. [Here's how the routing works](https://polkumap.com/en/routing/).

I want to contribute more to the wider geospatial ecosystem over time, whether through better map data, mapping tools, reusable algorithms or contributions to existing open-source projects.

### Other projects

**[MTB TrailMap JOSM Style](https://github.com/TommiContursi/MTB-TrailMap-JOSM-Style)** · A map style for the JOSM editor that visualises mountain biking difficulty, uphill grades, trail width, visibility, surface quality and missing mapping information.

**[polku-osm-data](https://github.com/TommiContursi/polku-osm-data)** · The automated geospatial data infrastructure behind Polku, processing and distributing map data, terrain models, routing datasets and other geographic information.

---

[LinkedIn](https://fi.linkedin.com/in/tommicontursi/) · [Polku](https://polkumap.com)
