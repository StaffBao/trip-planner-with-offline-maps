# Trip Planner with Offline Maps

[简体中文](README.md) · **English** · [Use the skill](#use-the-skill) · [Skill instructions](trip-planner-with-offline-maps/SKILL.md) · [Download ZIP](https://github.com/StaffBao/trip-planner-with-offline-maps/archive/refs/heads/main.zip)

**Know where you’re going before you get there.**

This AI skill turns saved places, travel plans, and bookings into an interactive HTML guide for your phone. See the whole trip on one map, then open any day to see where you’re headed, how long it takes to get there, and where you’ll sleep. The built-in maps and itinerary work offline.

<details>
<summary>Why I built this for myself, my mom, and her friends</summary>

When I’m reading about a city for the first time, I keep thinking, *I’d love to go there, too.* By the time I start planning, the question has changed. *Which day will I already be nearby?*

I want to be able to close the guide and still picture the trip. Which day are we crossing the river? Is that café I saved on the way from the museum to dinner? If the museum is closed or the line is too long, I’d like to know what else is around the corner.

When I planned a longer trip for my mom and her friends, a few more questions came up. Which way are we driving along the coast today? How far is it? Did we book enough rooms for everyone? At the hotel desk, I wanted anyone in the group to be able to open that day’s plan and find both reservations.

</details>

## Try the examples

| Self-contained guide | Try this |
| --- | --- |
| [Seoul and Busan · 7 days](docs/seoul-busan-demo.html) | Compare two cafés on the same island and see how each affects the trip to lunch. |
| [Nordic road trip and Arctic cruise · 37 days](docs/nordic-itinerary-demo.html) | Follow a loop around Iceland, check a day’s drive, and find the night missing from the booking records. |

On GitHub, open either HTML file, choose **Download raw file**, then open the downloaded file in a browser with JavaScript enabled. Each guide works on its own. No installation is required. To browse both guides, download the ZIP, extract it, and open [docs/index.html](docs/index.html).

**Both demos are in Chinese.** The walkthroughs below pair the on-screen labels with English translations.

### Seoul and Busan · Which café is on the way to lunch?

[![The seven-day trip from Seoul to Busan and two Day 6 routes from Huinnyeoul to lunch in Nampo. Having Moment is a short walk away. Thrill on the Mug takes you southeast before you head back northwest.](https://github.com/user-attachments/assets/15c71c19-6d04-4c62-93d7-b3577da69285)](docs/assets/seoul-busan-route.en.png)

On Day 6, getting from Huinnyeoul to lunch in Nampo takes **20–40 minutes** via Having Moment or **45–75 minutes** via Thrill on the Mug. Both estimates exclude time spent waiting in line and enjoying the view over coffee.

<details>
<summary>Compare both routes and try a different stop</summary>

On Day 6, we start by the sea at Huinnyeoul Culture Village on Yeongdo. Lunch is a bowl of *milmyeon* (cold wheat noodles) to the northwest in Nampo. After lunch, we head west to Gamcheon Culture Village. There’s time for coffee first. Both cafés overlook the sea, but only one is a short walk away.

| From Huinnyeoul | To the café | From the café to lunch | Total travel time |
| --- | --- | --- | --- |
| Having Moment | Walk 5–15 min | Taxi 15–25 min | **20–40 min** |
| Thrill on the Mug | Taxi 20–30 min | Taxi 25–45 min | **45–75 min** |

I’d pick Having Moment to leave more of the afternoon for Gamcheon. If the window seat at Thrill on the Mug is the reason you came, you might happily push lunch back. These estimates cover travel only. Add time for the queue and the coffee.

### Follow along in the city guide

1. **Get your bearings.** Open **总览** (Overview) to see how the seven days fit together. Under **地图** (Map), choose **全部地点** (All places). Tap a blue number to zoom in on nearby places.
2. **Follow one day.** Choose **Day 6 · 影岛的海与山城** (Yeongdo’s coast and hillside neighborhoods). Follow the dashed lines from breakfast to the waterfront, lunch, and Gamcheon. Tap a travel time below the map to compare walking, transit, and taxis.
3. **Swap the coffee stop.** In the same menu, try **在白浅滩窗边看海** (Having Moment), then **影岛高处的海景窗** (Thrill on the Mug). Gray shows the original route. Brown shows the detour and where it rejoins the day’s route.
4. **Find a place you saved.** Under **地点** (Places), paste `茶院` into the search box to find a tea house. Select **分类定位** (Show on category map). You can also explore restaurants, cafés and tea houses, attractions, or bars separately.

The city guide includes 90 public places, 69 travel segments, and 24 alternatives. Pins are approximate. Dashed lines show the order of stops. Live navigation, reservations, videos, and the optional detailed street map require an internet connection.

</details>

### Nordic road trip and Arctic cruise · How far today? Where do we sleep?

[![Counterclockwise drive around Iceland. The highlighted August 5 leg covers about 391 km. Other examples show two reservations at one hotel and an overnight gap before a flight.](https://github.com/user-attachments/assets/35433a88-4b6d-4e05-8296-856cf5a19b93)](docs/assets/nordic-route.en.png)

On July 31, two groups have separate reservations at one hotel. On August 15, everyone checks out a day before the flight. Check **36 nights** for a missing record before booking another room. All reservations in the demo are fictional.

<details>
<summary>Follow the Iceland loop, check driving distances, and review each night</summary>

Counting reservations won’t tell you whether every night is covered. Two bookings can cover one night, a single booking can cover several nights, and two weeks aboard a ship can look like a very long gap in a hotel list. I matched each booking to specific dates and checked the trip one night at a time.

### Follow along in the long-distance guide

1. **Trace the route.** In **全程总览** (Trip overview), follow the flights from Copenhagen via Oslo to Svalbard, then the cruise via Greenland to Iceland. Tap **看冰岛环线** (View the Iceland loop). From Keflavík Airport, the route runs east along the south coast, then continues counterclockwise through eastern, northern, and western Iceland. Select a date to highlight that day’s drive.
2. **Find both rooms at check-in.** Tap **看两张房单** (View both bookings) to open July 31. Two groups booked one room each. Open either confirmation and switch to the other. In **按天查看** (Day by day), use the date menu to compare August 1, when the group shares a two-bedroom suite, with August 4, when the previous day’s reservation still applies.
3. **Spot a long driving day.** On August 5, the drive from Reykjahlíð via Akureyri to Borgarnes is about 391 km, or 5 hours 43 minutes behind the wheel. Staying two nights leaves the next day for exploring. On August 10, the 277 km drive also involves two car ferries. Allow extra time for the crossings and queues.
4. **Check every night.** Open **逐晚核对** (Night-by-night check) and choose **待核对** (Needs review). The group checks out on August 15 and flies out on August 16. One night has no matching record. Check whether a confirmation is missing from the guide before booking another room.

| Nights on the trip | Hotels and apartments | Aboard the ship | Overnight flights | Needs review |
| --- | --- | --- | --- | --- |
| **36** | 19 | 14 | 2 | **1** |

The check counts each night once, even when two rooms have separate confirmations. A hotel stay covers the night of check-in through the night before checkout.

The 23 records under **模拟订单** (Sample bookings) are fictional, including 16 accommodation bookings, 6 flights, and 1 cruise. Dates, times, groups, and room types are illustrative. The demo contains no real travel documents or private booking links. In a private guide, you can attach confirmations to the dates when your group needs them.

</details>

## Use the skill

1. [Download the ZIP](https://github.com/StaffBao/trip-planner-with-offline-maps/archive/refs/heads/main.zip) and extract it. Inside the extracted folder, copy [trip-planner-with-offline-maps](trip-planner-with-offline-maps/) into the skills directory of an assistant that supports Agent Skills. Keep `SKILL.md`, `agents/`, and `references/` together. The `docs/` folder contains the examples only.
2. Start with a few saved places, an existing itinerary, or a handful of confirmed tickets. Mention your must-sees, walking preferences, and any times that cannot move.
3. The [skill instructions](trip-planner-with-offline-maps/SKILL.md) and [reference guides](trip-planner-with-offline-maps/references/) are in Chinese. With a multilingual assistant, use one of the prompts below to request an English guide. Specify your preferences for shopping, breakfast, and coffee breaks to override the defaults.

### English prompts

**For a city break**

```text
Use $trip-planner-with-offline-maps to create an English travel guide. Put my saved restaurants, cafés, and sights on one map. Group nearby stops by day and show where each day starts, which way we’re heading, and where we’ll finish. Keep my fixed bookings and allow time for walking, waiting, and transfers. If we’d have to double back, suggest a better day for that stop. Deliver a mobile-friendly HTML guide with maps I can use offline.
```

**For a road trip or cruise**

```text
Use $trip-planner-with-offline-maps to create an English travel guide for our group. Show the entire route first, using flights and cruises to divide the trip into stages. For each day, list the direction of travel, estimated road distance, driving time, stops, and where we’ll sleep. Show ferry crossings separately. Let us open every room confirmation from each night it covers. Check hotels, nights aboard ship, and overnight flights for gaps or uncertain room counts. If a day looks too full, suggest a stop we can move to another day.
```

## Before you travel or share

Maps and daily plans work offline. Live navigation, reservations, videos, and optional street maps need a connection. Before publishing your own guide, check both the visible page and its embedded data. Remove private hotel coordinates, names, reservation codes, tickets, and personal sharing links.

<details>
<summary>How distances were estimated and which transfers still need checking</summary>

The Seoul and Busan example starts and ends at public locations. The Nordic example estimates distances for 13 driving days. Its total includes a provisional 147 km on August 16, assuming departure from Lillehammer. The final starting point depends on where the group spends August 15.

Road distances exclude local sightseeing, ferry crossings, and unrecorded transfers. The example leaves two connections open. How will the group get from the port to the car rental desk on July 30, and from Oslo to Stavanger on August 8? Check opening hours, fares, and schedules for your actual dates.

</details>

<details>
<summary>Map data, licenses, and GitHub Pages setup</summary>

### Seoul and Busan

The offline map uses the December 11, 2026 snapshot of [Protomaps Basemap](https://docs.protomaps.com/basemaps/downloads) v4.15.2, clipped and simplified at several scales for Seoul, Busan, and the corridor between them. Geographic data comes from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) and [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/). The embedded geographic data is available under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The HTML stores GeoJSON in `offline-geo`, using WGS84 coordinates and a Web Mercator projection.

The optional street map uses the Liberty style from [OpenFreeMap](https://openfreemap.org/), [OpenMapTiles](https://openmaptiles.org/), and OpenStreetMap data. Opening it requests map data for the area from the provider. The **来源** (Sources) section includes the full license for the bundled MapLibre GL JS 5.6.2. Video references link to public pages and timestamps.

### Nordic and Arctic routes

The overview and regional maps use [Natural Earth](https://www.naturalearthdata.com/). Road estimates use the example waypoints and the [OSRM service hosted by FOSSGIS](https://routing.openstreetmap.de/about.html), with data from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Embedded routing data is available under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The road lines are simplified. Flight and cruise lines indicate direction only. Check actual routes and transfers between ports and airports before traveling.

### Publish the examples

Keep `docs/index.html`, both HTML guides, and the `docs/assets/` folder together. In **Settings → Pages**, choose **Deploy from a branch**, select the branch containing these files, and set the folder to **/docs**. Save and use the site address GitHub provides. See the [GitHub Pages guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

</details>

[MIT license](LICENSE) · See the credits above for map data and third-party licenses.
