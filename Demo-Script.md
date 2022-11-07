## Initialisation phase
* Our system is designed to simulate a war.
* Wars occur between two alliances.
  * An alliance is composed of one or more countries.

## War phase
* Alliances take turns performing actions on the map
  * The number of actions an alliance can perform is dictated by the number of countries in the alliance.
* Possible actions include: (run through GUI buttons)
  1. Moving troops from one area to another.
  2. Building Factories in occupied areas - Medics, Ammunition, Goods.
  3. Destroying enemy transport routes.
  4. Recruiting troops - Land or Air.
  5. Inspect other areas.
  6. End turn.


### Moving troops
* Countries occupy areas by marching units into them.
  * Marching units from an area into an enemy occupied area results in a battle.
    * Battles involve units taking turns to attack each other with the attacker going first .
    * Battles are resolved at the end of the alliances turn .
    * Battle can be resolved by:
      * The attacker being killed.
      * The defender being killed. 
      * The attacker retreating.
      * The defender retreating.
  * Marching units from an area into an unoccupied area creates a transport route between them.
    * Transport routes allow:
      1. Factories to be established .
      2. Units to retreat from battles.
      3. Units to request reinforcements during battles.
  * Marching units from an area into an ally occupied area merges the platoons.

### Building Factories
* Factories replenish the occupying units every turn.
* There are three types of factories each with their own effect.
  1. Medic factories:
    * Medic factories create medics which heal randomly selected units.
  2. Ammunition factories:
    * Ammunition factories create PewPew and BoomBoom ammunition for units to shoot during battle.
  3. Goods factories:
    * Goods factories create goods which increase the morale of the unit (and therefore of the country).
* Factories will only produce goods if the country's economy is large enough.
  * Economies grow proportionally to the number of areas the country occupies, capped at 1.5%.
* In order to build a factory in an area that area must be connected by a transport route to another area which has the requested factory.

### Destroying enemy transport routes
* In order to prevent enemies from receiving the benefits of transport routes said transport routes can be destroyed.

### Recruiting troops
* In order to build an army troops must be recruited.
* Users can create either Air or Land troops.
  * Discussion of troop types:
    * Air troops have a combat advantage over land troops.
    * Air troops can only be attacked by other air troops but can attack both air and land troops.
    * Land troops can be attacked by air and land troops but can only attack other land troops.
    * Air troops do not create transport routes when moving into new areas.
    * Land troops do create transport routes when moving into new areas.
    * It is therefore important to create land troops.
  * Discussion of troop mobility:
    * Only air troops can be requested as reinforcements during battles.
    * Air troops can retreat even if no transport route exists.

### Inspecting areas
* During an alliances turn it can choose to inspect any area on the map, this provides a summary of the area on the User Interface.
  * This summary includes:
    1. The area name, ID and occupying country.
    2. The factories in that area.
    3. The state of the air in that area, including troops.
    4. The state of the land in that area, including troops.
* Choosing to inspect an area does not count against an alliance's action tally. It is a free action.

### End turn
* At any point an alliance can choose to end its turn early.
* This passes the turn to the other alliance.

##Real Mode
Real mode uses a CPU class to make all the above decisions for alliances and thus can simulate a war with no user input.
