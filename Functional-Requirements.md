# The War Simulator will:
* ## Provide a God of War:
  *  From which interactive and simulation modes can be selected
  *  From where initialisation of sides will be controlled
  *  Through which the users will be allowed to make strategic decisions in a turn-based approach with a limit on the amount of moves per turn
  *  Through which users can view the map
* ## Provide a Player:
  *  That can be either a CPU or a User:
  *  ### The CPU will:
    * Make automated decisions on the initialisation of the game
    * Make automated decisions on the actions to take with each round
    * Make automated decisions about where to move platoons, which factories to request and when to attack transport routes
    * Make automated decisions about platoon strategy during battle, including when to change strategy, when to retreat and when to request reinforcements.
  * ### The User will:
    * Make decisions on the initialization of the game through GUI/Terminal
    * Make decisions on the actions to be performed each round
    * Make decisions about where to move platoons, add factories to areas/request from factories and when to attack transport routes
    * Make decisions about the platoons strategy mid battle, this includes when to change strategy, when to request reinforcements and when to retreat.
* ## Provide a Map
  * That contains and manages areas and transport routes
  * That contains a reference to all countries (active and inactive)
  * That manages the creation of transport routes between areas. 
  * That manages the requests for additional factories to specified areas.
  * That manages the requests for reinforcements by platoons
  * That manages the ability of platoons to move between areas
  * That controls the resolution of battles
* ## Provide a means to interact with the Map 
  * By allowing players to view the map
  * By allowing players to get detailed information about specific areas on the map
  * By allowing players to march platoons in and out of areas
  * By colouring the map to show the progress of the war
  * By managing the creation of trans
  * By allowing users to destroy selected transport routes
* ## Provide Areas that:
  * Consists of both Air and Land Theatres of War
  * Can be occupied by an alliance/country by marching in
  * Can have factories
  * ### Factories consist of:
    * Goods which increase the moral of the platoon
    * Medics which increase the health of the platoon
    * Ammo which replenishes the ammo of the platoon
  * Initiate battles between defenders and attackers
* ## Provide an internal Battle Engine:
  * Which controls the flow of battles between alliances/platoons in an area
  * Which works on a turn-based approach
  * Which allows users to change strategy
  * Which allows users to attack
  * Which allows users to request reinforcements from neighbouring areas
* ## Provide platoons that:
  * have the ability to attack other platoons
  * takes damage from other platoons
  * keeps track of the units' morale, health and damage
  * consists of soldiers and vehicles
  * has an active weapon strategy (precision/explosive) 
* ## Provide a means to construct platoons:
  * By adding a random amount of soldiers to the platoon
  * By adding a random amount of vehicles to the platoon
  * By initialising the platoon's ammo and strategy
  * By adding the platoon to a country, and thus an alliance
