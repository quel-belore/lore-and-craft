# Lore and Craft: Rules System

## Design Intent

The primary goal of this role-playing game is to allow players and the Game Master (GM) to experience adventures where each player controls **multiple playable entities**, while keeping combat smooth and fluid.

Battles are designed to be dynamic and easy to pick up in order to reduce the ratio between GM management time and player action time. They should be quick to set up and simple to resolve.

---

## 1. Dice Rolls

The system is based on a **100-sided die (d100)**:

* **Critical Failure (default):** 1 to 5
* **Critical Hit (default):** 96 to 100

### Roll Composition

A roll generally combines a **Stat**, a **Category (Sphere)**, and a **Skill**.

* *Example:* Identifying an unknown plant requires an `Intelligence + Knowledge` roll. If the GM decides a skill applies, they may allow it as a bonus: `Intelligence + Knowledge + Biology`.
* Rolling a Stat alone or a Category alone remains possible in rare cases.
* If no stat is specified for a category, use its **default stat**:

| Category (Sphere) | Default Stat |
| :--- | :--- |
| ♃ **Physical** ♃ | Strength |
| 🗝 **Adaptability** 🗝 | Agility |
| 🕮 **Knowledge** 🕮 | Intelligence |
| 🜻 **Aura** 🜻 | Endurance |
| 👁 **Concentration** 👁 | Spirit |
| ♫ **Influence** ♫ | Charisma |

---

### Types of Dice Rolls (GM)

#### 1. Single Threshold Roll *(recommended)*

The GM announces the difficulty before the roll. If the result meets or exceeds the threshold, the action succeeds.

* **Very Easy:** 4
* **Easy:** 8
* **Medium:** 12
* **Hard:** 16
* **Very Hard:** 20
* **Heroic:** 25
* **Legendary:** 30

#### 2. Hidden Target Roll

The GM announces the difficulty **after** the player rolls. Best reserved for unknown or mystical obstacles.

#### 3. Secret Roll (Concentration)

The GM asks for the player's stat, rolls the die in secret, and describes what the character perceives without giving any numbers.

* The GM must notify the player that a Concentration check is taking place.
* Unless otherwise stated, a Concentration roll **can never result in a critical failure**.
* **Critical Hit:** The GM reveals the exact die result. *(A player may also spend 1 Fate Die to learn the result).*

#### 4. Opposed Roll (Contested)

There is no difficulty threshold: the highest score wins. On a **critical hit**, the player adds their **Critical Strength (LS)** to the roll.

#### 5. Cumulative Roll

A player or group accumulates points toward an overall objective (with an optional minimum threshold). Standard scoring per roll:

* **Failure:** -1 point
* **Very Easy:** +0 points
* **Easy:** +1 point
* **Medium:** +2 points
* **Hard:** +3 points
* **Very Hard:** +4 points
* **Heroic:** +5 points
* **Legendary:** +6 points

#### 6. Ritual Roll

Out of combat only (**1 roll = 1 minute**). Costs **1 Fate Die** to begin, plus a ritual cost on each roll.

* The player adds **d6** rolls together until reaching a threshold.
* Reaching the threshold grants **1 ritual point** (+1 per additional tier reached).
* **Failure:** -1 ritual point | **Critical Failure:** -2 points. If the total drops to 0 or below, the ritual fails.

---

### Handling Critical Failures

A critical failure is a high-tension moment. The player may either **accept it** or **attempt to overturn it** by choosing a risk die (**d6, d8, d10, or d12**):

* **Result of 1:** Aggravated critical failure. *(Warning: rolling a 1 on a **d6** results in the character's permanent death without an ally's intervention).*
* **Result of 6 or higher:** The critical failure becomes a regular failure.
* **Maximum value on the die:** The critical failure turns into a **Critical Hit**.

---

## 2. Stats and Gauges

### Major Stats

* **Strength:** Grants +10 Attack Damage (AD) and +10 Physical Parry (PP).
* **Agility:** Grants +10 Initiative (INI) and +1 Energy.
* **Intelligence:** Grants +10 Ability Power (AP) and +5 Mana.

### Minor Stats

* **Endurance:** Grants +10 Encumbrance and +5 Hit Points (HP).
* **Spirit:** Grants +10 Elemental Parry (PE) and +10 Presence (PR).
* **Charisma:** Grants +10 Negotiation and +1 Inventory Point (IP).

### Special Stat: Luck

* Determines your base critical hit chance and grants **+10 Critical Strength (LS)**.
* *Restriction:* Can never be increased through a stat choice that does not explicitly mention Luck.

### Primary Gauges

* **Hit Points (HP):** `10 + (5 × Endurance ★)`
  * *At 0 HP:* The character falls into a coma. They are either healed back to 100% and return to combat with 50% of their HP, or they drop into negative HP. If they reach `-Max HP`, they die permanently.
* **Mana Points:** `5 + (5 × Intelligence ★)` — Used to cast spells.
* **Initiative (INI):** `2 × Agility ★`
* **Dodge:** Can never exceed Initiative. Functions like temporary HP: as long as you only lose Dodge, the attack does not apply any **IMPACT** effects.

---

## 3. Sub-Stats and Combat Rhythm

Sub-stats operate in **increments of 10**:

* **AD (Attack Damage):** +1 physical damage per 10 AD. The remainder is called the *carryover* (*remnant*).
* **AP (Ability Power):** +1 elemental damage or healing per 10 AP. The remainder is called the *carryover*.
* **LS (Critical Strength):** +1 damage on an offensive critical hit per 10 LS.
* **Armor:** Reduces physical damage taken by 1 per 10 Armor *(minimum 1 damage taken)*.
* **PP (Physical Parry):** Added to Armor when parrying *(minimum 1 damage taken)*.
* **Elemental Resistance:** Reduces elemental damage taken by 1 per 10 *(minimum 1 damage taken)*.
* **PE (Elemental Parry):** Added to Elemental Resistance when parrying. Also serves as the base damage for psychic attacks instead of AP.
* **PR (Presence):** +1 to unspecified healing per 10 PR. Increases **Astra** earned as quest rewards. Replaces AD or AP for certain weapons and skills.
* **Negotiation:** Added to social haggling rolls (increased by Charisma and visible equipment).

### Combat Rhythm

At the start of each combat, roll **2d10** to determine the **Offensive Rhythm** and **Defensive Rhythm**, which make use of the remainders (*carryovers*) of your sub-stats:

* **Offensive Rhythm:** Increases AD, AP, and LS.
* **Defensive Rhythm:** Increases PE, PR, and PP.

---

## 4. Spheres, Skills, and Specialties

* **Spheres (Categories):** Govern skills and provide an accuracy bonus during adventures.
  * *Concrete Spheres (direct outcome):* ♃ Physical, 🗝 Adaptability, 🕮 Knowledge.
  * *Abstract Spheres (open interpretation / delayed effect):* 🜻 Aura, 👁 Concentration, ♫ Influence.
* **Skills:** Go up to **5 ★**. Each ★ grants **+1 accuracy**.
* **Specialties:** Unlocked at a skill's 5th ★ (also up to **5 ★**). Each ★ in a specialty grants **+1% critical hit chance**. Every category has at least the *Mastery* specialty.

### Category Details

* **♃ Physical:** Actions tied to training and bodily discipline.
* **🗝 Adaptability:** Actions requiring quick reactions and resourcefulness.
* **🕮 Knowledge:** Actions based on learning and erudition.
* **👁 Concentration:** Includes skills such as *Perception*, *Investigation*, or *Sense* (subject to the GM's secret roll rules).
* **🜻 Aura & ♫ Influence (Social Discipline):**
  * Share the same skills (though points bought in Aura are not automatically gained in Influence).
  * **Aura:** Actions without direct opposition (speeches, intimidation, commanding presence).
  * **Influence:** Actions with direct opposition or debate (opposed roll; the GM may hide the skill used to conceal a lie).

---

## 5. Disciplines

### Social

A super-category combining Aura and Influence. Each point in Social grants +1 accuracy in both spheres.

### Weapons

Each point in Weapons increases accuracy. **Using a weapon without at least 1 point in its sphere imposes Disadvantage.**

* **Slashing:** Dagger, sword (1H / 2H), axe (1H / 2H), katana, claw.
* **Blunt:** Staff, hammer (1H / 2H) — *often used to stun*.
* **Piercing:** Spear, halberd — *designed to pierce heavy armor*.
* **Shield:** Category dedicated to shields.
* **Fist:** Unarmed combat (essential for monks and tavern brawls).
* **Leg:** Kicks and leg techniques.

### Ether (Magic)

Each point in Ether increases magical accuracy.

* **Arcane:** Magic based on order and study.
* **Natural:** Magic drawn from nature.
* **Faith:** A magic not yet fully understood.
* **Necromancy:** Magic drawing its power from the afterlife.

### Art

Each point in Art increases artistic accuracy.

* **Singing:** Hymns and bardic vocal magic.
* **Dancing:** Bodily expression usable on the battlefield as well as in society.

---

## 6. Equipment and Inventory

### Weapon Categories

* **Light Damage:** Dagger, mage staff, pistol.
* **Moderate Damage:** 1-handed sword, 1-handed hammer, bow.
* **Heavy Damage:** 2-handed weapons, spear, halberd, trident, rifle.

### Armor and Protection

* **Light Armor:** Can be embroidered for additional bonuses.
* **Medium Armor:** Made of leather, designed for mobility (grants an Initiative bonus).
* **Heavy Armor:** Imposes **-10 Initiative**.