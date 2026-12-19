# Airship: Kingdoms Adrift Interactive Map

A free, offline Windows tool for Airship Kingdoms: Adrift. It plans trade routes, shows the exact stock in every shop, and checks which ship parts fit your airframe. The program itself is called Adrift World Map. You'll see that name in the window and on the exe.

It's a fan project and isn't official. It runs offline, you never log in, and it doesn't touch your save or the game files.

**[Download the latest version](https://github.com/wolfscout1950-ui/Airship-Kingdoms-Adrift-Interactive-Map/releases/latest)**

I started it to plan trade runs for my own three-ship fleet, and I kept adding things until it covered most of what I needed. It now does four jobs. It shows the whole map, plans trade routes with travel time, fuel and profit, shows the exact stock in every shop, and checks which ship parts fit your airframe.

## Download and first run

Download the zip from the [releases page](https://github.com/wolfscout1950-ui/Airship-Kingdoms-Adrift-Interactive-Map/releases/latest). You'll find it under Assets. It's portable, so there's nothing to install.

Before you extract it, right-click the zip, open Properties, and tick Unblock if you see that box. Then extract it anywhere and open `Adrift World Map.exe`. Keep the `data` folder next to the exe, because the game data lives there.

Windows may show a SmartScreen warning the first time. I haven't paid for a code-signing certificate, so Windows doesn't know the program yet. Click More info, then Run anyway. If you want to check that your download is the file I uploaded, the SHA-256 is on the release page.

You need Windows 10 or 11 (64-bit) and Microsoft's WebView2 runtime. Windows 11 already has it. Some Windows 10 PCs will need to install it first.

## Map tab

![The Map tab](images/Map%20tab.png)

Drag to move around and scroll to zoom. Click any pin to see the town's name and type, and use the search box to find a town by name. The Map tab is only a map. Everything about trading lives in the Trading tab.

The left side lists every location type with a count. Untick a type to hide its pins, or press Only to show just that type. Open the small arrow next to a type to turn single towns on or off. If the pins feel too big or too small, use the Icon size slider in the corner.

![Choosing which locations to show](images/location%20checkbox.png)
## Trading tab

### Set up your fleet first

On the left you'll see three ship boxes: Flagship, Escort 1 and Escort 2. Pick each ship's airframe from its dropdown and its numbers fill in on their own. Every box can still be edited, and you should check them against your real ships, because upgrades change the numbers. The Hull stats button puts the stock numbers back.

![Fleet setup](images/fleet%20info%20app.png)

The real numbers are on your ship's Airframe tab in the game, under the cruising specification.

![A ship's Airframe tab in the game](images/ship%20full%20detail.png)

They match up like this:

- Fuel Storage is Tank
- Fuel consumption per second is Burn/s
- Max Cruising Drive Factor is Cruise
- Drive Readying and Priming Time are Ready(s) and Prime(s)
- Acceleration Factor is Accel
- Cargo is your ship's cargo slots

The route maths uses the slowest ship's pace. It adds the three tanks together plus 6,000 base fuel, and adds up all the cargo slots. Your numbers are saved on your PC, so you only enter them once.

The fleet screen in the game is a handy place to check the tanks and the fleet speed.

![The fleet screen in the game](images/ship%20information.png)

### Build a route

Click two or more ports on the map. Dens, crash sites and towns with no trade are hidden in this tab. Then choose a route type. Loop goes back to the first stop. One-way is a plain trip from A to B. Hub and spoke goes out from one hub to each other stop and back, with a thin line for each. Set "Story progress unlocked" to the chapter you've reached, so you don't get shops you can't use yet.

Press Smart route to sort the stops for the best profit, or Smooth sail to sort them for the shortest total distance.

![Smart route and the other route buttons](images/smart%20route.png)

The route shows up on the map as green lines.

![A route on the map](images/a%20route.png)

### Reading the result

The right side lists every leg of the route. A stop tells you what to buy, which shop has it, the exact stock, and how often that shop restocks. It also says where to sell and for how much. The Cap tag tells you what limited the amount: your cargo slots, the shop's stock, or the buyer's gold.

![The Route Order list](images/route%20order.png)

Under the list of stops you'll see the route type, the total time, the fuel and the net profit. It also says whether the fleet can make every leg. The tool assumes you refuel only at Supply Stations.

![Route summary with time, fuel and profit](images/route%20profit.png)

### Other things worth knowing

Press Shops on a stop or card, or right-click a pin, to see every shop in that town with its stock. Type an item name in the search box and the pins that have it in stock turn green. Grey pins are places you already bought it from in the last 24 hours.

After you really do a run in the game, press Complete run (24h). That marks those shops as emptied, so the next plan picks something else. Reset stock and gold clears all of that and starts fresh.
## Ship Outfitting tab

Choose your airframe at the top. The list is sorted by hull size, then A to Z.

![Choosing an airframe](images/airframe%20selection.png)

Once you pick a hull, the parts list only shows parts that can actually sit on that ship's coloured grid. The line under the hull stats says how many parts match. Parts can be turned sideways, and the colour rules are built in. Weapons go on red, for example. The buttons for Protection, Command, Weapon, Storage and the rest narrow things down, and weapons get a second row for the type, such as Direct Fire or Torpedo.

On any part, Show fit draws the hull and outlines every spot where that part can go.

![Show fit on a weapon](images/ship%20outfitting-show%20fit%20.png)

Press + Add to put a part on your shopping list. The Shopping Route on the right lists the cheapest store for each part, grouped by town in a short order. At the bottom you'll see the total cost, how many slots you've used, the net power and the weight. Each part card also lists every store that sells it, with the price, the exact stock and where in the town it is.

![The shopping route](images/Ship%20Outfitting.png)

## Updating the game data

All the game data lives in one file, `data\cities.js`. When there's a newer one, drop it into the `data` folder, replace the old file, and restart the program. The Guide button inside the program shows which data it's using right now.

## Things to know

- Some shops restock on certain weekdays, but the program treats every shop as restocking daily.
- The shopping list picks the cheapest store without checking how much stock it has.
- Utility parts and the 2x2 Alphahawk Loft are in the game, but their placement rules haven't been confirmed by the app's creator yet.
- Prices and stock come from the game files, so they can differ from what you see in game after your own trades.

## Questions and bugs

If something looks wrong, or you'd like a feature, open an issue on the [Issues tab](https://github.com/wolfscout1950-ui/Airship-Kingdoms-Adrift-Interactive-Map/issues).

## Credits and versions

Made by wolfscout1952.

- **1.0.0:** first release.
