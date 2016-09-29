These are the Abstract Summary stages broken up into smaller easier to digest targets. The order is not as critical. Nor are all items set in stone.

Testing Phase (Pre-Alpha milestone)

1. ~~Create a placeholder script that loads off workshop, assign contributors~~
1. ~~Configure script to read a config file containing things like starting balance, server bank balance, currency name, server trading company name, delivery method, delivery speed etc - although they will be placeholders at this stage they should read into memory~~
1. ~~Configure script to log players into a file with a starting balance~~
1. ~~Add a command to permit players to examine their balance~~
1. ~~Add a command for admins to set players balances~~
1. ~~Add a command to allow players to transfer their balance to other players~~
1. ~~Add a database of all ores and resources (and blocks?) and assign an arbitrary default value for each ore~~
1. ~~Add a command to read the price of a particular resource from this data base~~
1. ~~Configure script to create a file with the "server pool" balance of each resource type.~~
1. ~~Configure some sort of file to record items particular players have for sale, what quantity, and what price etc~~


Functionality Phase (Alpha 1 and 2 Milestone)

1. ~~Add functionality to read contents of players inventory~~
1. ~~Add functionality to allow these items to be added or removed~~
1. ~~Add functionality to sell items to "Server pool" This should remove item from inventory.~~
1. ~~Add functionality to buy items from "server pool" purchases from players should pay the correct player, and either place the item in inventory, or throw it at the player from open space~~
1. ~~Add functionality to display items for sale in server pool~~
1. ~~Add functionality to display all the prices and quantities available of given items for sale by players.~~
1. ~~Statistics commands?~~ Hud tells players available ~~funds~~, ~~faction~~, cargo space, ~~current missions~~, contract count and ~~gps location~~?
1. Restocking: Automatic resupply Missions / Contracts / incentive / subsidy of some sort?
1. some sort of auto price scaling based on scarcity or glut of given items in NPC market
1. refueling - trade of gas items directly
1. Global messaging + news log system

Usability Phase (Beta Milestone)

1. ~~Admin commands to adjust "default price" database~~
1. ~~Admin commands to tweak "server pool" bank balance - if the server runs out of money it should not buy more ore until the old ore is sold~~
1. ~~Admin commands to tweak quantities in server pool~~ ? 
1. ~~commands to tweak players sale items~~
1. ~~Appraisal of ships/stations~~
1. Under/over sell - where markets overlap the lowest priced in-stock item is the sell (to players) price displayed/available in pricing.  Likewise the highest buy (from players) price with available funds will be the price displayed/used when players trade.  
1. Ability to trade ships/stations automatically
1. Savings/loans commands - new players take out loan to build a miner and pay it back etc? can only trade with server until paid off etc etc
1. Gifting system?


Enhancement Phase (Beta 2)

1. Get player trade things like the load/unload/restrict/max buy/max sell cargo commands etc working.
1. Visual and sound queues when entering a trade zone
1. Ambient NPC traders? Used to balance stock on NPC markets. Despawn out of sight.   Effect market supply if captured or destroyed. Can trade with players.
1. Offers/Auction system: Players can post to buy or sell a qty of an item at a desired price.  This will follow a tiered pricing structure.  ie buy 10 ice,  if 4 ice is offered for sale for 1each, and 6 ice is for sale for 2each, then buying 10 would cost 16. (4x1 [+] 6x2) same process for buy offers.  Selling 10 ice, where a buy offer of 1 is offered on 4, and 6 on 2, the seller of 4 at 1 would earn 4, and the seller of 6 at 2 would earn 12.
1. Ability to auto scan GPS navigation data into a trade-able database (eg ore deposits, asteroids, drone/exploration, ships/stations, planets etc) where credit is given to scanner of data.  (asteroid #621 iron/ice/cobalt discovered by fred 1/1) (station #23 1000000 tons discovered by fred 2/1) (pirates spotted by fred 3/1) 
1. realism - can we make the plugin work with the contents of a in-game crate (for market interaction) and/or make it so items can be stolen by attacking a players market (eg grinding/destroying the beacon/crate throws out some (not all) stock)
1. tweak fees /security system. Should we have docking/mooring fees backed up by some sort of crude protection system? Ie a way to require permission to dock, and flag docked ships as not editable until they undock.


Advanced Wish list (Gamma/Major release Milestone)

1. Security system: limiting troll/exploit/abuse - some sort of new player probationary period?
1. Further Automation of NPC pricing.  Base all (initial?) prices on root ore prices, plus markup multiplied by build requirements and altered by available supply.   Ore prices can be effected by supply, which can alter the basic calculation that values all other components.  Component requirements are set by server settings, so this should resolve issues where our pricing is based on a 1:1:1 server and most servers run at least 1:2:2 which makes our prices wrong. backup with a /recalc command to reset the prices based on supply and server settings that effect component costs.
1. some way to grab out commands from a file written to/from by a php webpage? Or leave databases closed when not using so they can be edited live? ie a web front end for commodity trading
1. some way to spawn ships with ores? ie - to deliver shipments to players who bought them, or to deliver to trade outposts
1. Some way for a players bank balance to be available between servers
1. Some way for a player to travel between "sectors" (ie connect to another server map) and keep their space ship
1. A bounty and/or legal status and/or top gun scoring system.   (kill a pirate/raiding player get paid a bounty, your rating goes up, kill/raid/destroy/steal something your rating goes down.)  

Notes: when selling to "server pool" players are paid immediately but only get the default "value" set in the resource default price database; if selling on auction (call it free market?) players are only paid if the item is purchased.

## Key stages

~~Stage 0: autopsy of keen/other sample mods using functions useful to this mod, ore spawner, midspace admin, etc work out how they work, and hopefully get ours working~~

~~Stage 1: create a data file record for every player that joins with a balance, each player can /bal to get their balance~~

~~Stage 2: create a datafile where you specify a value to each item, and name your currency, each player can check what each ore is worth~~

~~Stage 3: spawn/delete functionality of items. If we get this far, then the idea can work.~~

~~Stage 4: implement buy/sell commands to server - Alpha Release milestone~~

Stage 5: Enhance - add in player market and modes and other ideas - Beta Release milestones