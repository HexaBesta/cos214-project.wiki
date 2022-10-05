## Map - questions and issues

***

### Questions
* It look like `string createTransportRoutes(Area *area1, Area *area2);` and `string destroyTransportRoute(Area *area1);` both return strings. What would those strings contain if they are meant to be there?
* How do we know which area is chosen in the `Area *chooseArea();` function? Should we take in an identifying parameter or am I missing something?
  - _We can print in the chooseArea function so that the user can select in interactive mode. Maybe pass in a boolean to determine which mode we're in and then in simulation mode we just select a random area based on some criteria. _
* What exactly will `void update();` do when called by `notify()`?
  - _It will attempt (based on whether there are transportRoutes etc) to send reinforcements to the Area/troop which called requestReinforcements triggering the notify. Could return a boolean if needs be to show success. 

***

### Issues
* none yet

***


## MapComponent- questions and issues

***

### Questions
* Why are there two `attach()` and `detach()` functions. I'm guessing this is a mistake, just making sure it is before I get rid of the duplicates
  - _Yes it's an oopsie._
* If only one Map object can observe a MapComponent, do we need to take a parameter in the `detach(Map* map)` function?
  - _Think that was just following the UML from the pattern (not sure), but we can take it out yes_
* Does the MapComponent need a `notify()` function? In the pattern it does so I would guess so.
  - _Technically only our Area uses it at the moment, but maybe things like destroyTransportRoute will trigger it in transportRoute? Then the notify in MapComponent will probably be pure virtual? Or we could abstract up if notify just passes a state or something._
***

### Issues
* none yet
***

## Area- questions and issues

***

### Questions
* What does `void updatePlatoons(int type, string platoonName);` do? Also, what does the `int type` represent?
  - _Think replaced by marchIn_
* Why would we want to iterate through an area with an Iterator? It has two platoons, maybe we can iterate through those?
  - _There were multiple platoons originally - you could be in a (big) area and not be involved in the battle/ multiple platoons per alliance. Think we can take it out. If we want to add an iterator we can add it to platoon or maybe military to evaluate strength/print all platoons._

***

### Issues
* none yet
***
