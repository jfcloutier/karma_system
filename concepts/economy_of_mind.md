# An economy of mind

The mind of a robot is a shifting collective of networked Cognition Actors (cognition processes). Cognition Actors interact with one another and, indirectly, with the robot's habitat. The goal of the collective is to learn from good vs bad experiences exploring/exploiting its habitat, adapt from what it learns and, hopefully, become increasingly competent at surviving.

There are two main kinds of Cognition Actors (CAs), static CAs (sensor and effector CAs) and dynamic CAs. Together, static and dynamic CA compose a growing abstraction hierarchy of cognitive processes. Static CAs, at the bottom of the hierarchy, permanently interface with the robot's sensors and effectors. Dynamic CAs, in the layers above, are transient and interact with the CAs "one level down" composing their umwelts.

When a robot is first activated, the abstraction hierarchy starts with a full set of static CAs at the bottom (one for each of the robot's sensors and effectors), and one dynamic CA one layer up. This first dynamic CA initially has all the static CAs below in its umwelt.

The collective grows when dynamic CAs create other dynamic CAs by replication (a CA copies itself), division (a CA cuts itself in two) and elevation (a CA creates a parent one level up).

The collective shrinks when dynamic CAs die and are removed from the collective. The death of a dynamic CA may open up "space" for new CAs to be created, thus enabling the collective to explore a space of possible organizations. Static CAs never die but may become temporarily inoperative.

A dynamic CA, when created, starts life with a given level of wellbeing. Wellbeing is composed of three measures: fullness (energy level), integrity (health) and engagement (usefulness). When added to the collective, a new dynamic CA is given full integrity (perfect bill of health), average engagement (wait-and-see expectations of usefulness), and some degree of fullness (initial energy reserves). How wellbeing constrains CAs and what causes wellbeing to fluctuate set up the conditions for an "economy of mind".

CAs gain and lose integrity as they operate and interact with each other and the robot's habitat. Damage from collisions or poisoning cause a loss of integrity to propagate from sensors involved to the entire collective. A static CA (sensor or effector) loses fullness from operation. A static CA that loses all fullness becomes temporarily "offline" until it regains energy. A dynamic CA losing all fullness or integrity dies.

The original dynamic CA starts life with maximum fullness whereas dynamic CAs created by other CAs start with a measure of fullness that depends on the circumstances of their birth. Fullness is then spent to cover "operating costs" (which grow with the size of the umwelt) and to regain integrity when diminished (a CA spends fullness to repair itself).

Fullness enters the collective from static CAs detecting food that grows within the habitat. Fullness is distributed throughout the collective from CAs sharing what they can with parents and umwelt CAs (their entourage). How much fullness a CA can draw from others depends on how useful it is to the collective and on the size of its umwelt (CAs with small umwelts receive proportionally more to reward specialization). Each dynamic CA keeps an updated engagement score reflecting its demonstrated usefulness. A CA is rewarded with fullness from other CAs also proportionally to its usefulness. It is punished with deprivation for being useless. The usefulness of sensor and effector CAs is never in question so they implicitly maintain a permanent, maximum engagement score.

A CA with a persistently diminishing engagement score will look to creating a CA, if it can, as a way to avoid looming starvation from "unworthiness". Creating a new CA is rewarded with an immediate boost to the engagement score; the CA did a service to the collective by growing it. This enables the CA to draw a greater share of fullness from its entourage, at least for a while. If it divides, it further benefits from lowering its possibly unsustainable operating cost (a smaller umwelt means a smaller operating cost) and draws relativelay more fullness from being more specialized. If it elevates a parent CA, it creates an additional CA it can be useful to thus helping raise its engagment score over the long term. There is a cost however to creating a new CA. The creating CA gives half of its fullness to the CA it creates when it replicates or divides itself, and it gives as much as it survivably can to the CA that it creates anew (it's not a copy) and elevates as its parent.

The system dynamics of this economy of mind drive and constrain the collective in its search for a competent organization, one that finds food reliably, economically and safely, with all CAs "pulling their weight".

## How a CA gains and loses wellbeing

The following details what makes wellbeing fluctuate throughout the life of a CA.

### Losing fullness

A dynamic CA loses fullness:

* from donating some of it (within self-preservation limits) to more needy CAs in its entourage on request
* from healing itself (integrity goes up by fullness going down)
* from splitting it in division (50-50%), replication (50-50%) or elevation (donating all it can afford)
* from "operating" (recurring, per-lifecycle loss proportional to umwelt size)

A static CA loses fullness every time it reads from a sensor or actuates an effector.

### Gaining fullness

A CA, static or dynamic, gains fullness from entourage CAs who have more and can donate some. Diffusion favors CAs with higher engagement (engagement is rewarded) and smaller umwelts (specialization is encouraged). A CA within empty engagement receives no fullness from diffusion, a state to be avoided at all costs. A static CA's engagement always stays at maximum.

A sensor CA reading the right color (green is the color of food) increases its fullness. Any amount beyond maximum fullness is immediately offered to parent CAs based on their last communicated needs. If some of the surplus cannot be offloaded to the parent CAs, it is lost. The parent CA's fullness is then distributed throughout the collective of CAs via diffusion, making room for them to receive more from the sensor CA. This is how energy from the habitat is transferred to the robot's society of mind until the food patch is consumed.

### Losing integrity

A sensor CA detecting touch (collision) or reading the wrong color (ingesting poison from a red patch) causes *its parents* to immediately lose some of their integrity (the sensors themselves are not affected).

A percentage of this loss of integrity by a dynamic CA propagates by being communicated to the dynamic CAs in its entourage, and so on to others (without circularity). The loss of integrity originating at a sensor CA eventually reaches all dynamic CAs in the collective, dampened by the "umwelt distance" from the originating sensor CA.

### Gaining integrity

A dynamic CA regains lost integrity (heals) by spending some of its fullness, as long as this does not exhaust it. A dynamic CA without sufficient fullness won't heal itself until it acquires sufficient fullness.

### Losing engagement

A dynamic CA automatically loses a small percentage of its engagement score with each of its lifecycle; usefulness to others is perishable and must be constantly demonstrated.

### Gaining engagement

A dynamic CA increases its engagement score by:

* donating fullness via diffusion (feeding others)
* receiving meaningful predictions (informing others)
* sending prediction errors (correcting others)
* executing directives (acting on behalf of others)
* holding affordances (being reliable for others)
* initiating division, replication or elevation (benefiting the collective by growing it)

## How wellness dynamics shape the collective

### Constraints

A dynamic CA dies if it has lost all integrity or fullness. A static CA does not die but becomes inoperative while it has no fullness (it never loses integrity).

Diffusion is the only source of fullness for most CAs. A CA receives fullness in proportion to its engagement score and umwelt smallness; being useful is rewarded and uselessness is punished, and specialization is rewarded.

The dynamic CA initiating the creation of another CA immediately maxes out its engagement score. This engagement boost entitles it to a greater share of diffusing fullness, at least temporarily.

A dynamic CA with a larger umwelt has a higher operating cost. It also has more children to diffuse fullness down to (more mouths to feed). It has, however, a higher chance of receiving fullness diffusing up from its umwelt. Two dynamic CAs with overlapping umwelts compete with each other for fullness diffusing up to them, but they share the burden of diffusing fullness down to their umwelts.

### Drivers

A dynamic CA with sufficient fullness and integrity but with a steadily diminishing engagement score is motivated to create another CA to restore its engagement score and forestall starving from receiving little to no diffusing fullness. The dynamic CA creates another  either via replication (making a copy), division (cutting itself in two) or elevation (creating a fresh new dynamic CA as its parent and as the parent of all its siblings). A dynamic CA can not create another if it has insufficient fullness or integrity. If it waits until its engagement score is very low to create a new CA, it may never receive enough fullness to save itself from dying.

A dynamic CA chooses replication if it can afford its umwelt, that is, when fullness lost to operating costs is not greater than fullness diffusing in. The replicant gets half of the replicating CA's fullness.

A dynamic CA chooses division if it can't afford its large umwelt and must reduce its operating costs. It can divide only if its umwelt can be split into two umwelts with more than one CA in each; a CA with only two or three CAs in its umwelt can not divide. The resulting, smaller dynamic CAs each keep half the fullness of the original CA. Both now have lower operating costs and a larger share of diffusing fullness.

A dynamic CA chooses elevation if it can no longer divide and has no parent. It creates a new CA as its parent (and the parent of all its siblings) and donates to it as much fullness as it can spare. It is worth the price though because, by giving itself a parent and starting a new layer, it creates opportunities to maintain its engagement score (by answering predictions and executing directives from the parent). It also creates a new path for fullness to diffuse to it, down instead of only up.

### Exploring morphospace

A collective of CAs starts life with a full bottom layer of sensor and effector CAs, all sharing one dynamic CA as parent.

This initial dynamic CA goes through its repeating lifecycle, observing, perceiving, feeling and acting and is quickly driven to replicate and then divide to maintain a viable engagement score. Once division is no longer possible, one of the dynamic CAs will elevate a new CA as everyone's parent. This parent CA will also go through its repeated lifecycle and soon undergo replication, division or elevation. An abstraction hierarchy of CAs grows.

Some CAs will have productive umwelts but others won't. Eventually those that don't will die. If the only parent of static CA dies, the orphaned static CA immediately rejoins the collective by being adopted by all dynamic CAs in the layer above that do not already have it in their umwelt. This may enable a previously fully divided CA (one with 3 umwelt CAs) to divide again. More importantly, it prevents the collective from losing access to the robot's sensors and effectors.

As the collective grows, shrinks, grows back differently, it explores a space of possible "shapes" (its morphospace), looking for an organization that keeps all components alive and thriving in a nourishing but challenging environment.

The robot is mortal. If all dynamic CAs die then the robot's mind dies. Hopefully the collective will discover, before it starves, a competent organization, one that reliably finds food while avoiding excessive damage.

## Wellbeing state diagram

``` mermaid
---
title: Dynamic CA wellbeing changes
---
stateDiagram-v2
    %% state integrity_lost <<choice>>
    %% state fullness_lost <<choice>>
    [*] --> CA_created
    CA_created --> active
    active --> fullness_lost : operation
    active --> fullness_lost : diffusion out
    active --> fullness_gained : diffusion in
    active --> integrity_lost : collision or poison
    active --> engagement_lost : time passed
    active --> engagement_gained : being useful
    engagement_lost --> fullness_lost : less diffusion in
    engagement_lost --> active
    engagement_lost --> CA_created : replication, division or elevation
    CA_created --> engagement_gained : reward
    engagement_gained --> fullness_gained : more diffusion in
    fullness_gained --> CA_created : energetic enough
    integrity_gained --> CA_created : healthy enough
    fullness_gained --> active
    fullness_lost --> active
    fullness_lost --> CA_dead : exhaustion
    fullness_lost --> integrity_gained : repaired
    integrity_lost --> fullness_lost : repairing
    integrity_lost --> CA_dead : broken
    integrity_gained --> active
    CA_created --> active
    CA_dead --> [*]
```
