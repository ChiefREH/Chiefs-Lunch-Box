# ENEMIES

> **Design Notes:** I used Professor DM's conversion for HP and AC. The Damage I made up!
> 
> Enemy statistics are converted from their original stat blocks using the following formulas:
> 
> - **Hit Points (HP):** Round the listed HP up to the nearest 10, then divide by 10.
> - **Armor Class (AC):** Subtract 5 from the listed AC.
> - **Damage:** Based on the enemy's DND Proficiency Bonus (PB):
>     - PB 5 or lower: 1d6 damage.
>     - PB higher than 5: 2d6 damage.
> 
> **Combat Flow:** A simplified combat guide is included to help new DMs run encounters or support DM-less play.

## Enemy Reference Table


| ENEMIES 1-33                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | ENEMIES 34-66                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Assassin<br>Bandit<br>Bandit Captain<br>Berserker<br>Bugbear Stalker<br>Bugbear Warrior<br>Chimera<br>Cultist<br>Cultist Fanatic<br>Dragon (Ancient, Black)<br>Dragon (Wyrmling, Blue)<br>Dragon (Young, Green)<br>Dragon (Adult, Red)<br>Dragon (Ancient, White)<br>Druid<br>Elemental (Air)<br>Elemental (Earth)<br>Elemental (Fire)<br>Elemental (Water)<br>Gelatinous Cube<br>Giant (Cloud)<br>Giant (Fire)<br>Giant (Frost)<br>Giant (Hill)<br>Giant (Stone)<br>Giant (Storm)<br>Gnoll Warrior<br>Goblin Boss<br>Goblin Minion<br>Goblin Warrior<br>Harpy<br>Hell Hound<br>Hobgoblin Captain | Hobgoblin Warrior<br>Homunculus<br>Iron Construct<br>Kobold Warrior<br>Lich<br>Mage<br>Mage Fanatic<br>Mimic<br>Nightmare<br>Ogre<br>Owlbear<br>Pirate Captain<br>Pirate Crewman<br>Priest Acolyte<br>Priest Fanatic<br>Roc Bird<br>Rust Monster<br>Sea Hag<br>Shield Construct<br>Skeleton Warhorse<br>Skeleton Warrior<br>Specter<br>Spy<br>Succubus<br>Troll<br>Vampire Familiar<br>Vampire Master<br>Vampire Spawn<br>Werewolf<br>Wraith<br>Xorn<br>Zombie<br>Zombie Ogre |

## Enemy Index

### 1. Assassin

A patient killer who studies the battlefield before striking, the assassin prefers isolated or weakened targets and vanishes before retaliation.

**AC:** 11
**HP:** 10
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** Poison  
**Special Senses:** None
**Languages:** Thieves' Cant plus any two languages

Traits:
- **Deadly Strike:** Make a precise weapon attack against a vulnerable or distracted target, dealing extra damage.
- **Poisoned Blade:** Strike with a poisoned weapon; the target must resist the poison or suffer additional damage.
- **Vanish:** Move to cover or concealment without provoking attacks, preparing for another ambush.

Combat AI: 
- **Trigger:** Target isolated or unaware
- **Target:** Pre-chosen mark (weakest/high-value)
- **Method:** Stealth → surprise strike → poison → disengage
- **Duration:** Until target is dead or alarm is raised

### 2. Bandit

A hardened outlaw who fights for coin rather than glory, bandits swarm weaker foes and retreat when the battle turns against them.

**AC:** 7
**HP:** 2
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common

Traits:
- **Cutthroat Strike:** Make a melee weapon attack against a nearby foe.
- **Crossbow Shot:** Fire at a distant target, preferably one engaged with an ally.
- **Pack Tactics:** Move to flank an enemy and coordinate an attack with another bandit.

Combat AI: 
- **Trigger:** Outnumbering foes or easy loot
- **Target:** Weakest or richest-looking
- **Method:** Melee rush or ranged harassment
- **Duration:** Until half are down, then flee

### 3. Bandit Captain

A ruthless leader who keeps lesser criminals organized through intimidation and tactical commands.

**AC:** 10
**HP:** 6
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common

Traits:
- **Commanding Strike:** Attack a foe while directing an ally to attack the same target.
- **Riposte:** When an enemy misses a melee attack, immediately counterattack.
- **Rally the Gang:** Nearby bandits gain courage and reposition toward a chosen enemy.

Combat AI: 
- **Trigger:** Combat begins or threatened authority
- **Target:** Strongest opponent or leader
- **Method:** Multiattack, command allies
- **Duration:** Until losing advantage

### 4. Berserker

A ferocious warrior who abandons caution once blood is spilled, relying on overwhelming aggression.

**AC:** 8
**HP:** 7
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common

Traits:
- **Frenzied Axe:** Make a brutal melee attack with a heavy weapon.
- **Reckless Assault:** Attack with increased aggression, leaving the berserker easier to hit until its next turn.
- **Blood Rush:** Charge toward the nearest wounded enemy and attack.

Combat AI: 
- **Trigger:** Any provocation
- **Target:** Nearest enemy
- **Method:** Reckless melee assault
- **Duration:** Until dead or no enemies remain

### 5. Bugbear Stalker

A hulking ambusher with surprisingly graceful movements, the stalker waits patiently before delivering devastating blows from concealment.

**AC:** 10
**HP:** 7
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Common, Goblin

Traits:
- **Sneak Attack:** Strike from hiding for greatly increased damage.
- **Long-Limbed Grab:** Reach out with a weapon or claw and pull a target closer.
- **Shadow Retreat:** After attacking, slip into darkness, foliage, or cover.

Combat AI: 
- **Trigger:** Enemy unaware
- **Target:** Isolated prey
- **Method:** Ambush burst damage
- **Duration:** One kill attempt, then retreat

### 6. Bugbear Warrior

A massive goblinoid bruiser who uses reach and brute strength to dominate close quarters.

**AC:** 9
**HP:** 4
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Common, Goblin

Traits:
- **Heavy Club:** Swing a massive weapon at an enemy.
- **Sweeping Blow:** Strike multiple nearby enemies with one broad attack.
- **Brutal Shove:** Smash a foe backward or knock it prone.

Combat AI: 
- **Trigger:** Combat engagement
- **Target:** Closest enemy
- **Method:** Brutal melee strikes
- **Duration:** Until victory or leader falls

### 7. Chimera

A grotesque fusion of lion, goat, and dragon that attacks unpredictably from three different angles.

**AC:** 9
**HP:** 12
**DMG:** 1d6
**Speed:** 30 ft.; Fly 60 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Draconic

Traits:
- **Triple Assault:** Bite, gore, and claw in a vicious sequence.
- **Fire Breath:** The dragon head exhales a cone of flame.
- **Savage Charge:** Rush toward a target and attack with horns and claws.

Combat AI: 
- **Trigger:** Hunger or territory intrusion
- **Target:** Largest threat
- **Method:** Multi-head attacks, breath weapon
- **Duration:** Until prey is dead or wounded

### 8. Cultist

A fanatical devotee willing to kill and die for a dark faith or forbidden master.

**AC:** 7
**HP:** 1
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common

Traits:
- **Ritual Blade:** Make a melee attack with a sacrificial weapon.
- **Dark Prayer:** Call upon a sinister power to bolster an ally or weaken an enemy.
- **Fanatical Advance:** Rush toward a chosen enemy without regard for personal safety.

Combat AI: 
- **Trigger:** Command or defense of cult
- **Target:** Nearest enemy
- **Method:** Simple melee swarms
- **Duration:** Until morale breaks

### 9. Cultist Fanatic

A dangerous zealot who channels forbidden magic and considers death an acceptable price for victory.

**AC:** 8
**HP:** 5
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common

Traits:
- **Dark Bolt:** Hurl a blast of sinister magical energy.
- **Commanding Prayer:** Empower a nearby cultist to strike immediately.
- **Sacrificial Fury:** Gain increased offensive power while wounded.

Combat AI: 
- **Trigger:** Religious fervor or threat
- **Target:** Divine enemies
- **Method:** Spells + melee
- **Duration:** Until death

### 10. Dragon — Ancient Black

An enormous swamp-dwelling tyrant whose acidic breath and cunning make it a nightmare among ruins and fetid wetlands.

**AC:** 14
**HP:** 20
**DMG:** 2d6
**Speed:** 40 ft.; Fly 80 ft.; Swim 40 ft.  
**Immunities:** Acid  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Blindsight 60 ft.; Darkvision 120 ft.
**Languages:** Common, Draconic

Traits:
- **Acid Breath:** Exhale a devastating line of corrosive acid.
- **Claw and Bite:** Tear into a nearby creature with claws and jaws.
- **Wing Buffet:** Beat enormous wings, damaging and potentially knocking back nearby creatures.

Combat AI: 
- **Trigger:** Territory intrusion
- **Target:** Clustered enemies
- **Method:** Acid breath, flyby attacks
- **Duration:** Until bored or threatened

### 11. Dragon — Wyrmling Blue

A young desert dragon with crackling lightning beneath its scales, already eager to establish its territory.

**AC:** 12
**HP:** 7
**DMG:** 1d6
**Speed:** 30 ft.; Burrow 15 ft.; Fly 60 ft.  
**Immunities:** Lightning  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Blindsight 10 ft.; Darkvision 60 ft.
**Languages:** Draconic

Traits:
- **Lightning Breath:** Blast enemies with a line of electrical energy.
- **Bite:** Snap at a nearby target with charged jaws.
- **Burrowing Lunge:** Dive into loose earth and emerge near an unsuspecting enemy.

Combat AI: 
- **Trigger:** Threat or curiosity
- **Target:** Closest
- **Method:** Lightning breath, skirmish
- **Duration:** Short bursts

### 12. Dragon — Young Green

A cunning forest predator who prefers manipulation and ambushes over straightforward combat.

**AC:** 13
**HP:** 14
**DMG:** 1d6
**Speed:** 40 ft.; Fly 80 ft.; Swim 40 ft.  
**Immunities:** Poison  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Blindsight 30 ft.; Darkvision 120 ft.
**Languages:** Common, Draconic

Traits:
- **Poison Breath:** Exhale a cloud of toxic vapor.
- **Bite and Claw:** Tear into an adjacent enemy.
- **Venomous Feint:** Fake an attack, forcing an enemy to expose itself before striking.

Combat AI: 
- **Trigger:** Manipulation or ambush setup
- **Target:** Weak-willed foes
- **Method:** Poison breath, deception
- **Duration:** Until advantage lost

### 13. Dragon — Adult Red

A colossal embodiment of fire and arrogance, the red dragon dominates its lair through terror and overwhelming force.

**AC:** 14
**HP:** 26
**DMG:** 2d6
**Speed:** 40 ft.; Climb 40 ft.; Fly 80 ft.  
**Immunities:** Fire  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Blindsight 60 ft.; Darkvision 120 ft.
**Languages:** Common, Draconic

Traits:
- **Fire Breath:** Unleash a devastating cone of flame.
- **Frightful Roar:** Terrify nearby creatures with a thunderous roar.
- **Claw, Claw, Bite:** Launch a savage sequence of natural attacks against one or more foes.

Combat AI: 
- **Trigger:** Rage or greed threat
- **Target:** Strongest enemy
- **Method:** Fire breath, aggressive melee
- **Duration:** Until dominance established

### 14. Dragon — Ancient White

A primordial hunter of frozen wastes, the ancient white dragon relies on brutal strength, ice, and ambush.

**AC:** 15
**HP:** 34
**DMG:** 2d6
**Speed:** 40 ft.; Burrow 40 ft.; Fly 80 ft.; Swim 40 ft.  
**Immunities:** Cold  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Blindsight 60 ft.; Darkvision 120 ft.
**Languages:** Common, Draconic

Traits:
- **Frost Breath:** Exhale a devastating cone of freezing energy.
- **Ice Bite:** Bite a target and coat the wound in supernatural frost.
- **Wing Sweep:** Strike nearby creatures with its wings and force them across the ice.

Combat AI: 
- **Trigger:** Hunger
- **Target:** Nearest prey
- **Method:** Cold breath, relentless pursuit
- **Duration:** Until prey escapes or dies

### 15. Dark Druid

A guardian of nature who fights with primal magic, animal forms, and control of the battlefield.

**AC:** 8
**HP:** 5
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Druidic plus two languages

Traits:
- **Entangling Vines:** Cause roots and plants to restrain nearby enemies.
- **Flame Strike:** Hurl a burst of natural fire at a target.
- **Wild Shape:** Transform into a beast suited to the current battlefield.

Combat AI: 
- **Trigger:** Nature threatened
- **Target:** Civilization-aligned foes
- **Method:** Control spells, wild shape
- **Duration:** Until enemies retreat

### 16. Elemental — Air

A living whirlwind that darts across the battlefield, scattering enemies and striking with invisible force.

**AC:** 10
**HP:** 10
**DMG:** 1d6
**Speed:** 0 ft.; Fly 90 ft. (hover)  
**Immunities:** Lightning, Poison; Exhaustion, Grappled, Paralyzed, Petrified, Poisoned, Prone, Restrained, Unconscious  
**Weaknesses:** None  
**Resistances:** Bludgeoning, Piercing, Slashing from nonmagical attacks; Thunder  
**Special Senses:** Darkvision 60 ft.
**Languages:** Auran

Traits:
- **Whirlwind:** Sweep creatures into a violent vortex.
- **Gust Strike:** Blast a target with compressed air.
- **Cyclone Dash:** Move rapidly across the battlefield without provoking ordinary attacks.

Combat AI: 
- **Trigger:** Disturbance
- **Target:** Random/nearest
- **Method:** Hit-and-run, whirlwind
- **Duration:** Until dissipated

### 17. Elemental — Earth

A hulking mass of stone that advances relentlessly and smashes anything in its path.

**AC:** 12
**HP:** 15
**DMG:** 1d6
**Speed:** 30 ft.; Burrow 30 ft.  
**Immunities:** Poison; Exhaustion, Paralyzed, Petrified, Poisoned, Unconscious  
**Weaknesses:** None  
**Resistances:** Bludgeoning, Piercing, Slashing from nonmagical attacks; Thunder  
**Special Senses:** Darkvision 60 ft.; Tremorsense 60 ft.
**Languages:** Terran

Traits:
- **Stone Fist:** Pound a target with an enormous rocky limb.
- **Earth Shatter:** Slam the ground, damaging and destabilizing nearby creatures.
- **Burrow:** Sink into the earth and emerge elsewhere.

Combat AI: 
- **Trigger:** Intrusion
- **Target:** Grounded enemies
- **Method:** Slow crushing melee
- **Duration:** Until destroyed

### 18. Elemental — Fire

A living inferno that spreads flames wherever it goes and burns creatures simply by approaching them.

**AC:** 8
**HP:** 10
**DMG:** 1d6
**Speed:** 50 ft.  
**Immunities:** Fire, Poison; Exhaustion, Grappled, Paralyzed, Petrified, Poisoned, Prone, Restrained, Unconscious  
**Weaknesses:** None  
**Resistances:** Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 60 ft.
**Languages:** Ignan

Traits:
- **Flame Touch:** Strike with burning limbs.
- **Fire Burst:** Explode outward in a wave of flame.
- **Blazing Charge:** Rush through enemies, leaving burning ground behind.

Combat AI: 
- **Trigger:** Flammable presence
- **Target:** Closest
- **Method:** Ignite and spread
- **Duration:** Until nothing burns

### 19. Elemental — Water

A towering wave given a vaguely humanoid form, constantly flowing around attacks and crushing foes beneath its mass.

**AC:** 9
**HP:** 12
**DMG:** 1d6
**Speed:** 30 ft.; Swim 90 ft.  
**Immunities:** Poison; Exhaustion, Grappled, Paralyzed, Petrified, Poisoned, Prone, Restrained, Unconscious  
**Weaknesses:** None  
**Resistances:** Acid; Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 60 ft.
**Languages:** Aquan

Traits:
- **Crushing Slam:** Strike with a massive watery limb.
- **Engulf:** Surround a creature and drag it into the elemental's body.
- **Tidal Surge:** Rush forward as a wave, pushing creatures aside.

Combat AI: 
- **Trigger:** Movement in territory
- **Target:** Nearest
- **Method:** Engulf/drown
- **Duration:** Until threat ends

### 20. Gelatinous Cube

A nearly invisible cube of living ooze that slowly glides through corridors, engulfing creatures and dissolving organic matter.

**AC:** 1
**HP:** 7
**DMG:** 1d6
**Speed:** 15 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Blindsight 60 ft.
**Languages:** None

Traits:
- **Engulf:** Move over a creature and trap it inside the cube.
- **Acidic Pseudopod:** Strike with corrosive slime.
- **Transparent Advance:** Glide forward while remaining difficult to detect.

Combat AI: 
- **Trigger:** Movement nearby
- **Target:** Any creature
- **Method:** Engulf
- **Duration:** Until digested or destroyed

### 21. Giant — Cloud

A proud giant who commands the skies from floating strongholds and fights with enormous weapons and storm magic.

**AC:** 9
**HP:** 21
**DMG:** 1d6
**Speed:** 40 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common, Giant

Traits:
- **Greatsword Strike:** Swing a colossal blade at an enemy.
- **Lightning Bolt:** Hurl a concentrated blast of lightning.
- **Cloud Step:** Vanish into mist and reappear at a nearby elevated position.

Combat AI:
- **Trigger:** Threat or hunger
- **Target:** Largest threat
- **Method:** Heavy melee, thrown objects
- **Duration:** Until bored or wounded

### 22. Giant — Fire

A disciplined giant warrior who forges weapons in volcanic furnaces and treats battle like smithing.

**AC:** 13
**HP:** 17
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** Fire  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Giant

Traits:
- **Greatsword Smash:** Bring a massive sword down on a target.
- **Flaming Boulder:** Hurl a burning stone.
- **Forge Heat:** Superheat its weapon and make its next attack burn intensely.

Combat AI:
- **Trigger:** Threat or hunger
- **Target:** Largest threat
- **Method:** Heavy melee, thrown objects
- **Duration:** Until bored or wounded

### 23. Giant — Frost

A brutal hunter of frozen wastes who uses enormous weapons and chunks of ice as ammunition.

**AC:** 10
**HP:** 15
**DMG:** 1d6
**Speed:** 40 ft.  
**Immunities:** Cold  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Giant

Traits:
- **Greataxe Strike:** Cleave into a nearby enemy.
- **Ice Boulder:** Throw a massive chunk of ice.
- **Freezing Roar:** Release a blast of freezing breath and intimidation.

Combat AI:
- **Trigger:** Threat or hunger
- **Target:** Largest threat
- **Method:** Heavy melee, thrown objects
- **Duration:** Until bored or wounded

### 24. Giant — Hill

A massive, dim-witted brute who relies on overwhelming strength and improvised projectiles.

**AC:** 8
**HP:** 11
**DMG:** 1d6
**Speed:** 40 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Giant

Traits:
- **Greatclub Smash:** Strike with a huge club.
- **Boulder Toss:** Hurl a large rock at a distant target.
- **Overrun:** Charge through smaller creatures and knock them aside.

Combat AI: 
- **Trigger:** Threat or hunger
- **Target:** Largest threat
- **Method:** Heavy melee, thrown objects
- **Duration:** Until bored or wounded

### 25. Giant — Stone

A powerful giant who manipulates stone and fights with patient, calculated strength.

**AC:** 12
**HP:** 13
**DMG:** 1d6
**Speed:** 40 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft. 
**Languages:** Giant

Traits:
- **Greatsword Strike:** Attack with a massive stone-forged blade.
- **Rock Throw:** Hurl a boulder at range.
- **Stone Curse:** Warp nearby stone to hinder or trap an enemy.

Combat AI: 
- **Trigger:** Threat or hunger
- **Target:** Largest threat
- **Method:** Heavy melee, thrown objects
- **Duration:** Until bored or wounded

### 26. Giant — Storm

A towering ruler of sea and sky whose mastery of lightning makes every battlefield dangerous.

**AC:** 11
**HP:** 24
**DMG:** 1d6
**Speed:** 50 ft.; Swim 50 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** Cold  
**Special Senses:** Truesight 60 ft.
**Languages:** Common, Giant

Traits:
- **Lightning Strike:** Blast a target with lightning.
- **Thunderous Blow:** Strike with a weapon while unleashing concussive thunder.
- **Storm Call:** Summon a violent burst of wind, rain, or lightning around the battlefield.

Combat AI: 
- **Trigger:** Threat or hunger
- **Target:** Largest threat
- **Method:** Heavy melee, thrown objects
- **Duration:** Until bored or wounded

### 27. Gnoll Warrior

A savage hyena-headed hunter who fights with reckless ferocity and becomes more dangerous when surrounded by bloodshed.

**AC:** 10
**HP:** 3
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Gnoll

Traits:
- **Spear Strike:** Jab a nearby enemy with a spear.
- **Goblin Archery:** Fire an arrow at a distant enemy with a shortbow. Prefers targets that are difficult to reach in melee.
- **Rampaging Charge:** Rush toward the nearest wounded enemy and attack with increased ferocity.

Combat AI:

- **Trigger:** Blood scent or enemy spotted.
- **Target:** Weakest visible enemy.
- **Method:** Ranged archery, followed by aggressive melee.
- **Duration:** Until no prey remains.

### 28. Goblin Boss

A cowardly but cunning goblin leader who relies on minions, dirty tricks, and sudden repositioning.

**AC:** 12
**HP:** 3
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Common, Goblin

Traits:
- **Boss's Blade:** Make a quick melee attack.
- **Redirect Attack:** Force a nearby goblin ally to become the target of an incoming attack.
- **Coward's Command:** Order an ally to attack while the boss moves toward safety.

Combat AI: 
- **Trigger:** Combat
- **Target:** Threats to self
- **Method:** Command, reposition
- **Duration:** Until losing

### 29. Goblin Minion

A small, expendable goblin that survives by swarming enemies and striking when opponents are distracted.

**AC:** 7
**HP:** 1
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Common, Goblin

Traits:
- **Rusty Blade:** Make a quick melee attack.
- **Sneaky Stab:** Attack a creature already threatened by another goblin.
- **Scurry:** Move quickly behind an ally, obstacle, or piece of cover.

Combat AI: 
- **Trigger:** Orders
- **Target:** Nearest
- **Method:** Hit-and-run
- **Duration:** Short bursts

### 30. Goblin Warrior

A nimble raider who favors ambushes, ranged harassment, and fighting from advantageous positions.

**AC:** 10
**HP:** 2
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Common, Goblin

Traits:
- **Scimitar Slash:** Make a fast melee attack.
- **Shortbow Shot:** Fire at a distant enemy.
- **Nimble Escape:** Disengage or hide as the goblin darts behind cover.

Combat AI: 
- **Trigger:** Opportunity
- **Target:** Isolated enemies
- **Method:** Pack tactics
- **Duration:** Until advantage lost

### 31. Harpy

A cruel winged predator whose enchanting song lures victims toward deadly cliffs and ambushes.

**AC:** 6
**HP:** 4
**DMG:** 1d6
**Speed:** 20 ft.; Fly 40 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common

Traits:
- **Captivating Song:** Sing a supernatural melody that charms or distracts creatures.
- **Talon Strike:** Dive at a target and rake it with claws.
- **Cliffside Dive:** Carry or shove a weakened target toward a dangerous drop.

Combat AI: 
- **Trigger:** Prey spotted
- **Target:** Weak-willed
- **Method:** Luring song → ambush
- **Duration:** Until fed

### 32. Hell Hound

A fiendish hunting beast wreathed in flame, trained to pursue prey relentlessly.

**AC:** 10
**HP:** 6
**DMG:** 1d6
**Speed:** 50 ft.  
**Immunities:** Fire  
**Weaknesses:** None  
**Resistances:** Cold; Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 60 ft.
**Languages:** Understands Infernal but cannot speak

Traits:
- **Fire Breath:** Exhale a cone of hellish fire.
- **Fiendish Bite:** Bite with flaming jaws.
- **Hunter's Pounce:** Leap onto a wounded or fleeing target.

Combat AI: 
- **Trigger:** Scent of prey
- **Target:** Closest
- **Method:** Fire breath + bite
- **Duration:** Until prey dies

### 33. Hobgoblin Captain

A disciplined military commander who turns individual warriors into a coordinated fighting force.

**AC:** 12
**HP:** 6
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Common, Goblin

Traits:
- **Longsword Assault:** Make a powerful melee attack.
- **Commanding Order:** Direct an ally to move or attack immediately.
- **Martial Advantage:** Attack a target threatened by an ally for increased damage.

Combat AI: 
- **Trigger:** Battle engagement
- **Target:** Tactical threats
- **Method:** Organized strikes
- **Duration:** Until strategy fails

### 34. Hobgoblin Warrior

A disciplined soldier trained to fight in formation and exploit openings created by companions.

**AC:** 13
**HP:** 2
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Common, Goblin

Traits:
- **Martial Strike:** Make a weapon attack against a nearby enemy.
- **Shield Bash:** Strike with a shield and attempt to stagger or knock down a foe.
- **Formation Advance:** Move alongside an ally, maintaining a defensive battle line.

Combat AI: 
- **Trigger:** Orders
- **Target:** Assigned
- **Method:** Formation fighting
- **Duration:** Until ordered to stop

### 35. Homunculus

A tiny artificial servant that obeys its creator without hesitation, darting around the battlefield to deliver venomous attacks.

**AC:** 8
**HP:** 1
**DMG:** 1d6
**Speed:** 20 ft.; Fly 40 ft.  
**Immunities:** Poison; Charmed, Poisoned  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Understands the languages of its creator

Traits:
- **Bite:** Snap at a nearby creature.
- **Venom Spit:** Spit a poisonous substance at a distant target.
- **Guardian's Interpose:** Move between its master and an incoming attacker.

Combat AI: 
- **Trigger:** Master’s command
- **Target:** Assigned
- **Method:** Harassment
- **Duration:** Until recalled

### 36. Iron Construct

A heavily armored artificial warrior built to obey commands and withstand tremendous punishment.

**AC:** 15
**HP:** 26
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** Poison; Charmed, Exhaustion, Frightened, Paralyzed, Petrified, Poisoned  
**Weaknesses:** None  
**Resistances:** Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 60 ft.
**Languages:** Understands Common but cannot speak

Traits:
- **Iron Fist:** Strike with a massive metal fist.
- **Magnetic Slam:** Pull nearby metal objects or creatures closer before striking.
- **Overdrive:** Temporarily increase speed and power at the cost of defensive stability.

Combat AI: 
- **Trigger:** Activation condition
- **Target:** All intruders
- **Method:** Direct assault
- **Duration:** Until destroyed

### 37. Kobold Warrior

A nervous but clever reptilian fighter who relies on numbers, traps, and attacks against distracted opponents.

**AC:** 9
**HP:** 1
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Common, Draconic

Traits:
- **Spear Thrust:** Make a melee spear attack.
- **Sling Stone:** Attack a distant target with a sling.
- **Cower and Dart:** Retreat behind cover, preferably while drawing an enemy toward an ambush.

Combat AI: 
- **Trigger:** Trap sprung
- **Target:** Trapped enemies
- **Method:** Pack + traps
- **Duration:** Until advantage gone

### 38. Lich

An ancient undead spellcaster who treats mortal lives as expendable pieces in an endless magical game.

**AC:** 15
**HP:** 32
**DMG:** 2d6
**Speed:** 30 ft.  
**Immunities:** Poison; Charmed, Exhaustion, Frightened, Paralyzed, Poisoned  
**Weaknesses:** None  
**Resistances:** Cold, Lightning, Necrotic  
**Special Senses:** Truesight 120 ft.
**Languages:** Common plus up to four other languages

Traits:
- **Necrotic Bolt:** Launch destructive necrotic energy.
- **Paralyzing Spell:** Attempt to freeze a creature in place with necromantic magic.
- **Soul Reaping:** Drain vitality from a weakened creature to empower the lich.

Combat AI: 
- **Trigger:** Threat to phylactery
- **Target:** Strongest foe
- **Method:** High-level spells
- **Duration:** Until retreat or victory

### 39. Mage

A versatile arcane spellcaster who controls the battlefield through carefully chosen magical attacks.

**AC:** 10
**HP:** 9
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Four languages

Traits:
- **Arcane Bolt:** Fire a concentrated blast of magical energy.
- **Flame Burst:** Explode an area with fire.
- **Teleport:** Instantly reposition to a safer or more advantageous location.

Combat AI: 
- **Trigger:** Combat
- **Target:** Biggest threat
- **Method:** Control + damage spells
- **Duration:** Until spell resources low

### 40. Mage (Archmage)

A dangerous spellcaster whose obsession with a magical or religious cause makes them reckless and destructive.

**AC:** 12
**HP:** 18
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common plus two additional languages

Traits:
- **Arcane Blast:** Launch a powerful damaging spell.
- **Binding Spell:** Attempt to restrain or immobilize an enemy with magic.
- **Fanatical Surge:** Sacrifice defensive safety to empower the next spell.

Combat AI: 
- **Trigger:** Ideological threat
- **Target:** Opponents
- **Method:** Aggressive spellcasting
- **Duration:** Until death

### 41. Mimic

A predatory shapeshifter that disguises itself as ordinary furniture or objects until prey comes within reach.

**AC:** 7
**HP:** 6
**DMG:** 1d6
**Speed:** 15 ft.; Climb 15 ft.  
**Immunities:** Acid; Prone  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** None

Traits:
- **Pseudopod:** Lash out with a sticky limb.
- **Adhesive Grab:** Stick to a creature and hinder its movement.
- **False Object:** Momentarily reshape itself to confuse enemies and reposition.

Combat AI: 
- **Trigger:** Prey touches it
- **Target:** That creature
- **Method:** Grapple + bite
- **Duration:** Until consumed

### 42. Nightmare

A terrifying undead-like steed from infernal realms, its flaming hooves and smoky body make it ideal for demonic riders.

**AC:** 8
**HP:** 7
**DMG:** 1d6
**Speed:** 60 ft.; Fly 90 ft.  
**Immunities:** Fire  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Understands Common, Infernal, and Abyssal but cannot speak

Traits:
- **Flaming Hooves:** Strike a nearby creature with burning hooves.
- **Hellish Charge:** Charge through enemies, leaving a trail of fire.
- **Smoke Step:** Disappear into supernatural smoke and reappear nearby.

Combat AI: 
- **Trigger:** Summoned or threatened
- **Target:** Rider’s enemy
- **Method:** Fire movement attacks
- **Duration:** Until dismissed

### 43. Ogre

A huge, hungry brute that relies on simple tactics, massive weapons, and overwhelming strength.

**AC:** 6
**HP:** 7
**DMG:** 1d6
**Speed:** 40 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Common, Giant

Traits:
- **Greatclub Smash:** Bring a massive club down on a foe.
- **Javelin Throw:** Hurl a large javelin at range.
- **Bull Rush:** Charge forward and knock enemies aside.

Combat AI: 
- **Trigger:** Hunger or anger
- **Target:** Nearest
- **Method:** Club smash
- **Duration:** Until bored or dead

### 44. Owlbear

A massive hybrid predator that combines the ferocity of a bear with the hunting instincts of an owl.

**AC:** 8
**HP:** 6
**DMG:** 1d6
**Speed:** 40 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** None

Traits:
- **Beak and Claw:** Tear into a creature with beak and talons.
- **Mauling Rush:** Charge and make a devastating claw attack.
- **Raking Wings:** Beat its wings and rake nearby enemies.

Combat AI: 
- **Trigger:** Territory intrusion
- **Target:** Nearest
- **Method:** Frenzied claws/beak
- **Duration:** Until threat gone

### 45. Pirate Captain

A charismatic and dangerous sea-raider who combines swordplay with shouted orders and dirty tricks.

**AC:** 12
**HP:** 9
**DMG:** 1d6
**Speed:** 30 ft.; Swim 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common plus one additional language

Traits:
- **Cutlass Flurry:** Make a rapid melee attack.
- **Pistol Shot:** Fire a firearm at a distant target.
- **Captain's Command:** Direct a crew member to move, attack, or protect an ally.

Combat AI: 
- **Trigger:** Battle
- **Target:** Enemy leader
- **Method:** Command + melee
- **Duration:** Until losing

### 46. Pirate Crewman

A rough sailor accustomed to fighting on unstable decks, using improvised weapons and teamwork.

**AC:** 9
**HP:** 4
**DMG:** 1d6
**Speed:** 30 ft.; Swim 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common

Traits:
- **Cutlass Strike:** Attack with a cutlass or similar weapon.
- **Boarding Hook:** Hook and pull a creature toward the pirate.
- **Dirty Trick:** Throw sand, kick an ankle, or otherwise hinder an opponent.

Combat AI: 
- **Trigger:** Orders
- **Target:** Nearest
- **Method:** Swarm tactics
- **Duration:** Until retreat called

### 47. Priest Acolyte

A devoted novice who combines simple divine magic with defensive support.

**AC:** 8
**HP:** 2
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common plus one additional language

Traits:
- **Sacred Strike:** Make a weapon attack empowered by faith.
- **Healing Prayer:** Restore a small amount of vitality to an ally.
- **Blessing:** Bolster an ally's next attack or defensive effort.

Combat AI: 
- **Trigger:** Threat
- **Target:** Allies (support)
- **Method:** Healing/support
- **Duration:** Until safe

### 48. Priest Fanatic

A zealous religious combatant who uses divine magic aggressively and refuses to retreat.

**AC:** 8
**HP:** 4
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common plus two additional languages

Traits:
- **Radiant Bolt:** Launch a burst of divine energy.
- **Flame of Faith:** Strike an enemy with searing holy power.
- **Zealous Rebuke:** Punish a creature that harms the fanatic or an ally.

Combat AI: 
- **Trigger:** Religious zeal
- **Target:** Enemies
- **Method:** Offensive + support magic
- **Duration:** Until death

### 49. Roc Bird

A gigantic predatory bird capable of carrying enormous creatures into the sky before dropping them.

**AC:** 10
**HP:** 25
**DMG:** 1d6
**Speed:** 20 ft.; Fly 120 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** None

Traits:
- **Talon Grab:** Seize a creature in its talons.
- **Sky Dive:** Plummet toward a target and strike with tremendous force.
- **Wing Gust:** Beat its wings to knock creatures backward.

Combat AI: 
- **Trigger:** Hunger
- **Target:** Large prey
- **Method:** Grab and drop
- **Duration:** Single attack cycle

### 50. Rust Monster

A strange insectoid creature that feeds on metal and instinctively destroys weapons and armor.

**AC:** 9
**HP:** 4
**DMG:** 1d6
**Speed:** 40 ft.; Climb 40 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.; Tremorsense 30 ft.
**Languages:** None

Traits:
- **Antenna Touch:** Corrode a metal weapon or object.
- **Bite:** Snap at an organic target when metal is unavailable.
- **Metal Scent:** Rush toward the strongest concentration of metal on the battlefield.

Combat AI: 
- **Trigger:** Metal detected
- **Target:** Metal gear
- **Method:** Corrode
- **Duration:** Until metal gone

### 51. Sea Hag

A hideous aquatic witch who uses fear, deception, and supernatural curses to torment victims.

**AC:** 9
**HP:** 6
**DMG:** 1d6
**Speed:** 30 ft.; Swim 40 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Aquan, Common, Giant

Traits:
- **Claw:** Strike with filthy, supernatural talons.
- **Horrific Visage:** Reveal her true appearance, terrifying nearby creatures.
- **Death Glare:** Fix a victim with a murderous stare that can leave it incapacitated or dying.

Combat AI: 
- **Trigger:** Malice or deception
- **Target:** Weak-minded
- **Method:** Fear + claws
- **Duration:** Until victim broken

### 52. Shield Construct

A magical guardian designed to protect an important creature, object, or location.

**AC:** 12
**HP:** 15
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** Poison; Charmed, Exhaustion, Frightened, Paralyzed, Petrified, Poisoned  
**Weaknesses:** None  
**Resistances:** Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 60 ft.
**Languages:** Understands its creator's languages but cannot speak

Traits:
- **Shield Bash:** Strike an enemy with its reinforced shield.
- **Protective Interpose:** Move between an ally and an incoming attack.
- **Lockdown:** Brace in place, making it difficult for enemies to pass.

Combat AI: 
- **Trigger:** Guard condition
- **Target:** Intruders
- **Method:** Defensive strikes
- **Duration:** Until deactivated

### 53. Skeleton Warhorse

An undead mount with glowing eyes and bone hooves that gallops without fatigue.

**AC:** 8
**HP:** 3
**DMG:** 1d6
**Speed:** 60 ft.  
**Immunities:** Poison; Exhaustion, Frightened, Poisoned  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** None

Traits:
- **Bone Hooves:** Strike a nearby creature with its hooves.
- **Death Charge:** Charge at a target with unnatural speed.
- **Skeletal Rear:** Rear up and strike multiple nearby foes.

Combat AI: 
- **Trigger:** Command
- **Target:** Assigned
- **Method:** Charge
- **Duration:** Until destroyed

### 54. Skeleton Warrior

An animated warrior that follows orders without fear, pain, or hesitation.

**AC:** 9
**HP:** 2
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** Poison; Exhaustion, Frightened, Poisoned  
**Weaknesses:** Bludgeoning damage is especially effective against its bones.  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Understands the languages it knew in life but cannot speak

Traits:
- **Rusty Sword:** Make a melee weapon attack.
- **Bone Shield:** Brace defensively, reducing incoming attacks.
- **Undead Advance:** March steadily toward the nearest living enemy.

Combat AI: 
- **Trigger:** Command
- **Target:** Nearest
- **Method:** Basic attacks
- **Duration:** Until destroyed

### 55. Specter

A translucent undead spirit that drifts through walls and feeds on the life energy of the living.

**AC:** 7
**HP:** 3
**DMG:** 1d6
**Speed:** 0 ft.; Fly 50 ft. (hover)  
**Immunities:** Necrotic, Poison; Charmed, Exhaustion, Grappled, Paralyzed, Petrified, Poisoned, Prone, Restrained, Unconscious  
**Weaknesses:** None  
**Resistances:** Acid, Cold, Fire, Lightning, Thunder; Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 60 ft.
**Languages:** Understands the languages it knew in life but cannot speak

Traits:
- **Life Drain:** Touch a creature and drain its vitality.
- **Incorporeal Move:** Pass through solid objects.
- **Haunting Wail:** Emit a chilling cry that frightens nearby creatures.

Combat AI: 
- **Trigger:** Life nearby
- **Target:** Living creatures
- **Method:** Life drain
- **Duration:** Until dispersed

### 56. Spy

A covert operative who fights only when necessary, using disguises, poison, and precise strikes.

**AC:** 7
**HP:** 3
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** None
**Languages:** Common plus two additional languages

Traits:
- **Sneaky Strike:** Attack a distracted or isolated enemy for extra damage.
- **Poison Dart:** Fire a concealed poisoned projectile.
- **Disengage and Hide:** Withdraw from melee and disappear into cover.

Combat AI: 
- **Trigger:** Exposure
- **Target:** Key witness
- **Method:** Precise strikes
- **Duration:** Until escape possible

### 57. Succubus

A seductive fiend who manipulates desire and trust before draining the life from her victims.

**AC:** 10
**HP:** 8
**DMG:** 1d6
**Speed:** 30 ft.; Fly 60 ft.  
**Immunities:** Fire, Poison; Poisoned  
**Weaknesses:** None  
**Resistances:** Cold, Lightning, Necrotic, Psychic; Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 60 ft.
**Languages:** Abyssal, Common, Infernal; Telepathy 60 ft.

Traits:
- **Claw:** Strike with fiendish claws.
- **Charm:** Enchant a creature into regarding the succubus as a trusted ally.
- **Life Drain:** Kiss or touch a vulnerable target and drain its vitality.

Combat AI: 
- **Trigger:** Opportunity to charm
- **Target:** Charisma-weak
- **Method:** Charm → drain
- **Duration:** Until target exhausted

### 58. Troll

A towering regenerative monster that tears enemies apart with claws and teeth and rapidly heals most injuries.

**AC:** 10
**HP:** 10
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** Fire, Acid — prevents or suppresses its regeneration  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Giant

Traits:
- **Claw Flurry:** Make two savage claw attacks.
- **Bite:** Sink powerful teeth into a nearby creature.
- **Regenerative Lunge:** Ignore minor wounds and charge toward the nearest living target.

Combat AI: 
- **Trigger:** Hunger
- **Target:** Nearest
- **Method:** Regenerating melee
- **Duration:** Until burned or dead

### 59. Vampire Familiar

A supernatural servant that scouts for its master and harasses enemies with unnatural speed.

**AC:** 10
**HP:** 7
**DMG:** 1d6
**Speed:** 30 ft.; Fly 40 ft.  
**Immunities:** Poison; Charmed, Frightened, Poisoned  
**Weaknesses:** Radiant damage; sunlight  
**Resistances:** Necrotic; Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 60 ft.
**Languages:** Understands its master's languages

Traits:
- **Blood Bite:** Bite a nearby creature and feed on its blood.
- **Bat Swarm:** Briefly transform into or summon a swarm of bats to obscure the battlefield.
- **Master's Retreat:** Flee toward its vampire master, carrying information or drawing pursuit.

Combat AI: 
- **Trigger:** Master’s command
- **Target:** Assigned
- **Method:** Harass
- **Duration:** Short

### 60. Vampire Master

An ancient predator who combines supernatural speed, charm, blood magic, and ruthless melee skill.

**AC:** 11
**HP:** 20
**DMG:** 1d6
**Speed:** 30 ft.; Climb 30 ft.  
**Immunities:** Poison; Charmed, Exhaustion, Frightened  
**Weaknesses:** Radiant damage; sunlight  
**Resistances:** Necrotic; Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 120 ft.
**Languages:** Common plus two additional languages

Traits:
- **Blood Drain:** Bite a restrained or grappled target and drain its life force.
- **Charm of the Night:** Enchant a creature into becoming a willing servant.
- **Misty Escape:** Transform into supernatural mist when badly wounded and retreat.

Combat AI: 
- **Trigger:** Threat or opportunity
- **Target:** Strongest or useful victim
- **Method:** Charm, drain, escape
- **Duration:** Until advantage lost

### 61. Vampire Spawn

A newly risen vampire driven by hunger, violence, and an instinctive desire to serve its master.

**AC:** 11
**HP:** 10
**DMG:** 1d6
**Speed:** 30 ft.; Climb 30 ft.  
**Immunities:** Poison; Charmed, Exhaustion, Frightened  
**Weaknesses:** Radiant damage; sunlight  
**Resistances:** Necrotic; Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 60 ft.
**Languages:** Common

Traits:
- **Claw:** Slash with supernatural claws.
- **Blood Bite:** Bite a grappled or weakened victim.
- **Wall Crawl:** Move across walls or ceilings to reach an isolated target.

Combat AI: 
- **Trigger:** Hunger
- **Target:** Nearest
- **Method:** Aggressive drain
- **Duration:** Until fed

### 62. Werewolf

A cursed hunter who combines human cunning with lupine senses and savage strength.

**AC:** 10
**HP:** 8
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** None  
**Weaknesses:** Silver weapons  
**Resistances:** Bludgeoning, Piercing, Slashing from nonmagical attacks that aren't silvered  
**Special Senses:** Darkvision 60 ft.
**Languages:** Common

Traits:
- **Claw:** Slash with werewolf talons.
- **Bite:** Bite with supernatural fangs, potentially spreading the curse.
- **Lupine Charge:** Rush toward prey and attack with claws and jaws.

Combat AI: 
- **Trigger:** Blood scent
- **Target:** Nearest
- **Method:** Bite/claw
- **Duration:** Until prey escapes or dies

### 63. Wraith

A hateful spirit that glides through darkness and drains life from those it touches.

**AC:** 8
**HP:** 7
**DMG:** 1d6
**Speed:** 0 ft.; Fly 60 ft. (hover)  
**Immunities:** Necrotic, Poison; Charmed, Exhaustion, Grappled, Paralyzed, Petrified, Poisoned, Prone, Restrained  
**Weaknesses:** None  
**Resistances:** Acid, Cold, Fire, Lightning, Thunder; Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 60 ft.
**Languages:** Understands the languages it knew in life but cannot speak

Traits:
- **Life Drain:** Drain a creature's vitality with a spectral touch.
- **Shadow Step:** Teleport between areas of darkness.
- **Grave Chill:** Surround an enemy with supernatural cold and dread.

Combat AI: 
- **Trigger:** Life nearby
- **Target:** Living
- **Method:** Life drain
- **Duration:** Until destroyed

### 64. Xorn

A bizarre earth-dwelling elemental that senses precious metals and moves effortlessly through stone.

**AC:** 14
**HP:** 9
**DMG:** 1d6
**Speed:** 30 ft.; Burrow 20 ft.  
**Immunities:** None  
**Weaknesses:** None  
**Resistances:** Bludgeoning, Piercing, Slashing from nonmagical attacks  
**Special Senses:** Darkvision 60 ft.; Tremorsense 60 ft.
**Languages:** Terran

Traits:
- **Bite and Claw:** Attack with its jaws and stone-cutting claws.
- **Stone Burrow:** Move through earth or stone without leaving a conventional tunnel.
- **Treasure Frenzy:** Focus attacks on creatures carrying valuable metal or gemstones.

Combat AI: 
- **Trigger:** Precious metals nearby
- **Target:** None (avoid combat)
- **Method:** Steal and flee
- **Duration:** Brief

### 65. Zombie

A shambling corpse driven by an instinctive hunger for living flesh.

**AC:** 3
**HP:** 2
**DMG:** 1d6
**Speed:** 20 ft.  
**Immunities:** Poison; Poisoned  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Understands the languages it knew in life but cannot speak

Traits:
- **Rotting Slam:** Strike with a fist or improvised limb.
- **Bite:** Bite a nearby creature.
- **Undead Resilience:** Continue moving despite suffering a potentially disabling blow.

Combat AI: 
- **Trigger:** Living presence
- **Target:** Nearest
- **Method:** Slow slam
- **Duration:** Until destroyed

### 66. Zombie Ogre

A gigantic reanimated corpse that combines an ogre's strength with an undead lack of self-preservation.

**AC:** 3
**HP:** 9
**DMG:** 1d6
**Speed:** 30 ft.  
**Immunities:** Poison; Poisoned  
**Weaknesses:** None  
**Resistances:** None  
**Special Senses:** Darkvision 60 ft.
**Languages:** Understands Common and Giant but cannot speak

Traits:
- **Massive Club:** Smash a creature with a huge club.
- **Corpse Throw:** Grab and hurl a body or nearby creature.
- **Zombie Charge:** Rush forward recklessly, crashing into enemies.

Combat AI: 
- **Trigger:** Living presence
- **Target:** Nearest
- **Method:** Heavy smash
- **Duration:** Until destroyed

