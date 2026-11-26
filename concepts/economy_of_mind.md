# An economy of mind

The mind of a robot is a collective of Cognition Actors (cognition processes) that interact with each other and, directly or indirectly, with the robot's habitat.

There are two main kinds of Cognition Actors (CAs), static CAs (sensor and effector CAs) that interface permanently and directly with the robot's sensors and effectors, and transient dynamic CAs that interact with CAs "one level down" in their umwelts. Together, static and dynamic CA form an abstraction hierarchy of cognitive processes.

When a robot is first activated, the initial abstraction hierarchy consists of a full set of static CAs (covering all of the robot's sensors and effector) at the bottom layer and of a single, fully energized dynamic CA one layer up, with all static CAs in its umwelt. The collective grows from CAs creating other CAs by replication (a CA copies itself), division (a CA cuts itself in two) and elevation (a CA is created one level up). It shrinks from dynamic CAs dying because of empty fullness or integrity.

A dynamic CA starts life with a certain level of wellbeing: full integrity (health), average engagement (expected usefulness), and some degree of fullness (energy reserves) based on the circumstances of its birth.

Each CA in the collective of CAs gains and loses wellbeing as it operates and interacts with other CAs or the robot's habitat. An effector CA that loses all integrity or fullness becomes temporarily "offline" until it regains energy and health, whereas a dynamic CA outright dies and is removed from the collective, eventually to be replaced by other dynamic CAs. Sensor CAs are always operative (their wellbeing is always full).

Fullness is spent by a CA to cover its ongoing "operating costs" and to regain its full integrity when diminished. Fullness is gained from static CAs finding food in the habitat and from CAs sharing surpluses with their entourage (parent and umwelt CAs). Integrity is lost due to habitat-caused damage (collisions, poisoning) and general from wear an tear. Engagement rises and falls as a measure of the CA's demonstrated usefulness.

The energy dynamics (economics) leading to the wellbeing gains and losses of CAs drive the collective to search for a competent organization (morphology) that can keep all CAs supplied with enough fullness to survive and thrive. A key driver is usefulness to other CAs in the collective, as measured by the engagement aspect of a CA's wellbeing. A CA is rewarded with fullness from other CAs for being useful and punished with deprivation for being useless.

## How a CA gains and loses wellbeing

The following details what makes the wellbeing of a CA fluctuate throughout its life.

### Losing fullness

A dynamic CA loses fullness:

* from donating some of it (within self-preservation limits) to more needy CAs in its entourage
* from healing itself (integrity goes up by fullness going down)
* from splitting it in division (50-50%), replication (50-50%) or elevation (donating all it can afford to)
* from "operating" (recurring, per-lifecycle loss is proportional to umwelt size)

An effector CA loses fullness with each executed actuation.

### Gaining fullness

A CA, static or dynamic, gains fullness from entourage CAs who have more and donate some to it. Diffusion favors CAs with higher engagement (engagement is rewarded); the maximum fullness a CA can receive is proportional to its engagement, and a CA within empty engagement receives no fullness from diffusion. A static CA's engagement always stays at maximum.

A sensor CA reading the right color (the color of food) increases its fullness. This is how energy from the habitat is transferred to the robot. This fullness is then distributed throughout the collective of CAs via diffusion.

### Losing integrity

A sensor CA detecting touch (collision) or reading the wrong color (ingesting poison) causes its parents to immediately lose some of their integrity.

A percentage of this loss of integrity by a dynamic CA is communicated to the dynamic CAs in its entourage, and so on to others (without circularity). The loss of integrity originating at a sensor CA eventually reaches all dynamic CAs in the collective, dampened with "umwelt distance" from the source.

### Gaining integrity

A dynamic CA regains lost integrity (heals) by expending some of its fullness, as long as this would not exhaust it. A dynamic CA without sufficient fullness won't heal itself until it acquires sufficient fullness.

### Losing engagement

A dynamic CA loses a small percentage of its engagement measure with each of its lifecycle; usefulness to others is perishable and must be constantly demonstrated.

### Gaining engagement

A dynamic CA increases its engagement score by:

* donating fullness via diffusion (feeding others)
* receiving meaningful predictions (informing others)
* sending prediction errors (correcting others)
* executing directives (being actively useful to others)
* holding affordances (being reliable for others)
* initiating division, replication or elevation (creating others)

## How energy dynamics shape the morphology of the collective

### Constraints

A dynamic CA dies if it has lost all integrity or fullness and an effector CA is inoperative while it has no integrity or no fullness. Diffusion is the only source of fullness for most CAs.

A dynamic CA receives receives fullness in proportion to its engagement score; being useful is rewarded and uselessness is punished.

The dynamic CA initiating the creation of another CA immediately maxes out its engagement score. It gets an engagement boost and so gets, at least a temporarily, a disproportionate share of diffusing fullness.

A dynamic CA with a larger umwelt has a higher operating cost. It also has more children to diffuse fullness down to. It has, however, a higher chance of receiving fullness diffusing up. Two dynamic CAs with overlapping umwelt compete with each other for fullness diffusing up to them, but they share the burden of diffusing fullness down to their umwelts.

### Drivers

A dynamic CA with a steadily diminishing engagement score is motivated to create another CA to restore its engagement score and forestall starving from receiving little to no diffusing fullness. It creates another dynamic CA either via replication (making a copy), division (cutting itself in two) or elevation (creating a new dynamic CA as its parent and the parent of all its siblings). The dynamic CA can not create another if it has insufficient fullness or integrity. If it waits until its engagement score is very low to create a new CA and restore its score, then it may never receive enough fullness to save itself.

A dynamic CA chooses replication if fullness lost to operating costs is not greater than fullness coming in (it can afford its umwelt). The replicant gets half of the replicating CA's fullness.

A dynamic CA chooses division if it can't afford its large umwelt and must reduce its operating costs, and the umwelt can be divided into two umwelts with more than one CA in it. The resulting, smaller dynamic CAs each keep half the fullness of the original CA.

A dynamic CA chooses elevation if it can no longer divide and has no parent. It creates a new CA as its parent (and the parent of all its siblings) and donates to it as much fullness as it can spare. It is worth the price though because, by giving itself a parent, it creates opportunities to increase its engagement score (by answering predictions and executing directives from the parent) and it creates a path for fullness to diffuse down to it instead of only up.

### Circle of Life

A collective of CAs (a.k.a. society of mind) starts life with a full bottom layer of sensor and effector CAs, all sharing one dynamic CA as parent. Every CA is given a fully loaded wellbeing (maximum fullness, integrity and engagement).

This initial dynamic CA goes through its repeating lifecycle, observing, perceiving, feeling and acting and is quickly driven to replicate and then divide to maintain a viable engagement score. Once division is no longer possible, one of the dynamic CAs will elevate a new CA as everyone's parent. This parent CA will also go through its repeated lifecycle will also undergo replication, division and elevation.

Some CA will have productive umwelts in terms fullness production but others won't. Eventually those that don't will die. If the only parent of static CA dies, the orphaned static CA seeks to rejoin the collective. It sends an "adopt me" event that all CAs in the layer above receive. Any CA without the orphaned CA in its umwelt immediately adopts it. This may enable a previously fully divided CA (one with 3 umwelt CAs) to divide again.

If all dynamic CAs dies than the robot's mind is dead. Hopefully the collective will explore a space of organizations until it finds a competent one where the robot finds sufficient food and avoids damage so that the mind of the robot survives and thrives.
