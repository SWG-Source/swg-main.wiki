It is quite useful to be able to specify which planets and space zones load up at server start. The primary reason for doing this is system resources, less zones loaded means less RAM needed and less CPU stress. A secondary reason is when testing modifications, if you run just one zone then the server will reboot very quickly.

There is a config (cfg) file on the VM that handles this procedure: **/home/swg/swg-main/exe/linux/localOptions.cfg**

You can edit it using any text editor and you will then see this: 

![](https://i.imgur.com/oiPUEZU.jpg)

Every ground, space and instance zone is listed there and can be disabled by simply placing a # at the beginning of the appropriate line as shown in this example: 

![](https://i.imgur.com/mKYr6Nx.jpg)

The only zones that will load when that server boots up are Tatooine ground and space, which are highlighted in that screenshot. Those two entries do no have a **#** symbol preceding them and so the server knows it has to load those up. **So with the server offline, edit the cfg file as desired and then reboot the server for your new cfg to take effect.**

You can use that process to easily configure what loads and what doesn't but more importantly, you can use this method to ease the strain on your PC hardware if you need to.

It is also worth noting that some of those zone names do not immediately give a clear idea of they actually do, this list should help with any confusion in that regard:

* corellia    [_Corellia Ground Zone_]
* dantooine    [_Dantooine Ground Zone_]
* dathomir     [_Dathomir Ground Zone_]
* endor     [_Endor Ground Zone_]
* lok     [_Lok Ground Zone_]
* kashyyyk_dead_forest     [_Kkowir Forest Ground Zone_]
* kashyyyk_hunting     [_Etyyy Hunting Grounds_]
* kashyyyk_main     [_Kachirho Ground Zone_]
* kashyyyk_north_dungeons     [_Arena & Blackscale Slaver Ground Zones_]
* kashyyyk_pob_dungeons     [_Avatar Platform & Myyydril Caverns Ground Zones_]
* kashyyyk_rryatt_trail     [_Rryatt Trail Ground Zone_]
* kashyyyk_south_dungeons     [_Bocctyyy & Hracca Glade Ground Zones_]
* mustafar     [_Mustafar Ground Zone_]
* naboo     [_Naboo Ground Zone_]
* rori     [_Rori Ground Zone_]
* talus     [_Talus Ground Zone_]
* tatooine     [_Tatooine Ground Zone_]
* yavin4     [_Yavin IV Ground Zone_]


* space_corellia     [_Corellia Space Zone_]
* space_dantooine     [_Dantooine Space Zone_]
* space_dathomir     [_Dathomir Space Zone_]
* space_endor     [_Endor Space Zone_]
* space_lok     [_Lok Space Zone_]
* space_kashyyyk     [_Kashyyyk Space Zone_]
* space_naboo     [_Naboo Space Zone_]
* space_nova_orion     [_Nova Orion Space Zone_]
* space_tatooine     [_Tatooine Space Zone_]
* space_yavin4     [_Yavin Space Zone_]


* space_heavy1     [_Deep Space Space Zone_]
* space_light1     [_Kessel Space Zone_]
* tutorial     [_Tutorial Ground Zone_]
* dungeon1     [_Corellian Corvette, Tansarii & Dungeon, ISD, Axkva Min, Exar Kun, IG-88, Meatlump, Nova Orion Zones_]
* adventure1     [_Tusken Army Heroic Instance Zone_]
* adventure2     [_Hoth Heroic Instance Zone_]
* space_npe_falcon     [_Tutorial Space Zone (Instance 1)_]
* space_npe_falcon_2     [_Tutorial Space Zone (Instance 2)_]
* space_npe_falcon_3     [_Tutorial Space Zone (Instance 3)_]
* space_ord_mantell     [_Tutorial Ord Mantell Space Zone_]


You can teleport to most of the zones by entering god mode and using this command:

**/planetWarp <zone name> x y z**   or   **/planetWarp <zone name>**

The first command allows you to specify exact co-ordinates on the planet, the second just teleports you to the default location.

