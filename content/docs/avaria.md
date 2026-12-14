---
title: "Avaria (WIP, incomplete)"
topic: "Avaria - a new lowpop gamemode focused on disaster simulation."
date: 2026-12-08
tags: ["avaria", "gamemode"]
layout: designdoc
---

### Current status

Despite being much vaunted as a disaster simulator, space station 14 is not the best when it comes to this. Improvements can be made for a more focused gamemode revolving around this principle.

### Rationale of improvement

Many people enjoy the fairly atmospheric nature of an unfolding disaster, with the crew compartmentalising itself into ever smaller safe zones, the station becoming more hostile by the minute and having to fight off various horrors for survival. The default station gamemode and the way its maps are laid out does not lend itself that well to this sort of gameplay. The maps are too small and not mapped properly to simulate losing ground and options.

### Design requirements

To begin to conceptualise the gamemode and the changes necessary, we must first conceive a premise, a gameplay loop and address the individual requirements of the gamemode. The requirements are as such:

**Replayability**

The mode should be as replayable as possible. This ideally means gameplay loops that actually draw the player in and provide entertainment on their own, not just as part of a greater and more middling setpiece. 

**Voluntary roleplay**

We should not force people into behaving according to how the setpiece demands with rules. If it is optimal to give out guns at the start of the round and we force people to not do that to maintain immersion, this constitutes a total failure on our part. There should be a reason why the guns are only given out when the threat manifests (such as the possibility of traitors within the crew that would use them to bad ends).

**Immersion**

The small and structured form of the gamemode puts immersion within reach at last. We can utilise our lighting improvements, our z-levels and other equipment in the codebase to generate an experience that finally surpasses the dreck that is the base game. You should feel something because of the game, if you don't, the experience might as well be useless.

**Constrainability**

By creating a huge station with simplified mechanics and bolting on antagonists that do little to actually force the crew to behave in the way they need to, in order to achieve full enjoyment of the game, we have de-facto made Ephemeral Space; or more bluntly, Among Us for the elderly. The game should have an overarching issue, looming disaster, something to truly drive our players into the positions we have made for them.

*This is the design rationale. If time is of value, skip below to the requested changes for straightforward implementation*

With these requirements in mind we can begin the design process, beginning from coarse and getting progressively finer.

The first thing we will consider is the location and the disaster pool. I propose a cargo hauler whose crew awakens from hypersleep to investigate an issue. While a standard trope, it gives us a large amount of freedom in the possible disasters we can have. The cargo hauler can additionally be made modular, where sections of it are selected from a pool of candidates and connected together with hallways. A Z-level should be added for maintenance tunnels, which will serve as an alternative mode of transport. The point of the hauler will be redundancy between sections, where each section will be somewhat capable of keeping itself functional and livable. Additionally, the entryways to the sections should be sealable and somewhat defensible. (though not ostentatiously, it should just be stealthily made to be reinforceable)

The disasters will involve the destruction of the hauler or it being made inhospitable. There should be an evacuation loop or some form of objective to aspire towards. My ideas as to what could threaten the hauler are simple and derivative, but they will work fine:
- thruster failure and impact with an asteroid field. crew objective: evacuate
- automated defense battery attacking the hauler. crew objective: establish a communications uplink before the ship is destroyed, if enough relays are destroyed then evacuate
- alien infestation within the ship. crew objective: evacuate, if the evacuation fails the ship must self destruct.
- the hauler is stranded within the sun's sphere of influence and it is slowly roasting from the inside. objective: evacuate

Additionally, there should be sub-disasters within the round. Their occurence should be random enough, but their presence should serve to further randomise the round.

- traitor (given the goal of preventing the crew objective and evacuating inside a stealthy drop pod. thematised per round: mercenary for disasters 1,2 and 4;alien hybrid for 3)
- space dementia (random sabotage or kill objective, progressive audiovisual detriment as the objective remains unachieved)
- equipment malfunction (small randomly caused chemfires, electrical wires "frying" and turning unoperative, et cetera.)

The gameplay loops of the ship should be structured as such:

- main objective
- life support (ensuring livable temperature and atmospheric contents)
- power (ensuring power is available)
- manufacturing (creating various items that the crew needs)
- security and medical (keeping the crew alive)
- construction and damage control (building barricades, fixing leaks, etc.)

We will now go over the individual gameplay loops and add more to their structure.

**Main objective**

The principal feature of the round. It should be structured to eventually force the crew to lose area and begin to huddle together. I see the idealised round structure as this:
- uncryoing, taking a breather, getting to know the ship (5 minutes)
- disaster announcement
- preparatory phase (10 minutes. the ship remains relatively untouched, the crew leverages its departments to the best of its ability)
- disaster strikes
- waning phase (20-40 minutes, the crew slowly loses ground and people)
- round end

*Asteroid ring*

The asteroid ring gamemode is fairly simple to understand. You are in a decaying orbit, you will hit an asteroid ring. Your thrusters are dead and there is no escape other than an evacuation shuttle. The shuttle has been sent from a nearby station and will arrive in a while. The direction from which the ship will be hit will be stated at the beginning of the game, and over the course of the game parts the ship will be torn away in periodic bursts, advancing slowly along the direction vector.

The evac shuttle will arrive at the end of the ship opposite to the vector of destruction, in space, and require a spacewalk to get to.

*ADS battery*

The ADS battery will begin by sending out transmissions to the ship and then fire upon it. The crew will have to bring comms relays (mapped in every department) online to get a signal through to it. These relays will require random items procured from various departments (with fitting tooltips, though some creative liberties can be afforded) to get back online, which will provide a serious time sink. When the ADS battery fires, the crew gets a ten second warning, and then a sizeable part of the ship is destroyed. The battery should target areas near people or with people to increase the damage - both real and perceived. It should not gib people. If a relay computer is destroyed, the others will have to be overclocked to compensate, increasing their power draw and/or requiring more items. If enough relays are destroyed, the ship will have to be evacuated instead, with a 5 minute wait timer before the shuttle arrives. 

*Alien infestation*

A spawning pool of powerful HTN aliens (utilising our advanced HTN system) will be added to the ship. Its destruction should be incredibly difficult and practically speaking untenable in most rounds. The aliens will begin advancing through departments as their numbers periodically swell, prying airlocks and being moved by a master controller to positions near people. They should be both incredibly lethal and easy to kill with guns. The end game should see the spawnrate increase, with hordes chasing down people. The aliens should be able to eventually mass up and tear down bulkheads.

*Sun*

The crew is in the sphere of influence of the sun. The ship rapidly heats up. Machinery in a vacuum or superheated air is slowly destroyed. People in a vacuum die immediately, when suited up they gain about a minute until the heat reaches lethal levels. Chemicals like leporazine should be harder to procure in this gamemode. As the ship heats up, systems begin to fail. The crew will maintain the ship's temperature using the coolers from atmos, which will become insufficient as the heating rate increases and necessitate their pooling down the line. Solar flares ignite chemfires/atmos fires around the ship randomly. (prioritise areas around people, again)

**The ship itself**

The cargo hauler should be built to ensure redundancy. There should be multiple ways to pass between segments, including side paths, main paths and the maintenance air vent Z-level. Bulkheads should be present throughout the ship and be externally controllable with enough access - a department should only be able to control its own bulkheads and the bulkheads of maintenance tunnels around it, a specialised computer in the bridge should have access to the entire station. Each department should have an airlock.

*Security*

There should be a system of cameras, with each department having a power-hungry camera server varedited to take up all of its spare power. A more resilient system should be presented by a series of motion detectors, which will light up on a monitor when entities pass by. These detectors should operate even when power is out. Guns should be relegated to the armory roundstart, and security should have the ability to give out the blueprints for them for all station lathes in an emergency. 

*Power*

The powernet should be dual tiered - the HV main power network which is powered by an easy to set up, easy to sabotage centralised generator (a slightly modified AME will do), and the emergency power operated by backup generators with spare fuel caches. These caches should not last for long, necessitating scavenging and/or bringing in external supplies. Arc flashes should continue to be present. 

*Life support*

A way to increase the need for atmospheric scrubbing and control should be devised. (more oxygen consumption, etc.) Tanks should be made considerably smaller, with them lasting 5 minutes at the very maximum. Oxygen refills should be handled by departmental life support systems' oxygen refillers, which should be fairly slow. (half a minute to fill a tank) The centralised atmos department should be reworked to contain: coolers, (required for the sun gamemode. initially one will suffice, then they will have to be concentrated), air grenades for fixing leaks, portable scrubbers (only emptiable at atmos), an immobile canister for refilling oxygen tanks (should be pipeable to an oxygen dispensing point with enough effort) and a central heating-cooling system (capable of delivering shipwide cooling, requires cosmetic pipes to function, disabled in the sun gamemode).

### Requested changes

WIP