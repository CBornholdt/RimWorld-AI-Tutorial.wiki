# Maps

The current visible map - `Find.VisibleMap`    
* can be null if no maps are visible

# Things

Looking for spawned items only - map.spawnedThings

General searching - map.listerThings or region.listerThings
* If searching for a single Def or ThingCategoryClass, the listerThings are the fastest (Things are sorted into appropriate lists when added to the lister)

There is no easy way to get all Things with a ThingComp, this requires first finding all potentials and then screen for the presence of the actual ThingComp

Tables are defined via surfaceType or their containing a CompGatherSpot - map.listerThings

If items are generally available - map.itemAvailability can be useful

# Buildings

Looking for all buildings capable of performing a particular recipeDef *recipe* on map *map*
```csharp
var potentialLocations = recipe.AllRecipeUsers.Where(thingDef => thingDef.IsBuildingArtificial)
			       .SelectMany(thingDef => map.listerThings.ThingsOfDef(thingDef))
```