http://steamcommunity.com/sharedfiles/filedetails/?id=481264606&preview=true

Project Notes: Econ
By PhoenixX and 4 collaborators
Private Guide (may become public when completed) for speccing out a programming project. 
current workshop holder for test release is here: 
http://steamcommunity.com/sharedfiles/filedetails/?id=504209260&devcomment=1&tscn=1440323237 

Guide will evolve into instruction manual for mod. 

Summary: 
Short term - Basically it is a plan for a mod that Takes my fictional space engineers "Blue Mining Inc" trading company, and makes it into a "RPG" trade / economy themed mod for players to use to trade ores and goods with each other. Much like a commodity market. It will use a fictional "in game currency" which you get by selling ores and materials. Which can be used to purchase other ores and materials. This is the main aim of the mod. Potentially more than one "market" could exist depending on how the "trade block" is designed, allowing for "Elite style" trade between trade stations on one server. 

Medium Term - Another possible feature may also be a "mission" or "bounty" type system, where a player is paid for completing a task or killing/capturing a particular player/ship/station. However this is outside the core purpose of the mod. Players will be able to directly pay other players, so "bounties" kill/capture X could simply be done via the faction chat interface or lcd screen interface and paid manually on proving they completed the task. 

Long term - it may (i use the term loosely as this may well be impossible to do) even evolve into a website script giving players and server admins a web front end to their game server for buying and selling their mined ores/materials/blueprints/spacehips/stations. So players can for example mine a pile of ore, dock at a trade station, alt-tab to a web browser, where the trade station has a web based front end, where he can see his ship is docked, sell his ore, and use the money to buy some other item or structure, and load it on his ship, then alt-tab back to the game, and his balance has updated, his cargo ship has been (or is) loading the purchased commodity into its cargo hold, and his shiny new ship is being delivered to his requested coordinates. This could work by using two "read only" work files, file one is only writeable by the mod, file two is only writable by the webserver script. These contain a queue of "tasks" such as load ore pay money etc, which once the queue is completed the mod creates a "flag" file to let the webscript clear the file. The same could work in reverse too. 

Please ignore for now. (unless you are contributing or offering suggestions to the project) 

Abstract/Outline of Project Stages and milestones	( edit )
This guide is to flesh out the specifics of a workshop modification I am planning in respect to the idea of integrating an economy into the game. Below is a rough outline in stages.

First stage is to create simply a plugin that records a players name or id, and assigns an arbitrary starting balance. This balance should survive reconnects or server restarts, (or map wipes, or used in other maps?) and can be listed in game by the relevent player, admins should also be able to read other players balances.

Second Stage is to allow this balance in part or full to be sent or received in game between players. Most likely using chat commands, although it should have some limitations such as antenna range and so forth this might not be in the initial version to begin with.

This point represents the pre-alpha milestone
Third stage is to allow staff to alter this balance in game. (This may eventually be expanded into a tiered system for different level staff)

Fourth stage is to assign arbitrary prices to resources and materials in a table which can be looked up in game.

Fifth stage is to allow items in the players inventory (or his ship's would be better) to be transferred either to a special block or sold by a chat command, exchanging that item for its calculated value based on the fourth stage price table.

Sixth stage is to allow the reverse, a player using either a special block or a chat command can then transfer items into his (or his ships) inventory for a requested amount paid out of his balance.

This point would be a major Alpha release milestone as it represents all major functionality

Seventh stage would be to integrate this buying/selling system into a "global" or "world" economy market - where items sold into the market by one player can be purchased out again by another. This would limit available purchases to available goods in the market. This would need to be backed up by an NPC bank balance or trader as the player starting balance would not likely be very practical to begin with and some items will not be in demand yet due to lack of player funds.
Optionally this "market" could be available to multiple maps (on the same server) to further maximise available resources. So players could join map 2; just to mine and earn money, but then use the money in map 1 to build a base.

Eighth stage would be to allow players to dictate buy or sell prices in this market - although the "NPC Bank" character should always be available to buy or sell items at the "table" value from stage 4 - the amount available here would need to be randomized to limit the "NPC" supply, and only where no other player has already listed some of this resource. The NPC could simply be a participant at the "world market" but only ever posts items at the table value. That way if another player undersells him that sells first, or if the NPC runs out of supply, an item posted at a higher price by a player will sell. If none is available at all then each hour (or a configurable time) of no supply, the NPC should post a small random amount of that supply. The NPC's ability to buy may also be dictated by its available supply of funds, which combined with buy/sell prices (slightly lower buy price, table value sell price.. or vice versa buy at table, sell at markup - maybe a configurable margin) and its ability to spawn in tiny quantities of ores the market is out of should be self sufficient.

This point would represent a major Beta Release milestone, all main enhancements are done. Further stages may not all be in the final version without change to core game, these are more of a wish list.
Ninth stage would be to allow players to purchase entire ships off blueprints with their funds, delivered to a specific location, and have the game spawn these it a random distance from the target location and fly by auto pilot to the target point. Ownership may need to be nobody, although if possible catering for spawning a ship in owned by the buyer would be preferable. The list of blueprints should probably be restricted (configurable?) to a specific list of designs at the server. (much like midspace prefabs) for realism players could somehow submit a design to their "bank" to allow it to be spawned in on another map where the economy is shared from that server.

Tenth stage would be adding more realism - which would be the most difficult to code.
Eg. - Spawning mining haulers containing purchased ores optionally. (delivery charge?) targeted to your location? This would replace any command line functionality that previously spawned right into player inventory. 

Usage of a "block" for transfers would not spawn a mining hauler but draw from the stored balance of the station the block is attached to... or alternately when a mining hauler is spawned it docks at the station and unloads your order, and loads any items sold to the station before flying off transferring its cargo to the central market pool and vanishing (despawn).

A mining hauler could also travel between stations picking up as well as dropping off ores. A "central" trade station could serve as the trade hub, and main repository (set indestructable) to any "trade blocks" players have installed elsewhere. Exploiting the prescision autopilot and GPS functionality. Further realism could be achieved by making the station construct haulers if any go missing (ie piracy) or simply configure the plugin to make haulers indestructable if admins dont want to have to deal with that. This means piracy for example could put a given factions trade station out of business as it has a limited supply of delivery ships. Players would need to supply the base more materials to allow it to construct replacements. In this situations a station with enough funds may increase its "NPC trader" buy prices to attract trade so it can construct a hauler - but until it does purchases from the station would not be possible to deliver to the player, he would have to go their personally etc. AI logic could also start building military ships if too many deliveries go missing, so prosperous stations would be harder to put out of business. This could work a bit like a tiered "level" system where a stations hauler and military fleet size is dictated by its net-worth. The station may even upgrade itself to add more docking points etc.

-- Gamma version- Major update --

Eleventh Stage would be adding some sort of external interface; for example to allow server admins to create a "trade website" for their server. This could simply allow players to buy/sell ores and ships (and stations they built?) from a website to other players with their balance.
A simple interface such as a file that gets written to by the website but read only to the game plugin containing a list of tasks (fly mining hauler X to trade station Y and transfer goods to player Z, transfer X balance from player Y to Player Z) the plugin could then create a "flag" file to indicate to the website the queue has been processed, which then clears the queue and resets the "flag"

** Final stage would be allowing the website to spawn in in-game currency via the stage 11 interface to a given player, in exchange for some sort of real or crypto currency spent on the website, or even vice versa - although this stage should probably only apply to the website as an optional "possibility" as it may have legal implications. Suggested functionality is here, that 1 unit of currency either fiat or crypto exchanges for a million units in game. Cash shops are a popular addition to many MMO multiplayer games and games like minecraft.. So the possibility should at least be entertained. 

-- Final release Job done --
Development Targets	( edit )
These are the Abstract Summary stages broken up into smaller easier to digest targets. The order is not as critical.

Testing Phase
1: Create a placeholder script that loads off workshop, assign contributors
2: Configure script to read a config file containing things like starting balance, server bank balance, currency name, server trading company name, delivery method, delivery speed etc - although they will be placeholders at this stage they should read into memory
3: Configure script to log players into a file with a starting balance
4: Add a command to permit players to examine their balance
5: Add a command for admins to set players balances
6: Add a command to allow players to transfer their balance to other players
7: Add a database of all ores and resources (and blocks?) and assign an arbitrary default value for each ore
8: Add a command to read the price of a particular resource from this data base
9: Configure script to create a file with the "server pool" balance of each resource type.
10: Configure some sort of file to record items particular players have for sale, what quantity, and what price - universal auction market?

Functionality Phase
1: Add functionality to read contents of players inventory
2: Add functionality to allow these items to be added or removed
3: Add functionality to sell items to "Server pool" or to the "auction list" of items players have for sale. This should remove item from inventory.
4: Add functionality to buy items from "server pool" or from the "auction list" - purchases from players should pay the correct player, and either place the item in inventory, or throw it at the player from open space
5: Add functionality to display items for sale in server pool
6: Add functionality to display all the prices and quantities available of given items for sale by players.

Usability Phase
1: Admin commands to adjust "default price" database
2: Admin commands to tweak "server pool" bank balance - if the server runs out of money it should not buy more ore until the old ore is sold
3: Admin commands to tweak quantities in server pool ? 
4: Admin commands to tweak players sale items ?
5: some way to spawn ships with ores?
6: some way to grab out commands from a file written to/from by a php webpage? Or leave databases closed when not using so they can be edited live?
7: realism - can we make the plugin work with the contents of a in-game crate?
8: Statistics commands?
9: Savings/loans commands - new players take out loan to build a miner and pay it back etc? can only trade with server until paid off etc etc

Notes: when selling to "server pool" players are paid immediately but only get the default "value" set in the resource default price database; if selling on auction (call it free market?) players are only paid if the item is purchased.
Data Structures (+logic considerations)	( edit )
The following data structures should cater up to at least Abstract stage 10 of functionality.

Database: Players
Purpose: Tracks players bank balance, UID, and when they last were online
Content:
UID, Balance, "alias", "Last seen timestamp"

Database: Stale
Purpose: Records players who have not logged in for a while and retains their balance.
Players in this database are removed from the main Player database.
Content:
UID, Balance, Last seen timestamp

Database: Price Table
Purpose: A generic list of default recommended prices for commodities, and a list human readable descriptions to use instead of less friendly product ID's
Content:
Product ID, plain text description, unit price

Database: Order Book
Purpose: Records all items for sale or wanted to buy by players, and the offer price, Optionally refer to the station which is selling the goods at this price (for elite style trading functionality) This could be replaced by simply creating an Order book for each station also.
Content:
UID of seller, Product ID, Sell, Quantity, Sell Price, Optional ID of trade station
UID of buyer, Product ID, Buy, Quantity, Desired Buy Price, Optional ID of trade stationt
Notes: Orderbook could also contain a qty filled/sold field, but shouldn't be needed as the figure drops as each sale is made.

Database: Assets
Purpose: Records any ships or space stations players have up for sale
Content:
UID of Seller, Description, Price, GPS location, Ship or Station ID

Database: Blueprints
Purpose: Records prefabs/blueprints that players are allowed to purchase.
These could be contructed at the ship yard, spawned in, or use the old blueprint "transfer" function if it still exists to copy the blueprint to the buyer. This database may be unusable for anything but prefabs server side - and is possibly made redundant by the Assets database
Content:
UID of Seller, Description, Price, ID or reference to relevent prefab/blueprint

Database: Stations
Purpose: Records the required autopilot GPS coordinates of each trade station to allow haulers to dock correctly in high precsision mode.
Content:
Station ID, GPS coords of the connector to dock at

Suggested Logic:
Assets would need to be flagged indestrucable, and converted to stations to prevent them moving. They should also be prevented from being powered up, and possibly remove ownership so that they cannot be exploted by the seller as an indestructable warship. Optionally they could be removed entirely from the map - or moved to a "used car lot" however this may cause issues with space stations which are usually aesthetically reliant on adjacent asteroids (or planets?)

Alternate system - ships are moved to a "used car lot" and have a "buy now" button or similar attached to it, (all doors are opened and only gravity is left running? perhaps have a single gravity generator in the used car lot providing gravity and the ships are powered off?) Similarly space stations are NOT moved but still have a buy now button on them. Sellers could opt to have an unlimited range beacon to advertise its location.

Alternate system 3 - ships are moved to a hidden location, and buyers must rely on the description of the sales listing (perhaps link to a webpage, image or mod item) (buyer beware!)

Alternate system 4 - make use of the image functionality of LCDs to display a picture of the ship or station for sale. Ships or stations location remain hidden until purchased. (they are not moved)

Data would be interpreted as follows.
When displaying order book, "summary"
Note: an additional filter by station may be needed for Elite style trading model
-----sort by product ID and sum qty of all each item for sale
-----locate the highest (or lowest as applicable to buy or sell) price for display as current price
-----for each item for sale cross reference Product ID with its plain text description in the Price table,
-----sort by buys or sells, and item name, and display to the player -
---------- Sells: Item(plain text), current (lowest) price, qty in market, (qty at this price)
---------- buys: Item(plain text), current (highest) price, qty in market, (qty at this price)

When displaying orders book, "all orders on a given product"
----iterate over file, and pull out all items of that type into an array
----sort by price
----cross reference by product ID in price table to get plain text description for heading, and the Price table recommended price.
----display heading (product name/description), Table price, and then the sorted price list
--------Item description (RRP $xxx.xxx)
-------- Sells: qty, price 
-------- Buys: qty, price

When completing a sale -
---- Total each orderbook item qty sold*price, Look up UID of player who posted sale, and increase his balance by the total. Reduce the item qty (or remove entirely if all sold) from the Order book. Look up the player UID who made the transaction, decrease his balance by the total, and transfer/spawn the required amount using the specified method (in his inventory, or drag dropping into a crate, or spawning it near him and throwing it at him, or dumping it like a connector into his docked ship whatever.)

When posting a buy order at a price nobody is selling at -
Look up the UID in the Player database, deduct the value of his order fom his balance, if he doesnt have enough cancel the buy and display a warning, if he has enough add the order to the Order book.

When posting a sell order at a price nobody is buying at -
Look up the players UID, Look up the players inventory/drag drop source and check if there is enough to cover the amount they want to sell, if not cancel and display warning, otherwise remove the item from the players inventory, and post the sell order in the order book.

When selling ships or stations
Transfer ownership and/or "teleport" the ship to the player, or the player to the station.

Logic considerations -
When multiple players post items at the same price, the script needs to cater for this and tally the totals for the orderbook at that price, it also needs to be able to pay the right amount to each player

When posting a buy at a price higher than the lowest price it should purchase all orders to the specified qty up to the price chosen. Example:
Order book -
Ice for sale (RRP: $80):
10 at $40
20 at $50
100 at $80
200 at $100

Player requests to buy 150 ice at $100
The script deducts 10*40 (-$400) and adds 10 ice to his inventory
The script deducts 20*50 (-$1000) and adds 20 ice to his inventory
The script deducts 100*80 (-$8000) and adds 100 ice to his inventory
The script deducts 20*100 (-$2000) and adds 20 ice to his inventory

After the sale the player has 150 ice, and order book looks like this:
Ice for sale (RRP: $80):
0 at $80
180 at $100

The player who posted the 10 ice will have increased their balance by 400
The player who posted the 20 ice will have 1000 more cash
The player (or NPC) who posted the 100 or shares therin has 8000 more 
The player selling 200 has 200 more
etc etc

Alternately for simplification simply only allow ore at a given price to be purchased per transaction, however this has potential issues as well, especially if a lot of tiny amounts are listed.
Pseudo Technical Suggestions and Thoughts	( edit )
The idea is an economy module for space engineers.
In short -
It tracks a money balance against all players that join the server.
It assigns a economic value to each raw material or resource
It allows players to calculate approximate value of ores or cargo quantities
It allows players to trade these.

Suggested Capabilities-
XML or INI type file where the base unit value of each material can be configured, and you can name your currency, eg "Marscoin" "Space Dollars" etc
XML or INI file where each player name/UID is listed with a currency balance
XML or INI file listing the available resources in the "resource pool"
XML or INI file listing items for sale by players at what price
It allows players to calculate the value of a hypothetical quantity (/eg /calc 100 uranium ingot)
It allows players to value the worth of a cargo in a ship etc (eg /worth <target ship>)
It allows players to value a given ship or structure based on its components/condition (eg /Value <target object>)
It allows players to sell these goods either to the server "resource pool" or simply to other players, or some middle ground between the two. (eg /sell ORE <qty> , /sell REFINED <qty>, /sell ALL, /sell item_name <qty>)
It allows players to buy these goods - either directly from the server "resource pool" or another player, or by spawning a delivery ship to ship it to a GPS location. (/eg /buy ORE GPS:me:1:2:3 )
It allows /eventually/ to allow trading either in an auction type setup or using fixed price either in game or via some supporting website (eg /sell ore <price> )
delivery cost?
resource pool prices change with market demand and supply?
Modes: unlimited (server pool has unlimited money and resources), limited (server pool has limited trading funds, and is limited to what is bought or sold from players), player only (only items for sale by players is available - although this mode would need a generous starting balance or implement some sort of automated money making system - hypothetical server corporation pays wages to miners who are currently logged in server, longer you play the more you earn)
Balances of players could be spent on repairing a given ship to 100% or buying an entire ship (spawning it in? changing ownership??)

Technical - cross reference uids between player lists and for sale items as the data relationship to minimise redundancy in data files

Player data - the create datafile event could trigger on connect by a player, or not at all until a player runs the /bal command, or someone tries to send him money, or he tried to sell something to the market. That way players not using trade dont trigger events in the trade mod keeping processing to a minimum? In fact the entire mod could be event driven perhaps.. much like old style perl/cgi auction scripts, nothing updates until someone loads the page, or in our case interacts with the trade system. The market database isn't touched until someone tries to buy or sell off it, instead of having the mod going all the time.

Thoughts:
Spawning ships may prove non practical - may need to invent some sort of "teleportation" method - or other role play element - for example we can spawn an ore, perhaps spawn it nearby and target it at the GPS location to simulate "rail gun delivery".. although this may be exploited potentially as a weapon - order 100 gravel and target it at an enemy base.. instant artificial asteroid shower :/ could be fun. Particularly as this would be limited by the rogue players in game currency balance. Turrets can be configured to attack moving objects.. interesting.

Summary:
Basically I want to track a money balance against all players, and assign a monetary value to each ore or refined raw material, configurable via a config file, say an xml or ini type setup.

Idea is add some way to buy or sell ores either to a special block or back to the server itself
and maybe a way to calculate the value of a cargo on a ship inventory etc

Long term goals is you buy ore and it spawns a ship 10k away etc and delivers it to a given gps point . Conversely if it could spawn a ship to "pick up" the ore you want to sell that would be cool too.

Other things it could do maybe is supplying parts for blueprints (eg someone buys a military FTL, and a ship delivers the parts to make one; deducting appropriate value - this means each block is valued by the items used to create it.)

What id love to also do is link it to a website where you can run a virtual trading company for your server but that one is not practical yet. This could potentially allow for things like trading supplies for your faction outside of the game, or even crypto or monetization, however this aspect requires consultation with Keen.

Stage 0: autopsy of keen/other sample mods using functions useful to this mod, ore spawner, midspace admin, etc work out how they work, and hopefully get ours working

Stage 1: create a data file record for every player that joins with a balance, each player can /bal to get their balance

Stage 2: create a datafile where you specify a value to each item, and name your currency, each player can check what each ore is worth

Stage 3: spawn/delete functionality of items. If we get this far, then the idea can work.

Stage 4: implement buy/sell commands to server - Alpha Release milestone

Stage 5: Enhance - add in player market and modes and other ideas - Beta Release milestone
General Notes to self	( edit )
Is it worth adding an option to back the value of currency with something like gold ingots; this adds extra complexities such as automatically updating a players bank balance based on the value of any gold ingots he has refined; which given the ambiguity of ownership in a faction refinery may render this idea unworkable; short of making the trade block belong to a faction, and gold deposited into it increases their NPC trading funds and having a faction bank seperate to player balances.. (actually i like that idea - it means players can manage their NPC trader's bank balance if they maintain elite style trade - ie multiple markets with different ores for sale or wanted by each space station - maybe consider this a late stage upgrade to the mod)
-----
I wonder if it is possible for two installed mods to communicate with each other.. 
that way other mods could potentially access the economy implemented in this mod
that worked out well in economy mods under minecraft; someone might create for example a "jobs" mod where players become employees or such in a career (mining building etc), or a role play mod where they uncover/hack treasure, collect bounties, do missions etc and get paid via the economy mod, or other server staff, or particular players get paid an "allowance" under some mods?
-----
The mod probably needs a better name than simply "Econ" 
Suggestions:
Blue Mining Trader Mod
Economy Mod
Blue Trading Mod
Etc
-----
If the bank balance and default value file can be stored in a common folder, it could become accessable to all game servers running maps on that machine with this mod installed..

this means items sold by miners mining map 2, would be available to players playing map 1 for example.. likewise the default value file is a fixed list so sharing it shouldnt hurt as it never gets written to.. possible issues - file locked, need to implement a catch and try error detection routine to retry reading the file - potentially tho this could become an issue if two maps try to add items to the market at once, as the reads and writes might not have completed, resulting in the second item being added while the first item vanishes.. in elite style however this wouldnt be an issue as markets are tied to a particular space station trade block; other maps wont share those.. kills the global market idea off somewhat tho; unless we also implement ways to travel between the worlds; if nothing else the players bank balance carries over anyway so not so bad

-----

Units should be in decimal places. Variables to 8 decimal places.

Then converted -
1 unit of currency = for example 0.00000100 
Used in game would be shown as 1.00
So 1 whole real unit would be equal to 1,000,000.00 in game (or 1.00000000)

This is a simple multiply by 1000000 function in the progam code before display as in game currency.
Or a divide by 1000000 to convert back to the real world currency or crypto
or 
This allows future use with crypto integration if possible.

Ie, a server manager could purchase a single unit of cryto currency eg ltc or mrs 
which is worth between 10 cents and $4 - each and then divide that into units of game currency.

That way a cash shop could use real crypto coin, (or even fiat dollars and cents) but not really cost more than a few cents to maintain massive in game currency reserves.

Note: This level may only need to function at the website end - the mod itself could just stick with whole units, and they only get converted back at the web shop stage.

-----

Further notes: I wonder if it is possble to make simple outbound socket connections from a mod. Probably not. This limits communication to readonly command queue files and flag files on the same server as the game server and webserver.


Mareks Tutorial video summed up in a text file	( edit )
Basic general C# tutorial -
http://www.tutorialspoint.com/csharp/csharp_basic_syntax.htm

Space engineers specific:
Note: if you use visual studio there is a demo project creator in batch file
that does most of the below steps in the main space engineers program folder. It includes an ore spawner, mod block function and logging file demo. The script will be located in the appdata/spaceengineers/mods folder

Limitations: file operations appear to be limited essentially to these operations -
MyAPIGateway.Utilities.WriteFileInLocalStorage("bank.txt", typeof(writethis));
togame = string.Format(Bank,Path.GetFileNameWithoutExtension(MyAPIGateway.Session.CurrentPath));
MyAPIGateway.Utilities.ShowMessage("path", togame);
//ok this gives me the full game save folder 
   MyAPIGateway.Session.CurrentPath
//this gives me just the save folder name alone
    Path.GetFileNameWithoutExtension(MyAPIGateway.Session.CurrentPath);
//this gives me bank with save folder name appended
     string.Format("bank{0}.txt",Path.GetFileNameWithoutExtension(MyAPIGateway.Session.CurrentPath));


* These can presumably be adapted to catch joins and steam uids
* MyAPIGateway.Session.OnSessionReady += Session_OnSessionReady;
* SteamId = selectedPlayer.SteamUserId


Mareks Tutorial youtube transcribed in summary - 

YouTube™ Video: Space Engineers - How to setup Visual Studio and create a simple mod 
Views: 33,378
This is a short tutorial that shows how to create a simple mod by using the API tools released in the last update 01.048.


install web edition of visual studio 2012
Folder layout
%appdata% -> space engineers -> mods -> modname -> data -> scripts

new project

Project type
c#

Type class library

location (script folder)

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TestScript1
{
public class Class1
{
}
}

TestScript -> properties -> assemblyinfo.cs -> delete it!
References -> properties -> references (rightclick add reference)
Game folder -> bin ->
Sandbox.Common.dll
Sandbox.Game.dll
VRage.Common.dll
VRage.Library.dll
VRage.Math.dll

adds:
using Sandbox.Common;
using Sandbox.Common.Components;
using Sandbox.Common.ObjectBuilders;
using Sandbox.Common.Definitions;
using Sandbox.Engine;
using Sandbox.Game;
using Sandbox.ModAPI;
using Sandbox.ModAPI.Ingame;
using Sandbox.ModAPI.Interface;

Save project?
Check scripts folder remove bin/obj/properties

//Alters 
namespace TestScript1
{
[MyEntityComponentDescriptor(typeof(MyObjectBuilder_SensorBlock))]
public class Class1 : MyGameLogicComponent
{

//Creates list:
public override void Close() {}
public override void Init(MyObjectBuilder_EntityBase objectBuilder) {}
public override void MarkforClose() {}
public override void UpdateAfterSimulation() {}
public override void UpdateAfterSimulation10() {}
public override void UpdateAfterSimulation100() {}
public override void UpdateBeforeSimulation() {}
public override void UpdateBeforeSimulation10() {}
public override void UpdateBeforeSimulation100() {}
public override void UpdateOnceBeforeFrame() {}
}
}
Mod Autopsy list - mods with examples of desired functionality	( edit )
Below is a quick list of mods containing capabilities similar to what our mod will require. These can hopefully be examined to see how they work.

Ability to Save / Load configuration data from disk - Motd/Config/logging modules in Midspace admin mod (316190120)
Ability to access player IDs (for linking balances) - the ban/kick/admin detection modules of midsplace admin mod
Ability to output text to a pop up window for listing commodity prices - the motd module of midspace admin mod
Ability to add items to player inventory or spawn ships - midspace admin mod /invadd command and /addprefab command
Ability to output text to a HUD arrangement, or locate players position eg to show currency balance - The original GPS mod (363037395)
Ability to spawn ore to space near player - The API dispensor example (315572550)
Simple example of capturing console text as commands - old teleport mod (316458119)
proxenergy manager contains some pretty straightforward command line handling
** had some other stuff here but power failure lost it before I saved


Draft Public Description	( edit )
Congratulations on joining the "Blue Mining Inc" trading network. Blue mining Prides itself for being the largest mining company in the frontier, and we welcome you to our family. 

What can your new trading system do for you? 
Below we have compiled a quick list of the benefits Blue Mining Inc can have to your occupation -
As a miner - your trading system allows you to easily sell your mined ores, and purchase much needed supplies in one place, and quickly be on your way back to your mine.
As a trader - your trading system will streamline the process of making money by buying and selling commodities, and quickly making your goods available to the market with a minimum of fuss in the one place.
As a mercenary - your trading system allows you to safely refuel, repair, and resupply your warships quickly.
As a contractor - your trading system allows you to easily requisition building materials and supplies to build your ships and bases quickly and efficiently without inconvenient distractions such as running out of air or the lights going out.
As a shuttle operator - your trading system allows you to unload passengers and supplies quickly and easily while you refuel, and replace your air supply with a minimum of fuss.

Blue Mining Inc Thanks you for your business.

Please refer to the attached manual for details on how to service and operate your Trade system.
Mockup of commands list and usage guide.	( edit )
The following represents command functionality up to Abstract Stage Eight of development.

Admin commands:
/bal top (displays top 10 player balances)
/bal # (displays a particular players balance)
/bal # add x (adds x balance to player #)
/bal # set x (sets player # balance TO x)
/bal NPC and /bal NPC set x (checks or sets the NPC traders bank balance)
/set X Y (set option X to setting Y, 
eg 
/set near_trade off [disable the requirement for traders to be physically nearby in the world in order trade with each other])
/set delivery instant/throw/hauler [select the default delivery method for players getting orders]
/set market free/closed [select if it is a "free" (player supplied) commodity market or a "closed" fixed price (unlimited supply) market]


Player commands
/bal (display their balance (or create a balance file if they have not used it before)

/pay # X Y (Pay player #, X amount of money, for optional Y reason [displayed on receiving player screen])

/request # X Y (Send a request to play X for # qty of money, for reason Y[A prompt will display on the target player screen to approve or deny])

/sell # X Y Z(Sell item #, amount to sell X, optionally for price Y [would be listed as an offer if no buy requests match price], optionally to player Z [player would be prompted to approve or decline], if no player or price is specified sell to server/NPC market at the default price, if no qty Y (or Z) is specified sell a single item.

/cancel sell/buy # X Y(cancel a listed sell or buy order for item #, up to qty X, optionally from listing at price Y, otherwise items are removed most expensive first for buy orders, and the money returned; or least expensive first for sell orders)

/buy # X Y Z(buy item #, amount to buy X, optionally for price Y [would be listed as buy offer if no matching sell items are listed, or if the requested price is above the current price buy the items at the lower price up to amount X], optionally from player Z [player would be prompted to approve the sale, and be given time to respond so they can grab the items] - money is taken from player and held with the buy request)

/worth # Z (display the preset retail price(buy/sell), and the current market listing price for item #, and optionally calculate how much qty Z would be worth in total at that price.

/orderbook # (display a listing of all items, qty available and the current buy/sell prices, optionally display the order book buy/sell prices and qtys per price of item #)

/seen # (Display the timestamp of the last time player # was seem by the plugin)

Block functionality
The "trade block" should appear to be a container with a qty of every ore and material available for purchase in it.

If an item or stack is dragged onto the "Trade Block" prompt the player if they wish to enter a unit price to list the item in the market, (no payment until sold) or sell directly for the reference price (gets paid right away) items are removed from inventory.

Dragging an item into your inventory (either player or ship?) from this block should trigger a prompt to confirm you wish to buy the specified qty at the current price. (or if tooltips can be used the price is displayed in tool tip and dragging makes the purchase from items at that price, higher price items will not sell until all lower price items sell) the trade block should prompt for each price point up to the desired qty - or ask if it should buy all items up to the desired qty within the limits of the players available fund balance.
Mod Roleplay Canon / backstory	( edit )
This workshop idea was inspired by the fictional mining trade company story dreamt up for my Space engineers ships, stations, game servers and so forth.

In these a simply named trading company called "Blue Mining Inc" has become a major player in Space mining in the region of space affectionaly named "Ramblers Frontier". 

Origins:
Blue Mining's head office is located on Mars, and they built their initial fortune from mining Mars. They expanded into the outer solar system where their reputation for valuing the safety of their staff and miners over profits (after all they still make a fortune mining on Mars) led to them adopting a policy of over engineered, if uninspired designs which incorporate multiple backup and redundant life support systems, along with modular ships that can by the addition or removal of modules be adapted to a variety of tasks. 

Rapid Growth:
This led to Blue Mining having the best safety record in the region, and subsequently the best SALES reputation since most of the time, orders arrived, and their crews were still alive. As such they rapidly grew to become the biggest mining operation in the sector, with most miners preferring to deal with them over other companies; since high profits are pretty pointless if you are dead. At their peak they had hundreds of space stations and thousands of miners and transports.. (this helps explain all the abandoned exploration mode ships and bases)

The AI war:
Blue Mining also had a policy of relying on real miners instead of AI control technology, while other companies with less than ideal safety records were forced to use AI systems, as nobody was willing to work (and Die) for them. Given corners were cut, and many of these AIs were designed by "The Federal Alliance" a sprawling great (and currupt) political bureaucracy.

As is often the case, the more currupt the regime, the more numerous its laws, so many contradictory politically driven and quite stupid laws were made to police the Rim sector - unsurprisingly a day came when the majority of these "AI police" suddenly went haywire one day after some particularly stupid new orders; with regard to those mining the quite lucrative oort cloud were sent and they decided all humans were immoral-lewd-pirate-tax-evaiding-smuggler-seperatists, and started attacking anything that moved with humans on board.

Quite amusingly the first place to be attacked by this malfunctuion was not the "immoral-lewd-pirate-tax-evaiding-smuggler-seperatists" but instead a deep space federal policing and (mostly) revenue (taxation) raising (confiscation) space station setup by the federal alliance which in practice was basically a protection racket picking on all the heavily laden mining freighters passing through the usually quiet Rim Sector - claiming "protection from pirates" of which there were none, unless you count the police themself.
This resulted in the loss of the space station, and a fleet of UFP (Universal Federal Police) survivers running with their tail between their legs to the much safer Ramblers Frontier region, where they consolodated their forces and have been keeping the AI raiders at bay. 

The Seperatist War (Ramblers Frontier War, and the Blue mining exodus):
Not so much a war, as a political exercise. To distract attention away from the AI war; which was caused by the Federal alliance cutting corners trying to make AI's enforce conflicting rules, they began running propaganda about a "seperatist movement" in the Ramblers Frontier region. This eventually culminated in pressure to deal with them; but since there was no real war, just a handful of armed miners and even less pirates, the UFP, fresh from their defeat by the AI's, started strong arming the mining companies in Ramblers frontier. Blue mining being the largest group eventually became the target; as they were building a recreation station for their miners; when the UFP confiscated a shipment meant for the facility claiming it was stolen, and rather than start a conflict, and make the propaganda into a self fulfilling prophecy, they chose instead to shut down mining operations in Ramblers Frontier and withdraw back to their Mars business.
To the UFP they said, "to hell with you all, '$^&% keep the ship then if you think the water was stolen, we got plenty more."
To everyone else they said simply, "They stole your beer, so we took away their entire supply chain rather than go to war. If anyone wants to know who to blame, ask the UFP why they took our supply shipment.."

This left a few hundred abandoned space stations(fully operational, on autopilot, even when leaving they didnt want to abandon their miners, they just told the guns to shoot at any UFP ships that got too close), leaving a few thousand very angry miners who all had guns, very many of which soon became pirates, a bunch of very desperate UFP ships with no supplies and pretty soon there was a real seperatist war on their hands, the entire Ramblers fronter section becoming classified as a politically "contested" region. Which had at least one benefitial side effect, the UFP were now actually forced to do their job as a police and protection force; instead of acting like a bunch of pirates themself, escorting the remaining mining company shipments, in return for supplies, lest the Federal alliance get nothing at all from the region.

Definitions:
"Federal Space" represents the space between the Sun and Jupiter. This area is controlled mainly by a political alliance of Earth, Mars etc

"UFP" Universal Federal Police - the military/police branch of the Federation Alliance, (the cats paw of the currupt political factions) at times little less than pirates themself, they usually protect small mining ships, industrial facilities and freighters from attacks by real pirates. 

"Ramblers Frontier" represents the space stretching from Jupiter outwards until Pluto. Principly that taken up by the lurative Kuiper Belt. Previously the sector was dominated by Blue Mining Inc, the sector is now a politically contested zone after a disagreement arose between Blue mining and the local government representatives in the UFP, and Blue mining left the sector in charge of the miners.

"(Ramblers) Lawless void" also known as the Rim Void Sector, representing the space between Pluto, the Heliopause and the edge of the bulk of the Oort Cloud. A previously busy region frequented by mining freighters, the region is now populated only by die hard pirates, meteor showers, and frequent raids by AI warships.

"(Ramblers) Oort cloud" a dangerouss resource rich region full of a high density of asteroids, it has a lot of places to hide, but it is dominated by a high density of AI warships too, and even more meteor showers than the void.

![](http://images.akamai.steamusercontent.com/ugc/422564128546268077/17504BC6676F58CABA2CCFB0B938FF7ED5A5E199/)