## COMBAT
<b>&nbsp;</b>--  Combat Basics<br>
&nbsp;--  Ranged Combat<br>
&nbsp;--  Timing Table<br>
&nbsp;--  Exploring and Fighting<br>
&nbsp;--  Armour and Resistances<br>
&nbsp;--  Fatigue Points<br>
&nbsp;--  The Strength Bonus<br>
&nbsp;--  Critical Hits<br>
&nbsp;--  Attacks of Opportunity<br>
&nbsp;--  Reach<br>
&nbsp;--  Leaving a Threatened Area<br>
&nbsp;--  Tactical Options<br>
&nbsp;--  Two-Weapon Combat<br>
&nbsp;--  Mounted Combat<br>
&nbsp;--  Charging<br>
&nbsp;--  Weapon Table<br>
&nbsp;--  Armour Table<br>
&nbsp;-- [[Home]] Return to Main Help Menu<br>
&nbsp;&nbsp;&nbsp;Combat in Incursion is resolved in much the same way as it is in its parent OGL system, but with the distinct differences caused by the percentile speed and movement rates, and the lack of initiative or round-based ordering of actions. <br>
<b>&nbsp;</b><br>
## COMBAT BASICS
&nbsp;&nbsp;&nbsp;Whenever one character attacks another in Incursion, the game makes an attack roll to determine if the attack is a hit, miss or critical hit. The attack roll is the sum total of the attacker's base attack bonus in the relevant category (archery, brawl, melee or throwing), any modifiers due to weapon, magic, feats, ability scores or circumstances, and the result of a single twenty-sided dice. If this value is equal to or higher than the opponent's Defense Class, the attack is a hit. If it is lower, the attack is a miss.<br>
&nbsp;&nbsp;&nbsp;<b>Timing:</b> A single attack at 100% speed takes 30 segments to complete. This value is modified by the percentile speed exactly as one might expect -- a character with 200% speed requires 15 segments to perform an attack, while one with 50% speed requires 60 segments. In comparison, it takes 10 segments for a character with 100% movement rate to move ten feet (one square), seven segments for a character with Dexterity 10 to pick up an object, and ten segments for a character to cast a spell or use most special abilities.<br>
&nbsp;&nbsp;&nbsp;Actions occur on a timeline scheme. If you perform an action that takes six segments, your next action will occur six segments further down on the timeline. One consequence of this is that if you have a faster speed than another character, they will never be able to attack you more than once in combat without you having an action in the interim.<br>
&nbsp;&nbsp;&nbsp;<b>Natural Attacks:</b> Monstrous creatures have natural attacks -- claw rakes, fanged bites, tentacles that lash and ensnare, and so forth. Often, they will have more than one form of attack. Creatures can make all of their natural attacks in a single sequence at the same time -- for example, many creatures have a bite/claw/claw pattern. The first attack is at no penalty, but all the latter attacks suffer a -5 penalty to hit, or -2 if the creature has the Multiattack feat. All of these individual attacks occur at the same time, and the whole sequence costs segments only as per a single attack. <br>
<b>&nbsp;</b><br>
## RANGED COMBAT
&nbsp;&nbsp;&nbsp;Ranged combat is handled in largely the same way as melee combat, with a few notable exceptions. Running into a monster with arrow keys obviously always represents a melee attack. To make a ranged attack, you can either use the 'f' command, or the \[SHIFT\]+Arrow Key keyboard shortcuts.<br>
&nbsp;&nbsp;&nbsp;<b>Cover:</b> When making a ranged attack -- with a bow or crossbow, a thrown weapon or a ray spell -- it becomes more difficult to hit targets who are behind cover. The game considers this to be the case whenever there is a solid stone block directly beside the intended target in the horizontal or vertical direction that points closest to the attacker. For example, the hill giant below receives cover against the adventurer's archery: <br>
&nbsp;&nbsp;&nbsp;&nbsp;\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\# <br>
&nbsp;&nbsp;&nbsp;&nbsp;\#&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>@</b>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <br>
&nbsp;&nbsp;&nbsp;&nbsp;\#H<b>\#</b>\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\# <br>
&nbsp;&nbsp;&nbsp;&nbsp;\#&nbsp;\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\# <br>
&nbsp;&nbsp;A target that has cover is assigned a miss chance of 50%. This means that the attack has a 50% chance of simply having been determined to have missed without the attack roll even having been made. The game will notify you of a miss that is due to a percentile miss chance by telling you that you missed 'wildly'. <br>
&nbsp;&nbsp;There are some magical effects that also grant a percentile miss chance, such as the <b>Blink</b> spell or a Cloak of Displacement. If more than one miss chance applies, each is rolled separately.<br>
&nbsp;<br>
&nbsp;&nbsp;<b>Creature Cover:</b> A body standing between you and your target is cover too, and it stacks with the wall cover above. Each square in the shot's path that holds a creature costs your attack a -4 penalty, and the target's own square costs a further -4 if the target is not the first creature standing there. It does not block the shot the way a wall does.<br>
&nbsp;<br>
&nbsp;&nbsp;A shot that misses the target by little enough can still find one of those bodies instead of sailing past harmlessly. The game picks whichever square the shot's roll came closest to reaching, and every creature standing in that square, one at a time, makes a Reflex save against a Difficulty Class set by how close the shot came. The first one to fail the save is the one who is hit; if everyone in the square saves, the shot misses outright and nothing is struck.<br>
&nbsp;<br>
<b>&nbsp;</b><br>
## COMBAT TIMING TABLE
&nbsp;<b>Action&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Timecost</b><br>
&nbsp;&nbsp;&nbsp;Move One Square&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(10 x Mod) segments<br>
&nbsp;&nbsp;&nbsp;Use the Jump skill&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20 segments<br>
&nbsp;&nbsp;&nbsp;Disarm a trap or pick a lock&nbsp;&nbsp;&nbsp;&nbsp;50 segments<br>
&nbsp;&nbsp;&nbsp;Use Animal Empathy&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;50 segments<br>
&nbsp;&nbsp;&nbsp;Turn or Command Undead&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30 segments<br>
&nbsp;&nbsp;&nbsp;Open or close a door&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10 segments<br>
&nbsp;&nbsp;&nbsp;Make a Melee Attack&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(30 x Spd) segments<br>
&nbsp;&nbsp;&nbsp;Mave a Natural Attack Seq&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(30 x Spd) segments<br>
&nbsp;&nbsp;&nbsp;Make a Two-Weapon Attack&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(30 x higher Spd) +<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(30 x lower Spd) / 2<br>
&nbsp;&nbsp;&nbsp;Perform a Grapple Maneuver&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30 segments <br>
&nbsp;&nbsp;&nbsp;Get an item from your pack&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(15 / Dex) segments<br>
&nbsp;&nbsp;&nbsp;Cast a normal spell&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30 segments<br>
&nbsp;&nbsp;&nbsp;Cast a quickened spell&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12 segments<br>
&nbsp;&nbsp;&nbsp;Use an innate spell ability&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20 segments<br>
&nbsp;&nbsp;&nbsp;Read a scroll&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30 segments<br>
&nbsp;&nbsp;&nbsp;Drink a potion&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30 segments<br>
&nbsp;&nbsp;&nbsp;Activate a Wonderous Item&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30 segments<br>
&nbsp;&nbsp;&nbsp;Fire a wand or staff&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20 segments<br>
&nbsp;&nbsp;&nbsp;Wield / put away an item&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(20 / Dex) segments<br>
&nbsp;&nbsp;&nbsp;Pick up an item&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(15 / Dex) segments<br>
&nbsp;&nbsp;&nbsp;Drop an item&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(10 / Dex) segments<br>
&nbsp;&nbsp;&nbsp;Insert/remove item from pack\*&nbsp;&nbsp;&nbsp;50 segments<br>
&nbsp;&nbsp;&nbsp;Reload a Crossbow&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30 segments<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(with Rapid Reload)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10 segments<br>
&nbsp;&nbsp;&nbsp;Use a Breath Weapon&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30 segments<br>
&nbsp;&nbsp;&nbsp;Perform a Great Blow or Kick&nbsp;&nbsp;&nbsp;&nbsp;(50 / Spd) segments<br>
&nbsp;&nbsp;&nbsp;Perform a Whirlwind Attack&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(50 / Spd) segments<br>
&nbsp;&nbsp;&nbsp;Perform a Coup de Grace&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30 segments<br>
&nbsp;&nbsp;&nbsp;Perform a Touch Attack&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(20 / Spd) segments<br>
&nbsp;&nbsp;&nbsp;Make an Attack of Opportunity&nbsp;&nbsp;&nbsp;0 segments (free)<br>
&nbsp;&nbsp;&nbsp;Stand up from being prone&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(15 / Dex) segments<br>
&nbsp;&nbsp;&nbsp;\*&nbsp;Placing items in or taking items out of other containers has a timecost in segments that varies with the container. Special purpose containers, such as the ivory scroll case that Mages begin play with, are often much faster in this regard than the leather backpack.<br>
&nbsp;<br>
<b>&nbsp;</b><br>
## EXPLORING AND FIGHTING
&nbsp;&nbsp;&nbsp;Your character's first status line on the status panel always reads either 'Exploring' or 'Fighting'. This describes the character's state of combat readiness in relation to the situation around him. As soon as a character is either attacked, or attacks another character (with a spell or weapon), the status will change from Exploring to Fighting, and will remain that way for several rounds thereafter -- the exact number of rounds a character remains alert is based on his Wisdom score.<br>
&nbsp;&nbsp;&nbsp;A character who is attacked while Exploring is said to have been caught <b>off-guard</b>. Such a character loses their Dexterity bonus to their Defense Class, as the attack caught them partially unexpectedly and they did not have time to fully ready themselves for combat. Essentially, a minor advantage goes to whichever characters strike the first blow in a given combat, and against those who are struck before they can strike.<br>
&nbsp;&nbsp;&nbsp;This may seem like a trivial penalty, and usually it is. It can be much more deadly when fighting Rogues or other characters with the Sneak Attack ability, however, as they gain significant amounts of bonus damage when attacking off-guard characters.<br>

&nbsp;<br>
## SURPRISE ATTACKS
&nbsp;&nbsp;&nbsp;When a character attacks another character, and the victim is cannot perceive the attacker -- as a result of invisibility, hiding in shadows, the victim being blind or any other cause -- an opposed Move Silently versus Listen check is made. If the victim succeeds, she hears the attacker and negates surprise. If the attacker succeeds, however, she has scored a surprise attack. Any attack made against a sleeping creature is also considered a surprise attack.<br>
&nbsp;&nbsp;&nbsp;Surprise attacks receive a +4 surprise bonus to hit, and the attacker can substitute her Dexterity for Strength when determining damage, if doing so benefits her. The victim is also denied her Dexterity bonus to defense, as with being off-guard above -- thus allowing a Rogue to gain Sneak Attack damage. Obviously, setting up surprise attacks is very valuable especially to Rogues, but also to any high-Dexterity character.<br>
&nbsp;<br>
<b>&nbsp;</b><br>
## ARMOUR AND RESISTANCES
&nbsp;&nbsp;&nbsp;In Incursion, armour subtracts damage rather than just adding a set value to defense that must be beaten on the attack roll. Every type of armour has three ratings -- resistance to slashing, piercing and blunt damage. Similarly, all weapons inflict one of these types of damage, determining which armour value is used against them. Some weapons inflict two types of damage -- slashing and piercing, for example. In this case, whichever damage type is more beneficial to the attacker is used.<br>
&nbsp;&nbsp;&nbsp;Armour takes points straight off the damage of every blow that lands on it. Twelve points of damage against four points of armour does eight. There is no table and no dice in that subtraction: whatever the armour is worth against a blow, it takes off in full.<br>
&nbsp;&nbsp;&nbsp;How much it is worth against a blow is not fixed. A good attack roll finds a gap and turns part of the armour aside before the subtraction ever happens, so the same suit that stops four points against one blow may stop only one against the next. Coverage, below, is the rule that decides it.<br>
&nbsp;&nbsp;&nbsp;A blow that lands always does at least one point, however heavily armoured its target -- everything has a weak spot, and no armour in the game makes its wearer immune to being hit.<br>
&nbsp;&nbsp;&nbsp;<b>Resistances</b> are gained from magical items. Instead of applying against slashing, piercing or blunt damage, resistances lower damage from the elemental types: fire, cold, acid, lightning, toxic damage or sonic damage. Resistances do NOT work the way armour does. A resistance removes a share of the damage rather than a fixed number of points, and a large enough resistance can stop a small attack outright. They are typically a little higher than armour values, because elemental damage is usually doled out in larger amounts at once, coming from sources such as a wizard's spell or a dragon's breath weapon.<br>
&nbsp;&nbsp;&nbsp;<b>Stacking Armour:</b> Armour and resistances can be gained from multiple sources in Incursion -- for example, a lizardman in a chainmail hauberk has both his natural armour rating and the armour values of the chainmail. Similarly, a Mage might have fire resistance both from an amulet he wears and from a spell he just cast. In these cases, the final applicable value is the largest of them, plus half of the second largest, plus a third of each one after that.<br>
&nbsp;&nbsp;&nbsp;Note that like all things in Incursion, values from similar sources overlap, rather than stacking. Specifically, resistances may benefit at most from A) one permanent item granting that resistance, and B) one spell, potion or scroll granting that resistance. Thus, the fire resistance of a Ring of Fire Resistance does not stack with a second ring, but it would stack with a Resist Fire spell.<br>
&nbsp;&nbsp;&nbsp;<b>Coverage:</b> Coverage describes how much of the body a suit of armour actually covers. Every suit has a coverage rating, and an armoured helmet, gauntlets or boots each add their own. A shield adds its coverage only to a character with the Shield Expert feat.<br>
&nbsp;&nbsp;&nbsp;Coverage is the second thing an attack roll is measured against. Beat the target's Defense Class and you have hit him. Beat his Defense Class PLUS the coverage of the armour and you have found a gap in it -- and every point you rolled above that turns aside one further point of that armour. Beat it by five and five points of armour do nothing. There is no single number at which armour stops mattering all at once; a better roll is always worth something, and the best roll gets through the most.<br>
&nbsp;&nbsp;&nbsp;Natural armour -- a dragon's scales, a barbarian's hardened hide -- is penetrated the same way, but it covers the whole body, so the roll needed to start finding a way past it is much higher. A creature wearing armour over natural armour has two gaps to be found, at two different numbers, and each is worn away separately. Cut through a lizardman's chainmail and you still have his hide to get through.<br>
&nbsp;&nbsp;&nbsp;<b>Penetration:</b> Certain weapons -- an axe, a warhammer, a stiletto, a crossbow -- are built to defeat armour rather than to cut what is behind it. Such a weapon ignores two points in every five of whatever armour it faces, natural or otherwise, on top of any gap the attack roll found. Against light armour this is worth almost nothing. Against plate it is worth a great deal, which is what those weapons are for.<br>
&nbsp;&nbsp;&nbsp;Strength does not penetrate armour directly. It does not need to: a stronger character hits at a higher bonus, and a higher bonus is a higher total for coverage to be measured against, so his blows find gaps that a weaker character's do not.<br>

&nbsp;<b>Armour vs. Special Attacks</b><br>
&nbsp;&nbsp;&nbsp;If a physical attack (a claw or sting, for example) carries with it a special form of damage or deleterious effect (such as poison, Experience or attribute draining or so forth -- but not elemental damage), the victim will only suffer that damage if the attacker's attack roll is higher than the victim's Defense Class + (Coverage - 4). If the attack roll is higher than DC but not DC + (Coverage - 4), then the attack will inflict only Hit Point damage.<br>
&nbsp;&nbsp;&nbsp;If a character has armour with the <b>sacred</b> quality, that armour will block touch attacks with special effects the same way it blocks claws and other physical attacks. <br>
<b>&nbsp;</b><br>
## FATIGUE POINTS
&nbsp;&nbsp;&nbsp;Adventurers consistently attempt difficult and tiring actions, not the least of which is brutal combat. Some activities strain the body and spirit even more than these trials, however. The berserk fury of a Barbarian, a Priest's ability to channel sacred energies from the positive material plane through his own body to drive off the undead, or even the titanic strike of a Warrior praying to down a terrible foe with a single mighty blow -- all these things place strain on an adventurer far beyond what they normally experience.<br>
&nbsp;&nbsp;&nbsp;This strain is represented by Fatigue Points. A number of different actions cost Fatigue, as shown on the table below. If a character drops below 0 Fatigue Points, they are considered to be fatigued, and will suffer a reduction in effective Strength, Dexterity and Charisma. If they continue to expend Fatigue until they reach negative Fatigue Points equal to their normal positive maximum, they are considered to be exhausted. Spending any further Fatigue Points when exhausted entails a risk of passing out for several turns, leaving the character effectively helpless. If this risk is accepted, a Fortitude save is made to determine whether the character can remain conscious whenever more Fatigue Points are spent.<br>
&nbsp;&nbsp;&nbsp;<b>Recovering Fatigue</b>: Normal magical healing does nothing to restore lost Fatigue. A full night of rest restores it: a character who is not exhausted regains all of their Fatigue Points, and an exhausted character regains Fatigue Points equal to their Constitution modifier (minimum 1). An encounter cuts the rest short. The character then regains a share of the Fatigue Points they are missing, counting from their maximum down through any negative total. The share equals the part of the night they slept, but is never less than a quarter. An interrupted rest never restores all fatigue. Waiting also restores Fatigue, slowly: a character regains 1 Fatigue Point per 250 turns without a fight, up to half their maximum (at least 1). Fatigue Regeneration speeds this pace and raises the limit by 5% of the maximum per rank.<br>
&nbsp;&nbsp;&nbsp;<b>Fatigue Costs:</b> The following actions all cause a character to expend Fatigue. Actions marked with an asterisk are not currently implemented in this version of Incursion, but will appear in a future release.<br>
&nbsp;<b>&nbsp;&nbsp;Action&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Fatigue Cost</b><br>
&nbsp;&nbsp;&nbsp;Turn or Command Undead&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 FP<br>
&nbsp;&nbsp;&nbsp;Use Berserk Rage&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3 FP<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(as an Orc)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 FP<br>
&nbsp;&nbsp;&nbsp;Cast a Metamagic spell&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(MM Levels) FP<br>
&nbsp;&nbsp;&nbsp;Perform a Great Blow&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 FP<br>
&nbsp;&nbsp;&nbsp;Being Stunned&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 FP<br>
&nbsp;&nbsp;&nbsp;Being Poisoned&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 FP<br>
&nbsp;&nbsp;&nbsp;Being Diseased&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 FP<br>
&nbsp;&nbsp;&nbsp;Using the Tumble skill&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 FP<br>
&nbsp;&nbsp;&nbsp;Going to negative HP and living&nbsp;3 FP<br>
&nbsp;&nbsp;&nbsp;Moving under Extreme encumb.&nbsp;&nbsp;&nbsp;&nbsp;1 FP / 20 squares<br>
&nbsp;&nbsp;&nbsp;Using a Breath Weapon&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 FP<br>
&nbsp;&nbsp;&nbsp;Suffering a critical hit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 FP<br>
&nbsp;&nbsp;&nbsp;Digging a Tunnel&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 FP / square<br>
&nbsp;&nbsp;&nbsp;Sprinting&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 FP<br>
&nbsp;&nbsp;&nbsp;Climbing up/down a chasm&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 FP<br>
&nbsp;<br>
<b>&nbsp;</b><br>
## THE STRENGTH BONUS
&nbsp;&nbsp;&nbsp;All attacks gain an attribute bonus to hit -- by default, melee and brawling attacks are modified by Strength, whereas archery and thrown weapons are modified by Dexterity. (The Combat Finesse feat allows characters to substitute Dexterity for Strength on most brawl and melee attack rolls).<br>
&nbsp;&nbsp;&nbsp;However, normally only Strength grants a bonus to damage, and this bonus is granted on nearly all types of attacks. There are several factors which influence exactly what bonus is granted based on Strength, however:<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;If a character wields a weapon in both hands, they are able to place greater force behind their attacks, and receive 1.5 times their normal Strength bonus to attack.<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;If a character is fighting with two weapons, the weapon in their off hand receives only half of the character's normal Strength bonus to damage.<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;When making a natural attack sequence, creatures receive their full Strength bonus to damage on the first attack and only half their Strength bonus to damage on the remainder of their attacks.<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;Characters using a bow receive their Strength bonus to damage only if their bow has the Mighty quality. Characters using a crossbow never receive a Strength bonus to damage.<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;A normal punch by a humanoid character receives full Strength bonus; a kick receives 1.5 times the normal Strength bonus, but also has the attack time in segments increased from 30 to 50.<br>
&nbsp;<br>
<b>&nbsp;</b><br>
## CRITICAL HITS
&nbsp;&nbsp;&nbsp;Every attack in Incursion has the potential to be a critical hit. When the attack roll scores very high before any modifiers are applied to the roll, and hits the creature's Defense Class, a second identical attack roll is immediately made to see if the attack is a critical hit. If the second attack roll also hits the creature's Defense Class, the attack is considered to be a critical hit.<br>
&nbsp;&nbsp;&nbsp;<b>Threat Range:</b> The threat range of a weapon or attack determines what must be rolled on the first attack roll before any modifiers are applied for that roll to be a potential critical hit, or a <b>threat</b>. For example, the long sword has a threat range of 19-20, meaning that it scores a threat whenever the 1d20 rolled for the attack roll comes up as a 19 or 20. In other words, 10% of all attacks rolled with a long sword will be threats. Unless otherwise noted, all attacks have a threat range of 20 -- normally only weapon attacks benefit from an increased threat range.<br>
&nbsp;&nbsp;&nbsp;Several factors can increase the threat range of an attack. The <b>keen</b> weapon quality and the <b>Improved Crit</b> feat are the most common. Both of these abilities double the threat range of an attack. Multiple doublings triple or quadruple rather than growing exponentially, however; thus, the threat range of a keen long sword in the hands of a character with Improved Crit is 15-20, or three times the base threat range of a long sword.<br>
&nbsp;&nbsp;&nbsp;<b>Crit Multiplier:</b> All attacks also have a crit multiplier; if not noted elsewhere, the default crit multiplier for an attack is x2. This is the figure by which the damage the attack inflicts is multiplied by on a critical hit. Since the battleaxe has a x3 crit multiplier, it inflicts three times its normal damage when a critical hit is scored.<br>
&nbsp;&nbsp;&nbsp;The damage multiplier affects all the damage a weapon inflicts, including damage bonuses due to skill, magic and Strength. The only exception to this is that bonus dice of damage -- such as those from a flaming sword or a Rogue's sneak attack ability -- are not multiplied by a critical hit, though they are added in once normally.<br>
&nbsp;&nbsp;&nbsp;<b>Crit Immunity:</b> Critical hits most often depend upon striking a vital area or landing a particularly solid blow. Creatures with no discernable anatomy -- golems, oozes and jellies, elementals and similar beings -- are immune to critical hits for this reason, though they still suffer normal damage from an attack that would have been a crit. Undead are immune to critical hits only from piercing weapons, as they have no functioning internal organs to puncture.<br>
&nbsp;<br>
<b>&nbsp;</b><br>
## ATTACKS OF OPPORTUNITY
&nbsp;&nbsp;&nbsp;In certain circumstances, creatures are allowed to make bonus attacks on other creatures, usually due to those creatures taking some action that leaves a hole in their defenses. Holding a sword, an adventurer can keep the pointy end leveled at his adversaries and hold them at bay on risk of impalement. However, if the adventurer instead decides to ready his longbow and shoot an arrow while a monster is standing right next to him, that choice leaves him open to attack, and the monster is allowed to make a free bonus attack against him. This attack is called an attack of opportunity, and such attacks can be distinguished from normal attacks because the attack message that results is usually (but not always) prefixed with 'Seeing an opportunity, '. Both the player character and the monsters are allowed to make attacks of opportunity. The following situations provoke these attacks:<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;When a character casts a spell, he provokes an attack of opportunity from any creature that has him in their threatened area. The Defensive Spell feat can be used to negate this.<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;When a character makes a ranged attack, either by firing a bow, sling or crossbow, or throwing something, attacks of opportunity are similarly provoked.<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;When a character is within another creature's threatened area and attempts to leave that area by fleeing, they provoke an attack of opportunity from each creature whose threatened area they are leaving.<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;When a creature is held or paralyzed, they provoke one attack of opportunity from every creature whose threat range they are in every round.<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;When a creature without the Martial Mastery feat (or the Monk's Unarmed Strike class feature, which supercedes the feat) punches or kicks an enemy, they provoke an attack of opportunity from that specific enemy.<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;When a creature uses certain tactical options (such as Bull Rush or Disarm) and does not have the feat that improves their skill with those, they provoke an attack of opportunity.<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;When a creature invokes an innate spell-like ability, they provoke an attack of opportunity from all creatures threatening them, unless they have the Guarded Invocation feat.<br>
&nbsp;&nbsp;&nbsp;<b>\*</b>&nbsp;When a creature attacks an enemy who is wielding a weapon two or more size categories larger than her own, the enemy receives an attack of opportunity -- it is hard to fight a sword-wielder with a dagger! This does not apply if the attacker uses a martial arts weapon, or the defender is surprised, caught off-guard or unable to perceive the attacker. &nbsp;&nbsp;Note that Incursion is slightly nicer about attacks of opportunity than its parent system: using magic items generally does not provoke an attack of opportunity, nor does moving around within another creature's threatened area, so long as you aren't leaving it.<br>
&nbsp;&nbsp;&nbsp;<b>Making the Attack:</b> Attacks of opportunity are in most ways exactly like any other attack. They are always a true single attack - creatures with a natural attack sequence make only their first attack as an attack of opportunity, not the whole sequence. Similarly, when wielding two weapons, creatures do not get an offhand attack on an attack of opportunity, and feats like Cleave do not affect opportunity attacks. In Incursion, opportunity attacks are always normal attacks -- you can't perform a disarm or other tactical option as an attack of opportunity.<br>
&nbsp;&nbsp;&nbsp;There is a set limit to the number of attacks of opportunity that a character can make in one round (60 segments). For most characters, this limit is a single attack; for characters with the Combat Reflexes feat, the limit is 1 + the character's Dexterity modifier.<br>
&nbsp;&nbsp;&nbsp;<b>Threatened Area:</b> When a creature does something that provokes attacks of opportunity, usually only creatures that have the character in their threatened areas can make an attack of opportunity on him. A character's threatened area describes the area where other creatures must be standing in order for him to be able to make melee attacks on them. For most character, this is the eight squares immediately surrounding the character's current location. For characters with reach, the threatened area may be larger, as described below. <br>
<b>&nbsp;</b><br>
## REACH
&nbsp;&nbsp;&nbsp;Some weapons are longer than others. Reach weapons are long enough to allow characters to attack opponents who are one square distant from them, rather than those that are right beside them. Usually, this means that the wielder of a reach weapon can only attack creatures at this range -- once they have slipped closer, his current weapon is useless and he must first wield something else or move back if he wishes to make an attack. Some rare weapons, such as the spiked chain, allow a wielder to attack creatures both close up and up to one square away.<br>
&nbsp;&nbsp;&nbsp;<b>Closing:</b> Reach weapons can be used to prevent a creature from closing to normal melee range. When a creature attempts to move up beside an enemy who wields a reach weapon, they must make a Reflex saving throw against a DC equal to 10 + half the wielder's BAB (melee or brawl, as suitable), plus her Dexterity modifier, plus the parry modifier of the weapon used, if any. If the save is successful, the movement is completed normally. If the save fails, however, the movement is halted and the creature attempting to move is delayed for 30 segments.<br>
&nbsp;&nbsp;&nbsp;<b>Natural Reach:</b> Some creatures -- usually giants -- are born with natural reach as a result of the length of their arms. They can attack as if with a reach weapon regardless of what (if anything) they are wielding. Creatures with natural reach can always attack creatures right next to them as well, in a manner similar to spiked chain wielders.<br>
&nbsp;<br>
<b>&nbsp;</b><br>
## LEAVING A THREATENED AREA
&nbsp;&nbsp;&nbsp;Creatures (including the player) threaten the space around them, meaning that attempting to leave their vicinity can be dangerous. (Creatures with reach weapons, special abilities or different feats may threaten a larger area.) When you make a movement that would take you out of one or more creature's threatened areas, the game offers you three options:<br>
&nbsp;&nbsp;&nbsp;\* <b>Disengage</b> -- You try to withdraw from melee tactically without exposing yourself to danger. If you win an opposed contest with each threatening creature of your Base Attack Bonus + 1d20 (Brawl or Melee bonus, whichever is higher), you are able to complete the movement action without provoking an attack of opportunity. If you fail, you both provoke an attack of opportunity from each creature you failed against, and you don't move at all.<br>
&nbsp;&nbsp;&nbsp;\* <b>Flee</b> -- You automatically escape melee and complete the selected movement action, but provoke an attack of opportunity from every creature whose threatened area you leave.<br>
&nbsp;&nbsp;&nbsp;\* <b>Abort</b> -- You elect to re-think things, and do not move at all. Use this option if you didn't realize you were threatened, and want to do something other than retreat.<br>
&nbsp;&nbsp;&nbsp;Note that disengage, if successful, gives you a slight head start as you distract the enemy, but flee does not. Thus, flee is useless if the enemy is has a faster Mov than you -- you give them an attack of opportunity, and they'll just close with you again immediately after your move. <br>
<b>&nbsp;</b><br>
## TACTICAL OPTIONS
&nbsp;&nbsp;&nbsp;Incursion offers the player a number of different possible options in combat. Simple melee or unarmed attacks can be performed by running into a monster, while ranged weapons can be fired by pressing SHIFT and an arrow key. However, there is also a menu of more involved combat maneuvers that can be accessed by pressing 'c'. These choices are as follows:<br>
&nbsp;&nbsp;&nbsp;<b>Attack:</b> Use this option to perform a normal attack against a creature who is not yet hostile to you (Walking into these characters will normally just displace them) or is invisible or otherwise imperceptible.<br>
&nbsp;&nbsp;&nbsp;<b>Break Grapple:</b> You attempt to break out of an enemy's grab or grapple with a grapple check. If successful, this maneuver takes no time to complete, giving you an opportunity to get out of melee range, but if failed it takes up a full round.<br>
&nbsp;&nbsp;&nbsp;<b>Bull Rush:</b> You attempt to force an opponent back one square by charging into them. This is resolved with an opposed Strength roll modified by +4/-4 for every difference in size category between you and your opponent. A bull rush normally provokes an attack of opportunity from the target.<br>
&nbsp;&nbsp;&nbsp;<b>Called Shot:</b> You aim an attack at a specific part of an opponent's body, hoping to inflict a debilitating injury rather than just going for the kill. <b>Not implemented yet.</b><br>
&nbsp;&nbsp;&nbsp;<b>Charge:</b> You run in a straight line, accumulating plusses to hit and damage due to momentum as you move. See below for more information.<br>
&nbsp;&nbsp;&nbsp;<b>Charge, Automatic:</b> As <b>Charge</b> above, but whenever you change directions you automatically start charging in the new direction if an enemy is visible that way (the <b>Ride-by-Attack</b> feat helps here). You will not be asked confirmation questions about breaking off charges and starting new ones. This option is handy, but dangerous, for mounted combatants.<br>
&nbsp;&nbsp;&nbsp;<b>Coup de Grace:</b> You deliver a killing blow to a paralyzed or sleeping living humanoid opponent within 10 feet of you. The attack is an automatic critical, and even if the foe survives the damage they must make a Fortitude save (DC 10 + half of the damage dealt) or die anyway. Performing a Coup de Grace provokes attacks of opportunity from every non-paralyzed or sleeping enemy within 1 square.<br>
&nbsp;&nbsp;&nbsp;<b>Disarm:</b> You cause an opponent to lose their weapon. An opposed attack roll is made, modified by both Strength and Dexterity, as well as +/- 4 for weapon size differences, and using the weapon's parry modifier instead of its accuracy. Success causes the opponent to lose their weapon; failure means they are allowed to make an immediate Disarm attempt against you, without it costing them an action. A Disarm attempt normally provokes an attack of opportunity.<br>
&nbsp;&nbsp;&nbsp;<b>Fight Defensively:</b> By devoting your full attention to defense, you can gain a +4 circumstance bonus to your Defense Class at the expense of suffering a -4 circumstance penalty to attack rolls, -2 to damage, 75% normal movement rate and a -20% spell success chance. Once fighting defensively, you can stop by using the 'x' command.<br>
&nbsp;&nbsp;&nbsp;<b>Grapple:</b> You grab your opponent and initiate a grapple with him. Grappling is resolved with grapple checks, which are opposed contests of Brawl attack bonus plus Strength modifier plus or minus 4 for every divergence in size category, favouring the larger character. To begin grappling, however, you must hit your target's DC as per a normal attack. Initiating a grapple provokes an attack of opportunity from your target.<br>
&nbsp;&nbsp;&nbsp;<b>Great Blow:</b> You execute a titanically powerful blow with your weapon, allowing you to double your Strength modifier to attack and damage, and lowering the threat range of your attack by 3 (i.e., 19-20 becomes 16-20). However, a great blow takes 1 1/2 times as long as a normal attack, costs two Fatigue Points and leaves you off-balance and Exposed for a full round after you finish it.<br>
&nbsp;&nbsp;&nbsp;<b>Sprint:</b> You put on a desperate burst of speed, and increase you movement rate by 50% for \[1 + Constitution modifier\] rounds (minimum 1) at the cost of two Fatigue Points. Since you are running full out, Sprint also decreases your defense class by two.<br>
&nbsp;&nbsp;&nbsp;<b>Sunder Weapon:</b> You strike an opponent's weapon (or, at your option, any unattended object) and attempt to damage or destroy it. This provokes an attack of opportunity from the person using the weapon. Weapons with a magical plus can not be destroyed by any weapon with a lower magical plus than their own.<br>
&nbsp;&nbsp;&nbsp;<b>Throw:</b> You throw an enemy you are grappling with already one or more squares away from you. You must succeed in a grapple check against them, and this action ends the grapple. You inflict your normal unarmed damage value in subdual damage, plus one point per square the enemy is thrown.<br>
&nbsp;&nbsp;&nbsp;<b>Trip:</b> You attempt to knock an opponent prone. You must first make a successful attack roll against his DC, and then you make a Strength check opposed by his Strength or Dexterity, whichever favours him more. Success knocks the target prone. Failure allows the target to make an immediate, free attempt to trip you in return. Some weapons grant a bonus to trip attempts, such as the quarterstaff.<br>
&nbsp;&nbsp;&nbsp;Note that if you have them, the Spring Attack and Whirlwind Attack feats also appear on this menu. <br>
<b>&nbsp;</b><br>
## TWO-WEAPON COMBAT
&nbsp;&nbsp;&nbsp;Characters in Incursion can fight with two weapons at once. To do this, wield one weapon in your ready hand slot and the other in your weapon slot; you'll then automatically fight in two-weapon style. This means that you get to make one attack with each weapon, using up total segments equal to a single attack with whichever weapon in slower plus half the segments of a single attack with the faster weapon. However, you also suffer penalties to the attack rolls with each hand, starting at -4 / -6. These penalties are reduced, however, by taking the Two-Weapon Style and Ambidexterity feats, and if the weapon in your offhand is one or more size categories smaller than the weapon in your primary hand.<br>
&nbsp;<br>
<b>&nbsp;</b><br>
## MOUNTED COMBAT
&nbsp;&nbsp;&nbsp;Incursion allows characters to ride horses and stranger creatures, gaining a combat advantage by so doing. A creature must be allied to be a suitable mount; to mount a creature, select the Mount verb from the Yuse ('y') command menu. Characters built around mounted combat might find it beneficial to bind a Quick Key to this verb. The Dismount command is also found on the Yuse menu, or you can dismount using the Cancel ('x') command<br>
&nbsp;&nbsp;&nbsp;Some weapons (e.g., the heavy lance and great lance) cannot be used unless mounted (or unless you are really huge). Paladins start with mounts and eventually gain sacred mounts. Mages can summon them with, for example, the 1st level spell 'Mount'. Druids can eventually summon animal companions that will serve as mounts. A very handy (and very dangerous) command for mounted players is the 'Charge, Automatic' command in the Combat Options menu. The Mounted Combat feat tree allows characters to make the best use of their mount in combat.<br>
&nbsp;&nbsp;&nbsp;Casting a spell with somatic gestures while mounted requires 15 phases extra, since the character must control the mount. This does not apply if the spell is Stilled, or if the character has a Ride skill of 10+ or a Balance skill of 20+.<br>

&nbsp;<b>Mounts and Terrain</b><br>
&nbsp;&nbsp;&nbsp;Difficult terrain will pay attention to whether you are mounted or not. If you are mounted, your mount makes the balance check on grease or ice. Your mount takes the fire damage from brimstone. If your mount has the Woodland Stride ability, it carries you through safely even if you don't. Note that some magical items (e.g., girdles of the inferno) specifically say that they protect both you and your mount. If your mount is a Paladin's sacred mount or a ranger or Druid's animal companion, spells you cast on yourself (e.g., resist fire, resist water) will also affect it, which may make some terrain easier.<br>
&nbsp;&nbsp;&nbsp;If you would be knocked prone while you are mounted, you can made a Ride skill check (DC 20) to keep steady on your mount. Otherwise you fall off. If your mount would be knocked prone while you are mounted, you can make a Ride check (DC 40) to keep your mount from falling. Otherwise you also fall off.<br>
&nbsp;&nbsp;&nbsp;Deep (or turbulent) water is the only truly complicated case. Both of you have to survive the water somehow. If you are OK with water but your mount is not (e.g., lizardfolk riding a horse), your mount will still need swim checks and may drown out from under you. If your mount does not need to breathe air but you do (e.g., Human riding a giant shark), you can still drown. If you both don't care about the water, however, everything is fine (e.g., Graveborn Necromancer riding a Zombie Warhorse). Finally, if your mount carries you completely above the water (e.g., because it is flying or has water-walking) then you don't even need to make the swim checks and will not drown.<br>

&nbsp;<b>CHARGING </b><br>
<b>&nbsp;========</b> &nbsp;&nbsp;Characters can charge in combat using the Combat Options panel, allowing them to inflict greater damage as a result of gained momentum. Some weapons double or triple the damage bonus that charging grants, and being mounted also increases the effect. You can only charge if you have a visible opponent in the direction you wish to charge in -- you can't charge at hypothetical enemies.<br>
&nbsp;&nbsp;&nbsp;As you charge, you accumulate a Charge Bonus shown at the bottom of the screen in the Status Window. This bonus increases the more squares you charge. When you make an attack at the end of a charge, you will receive a flat +2 bonus to hit; if you do hit, this charge bonus will be added to your damage.<br>
&nbsp;&nbsp;&nbsp;While charging, you can only move in the direction you started the charge in and the two directions immediately next to that direction -- for example, if you charge north, you can only move north, northeast or northwest; any other direction will cause you to break off the charge and lose any existing Charge Bonus.<br>
&nbsp;&nbsp;&nbsp;While you are charging you move at 150% of your normal rate, but suffer a -2 penalty to Defense. You can Charge and Sprint at the same time, but thde higher Sprint movement bonus replaces the Charge movement bonus rather than stacking with it. You are considered to be exposed while charging, and for one turn thereafter.<br>
&nbsp;&nbsp;&nbsp;As you charge, you accumulate a damage bonus determined by your movement rate and the combined mass of you and your mount. The bonus per set is calculated internally from a table inside the game, and ca become quite substantial with a long charge on a heavy, fast mount.<br>
&nbsp;&nbsp;&nbsp;While you are charging you do not get to make attacks of opportunity. You are denied your Dexterity bonus to your Defense Class. You are subject to sneak attacks as if you were off-guard or flanked. After your first step, every step you take while charging provokes an attack of opportunity (movement) from all nearby foes. If you attempt mounted archery, your penalty is doubled while charging.<br>
&nbsp;&nbsp;&nbsp;If you have the Power Charge feat, your threat range is increased by one third of your charge bonus. If you hit with a lance, spear or polearm while charging you do double damage. If you have the Spirited Charge feat and you are mounted, you do triple damage instead (or double damage with a non-lance). On one in four successful hits, your weapon takes blunt damage equal to your charge bonus.<br>
&nbsp;&nbsp;&nbsp;Notably, this means that if you charge with a non-magical (or even weakly magical) lance it will eventually break. Read up on actual jousting if this seems unrealistic to you. Realism aside, the game balance reason is that charging is quite powerful, especially at low levels, and should not be undertaken lightly or used constantly. That said, the 'Charge, Automatic' option in the Combat Options menu makes it much easier.<br>
&nbsp;&nbsp;&nbsp;Closing with an opponent that has a reach weapon normally requires a Reflex save. If you are charging, you generally close automatically. However, if when you close with something while charging that thing gets a free attack of opportunity (movement) against you. If you take any damage in that attack you must DC 30 Reflex save to avoid tripping. If any part of this stops you from charging, you fail to close.<br>
&nbsp;&nbsp;&nbsp;An opponent making a movement-based attack of opportunity against you while you are charging also adds your charge bonus to damage against you (and deals double damage with an appropriate weapon) -- momentum is symmetric. The Guarded Stance feat provides bonuses in this area. Charging into a set of braced polearms is not a good idea.<br>

## WEAPON TABLE
&nbsp;&nbsp;&nbsp;The following table summarizes the traits of the various weapons found in Incursion. Type specifies the type of damage inflicted; \[S\]lashing, \[P\]iercing or \[B\]lunt; weapons that can inflict multiple types of damage are always treated as inflicting the most favourable type. SDmg is the base damage against creatures of Medium size or smaller; LDmg is the damage against Large or larger creatures. Acc is a modifier to the attack roll, while Parry is a modifier to the wielder's Def against attacks made with slashing weapons. Speed is a percentile multiple to attack speed, while Threat specifies what range must be rolled on an attack roll naturally before any modifiers to score a threat. Crit is the damage multiplier on critical hits. Traits specifies any special qualities possessed by the weapon. Exotic weapons are marked with an asterisk.<br>
&nbsp;<br>
<b>Melee Weapon&nbsp;&nbsp;Type&nbsp;S&nbsp;SDmg&nbsp;LDmg&nbsp;Ac&nbsp;Pa&nbsp;Spd&nbsp;&nbsp;Ra&nbsp;Threat&nbsp;Crit&nbsp;Spec</b><br>
bastard sword&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d10&nbsp;1d12&nbsp;+2&nbsp;+3&nbsp;100%&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
battleaxe&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d10&nbsp;1d12&nbsp;+1&nbsp;+2&nbsp;70%&nbsp;&nbsp;--&nbsp;19-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;P<br>
broadsword&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;2d4&nbsp;&nbsp;2d5&nbsp;&nbsp;+0&nbsp;+2&nbsp;110%&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
club&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d6&nbsp;&nbsp;1d4&nbsp;&nbsp;+2&nbsp;+1&nbsp;90%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;S<br>
dire flail\*&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d8&nbsp;&nbsp;1d6&nbsp;&nbsp;+4&nbsp;+4&nbsp;100%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;RS2<br>
dwarven wara\*&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;2d6&nbsp;&nbsp;3d6&nbsp;&nbsp;+2&nbsp;+2&nbsp;90%&nbsp;&nbsp;--&nbsp;19-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;P<br>
elven thinbl\*&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d12&nbsp;1d10&nbsp;-1&nbsp;+6&nbsp;160%&nbsp;--&nbsp;18-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;PD<br>
falchion&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;2d4&nbsp;&nbsp;2d6&nbsp;&nbsp;+1&nbsp;+3&nbsp;120%&nbsp;--&nbsp;18-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
fighting stic&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d6&nbsp;&nbsp;1d4&nbsp;&nbsp;+1&nbsp;+7&nbsp;130%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;SD<br>
fullblade\*&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;3d6&nbsp;&nbsp;3d8&nbsp;&nbsp;+0&nbsp;+2&nbsp;75%&nbsp;&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
glaive&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S/P&nbsp;&nbsp;L&nbsp;1d8&nbsp;&nbsp;1d8&nbsp;&nbsp;+1&nbsp;+1&nbsp;75%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;RC<br>
great lance\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d10&nbsp;1d20&nbsp;+0&nbsp;+0&nbsp;70%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;RKCM<br>
great maul&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;H&nbsp;2d12&nbsp;2d12&nbsp;+2&nbsp;+3&nbsp;70%&nbsp;&nbsp;--&nbsp;19-20&nbsp;&nbsp;x4&nbsp;&nbsp;&nbsp;SK<br>
greataxe&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;2d8&nbsp;&nbsp;2d10&nbsp;+1&nbsp;+2&nbsp;80%&nbsp;&nbsp;--&nbsp;19-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;P<br>
greatsword&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;3d4&nbsp;&nbsp;3d6&nbsp;&nbsp;+0&nbsp;+2&nbsp;80%&nbsp;&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
guisarme&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;2d4&nbsp;&nbsp;1d6&nbsp;&nbsp;+0&nbsp;+1&nbsp;90%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;RT<br>
halberd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S/P&nbsp;&nbsp;L&nbsp;1d10&nbsp;1d12&nbsp;+1&nbsp;+4&nbsp;70%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;CT<br>
heavy flail&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d12&nbsp;1d8&nbsp;&nbsp;+4&nbsp;+5&nbsp;70%&nbsp;&nbsp;--&nbsp;18-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;S<br>
heavy lance&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d8&nbsp;&nbsp;1d12&nbsp;+0&nbsp;+0&nbsp;70%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;KCM<br>
heavy mace&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d10&nbsp;1d8&nbsp;&nbsp;+2&nbsp;+3&nbsp;80%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;S<br>
huge mornings&nbsp;P/B&nbsp;&nbsp;H&nbsp;3d8&nbsp;&nbsp;3d8&nbsp;&nbsp;+1&nbsp;+3&nbsp;80%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;S<br>
knife&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;T&nbsp;1d3&nbsp;&nbsp;1d3&nbsp;&nbsp;+1&nbsp;+0&nbsp;140%&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
kukri\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;T&nbsp;1d3&nbsp;&nbsp;1d2&nbsp;&nbsp;+2&nbsp;+3&nbsp;160%&nbsp;--&nbsp;18-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
large club&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d10&nbsp;1d6&nbsp;&nbsp;+4&nbsp;+2&nbsp;70%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;S<br>
light flail&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d9&nbsp;&nbsp;1d7&nbsp;&nbsp;+4&nbsp;+5&nbsp;90%&nbsp;&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;S<br>
light lance&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d6&nbsp;&nbsp;1d10&nbsp;+0&nbsp;+0&nbsp;70%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;KC<br>
light mace&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d6&nbsp;&nbsp;1d6&nbsp;&nbsp;+2&nbsp;+4&nbsp;110%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;S<br>
long sword&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d8&nbsp;&nbsp;1d8+1+2&nbsp;+3&nbsp;115%&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
lucern hammer&nbsp;P/B&nbsp;&nbsp;L&nbsp;2d4&nbsp;&nbsp;1d6&nbsp;&nbsp;-1&nbsp;+1&nbsp;70%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;RCP<br>
main gauche&nbsp;&nbsp;&nbsp;S/P&nbsp;&nbsp;T&nbsp;1d4&nbsp;&nbsp;1d3&nbsp;&nbsp;+0&nbsp;+5&nbsp;130%&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;D<br>
maul&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;2d8&nbsp;&nbsp;2d8&nbsp;&nbsp;+2&nbsp;+3&nbsp;70%&nbsp;&nbsp;--&nbsp;19-20&nbsp;&nbsp;x4&nbsp;&nbsp;&nbsp;SK<br>
mercurial br\*&nbsp;S/B&nbsp;&nbsp;M&nbsp;3d4&nbsp;&nbsp;3d6&nbsp;&nbsp;+2&nbsp;+3&nbsp;80%&nbsp;&nbsp;--&nbsp;19-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;S<br>
morningstar&nbsp;&nbsp;&nbsp;P/B&nbsp;&nbsp;M&nbsp;1d8&nbsp;&nbsp;1d8&nbsp;&nbsp;+3&nbsp;+3&nbsp;80%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;S<br>
nunchaku&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d6&nbsp;&nbsp;1d4&nbsp;&nbsp;+1&nbsp;+5&nbsp;160%&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;D<br>
orc double a\*&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d10&nbsp;1d12&nbsp;+1&nbsp;+3&nbsp;80%&nbsp;&nbsp;--&nbsp;19-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;P2<br>
pickaxe\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d8&nbsp;&nbsp;1d8&nbsp;&nbsp;-1&nbsp;+3&nbsp;70%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x4&nbsp;&nbsp;&nbsp;P<br>
punching dag\*&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;T&nbsp;1d6&nbsp;&nbsp;1d4&nbsp;&nbsp;-1&nbsp;+2&nbsp;140%&nbsp;--&nbsp;18-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;<br>
quarterstaff&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d8&nbsp;&nbsp;1d6&nbsp;&nbsp;+4&nbsp;+8&nbsp;100%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;T<br>
ranseur&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;2d4&nbsp;&nbsp;2d4&nbsp;&nbsp;+1&nbsp;+1&nbsp;80%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;RCD<br>
rapier&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d12&nbsp;1d10&nbsp;-1&nbsp;+6&nbsp;150%&nbsp;--&nbsp;18-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;D<br>
sap\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;T&nbsp;1d4&nbsp;&nbsp;1d2&nbsp;&nbsp;-2&nbsp;+2&nbsp;60%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
scimitar&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S/P&nbsp;&nbsp;M&nbsp;1d8&nbsp;&nbsp;1d8&nbsp;&nbsp;+2&nbsp;+5&nbsp;115%&nbsp;--&nbsp;18-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
scourge\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d6&nbsp;&nbsp;1d6&nbsp;&nbsp;+3&nbsp;+5&nbsp;85%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;ETD<br>
scythe\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;2d6&nbsp;&nbsp;1d8&nbsp;&nbsp;-2&nbsp;+4&nbsp;80%&nbsp;&nbsp;--&nbsp;18-20&nbsp;&nbsp;x4&nbsp;&nbsp;&nbsp;KT<br>
short sword&nbsp;&nbsp;&nbsp;S/P&nbsp;&nbsp;S&nbsp;1d6&nbsp;&nbsp;1d6+1+1&nbsp;+4&nbsp;140%&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
siangham&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d6&nbsp;&nbsp;1d4&nbsp;&nbsp;+2&nbsp;+3&nbsp;120%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;D<br>
sickle&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d6&nbsp;&nbsp;1d3&nbsp;&nbsp;+1&nbsp;+3&nbsp;110%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
small long sw&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d6&nbsp;&nbsp;1d6+1+2&nbsp;+3&nbsp;115%&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
spiked chain\*&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;2d4&nbsp;&nbsp;2d6&nbsp;&nbsp;+3&nbsp;+7&nbsp;100%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;RET<br>
stiletto&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;T&nbsp;1d6&nbsp;&nbsp;1d3&nbsp;&nbsp;+0&nbsp;+3&nbsp;170%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;P<br>
tiger claws&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;T&nbsp;1d6&nbsp;&nbsp;1d3&nbsp;&nbsp;+1&nbsp;+1&nbsp;120%&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
two-bladed h\*&nbsp;S/P&nbsp;&nbsp;L&nbsp;1d10&nbsp;1d10&nbsp;+2&nbsp;+4&nbsp;70%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;CT2<br>
two-bladed s\*&nbsp;S/P&nbsp;&nbsp;L&nbsp;1d8&nbsp;&nbsp;1d8&nbsp;&nbsp;+1&nbsp;+4&nbsp;120%&nbsp;--&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;2<br>
voulge&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;2d6&nbsp;&nbsp;2d6&nbsp;&nbsp;-1&nbsp;+1&nbsp;70%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;P<br>
warhammer&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d8&nbsp;&nbsp;1d8&nbsp;&nbsp;+0&nbsp;+3&nbsp;80%&nbsp;&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;SP<br>
whip\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d4&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;+1&nbsp;+5&nbsp;130%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;RSTD<br>
<b>Ranged Weapon&nbsp;Type&nbsp;S&nbsp;SDmg&nbsp;LDmg&nbsp;Ac&nbsp;Pa&nbsp;Spd&nbsp;&nbsp;Ra&nbsp;Threat&nbsp;Crit&nbsp;Spec</b><br>
bolas\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S/B&nbsp;&nbsp;S&nbsp;1d6&nbsp;&nbsp;1d4&nbsp;&nbsp;+1&nbsp;+0&nbsp;70%&nbsp;&nbsp;3&nbsp;&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;EK<br>
boomerang\*&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d6&nbsp;&nbsp;1d4&nbsp;&nbsp;+2&nbsp;+0&nbsp;100%&nbsp;6&nbsp;&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;X<br>
chakram&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d8&nbsp;&nbsp;1d6&nbsp;&nbsp;+0&nbsp;+1&nbsp;115%&nbsp;3&nbsp;&nbsp;19-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;X<br>
dagger&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S/P&nbsp;&nbsp;T&nbsp;1d4&nbsp;&nbsp;1d3&nbsp;&nbsp;+0&nbsp;+4&nbsp;135%&nbsp;3&nbsp;&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
halfspear&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d6&nbsp;&nbsp;1d6&nbsp;&nbsp;+0&nbsp;+3&nbsp;100%&nbsp;2&nbsp;&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;C<br>
handaxe&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d6&nbsp;&nbsp;1d6&nbsp;&nbsp;-1&nbsp;+1&nbsp;120%&nbsp;1&nbsp;&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;P<br>
hunga-munga&nbsp;&nbsp;&nbsp;S/P&nbsp;&nbsp;M&nbsp;1d10&nbsp;1d8&nbsp;&nbsp;+2&nbsp;+2&nbsp;95%&nbsp;&nbsp;2&nbsp;&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
javelin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d6&nbsp;&nbsp;1d6&nbsp;&nbsp;-1&nbsp;+0&nbsp;90%&nbsp;&nbsp;3&nbsp;&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
longspear&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d8&nbsp;&nbsp;1d8&nbsp;&nbsp;+0&nbsp;+1&nbsp;100%&nbsp;1&nbsp;&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;RC<br>
rock&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;T&nbsp;1d6&nbsp;&nbsp;1d2&nbsp;&nbsp;-1&nbsp;+1&nbsp;90%&nbsp;&nbsp;1&nbsp;&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
shortspear&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d8&nbsp;&nbsp;1d8&nbsp;&nbsp;+0&nbsp;+4&nbsp;100%&nbsp;2&nbsp;&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;C<br>
shotput\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;B&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d10&nbsp;1d8&nbsp;&nbsp;+0&nbsp;+0&nbsp;70%&nbsp;&nbsp;2&nbsp;&nbsp;19-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;SK<br>
shuriken&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;T&nbsp;1d2&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;+0&nbsp;175%&nbsp;4&nbsp;&nbsp;18-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;<br>
trident&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d8&nbsp;&nbsp;1d8&nbsp;&nbsp;+0&nbsp;+4&nbsp;110%&nbsp;1&nbsp;&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;C<br>
<b>Bow/Crossbow&nbsp;&nbsp;Type&nbsp;S&nbsp;SDmg&nbsp;LDmg&nbsp;Ac&nbsp;Pa&nbsp;Spd&nbsp;&nbsp;Ra&nbsp;Threat&nbsp;Crit&nbsp;Spec</b><br>
arbalest&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d10&nbsp;1d4&nbsp;&nbsp;+4&nbsp;+0&nbsp;135%&nbsp;12&nbsp;18-20&nbsp;&nbsp;x5&nbsp;&nbsp;&nbsp;P<br>
blowpipe&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;+2&nbsp;+0&nbsp;200%&nbsp;5&nbsp;&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
cranquin\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d12&nbsp;1d8&nbsp;&nbsp;+5&nbsp;+0&nbsp;135%&nbsp;14&nbsp;18-20&nbsp;&nbsp;x5&nbsp;&nbsp;&nbsp;SP<br>
hand crossbo\*&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;T&nbsp;1d6&nbsp;&nbsp;1d3&nbsp;&nbsp;+5&nbsp;+0&nbsp;135%&nbsp;8&nbsp;&nbsp;18-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;P<br>
long bow&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;L&nbsp;1d8&nbsp;&nbsp;1d4&nbsp;&nbsp;+0&nbsp;+0&nbsp;150%&nbsp;10&nbsp;18-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;<br>
short bow&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;M&nbsp;1d6&nbsp;&nbsp;1d3&nbsp;&nbsp;+0&nbsp;+0&nbsp;165%&nbsp;7&nbsp;&nbsp;18-20&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;<br>
sling&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1d6&nbsp;&nbsp;1d2&nbsp;&nbsp;+0&nbsp;+0&nbsp;100%&nbsp;5&nbsp;&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x3&nbsp;&nbsp;&nbsp;S<br>
<b>Projectile&nbsp;&nbsp;&nbsp;&nbsp;Type&nbsp;S&nbsp;SDmg&nbsp;LDmg&nbsp;Ac&nbsp;Pa&nbsp;Spd&nbsp;&nbsp;Ra&nbsp;Threat&nbsp;Crit&nbsp;Spec</b><br>
crossbow bolt&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;T&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;+0&nbsp;+0&nbsp;100%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
dart&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;T&nbsp;1d3&nbsp;&nbsp;1d4&nbsp;&nbsp;+0&nbsp;+0&nbsp;150%&nbsp;2&nbsp;&nbsp;19-20&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
flight arrow&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;+0&nbsp;+0&nbsp;100%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
sheaf arrow&nbsp;&nbsp;&nbsp;P&nbsp;&nbsp;&nbsp;&nbsp;S&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;+0&nbsp;100%&nbsp;-2&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
sling stone&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;+0&nbsp;+0&nbsp;100%&nbsp;--&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;x2&nbsp;&nbsp;&nbsp;<br>
<b>R:</b> This is a reach weapon.<br>
<b>S:</b> On a critical hit or great blow, or on 1 in 3 normal attacks, this weapon will stun a foe who fails a Fortitude save for 1d4+1 rounds.<br>
<b>E:</b> On a critical hit, or on 1 in 3 normal attacks, this weapon will entangle a foe of its size category or smaller who fails a Reflex save.<br>
<b>K:</b> On a critical hit or great blow, or on 1 in 3 normal attacks, this weapon will knock prone a character of its size category or smaller who fails a Fortitude save when struck.<br>
<b>C:</b> This weapon deals double damage when used in a charge attack.<br>
<b>M:</b> This weapon can only be used while mounted unless you are one size larger than it is.<br>
<b>P:</b> This weapon ignores two points in every five of any armour it faces.<br>
<b>T:</b> This weapon grants a +4 bonus to trip attempts.<br>
<b>D:</b> This weapon grants a +4 bonus to disarm attempts.<br>
<b>2:</b> This is a double weapon, and may be used as if wielding two different weapons at the same time.<br>
<b>X:</b> This weapon returns to the user when thrown.<br>

<b>Weapon Groups&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Weapons</b><br>
Simple Weapons&nbsp;&nbsp;&nbsp;&nbsp;club, quarterstaff, light mace, dagger, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;knife, sickle, sap, tiger claws, rock, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;arbalest, crossbow bolt, dart, sling<br>
Exotic Weapons&nbsp;&nbsp;&nbsp;&nbsp;dire flail, orc double axe, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dwarven waraxe, great lance, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;two-bladed halberd, two-bladed sword, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fullblade, elven thinblade, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mercurial broadsword, punching dagger, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;kukri, spiked chain, scourge, whip, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scythe, bolas, shotput, boomerang, sap, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cranquin, hand crossbow, pickaxe<br>
Short Blades&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;short sword, falchion, rapier, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;elven thinblade<br>
Long Blades&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scimitar, broadsword, long sword, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;small long sword, two-bladed sword, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;bastard sword, greatsword, fullblade, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mercurial broadsword, scythe<br>
Axes&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;handaxe, greataxe, orc double axe, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;battleaxe, dwarven waraxe, halberd, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pickaxe<br>
Archery&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;long bow, short bow, sheaf arrow, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;flight arrow, arbalest, blowpipe<br>
Staves&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;quarterstaff<br>
Impact&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;club, large club, maul, great maul, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;light mace, heavy mace, morningstar, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;huge morningstar, warhammer<br>
Thrown&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;handaxe, dagger, stiletto, knife, bolas, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;shotput, chakram, boomerang, hunga-munga, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;shuriken, rock, javelin, dart, sling, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sling stone<br>
Polearms&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;longspear, halberd, ranseur, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lucern hammer, two-bladed halberd, glaive, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;guisarme, voulge<br>
Spears&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;halfspear, shortspear, trident, longspear, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;javelin<br>
Lances&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;light lance, heavy lance, great lance<br>
Daggers&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dagger, stiletto, main gauche, knife, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;punching dagger, kukri<br>
Martial Weapons&nbsp;&nbsp;&nbsp;quarterstaff, fighting stick, nunchaku, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;chakram, hunga-munga, siangham, shuriken, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tiger claws<br>
Flexible&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;light flail, spiked chain, scourge, whip<br>
Firearms<br>
Light Weapons&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;light flail, handaxe, halfspear, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;quarterstaff, light mace, short sword, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scimitar, long sword, small long sword, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rapier, elven thinblade, dagger, stiletto, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;main gauche, knife, punching dagger, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;kukri, sickle, sap, siangham, tiger claws<br>
Flails&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dire flail, heavy flail<br>
Crossbows&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;arbalest, cranquin, hand crossbow<br>


&nbsp;<b>Weapon Saving Throws</b><br>
&nbsp;&nbsp;&nbsp;Some weapons have special effects that occur on a failed saving throw, such as stunning. The formula for calculating a weapon's saving throw DC is 10 + half the wielder's melee BAB, plus either the wielder's Strength modifier (knockdown, stunning) or Dexterity modifier (entangling, reach closing DC). The entangle DC also adds the weapon's Acc modifier, closing DC adds the weapon's Parry modifier and stun or knockdown add a custom modifier based on the weapon's size or weight. Characters not proficient with the weapon have a -4 penalty to this save DC, while weapon focus, specialization, mastery, high mastery and grand mastery each increase the DC by +2, culmulatively.
