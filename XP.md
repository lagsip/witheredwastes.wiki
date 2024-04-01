<b>XP</b><br><br>

XP is a well known and commonly used system. You gain experience points through performing various everyday tasks and once you have accumulated a certain amount you will be able to level up. Leveling up in turn will allow you to gain stat points to invest into your stats.<br><br><br>

In this pack I have classified its sources into 6 categories:<br>
<ol>
<li>Combat Tasks:
<ul>
<li>varying base XP for killing mobs (see below)</li>
</ul>
</li>
<li>Social Tasks:
<ul>
<li>4 base XP for curing zombie villagers</li>
<li>8 base XP for defending against raids</li>
<li>2 base XP for trading with villagers</li>
<li>4 base XP for defeating raid captains</li>
</ul>
</li>
<li>Sorcery Tasks:
<ul>
<li>2 base XP for enchanting items</li>
</ul>
</li>
<li>Fortune Tasks:
<ul>
<li>1 base XP for fishing</li>
</ul>
</li>
<li>Alchemy Tasks:
<ul>
<li>2 base XP for brewing potions</li>
</ul>
</li>
<li>Nature Tasks:
<ul>
<li>1 base XP for breeding animals</li>
<li>2 base XP for taming animals</li>
</ul>
</li>
</ol>

<u>Special Task - Mob Kills</u><br><br>

The XP a mob kill rewards in base depends on its own attributes. The pack uses attack damage, max hp and movement speed for calculation as follows:<br>
base_xp = (atk_dmg/2) + (max_hp/20) + (mov_spd/700)<br><br><br>

<u>Multipliers</u><br><br>

There are three XP multipliers in total:<br>
<ol>
<li>Global XP Multiplier</li>
<li>XP Class Multiplier</li>
<li>Cooldown Multiplier</li>
</ol>
<br><br>
Global XP Multiplier:<br>
This multiplier is a positive, fixed multiplier that will be multiplied with any base XP. It is applied first. It is by default set to 8 but can be modified in the settings.<br><br>
XP Class Multiplier:<br>
This multiplier is a positive, dynamic multiplier that will be multiplied with the result of base XP with the Global XP Multiplier. So it is applied after the Global XP Multiplier. It uses your Stat Points in order to determine individual multipliers for every XP Class.<br>
<ol>
<li>The Combat Multiplier is the average of all Combat Stats (Strength + Agility + Dexterity + Vitality)/4 divided by 1.5 divided by 64. ((((str+agi+dex+vit)/4)1.5)/64)</li>
<li>The Social Multiplier is calculated by your Charisma Stat divided by 64. (char/64)</li>
<li>The Sorcery Multiplier is calculated by your Magic Stat divided by 64. (mag/4)</li>
<li>The Fortune Multiplier is calculated by your Foresight Stat divided by 64. (fos/4)</li>
<li>The Alchemy Multiplier is calculated by your Intelligence Stat divided by 64. (int/4)</li>
<li>The Nature Multiplier is calculated by your Wisdom Stat divided by 64. (wis/4)</li>
</ol>
<br><br>
Cooldown Multiplier:<br>
This multiplier is a negative, dynamic multiplier reducing the amount of XP gained. It is applied last. What it is, is a percentage ranging from 0% to 100% based on how much XP you gained recently in order to prevent extensive XP farming.<br>
For every <b>Base XP with Global Multiplier</b> (so before the Class Multiplier is applied) you gain, the cooldown will be reduced by 1%, and every tick it will increased by 0.1% until hitting 100% again.

