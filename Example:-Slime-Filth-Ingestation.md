# Cave Slimes As Vacuum Cleaners : Complete Pawn AI Example

Lets say, for laughs, that you were a bunch of lazy troglodytes and needed local cave slime to wander around the map eating filth just to keep the floor clean. Beyond issues of poor planning and/or management, there is obvious value to having slime eat filth. From a 10000-meter view, we must do the following
1. Create a new pawn Job/JobDriver for the slime eating
2. Create a new JobGiver to give that newly created job
3. Insert that JobGiver into the appropriate pawn's ThinkTree

Parts 1 & 2 are straightforward and will be discussed first. The 3rd piece could be accomplished several different ways, and each will be briefly considered.

## Features First

Before just rushing into code, its very important to have a strong grasp of your design. Having slime eat filth is grand as a initial thought, but immediately certain questions emerge
1. What filth exactly will a slime eat?
2. How will they eat it? Instantly? Over time?
3. When and why will they eat it? (where in the ThinkTree and why is it being reached)
4. Will they gain anything from this?

For the purposes of this example, lets be a little ambitious shall we? Lets have filth eating to be a primary activity for the slime, which gives us the following answers
1. Any/All nearby filth
2. Filth eating will take time/work, and will operate proportionally to the depth the filth
3. They will eat for primary nutrition, and when lazy. Essentially whenever filth is available
4. Nutrition, and the respect of the local cat maid 

## Implementation concerns

Designing a new Job in RW involves the creation of 2 highly coupled entities, the `JobDriver` and the `JobGiver` (this is a recurring pattern). The JobDriver coordinates the implementation/execution of the Job, while the JobGiver coordinates who can be given the job; it also determines the exact parameters for the JobDriver. First and foremost is determining what parameters the job (and thus the JobDriver) will be receiving.

Here, the Job is to go and eat filth: so the only question for that Job is *what filth to eat*. Hence the filth will be passed as the first parameter TargetA. However, peaking at `JobDriver_CleanFilth` gives another potential complication to this affair: TargetQueues.

## Target Queues

A job can be passed up to 3 parameters (TargetA, TargetB, and TargetC), nonetheless it is possible to pass more than 3. It can accept 3 *types* of parameters, or it can accept a queue of targets in the stead of one of those parameters.  The job will then utilize special Toils/logic to pop the top queue element and process until empty. One advantage of using queues instead of launching numerous smaller jobs is continuity of action (and some performance efficiency); the pawn will move seamlessly between targets including if the targets are interrupted by another entity. Otherwise it would be possible for the target to be interrupted/destroyed/eaten by another slime during transit, which fails the job causing the slime to then re-evaluate their ThinkTree for another job (as their current job failed).

*NOTE* If you want a set of Targets to be performed in a certain order, use TargetQueues 

## JobGiver
```csharp
public class JobGiver_IngestFilth : ThinkNode_JobGiver
{
    private readonly int MAX_SEARCH_DISTANCE = 200;

    protected override Job TryGiveJob(Pawn pawn)
    {
        if(pawn.kindDef != StupidCaveCreatureDefs.RWBSlime)
            return null;

        var allFilth = pawn.Map.listerThings.ThingsInGroup(ThingRequestGroup.Filth);
        float minDistance = MAX_SEARCH_DISTANCE * MAX_SEARCH_DISTANCE;
        Thing resultFilth = null;
        
        foreach(var filth in allFilth) {
            float distance = filth.Position.DistanceToSquared(pawn.Position);
            if(distance < minDistance 
                && pawn.CanReach(filth.Position, PathEndMode.OnCell, Danger.Some)) {
                minDistance = distance;
                resultFilth = filth;
                if(distance < 25)   //If within 5 cells just go for it
                    break;
            }
        }

        if(resultFilth == null)
            return null;
            
        Job ingestFilth = new Job(RimWorldBiomes.BiomeJobDefs.RWBIngestFilth);
        foreach(var target in allFilth.Where(filth => 
                                filth.Position.DistanceToSquared(resultFilth.Position) < 100))
            ingestFilth.AddQueuedTarget(TargetIndex.A, target);
        ingestFilth.targetQueueA.SortBy(target => target.Cell.DistanceToSquared(pawn.Position));    
        return ingestFilth;
    }
}```