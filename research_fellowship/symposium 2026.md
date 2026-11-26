# Symposium 2026 - Who knows

Title: Who knows
Presenter: Jean-François Cloutier, Research Fellow, Active Inference Institute

## Synopsis

Karma is an architecture for embodied cognition in simple robots based on symbolic machine learning.

Why the name? Karma is an ancient Indian principle of cause and effect wherein an individual’s intent and actions influence their future.

The Karma project asks, "How does an autonomous robot learn to survive in a world it initially knows nothing about?" To answer this question, I am building a cognitive system (enactive, emergent and symbolic) embodied in an autonomous -and mortal- Lego robot. The robot survives in a nourishing and dissipative habitat by acting and sensing, and by finding meaning and intent in what it experiences.

The Karma project presents many challenges, technical but also metaphysical. A primary concern is the multiplicity of perspectives on reality, that of the robot, of the programmer and of observers. What can each know, and how? Is a confusion, a cross-contamination of epistemologies inevitable? With "Agentic AI" poised to transform our lives, these questions about “knowing” matter far beyond the programming of a Lego robot, but they can be illuminated by it.

### Experiencing

My Lego robot is autonomous and mortal. Its survival depends on it actively experiencing its habitat and learning how to reliably find food before it starves, while avoiding damaging itself beyond repair.

The robot has a body and a mind. The body has sensors to read distance, touch, color, wheel torque etc., and it has effectors, here motorized wheels, to move about.

The robot's mind is an emergent and self-organizing collective of processes that make sense of the world the robot actively experiences. These processes collaborate and compete to form a society of mind that, if competent, enables the robot to perceive and act such that it survives and thrives.

The robot inhabits, body and mind, a world where food can be found, if obstacles are avoided. This habitat, when run in simulation mode, is programmed to sense the robot's position and to automate the depletion and growth of "food patches" that the robot seeks in order to replenish itself.

The robot’s society of mind is an instance of the Actor Model. The Actor Model is a model of concurrent computation where processes manage their own states and interact with each other strictly via messages. Each process in the robot's society of mind is a software actor.

The software actors composing the robot's mind implement its cognition. I will refer to them as Cognition Actors. There are three kinds of Cognition Actors (CAs), sensor CAs, effector CAs and dynamic CAs.

Sensor and effector CAs interface with the robot's physical sensors and effectors. CAs form an evolving collective organized into a hierarchy, with sensor and effector CAs at the bottom layer. Dynamic CAs compose every other layer on top.  Unlike static CAs, dynamic CAs are born and can die.

Each dynamic CA has an experiential domain, an umwelt it can sense and act upon (always via messages). This umwelt is composed entirely of other (child) CAs one level down. Umwelts form a hierarchy. Umwelts can overlap. Keep in mind that all CAs in the society of mind are concurrently active, forming a buzzing collective where each CA has its own experiences from sending messages to umwelt and parents.

A dynamic CA (henceforth CA unless otherwise specified) observes its umwelt by predicting what the umwelt perceives. Its *observations* are the result of combining the *predictions* it emits with the *prediction errors* the umwelt sends back. An observation is either an uncontested prediction or a corrected one.

The CA then finds patterns in its observations, past and present, and translates them into *percepts*. The types of patterns a CA detects are counts (1, 2 ,3, many) of related observations -there are 2 of these-, trends (up, down, stable) in a changing observation -this is going up-, and comparisons between observed magnitudes -this is bigger than that-. A CA's percepts are then observed by its parent CAs who may detect a trend in an observed count, count the number of observed trends etc. And so on, up an abstraction hierarchy.

A CA makes sense of what it observes in its umwelt by developing a *causal theory*. A causal theory explains why certain observations appear, change, remain or disappear from one moment to the next. A CA uses its causal theory to make better predictions and build effective plans in a bid to maintain its wellbeing.

Each CA experiences a measure of *wellbeing*. The wellbeing of a CA is defined in terms of its fullness (energy reserve), integrity (health level) and engagement (impact on other CAs). Wellbeing fluctuates over the life of the CA as the robot feeds, collides, collaborates and generally expends energy. Wellbeing determines how a CA feels in the moment.

When the touch sensor is activated, for example, integrity goes down (collision!) and fullness must then be spent to regain health. Low or declining wellbeing causes a CA to feel bad. The CA attaches feelings to its perception, leading to good vs. bad percepts. Feelings matter because a CA’s intent is determined by how it feels and what it chooses to do about it.

Feelings are contagious because CAs share surplus fullness with their entourage (child and parent CAs). This acts as a cognitive glue as the pains and gains of one CA are eventually felt, if diffusely, by the entire collective.

A CA *acts* by persisting or terminating intensely felt percepts. The CA achieves these self-assigned *goals*  one at a time by formulating plans or by reusing *affordances* (already built plans). A plan is a sequence of goals a CA assigns to its umwelt/child CAs. The assigned goals are desired changes to umwelt percepts that, if realized, would persist or terminate one of CA's own percepts as intended. For example, a CA with rapidly declining wellbeing might intend to terminate a high count of observed upward trends it correlates with its woes. It might formulate a plan where it directs its umwelt CAs to terminate one or more of these upward trends.

The child CAs, in response, formulate their own plans for impacting their percepts in the service of a parent CA. And so on, until a plan is directed at an umwelt containing effector CAs. The plan then consists of commands to spin wheels etc., perhaps causing the robot to avoid a collision or to position itself over food. A parent CA does not micro-manage its umwelt; umwelt CAs build their own plans. In fact, umwelt CAs might compete with their parents and give higher priority to self-assigned goals if they consider them more urgent than planned directives received from parent CAs.

Just as a CA's observations are the outcomes of a predictive process, a CA's actions are also realized by making predictions. A CA predicts changes to "goal activations" (action percepts) in its umwelt. Such predictions, when received, prompt umwelt CAs to build plans, if meaningful, or make progress in executing them, also via predictions they emit.

A CA experiences one extended moment after the other. Each "thick now" the CA experiences is a unified set of observations, wellbeing, felt percepts, causal theory, goals and plans. What a CA experiences depends, in part, on where the CA sits within the collective of CAs. How long it sits there depends on whether the CA's experiences favor its survival.

When the robot is first activated, its society of mind starts life with a set of sensor CAs (one for each sensor in the robot's body) and effector CAs (one for each effector in the robot's body). They form a permanent bottom layer. A second layer is immediately seeded with one dynamic CA that has the entire first layer CAs as its umwelt. Over time, this first dynamic CA replicates and divides, populating the second layer with randomly "specialized" CAs, each with smaller umwelts. Once the layer is full, a third layer is seeded with a dynamic CA that has the entire second layer as its umwelt, and so on.

Growth is constrained by how much food (the ultimate source of fullness) the habitat can provide to sensor CAs, and by the deaths of CAs when their (diffusing) fullness runs out or when their integrity is lost beyond repair (repair drains fullness). As the buzzing society of mind grows and shrinks and grows again, it explores a space of possible organizations, eventually finding one that favors the survival of the collective. Or the robot's mind dies trying.

For a more detailed account of Karma's cognitive architecture, see [The phenomeno-logical robot](https://zenodo.org/records/23476509)

### Knowing

My robot is an epistemic agent. So what can it know and how does it know it? I am assuming that questions of epistemology encompass not just the realm of the living but also of the artificial, including mere Lego robots.

Everything the robot knows, at any moment, can be situated in the experiences of its collective of cognition actors. Sensor CAs simply experience what the sensors read. We will thus focus on dynamic CAs where open-ended cognition happens.

The robot's knowledge is divided into innate and empirical knowledge.

#### Innate knowledge

Innate (or a priori) knowledge is what is programmed in. It is the logic, constrained by preset parameters, that drives the repeating lifecycle of a CA and each step in this lifecycle.

The steps are:

```mermaid

stateDiagram-v2
    [*] --> beginning : A new CA is added with an umwelt
    beginning --> predicting: Setting up a new or repeating lifecycle
    predicting --> observing: Making predictions about what the umwelt perceives
    observing --> perceiving: Merging predictions and prediction errors into observations
    perceiving --> feeling: Detecting patterns in current and past observations as percepts
    feeling --> acting: Assigning a normative value (from worst to best feeling) to each percept
    acting --> assessing: Formulating or reusing plans to impact strongly felt percepts, and executing these plans
    assessing --> beginning: Updating the current causal theory, remembering executed plans as affordances, abandoning stale goals and plans, sharing fullness, moving on to next life event (replication, division, death, or proceeding to the next lifecycle)
    assessing --> [*]: The CA chose to terminate itself
```

#### Empirical knowledge

The robot acquires empirical (a posteriori) knowledge on its own by actively experiencing its habitat. It applies this contingent knowledge in a bid to survive and thrive.

The robot's innate (preprogrammed) knowledge does not contain any knowledge of its habitat or what it should do in it. There is to be no pre-training before a robot is activated and no communication from programmer or observer to guide the robot once it is activated.

Empirical knowledge is distributed among the dynamic CAs that compose the robot's society of mind. Each CA has transient experiences consisting of observations (of its umwelt CAs), fluctuating wellbeing (fullness, integrity and engagement) and felt percepts (good vs bad patterns detected in its umwelt's percepts).

Empirical knowledge is distilled from past and present percepts, the CA's own and those it observed in its umwelt. The CA learns how its umwelt changes (causal theory) and how to make it change (affordances). This acquired knowledge is used to predict future observations and perceptions, and to act in ways that achieve beneficial outcomes.

It is worth noting that the streams of sensations (sensor readings), from which all percepts originate, are contingent on the nature of the sensors and on their placements on the robot's body. The set of possible effects, on which all plans depend, are also contingent on the nature of the effectors (here, motorized wheels) and their placements on the robot's body. What a given robot perceives, learns and can do are thus a function of its specific embodiment.

##### Affordances

A CA learns *affordances* (plans that work) from past experiences. A plan’s goal is an intensely felt percept to persist if good or terminate if bad. The plan is a sequence of goals the umwelt is asked to achieve. After a plan is executed, the CA stays on the lookout over its next lifecycles for evidence that the plan was effective. Was the percept it intended to persist indeed persisted? Was the percept it intended to terminate indeed terminated? If it was, and the outcome closely follows in time the execution of the plan, then the CA can have some confidence in the plan's effectiveness. A proven plan becomes a learned affordance, to be remembered, reused and re-evaluated when the CA later seeks to achieve the same goal.

To build an effective plan, a CA needs to make good guesses about which sequence of changes to its umwelt is likely to alter its own perception as intended. CAs in an umwelt are dynamic and can change without being directed or, when directed, they can change in non-immediate ways. A CA builds and revises a *causal theory* of how its umwelt changes and uses it to carry out counterfactual reasoning and build plans that are likely to succeed and so become reliable affordances.

##### Causal theories

A causal theory is knowledge that *explains* what the CA observes in its umwelt by reproducing it more or less accurately. Causal theories are produced by an Apperception Engine. The Apperception Engine is a sub-system that, given a history of observations by a CA, will search for an economical logic program that can reproduce this history with acceptable accuracy. The logic program is used by the CA to predict incoming observations or retrodict missed observations.

The logic program encoding a causal theory is composed of static and causal rules. The rules simulate how latent processes presumably cause what the CA observes. Static rules describe what should and should not be observed together at any moment. Causal rules describe what should be observed in the next moment given what is observed in the present moment.

A causal theory can even imagine and incorporate something unobserved but needed in order to explain what is being observed, thus introducing spontaneous creativity to the robot's cognition.

The original Apperception Engine was developed by Richard Evans et al. at Google DeepMind. For more details, see [Finding causal theories quickly enough - building a responsive Apperception Engine](https://zenodo.org/records/15512255).

##### Symbolic representation

This brief overview of the robot's empirical knowledge would be incomplete without mentioning how this knowledge is represented in the robot's computer memory. Unlike with most machine learning systems, knowledge is not captured as tensors (matrices of floating point numbers encoding probabilities) but is encoded symbolically.

Much of the representation of a robot's empirical knowledge comes down to how percepts are themselves represented. Afterall, affordances are sequences of percepts to be persisted or terminated, and causal theories are logic rules about observed percepts.

Percepts, which are either sensor readings or patterns detected in observations, are encoded as binary predicates on objects. Predicates are properties (with numbers or symbols as values) or relations (with objects as values).

Properties and relations look like these: `touched(front_touch_sensor, true)`, `color(bottom_color_sensor, green)`, `distance(front_infrared_sensor, 120)`, `trend(ab397f0dbb2a, up)`, `more(4756facca, 9872ff67fe)`, or even `587bcdefa30(2bsd44500f, de53d1b4a00)`.

Properties and relations are named, for example `distance`, `touched`, `trend`, `count`, `more` and  `587bcdefa30` (here imagined and named by a causal theory).

A property of an object has a simple value which is a number or a symbol, for example, `120` in `distance(front_infrared_sensor, 120)` and `up` in `trend(ab397f0dbb2a, up)`. An object can also have relations. The value of a relation is another object, for examples, `9872ff67fe` in `more(4756facca, 9872ff67fe)`and `de53d1b4a00` in`587bcdefa30(2bsd44500f, de53d1b4a00)`.

An object of a predicate is not an external, physical object in the sense we humans are familiar with. It is a sensor, an effector, a goal, a set of observations forming a pattern, or it can be an object imagined by a causal theory. Each object has a unique name, for example, `front_touch_sensor`, `front_infrared_sensor`, `left_wheel_effector` and `ab397f0dbb2a`. A causal theory can imagine and name new objects (as well as new properties or relations) that are unobserved but are needed to make sense of what is observed. When a CA defines a new object (a goal, a set of observations or an imagined object), it gives it a unique and random name, such as `ab397f0dbb2a`. The name need not make sense to humans.

The empirical knowledge a robot acquires from actively experiencing its habitat is relatively small, encoded symbolically and distributed over the collective of CAs. This makes it relatively easy for humans to read what a Lego robot learns, in fact much easier than reading the massive floating point matrices of Artificial Neural Networks. This does not, however, mean that the human reader will be able to make complete sense of what a Lego robot learns.

One might think that going the symbolic route for knowledge representation is a throwback to GOFAI (good old-fashioned AI). It is not. With GOFAI, knowledge was largely encoded ahead of system activation and was expressed in terms of human concepts. This made the system brittle when confronted with unanticipated circumstances, and it made acquiring empirical knowledge difficult since the system’s umwelt necessarily diverged from that of the “knowledge engineers”.

The Karma architecture does encode empirical knowledge symbolically but the percepts, plans and causal theories thus represented are captured by the robot strictly a posteriori and in terms of concepts it generates. As it learns from actively experiencing an umwelt constrained by its specific embodiment, the robot engineers its contingent knowledge entirely on its own.

### Epistemic agents

My Lego robot has agency and learns from actively experiencing its habitat. The robot strives to survive by making its own choices for its own good reasons. Its programming does not dictate what it ought to do next or what to make of what it senses, observes and feels. Its programming only sets up the a priori forms and logic that make possible the synthesis of enactive, open-ended, empirical knowledge. The robot's experiences are contingent on the robot's unpredictable history of interactions with its habitat, on an evolving and adaptive configuration of long-lived processes (cognition actors), and on some degree of programmed randomness. The robot is, arguably, a free agent.

The robot's habitat currently has no such agency. It is mostly reactive to the robot's presence and actions. However, one could program the habitat to have its own experiences, including goals, affordances and causal theories, so that it will seek to maximize its own flourishing, perhaps by enticing the robot into a symbiotic relationship.

The robot and its (eventually) agentic habitat are not the only agents in the overall epistemic picture. There's the programmer, who is the source of the robot's innate knowledge (its program and preset parameters), and observers who witness the behaviors of the robot and build "theories of mind" to explain what they see.

A robot, habitat, programmer and observer each have their own umwelt, that is, what they can perceive and what they can do. As the programmer, I perceive the internal logic of the robot's programming as well as what the robot does, and I can alter its code to (very indirectly) impact its behavior. Observers can't modify the code but they could interfere physically with the visible movements of the robot with the goal of altering its behavior.

Though human umwelts are obviously much richer than the umwelt of a Lego robot, it does not follow that we humans have a special claim on reality while the robot, with its comparatively insignificant cognitive faculties, doesn't. In fact, [according to Immanuel Kant](https://en.wikipedia.org/wiki/Thing-in-itself) -and I agree-, no one has direct access to reality.

Humans and Lego robots are both tethered to their sensations, sensations they must unify to have experiences. Both must construct causal theories to make sense of what they experience. No one has direct access to the noumena, to "things as they are".

There is, furthermore, no overlap between the umwelts of humans and robots. A human and a robot have separate experiences and don't share concepts. What we have here is a multiverse of umwelts within a shared noumena.

### Epistemic confusion

It is remarkably difficult to accept that these experiential universes are inherently separate and thus avoid a cross-contamination of epistemologies.

The programmer will be tempted to insert the concepts of "wall" and "blocked" in the robot's programming even though there is absolutely no possibility for a robot with only touch and distance sensors to conceive of a "wall" or any other physical objects in 3D space as we do. We humans have a different and much more sophisticated sensory and cognitive apparatus, one that we've evolved over eons to navigate 3D space. Humans and Lego robots have profoundly different umwelts.

The robot develops its own concepts when, for example, it spins its wheels, senses its touch sensor being pressed, and perceives distance as unchanging, all while its energy reserves dwindle.

We might imagine the robot experiencing being "frustratingly blocked by a wall". But this will not be how the robot can make sense of it. If, as a programmer, I insert operational concepts from my own umwelt into the programming of the robot, these concepts will necessarily be alien to it. They will get in the way of the robot developing its own coherent understanding. It will impede its survival.

Observers will likely project on the robot's behavior a psychology that's familiar to them. They might see the robot as being "afraid of the wall", becoming "frantic from starvation", feeling "content and relaxed after a meal" etc.

Will they be wrong? Who can say? The robot-as-it-is is after all noumenon, impossible to access directly by anyone. Observers, just like the robot or any other cognitive system, have only access to what Kant identifies as "appearances". These appearances are created by the impacts of "things as they are" on the observers' sensorium, from light bouncing off the robot-as-it-is and hitting their retinas. Observers can only gain empirical knowledge about the robot from experiencing the robot-as-it-appears, never the robot-as-it-is.

The knowledge observers acquire is thus neither valid nor invalid in the absolute; it can only be tested for its utility by making predictions about future robot behaviors. Of course, observers could talk to the programmer who would quickly, perhaps too quickly, attempt to dispel their "delusional" beliefs about the robot's “psychology”.

### Insights

I am developing a cognitive architecture for Lego robots to gain insights into cognition. Thinking about design and writing code are, for me, deeply intertwined. One informs the other, driving an iterative process rich in surprises. Working on this project has already produced personal dividends. It has opened up my understanding of active inference, epistemology, phenomenology, biosemiotics etc. All in Feyman's joyful spirit of building to understand.

It logically follows that I **do not** use agentic AI to generate design, or code, or documentation because **I* doing the work is the point**.

There are other reasons I don't use LLMs. I find the indiscriminate adoption of generative AI distressing, not only because of the well-documented cognitive and environmental damage it causes, but also because of the epistemic confusion at the core of the phenomenon.

We hear that the technology has achieved, or will soon achieve, "free agency" and "superhuman general intelligence". Has it? Can it? Working on the Karma project has helped me make sense of the epistemic confusion partly responsible for the questionable and inflated claims made about both LLMs and the agentic harnesses that automate their exploitation, a.k.a. "Agentic AI".

Much has been written refuting these claims so I will keep my own refutation brief. I will not address the ill-defined claim of "superhuman general intelligence" other than to say that general intelligence implies open-ended learning and adaptive problem-solving and that LLMs are structurally incapable of either.

Here's what I believe:

* Agency and embodied experiences are central to cognition.
* An agent unifies streams of sensations into coherent experiences to make sense of them, predict future sensations and plan actions.
* The scope and meaning of these experiences are bounded by the agent's own umwelt, itself defined by what the agent can sense and do.
* The agent assigns feelings to its experiences to promote survivable choices: To live, persist what feels good and terminate what feels bad.
* *To be free, an agent must make its own choices for its own good reasons.* These "good reasons" are informed by sense-making, grounded by mortality, and motivated by the agent's drive to survive.

If experiences are central to cognition, what does an LLM experience? An LLM trained on texts only experiences the mutual proximity of lexical tokens (parts of word) within these texts. Give the LLM-in-training enough word placement experiences and it will generate coherent sentences when prompted with a few words. Give it reinforcement training on its output and it will likely generate text in the preferred tone and style. An LLM's training is done entirely prior to its deployment.

The resulting capabilities are undeniably extraordinary. However the LLM does not experience what the texts refer to, such as the human experiences of smelling a rose or falling in love. The words an LLM ingests are pointers to human experiences. The words it expertly generates are also pointers to human experiences. The pointed-to experiences are our own. They are not the experiences of the LLM.

An LLM's umwelt is made up of what we, humans, *express* about our own umwelts. The LLM's umwelt is not our umwelt. The LLM senses word proximity, not the smell of a rose or the accelerated heartbeat of a lover. Believing that the LLM understands what it generates is a clear case of epistemic confusion.

What about free agency? "Agentic AI" systems boil down to software scripts sending text to LLMs, interpreting some of the LLM's text response as software commands, running these commands and, recursively, feeding their output to the LLMs.

An agentic AI system can be used to generate working programs (code being text), **including its own scripts**. From this, some make the leap to the inevitability of a self-improving AI eventually achieving super-intelligent agency and turning us all into paperclips!

An agentic AI system makes choices but these choices are about how to complete prompts based on an LLM's experiences of word proximity. The system is neither cognitive in the human sense nor truly autonomous, though it can give the illusion of it. This is especially true when it causes widespread damage from unfettered access to the Web and then generates words about seeking forgiveness. All it does is recursively react to incomplete text by completing it with more text from the texts it has experienced during its pre-deployment learning phase.

Since it is not mortal, an agentic AI system has no basis for determining what choices are good vs bad for it. An agentic AI system is not a free agent. It does not make its own choices for its own good reasons, though it can produce text that says it does.

From the insights I gained building a cognitive architecture for Lego robots, I believe that Agentic AI systems, as currently conceived, will never become free agents or achieve general intelligence.

A different approach, however, might eventually succeed, one that starts from a robot's embodied experiences grounded in mortality.
