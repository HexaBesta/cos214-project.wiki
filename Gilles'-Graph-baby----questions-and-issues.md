## Map - questions and issues

***

### Questions
* It look like `string createTransportRoutes(Area *area1, Area *area2);` and `string destroyTransportRoute(Area *area1);` both return strings. What would those strings contain if they are meant to be there?
* How do we know which area is chosen in the `Area *chooseArea();` function? Should we take in an identifying parameter or am I missing something?
* What exactly will `void update();` do when called by `notify()`?

***

### Issues
* none yet

***


## MapComponent- questions and issues

***

### Questions
* Why are there two `attach()` and `detach()` functions. I'm guessing this is a mistake, just making sure it is before I get rid of the duplicates
* If only one Map object can observe a MapComponent, do we need to take a parameter in the `detach(Map* map)` function?
* Does the MapComponent need a `notify()` function? In the pattern it does so I would guess so.

***

### Issues
* none yet
***

## Area- questions and issues

***

### Questions
* What does `void updatePlatoons(int type, string platoonName);` do? Also, what does the `int type` represent?
* Why would we want to iterate through an area with an Iterator? It has two platoons, maybe we can iterate through those?

***

### Issues
* none yet
***
