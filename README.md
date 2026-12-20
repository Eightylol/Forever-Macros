# 📜 WoW Forever Macro Compendium

Practical class, profession and utility macros for **World of Warcraft: Forever**. Choose macros that add useful targeting, modifiers or control; put ordinary single-action spells directly on your action bar.

> 🧪 **Testing status:** Documentation reviewed December 10, 2026 against Blizzard's hotfixes through December 9 and WoW Forever client data for build 1.60.1.71346. This review did not include live-game testing. Spell availability depends on level, talents, race and pet. Check each macro with your character before relying on it.

<a id="contents"></a>

## 🧭 Contents

- [Setup and macro rules](#setup-and-macro-rules)
- [Communication and Lua](#communication-and-lua)
- [Druid](#druid)
- [Hunter](#hunter)
- [Mage](#mage)
- [Paladin](#paladin)
- [Priest](#priest)
- [Rogue](#rogue)
- [Shaman](#shaman)
- [Warlock](#warlock)
- [Warrior](#warrior)
- [Universal](#universal)
- [Professions and camping](#professions-and-camping)
- [Sources](#sources)
- [Buy me a coffee](#buy-me-a-coffee)

<br>

---

<br>

<a id="setup-and-macro-rules"></a>

## 🛠️ Setup and macro rules

Open `/macro`, create a character-specific macro, select the question-mark icon and paste one code block. Keep each macro within **255 characters**, including line breaks; the examples below are checked against that conservative limit. Use spell names from your localized spellbook. Unranked spells avoid pinning an obsolete rank. Talent spells must be learned.

- One press normally executes at most one ability on the global cooldown (GCD). Separate `/cast` lines do not wait. Off-GCD actions and item cooldown rules still apply.
- `/castsequence` needs repeated presses, advances only when its current action succeeds, and can stall. `reset=5` counts inactivity, not a timer that casts the next spell.
- `[@mouseover,help,nodead][help,nodead][@player]` means friendly living mouseover, friendly living target, then self. `[]` uses normal targeting/auto-self-cast settings; it is not an explicit self target.
- `[@focus,harm,nodead][harm,nodead]` means hostile living focus, then target. Focus is set with `/focus`; it is not automatically your tank.
- Use `mod:shift`, `mod:ctrl`, or `mod:alt` for deliberate choices. A conflicting modified key binding can intercept the press.
- `!` prevents toggling an applicable toggle off. It does not bypass a cooldown, force a proc or confirm a cast.
- `/stopcasting` interrupts your current cast/channel. Use it deliberately for urgent interrupts, not on every heal.
- `/cancelaura` removes a cancellable aura, not arbitrary harmful debuffs. `/cancelform` can expose a druid in caster form.
- `/startattack` may break crowd control or stealth. It is intentionally omitted from control/opening macros.
- Warrior stances normally use 1 Battle, 2 Defensive, 3 Berserker. Verify druid form indices on your character before using form conditions.
- `[@cursor]` specifies ground placement for supported spells; it is not a general `cursor` condition.

**Commands:** `/cast`, `/use`, `/stopcasting`, `/stopattack`, `/startattack`, `/focus`, `/clearfocus`, `/petattack`, `/petpassive`, `/petfollow`, `/petmoveto`, `/equipslot`, `/dismount`, `/cancelaura`, `/stopmacro`.

<br>

### Conditions in square brackets

Conditions filter an action; they do not wait for it to become usable. Unit selectors choose whom it affects. `btn:2` matches a right-click on the action-bar button. A normal keybind uses the default branch unless a separate modifier matches. See [macro conditional syntax](https://us.forums.blizzard.com/en/wow/t/macros-essential-information/21139).

| Syntax                                    | Purpose                                        |
| ----------------------------------------- | ---------------------------------------------- |
| `@mouseover`, `@focus`, `@player`, `@pet` | Select mouseover, focus, yourself or your pet. |
| `help` / `harm`                           | Require an ally / enemy.                       |
| `exists`                                  | Require a unit.                                |
| `dead` / `nodead`                         | Require a dead / living unit.                  |
| `combat` / `nocombat`                     | Check your combat state.                       |
| `mod:shift`, `mod:ctrl`, `mod:alt`        | Check held modifier keys.                      |
| `nomod`                                   | No modifier held.                              |
| `stance:1` / `form:3`                     | Check stance / form index.                     |
| `stealth` / `nostealth`                   | Check stealth state.                           |
| `pet` / `nopet`                           | Check pet presence.                            |
| `channeling` / `nochanneling`             | Check whether you are channeling.              |
| `worn:Bows` / `equipped:Bows`             | Check equipped item type; synonymous keywords. |
| `group:party` / `group:raid`              | Check group type.                              |

**Reading a line:** commas require all tests; adjacent brackets offer alternatives; a semicolon introduces another action; `[]` accepts normal targeting. A matching option that fails range or cooldown checks does not fall through.

**Avoid redundant checks:** `help`, `harm` and `dead` each imply `exists`; adding `exists` to the same bracket is unnecessary. `@target` is also optional because the current target is the default. Keep `nodead` when you need a living unit: `help` and `harm` do not replace it. Without it, a dead mouseover can match and block the target/self fallback. `nodead` alone does not establish that a unit exists, so pet checks such as `[@pet,exists,nodead]` remain useful.

`!` precedes applicable toggle spells; `#showtooltip` controls button display. Neither is a bracket condition. Keep condition keywords in English; localize spell names and equipment-type values. Confirm your character's form indices.

<br>

**Equipment slots:** **13** first trinket, **14** second trinket, **16** main hand, **17** off hand. Equipping a trinket is not activating it; equipment restrictions and equip cooldowns still apply.

---

<br>
<br>

<a id="communication-and-lua"></a>

## 💬 Communication and Lua

Modern API namespaces, protected/secret values, encounter restrictions and chat throttles must be checked against the current client. Addon messaging belongs in an addon using its supported API, not this copy-ready library.

Use `%t` in slash-command chat for the current target. Do not rely on `%f` or `%m`, or expect `%t` embedded in a Lua string to perform slash-command substitution. `/run` cannot bypass secure casting/targeting restrictions. Raid warnings require appropriate group privileges. Whisper recipients should be entered explicitly; a creature focus is not a whisper recipient.

<br>

### Separate party intent callout

This announces your **current target**, not your mouseover or focus. Press only when useful. A `/cast` followed by chat sends the chat even if the cast fails. Use callouts to communicate intent rather than confirm success.

```text
/p Preparing crowd control on %t - please avoid damage.
```

---

<br>
<br>

<a id="druid"></a>

## 🌿 Druid

**WoW Forever changes:** Use Faerie Fire in caster or feral forms. Revive provides out-of-combat resurrection. Use your learned Bear/Dire Bear name in form templates. Shifting and a follow-up ability can need another press after the GCD. See [official Druid changes](https://news.blizzard.com/en-us/article/24301515/world-of-warcraft-forever-class-deep-dives-hunter-and-druid).

Focus: form setup, crowd control and healing without changing targets. Put straightforward abilities such as Barkskin directly on your action bar.

**Form numbers follow the buttons on your shapeshift bar, from left to right.** `form:3` means the third form button, not always Cat Form. With Bear, Aquatic and Cat learned, Cat is form 3. If you have not learned Aquatic Form, Cat is the second button, so use `form:2` instead. Adjust every Cat Form condition in these templates, including `noform:3` and the Cat entry in `form:1/3`, to match your own bar.

<br>

### Bash / bear setup

Replace Dire Bear Form with Bear Form if that is what you know.

```text
#showtooltip Bash
/cast [noform:1] Dire Bear Form
/cast [form:1] Bash
```

<br>

### Cat Form

Enters Cat Form. From Cat Form, this can re-enter the form and spend Mana. Use a separate attack key for repeated combat presses.

```text
#showtooltip Cat Form
/cast !Cat Form
```

<br>

### Re-enter Bear / Cat Form — roots and slows

Re-enter your current feral form to clear removable roots and slows. Acts only in Bear/Dire Bear or Cat Form. Verify Bear is form 1 and Cat is form 3; replace Dire Bear Form with Bear Form if needed. Each press spends shifting resources, so keep this separate from normal attacks. Adapted from [Method's Forever Druid guide](https://www.method.gg/wow-forever/class-guides/feral-tank-druid/interface-addons-and-macros).

```text
#showtooltip
/cast [form:1] Dire Bear Form; [form:3] Cat Form
```

<br>

### Feral Charge — Bear / Cat

Requires the talent. Use from Bear/Dire Bear or Cat Form on a hostile living mouseover or your current enemy. Verify Bear is form 1 and Cat is form 3. Bear interrupts and immobilizes. Cat leaps behind the target and enters combat on a successful charge, so plan Prowl before the leap. Test both forms. If the wrong variant appears right after shifting, let the bar update and try the learned spellbook button. [Blizzard's Druid changes](https://news.blizzard.com/en-us/article/24301515/world-of-warcraft-forever-class-deep-dives-hunter-and-druid) and [November 9 and December 1 hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip Feral Charge
/cast [form:1/3,@mouseover,harm,nodead][form:1/3,harm,nodead] Feral Charge
```

<br>

### Growl

Taunts a hostile mouseover, then your current enemy, while in Bear Form.

```text
#showtooltip Growl
/cast [form:1,@mouseover,harm,nodead][form:1,harm,nodead] Growl
```

<br>

### Lacerate

Requires the Feral talent and Bear or Dire Bear Form. Apply or refresh Lacerate on a living hostile mouseover without changing your selected target, or use it on your current enemy. The December 7 hotfix increased the weapon damage per existing stack and reduced its threat multipliers. [Blizzard hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip Lacerate
/cast [form:1,@mouseover,harm,nodead][form:1,harm,nodead] Lacerate
```

<br>

### Faerie Fire

Targets a hostile living mouseover, then your current enemy. In WoW Forever the same spell works in Cat, Bear and Dire Bear Form. It prevents an affected enemy from entering Stealth or turning invisible. [Blizzard's Druid changes](https://news.blizzard.com/en-us/article/24301515/world-of-warcraft-forever-class-deep-dives-hunter-and-druid).

```text
#showtooltip Faerie Fire
/cast [@mouseover,harm,nodead][harm,nodead] Faerie Fire
```

<br>

### Entangling Roots

Hostile mouseover → hostile focus → current enemy. Your selected target stays unchanged.

```text
#showtooltip Entangling Roots
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Entangling Roots
```

<br>

### Hibernate

Hostile mouseover → hostile focus → current enemy. Your selected target stays unchanged.

```text
#showtooltip Hibernate
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Hibernate
```

<br>

### Innervate

Friendly mouseover → friendly target → self, without changing your selected target. With the Dreamstate talent, casting Innervate on another player also returns Mana to you. [November 25 hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip Innervate
/cast [@mouseover,help,nodead][help,nodead][@player] Innervate
```

<br>

### Remove Curse / Abolish Poison

**Normal:** Remove Curse. **Shift:** Abolish Poison. Targets a living friendly mouseover, then a living friendly target, then yourself. This Feral setup leaves Bear or Cat Form before casting. Adjust the Cat form number to match your bar.

```text
#showtooltip
/cancelform [form:1/3]
/cast [mod:shift,@mouseover,help,nodead][mod:shift,help,nodead][mod:shift,@player] Abolish Poison; [@mouseover,help,nodead][help,nodead][@player] Remove Curse
```

<br>

### Healing Touch

Friendly mouseover → friendly target → self. Useful for a direct heal without changing your selected target.

```text
#showtooltip Healing Touch
/cast [@mouseover,help,nodead][help,nodead][@player] Healing Touch
```

<br>

### Rejuvenation

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Rejuvenation
/cast [@mouseover,help,nodead][help,nodead][@player] Rejuvenation
```

<br>

### Regrowth

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Regrowth
/cast [@mouseover,help,nodead][help,nodead][@player] Regrowth
```

<br>

### Wild Growth / Nature's Swiftness

**Normal:** Cast Wild Growth on a friendly living mouseover, a friendly living target, or yourself. **Shift:** Prepare Nature's Swiftness and attempt Wild Growth. Learn both talents and check that Wild Growth is ready before spending Nature's Swiftness. Blizzard added this instant-cast interaction on November 10. [Blizzard hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip Wild Growth
/cast [mod:shift] Nature's Swiftness
/cast [@mouseover,help,nodead][help,nodead][@player] Wild Growth
```

<br>

### Mark / Gift of the Wild / Thorns

**Normal:** Mark of the Wild. **Shift:** Gift of the Wild. **Ctrl:** Thorns. Choose a friendly target or use your normal self-cast behavior. Learn the selected spell and carry its reagents; this does not automatically leave a form or cycle through buffs.

```text
#showtooltip
/cast [mod:ctrl] Thorns; [mod:shift] Gift of the Wild; Mark of the Wild
```

<br>

### Pounce / Rake

Use in Cat Form with Prowl for the stealth opener. Do not add `/startattack` before it. Shadowmeld alone does not grant Pounce or Ravage; Blizzard corrected that interaction in the [November 6 hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-november-6-2026).

```text
#showtooltip
/cast [stealth] Pounce; Rake
```

<br>

### Pounce / Rake — shared action-bar slot

Put this macro in the same slot on your unshifted, Bear and Cat bars. It chooses by your actual form if the visible bar is slow to update. In Cat Form, it uses Pounce from Prowl or Rake otherwise. It uses Maul in Bear and Moonfire when unshifted. Adjust the form numbers to match your bar. [Adapted from Snupy's Feral Druid macros](https://gist.github.com/Snupy1/b7d06ac7e05d09bf466175b29d39ccfe).

```text
#showtooltip
/cast [form:3,stealth,harm,nodead] Pounce; [form:3,harm,nodead] Rake; [form:1,harm,nodead] Maul; [noform,harm,nodead] Moonfire
```

<br>

### Ravage / Shred

In Cat Form: Ravage while stealthed with Prowl, otherwise Shred. Position requirements still apply.

```text
#showtooltip
/cast [stealth] Ravage; Shred
```

<br>

### Shred / Shifting Power

**Normal:** start attacking a living enemy and use Shred. **Shift:** use your learned Shifting Power talent. Use in Cat Form; Shred's position and resource requirements still apply. Shift does not start auto-attack, but it does not stop an attack already running.

```text
#showtooltip
/startattack [nomod:shift,harm,nodead]
/cast [mod:shift] Shifting Power; [harm,nodead] Shred
```

<br>

### Prowl / Cat setup

Verify Cat is form 3. May need another press after shifting.

```text
#showtooltip Prowl
/cast [noform:3] Cat Form
/cast [form:3,nocombat] !Prowl
```

<br>

### Dash / Cat setup

Enter Cat Form, then use Dash. Another press may be needed after shifting.

```text
#showtooltip Dash
/cast [noform:3] Cat Form
/cast [form:3] Dash
```

<br>

### Rebirth / Revive

Combat selects Rebirth; otherwise Revive. A living or hostile target is not selected. Rebirth still needs its reagent/cooldown.

```text
#showtooltip
/cast [combat,@mouseover,help,dead][combat,help,dead] Rebirth; [@mouseover,help,dead][help,dead] Revive
```

<br>

### Healing potion / Healthstone — item template

**Normal:** healing potion. **Shift:** Healthstone. The macro keeps your current form. Replace the examples with the exact items in your bags. [Blizzard's shapeshifting changes](https://news.blizzard.com/en-us/article/24301515/world-of-warcraft-forever-class-deep-dives-hunter-and-druid).

```text
#showtooltip
/use [mod:shift] Major Healthstone; Major Healing Potion
```

<br>

### Cancel form

Return to caster form with a dedicated button.

```text
/cancelform
```

<br>

### Travel forms

Only learned forms; no automatic fallback if the selected form is unavailable.

```text
#showtooltip
/cast [swimming] !Aquatic Form; [outdoors] !Travel Form; !Cat Form
```

---

<br>
<br>

<a id="hunter"></a>

## 🏹 Hunter

**WoW Forever changes:** Traps work in combat, are placed at your feet and share a cooldown. Use control and traps separately. Talent-dependent abilities such as Bestial Wrath and Scatter Shot require the appropriate build. Summoned Hawks can keep attacking even when your controllable pet is Passive. Dismiss them separately before crowd control. [Blizzard development notes](https://us.forums.blizzard.com/en/wow/t/2360696/9) and [November 25 hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

Focus: Auto Shot, pet handling and crowd control. Put Bestial Wrath and Rapid Fire directly on your action bar. Use [shared pet positioning](#pet-positioning) to park or recall your pet. Place Freezing Trap at your feet on a separate action from Scatter Shot.

<br>

### Aimed Shot

Starts Auto Shot without toggling it off on repeated presses. Since December 4, Strider Kick shares a cooldown with both Aimed Shot and Multi-Shot. The usual range and movement rules still apply. [Blizzard hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip Aimed Shot
/cast !Auto Shot
/cast [harm,nodead] Aimed Shot
```

<br>

### Arcane Shot

**Normal:** start Auto Shot and use Arcane Shot. **Alt:** use Summon Hawk if you have the Beast Mastery talent. Both abilities share a cooldown. Repeated presses preserve Auto Shot.

```text
#showtooltip [mod:alt] Summon Hawk; Arcane Shot
/cast [nomod:alt,harm,nodead] !Auto Shot
/cast [mod:alt,harm,nodead] Summon Hawk; [harm,nodead] Arcane Shot
```

<br>

### Serpent / Viper / Scorpid Sting

**Normal:** start Auto Shot and apply Serpent Sting. **Alt:** Viper Sting. **Ctrl:** Scorpid Sting. The modifier branches leave your current Auto Shot setting alone.

```text
#showtooltip [mod:alt] Viper Sting; [mod:ctrl] Scorpid Sting; Serpent Sting
/cast [nomod:alt,nomod:ctrl,harm,nodead] !Auto Shot
/cast [mod:alt,harm,nodead] Viper Sting; [mod:ctrl,harm,nodead] Scorpid Sting; [harm,nodead] Serpent Sting
```

<br>

### Auto Shot

Starts Auto Shot without toggling it off on repeated presses. Requires a valid enemy and normal range/movement conditions.

```text
#showtooltip Auto Shot
/cast !Auto Shot
```

<br>

### Hunter's Mark — mouseover

Marks a living hostile mouseover or your current enemy. Useful for marking before a pull while keeping your current target and leaving the pet in place.

```text
#showtooltip Hunter's Mark
/cast [@mouseover,harm,nodead][harm,nodead] Hunter's Mark
```

<br>

### Hunter's Mark / pet attack

Starts the pet immediately. Use the mouseover version above for marking before a pull.

```text
#showtooltip Hunter's Mark
/petattack [harm,nodead]
/cast [harm,nodead] Hunter's Mark
```

<br>

### Feign Death

Stops your cast and attacks, recalls your pet, then attempts Feign Death.

```text
#showtooltip Feign Death
/stopcasting
/stopattack
/petpassive
/petfollow
/cast Feign Death
```

<br>

### Scatter Shot

Stops your cast and attacks, recalls your pet, then attempts Scatter Shot on a hostile living mouseover or your current enemy. Existing damage over time can still break the effect.

```text
#showtooltip Scatter Shot
/stopcasting
/stopattack
/petpassive
/petfollow
/cast [@mouseover,harm,nodead][harm,nodead] Scatter Shot
```

<br>

### Tranquilizing Shot

Removes an eligible effect from a hostile living mouseover, then focus, then your current enemy. Your selected target stays unchanged.

```text
#showtooltip Tranquilizing Shot
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Tranquilizing Shot
```

<br>

### Scare Beast

Attempts to fear a hostile living mouseover or your current enemy. The selected unit must be an eligible beast. Choose your mouseover carefully when fighting mixed packs.

```text
#showtooltip Scare Beast
/cast [@mouseover,harm,nodead][harm,nodead] Scare Beast
```

<br>

### Flare — cursor placement

Places Flare on the ground under your cursor to reveal hidden enemies. Aim before pressing the key to place it without a targeting click.

```text
#showtooltip Flare
/cast [@cursor] Flare
```

<br>

### Volley — cursor placement

Starts channeling Volley at the ground under your cursor. Repeated presses preserve the current channel. Volley has a 30-second cooldown in Forever.

```text
#showtooltip Volley
/cast [@cursor,nochanneling] Volley
```

<br>

### Freezing Trap / pet recall

Stops your attacks and recalls your pet before placing the trap at your feet. Existing damage-over-time effects can still break the freeze. Your pet stays Passive until you change its behavior or give another attack command.

```text
#showtooltip Freezing Trap
/stopcasting
/stopattack
/petpassive
/petfollow
/cast Freezing Trap
```

<br>

### Aspects: Hawk / Cheetah / Monkey / Pack

**Normal:** Hawk. **Shift:** Cheetah. **Ctrl:** Monkey. **Alt:** Pack. Learn the chosen aspect before using it. Repeated presses preserve it.

```text
#showtooltip
/cast [mod:alt] !Aspect of the Pack; [mod:ctrl] !Aspect of the Monkey; [mod:shift] !Aspect of the Cheetah; !Aspect of the Hawk
```

<br>

### Cancel travel aspects

Remove your own Cheetah or Pack before taking hits, without casting another aspect. This does not remove an existing daze or another Hunter's Pack.

```text
/cancelaura Aspect of the Cheetah
/cancelaura Aspect of the Pack
```

<br>

### Revive / Call / Mend Pet

Shift forces Revive Pet when a dead or despawned pet is unavailable as a pet unit. Repeated presses preserve an active channel. The December 8 hotfix increased Mend Pet healing by 25%. [Blizzard hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip
/stopmacro [channeling]
/cast [mod:shift][@pet,dead] Revive Pet; [nopet] Call Pet; [@pet,exists,nodead] Mend Pet
```

<br>

### Pet attack / recall

Normal press sends your pet to a hostile living mouseover, otherwise your current enemy. Shift recalls even when an enemy remains selected. For ground placement, use [shared pet positioning](#pet-positioning).

```text
#showtooltip
/petattack [nomod:shift,@mouseover,harm,nodead][nomod:shift,harm,nodead]
/petpassive [mod:shift]
/petfollow [mod:shift]
```

<br>

### Pet family ability — manual control

Commands your active pet to use its listed family ability on your current living enemy. Teach the ability first and turn off autocast if you want to save it for this key. Use your client’s pet family and spell names. Bird of Prey is the current family name for owls.

```text
#showtooltip
/stopmacro [noharm][dead][nopet]
/cast [pet:Hyena] Tendon Rip; [pet:Spider] Web; [pet:Crocolisk] Dismember; [pet:Crab] Pinch; [pet:Bird of Prey] Mine!; [pet:Bat] Sonic Blast
```

<br>

### Growl autocast — enable / disable

**Normal:** enable Growl autocast. **Shift:** disable it when another tank should hold enemies. Repeated presses preserve your chosen setting. Requires a pet with Growl; check the pet-bar autocast indicator and insert the learned rank if your client requires it. This changes autocast, not the pet's attack target.

```text
#showtooltip Growl
/petautocaston [nomod:shift] Growl
/petautocastoff [mod:shift] Growl
```

<br>

### Eagle Eye scouting

Recast Eagle Eye from the current scouting view rather than returning to your character. Click each new ground destination yourself. Useful for checking distant areas and searching for rare beasts; loading and zone limits still apply. See [Gladius Gaming's Forever scouting example](https://mobalytics.gg/wow-forever/classes/forever-solo-hunter-gladius-gaming).

```text
#showtooltip Eagle Eye
/cast !Eagle Eye
```

<br>

### Feed Pet — item template

Replace YOUR PET FOOD with an appropriate food from your bags. Verify Feed Pet exists and the pet diet accepts it.

```text
#showtooltip Feed Pet
/cast [nocombat,@pet,exists,nodead] Feed Pet
/use [nocombat,@pet,exists,nodead] YOUR PET FOOD
```

<br>

### Melee choices

**Normal:** Raptor Strike. **Shift:** Mongoose Bite after a dodge or an Expose Prey proc. [Forever Mongoose Bite spell data](https://talentsforever.com/hunter/abilities/mongoose-bite).

```text
#showtooltip
/cast [mod:shift] Mongoose Bite; Raptor Strike
/startattack [harm,nodead]
```

---

<br>
<br>
<br>

<a id="mage"></a>

## ❄️ Mage

**WoW Forever changes:** Arcane Blast requires its talent. Use deliberate downranking for utility rather than damage; see [Mage changes](https://news.blizzard.com/en-us/article/24302097/world-of-warcraft-forever-class-deep-dives-mage-and-shaman).

Focus: interrupts, crowd control, cursor placement and preserving channels.

<br>

### Arcane Blast

Does not interrupt an existing channel when pressed again.

```text
#showtooltip Arcane Blast
/cast [nochanneling] Arcane Blast
```

<br>

### Armor / magic buffs

With no modifier, use the keybind or left-click for Ice Armor and right-click for Mage Armor. **Shift:** Arcane Intellect. **Ctrl:** Dampen Magic. **Alt:** Amplify Magic. Select the intended ally for the targeted buffs. Replace Ice Armor with Frost Armor until you learn it.

```text
#showtooltip
/cast [mod:alt] Amplify Magic; [mod:ctrl] Dampen Magic; [mod:shift] Arcane Intellect; [btn:2] Mage Armor; Ice Armor
```

<br>

### Conjure Food / Water

**Normal:** conjure water. **Shift or right-click:** conjure food.

```text
#showtooltip
/cast [mod:shift][btn:2] Conjure Food; Conjure Water
```

<br>

### Eat and drink — conjured item template

Out of combat, use your conjured water and food together when you need both mana and health. Replace both names with the exact items in your bags. Stay seated while eating and drinking.

```text
#showtooltip Conjured Crystal Water
/stopmacro [combat]
/use Conjured Crystal Water
/use Conjured Cinnamon Roll
```

<br>

### Conjure Mana Gem

**Normal:** Agate. **Shift:** Jade. **Ctrl:** Citrine. **Alt:** Ruby. Each press selects a single gem. Learn its conjuring spell before using the corresponding key.

```text
#showtooltip
/cast [mod:alt] Conjure Mana Ruby; [mod:ctrl] Conjure Mana Citrine; [mod:shift] Conjure Mana Jade; Conjure Mana Agate
```

<br>

### Use Mana Gem

Uses the strongest mana gem in your bags, starting with Ruby and working down to Agate. The gems share a cooldown.

```text
#showtooltip
/use Mana Ruby
/use Mana Citrine
/use Mana Jade
/use Mana Agate
```

<br>

### Wizard oil / scrolls / elixir — item template

**Normal:** wizard oil. **Shift:** weapon imbue scroll. **Ctrl:** frog familiar. **Alt:** elixir. Left-click or use the keybind to apply a coating to the main hand. Right-click for the off hand. Match the scroll to an eligible weapon, use exact item names, and confirm any replacement dialog manually.

```text
#showtooltip
/use [mod:alt] Minor Arcane Elixir; [mod:ctrl] Scroll of Frog Familiar; [mod:shift] Scroll of Imbue Spark; Lesser Wizard Oil
/stopmacro [mod:alt][mod:ctrl]
/use [btn:2] 17; 16
```

<br>

### Teleport — Alliance

**Normal:** Stormwind. **Shift:** Ironforge. **Ctrl:** Darnassus. **Alt:** Dalaran, learned at level 50 in Forever. Requires the corresponding learned spell and a Rune of Teleportation. [Forever teleport trainer list](https://wowforeverclasses.com/articles/mage-portals-teleports-wow-forever).

```text
#showtooltip
/cast [mod:alt] Teleport: Dalaran; [mod:ctrl] Teleport: Darnassus; [mod:shift] Teleport: Ironforge; Teleport: Stormwind
```

<br>

### Teleport — Horde

**Normal:** Orgrimmar. **Shift:** Thunder Bluff. **Ctrl:** Undercity. Requires the corresponding learned spell and a Rune of Teleportation.

```text
#showtooltip
/cast [mod:ctrl] Teleport: Undercity; [mod:shift] Teleport: Thunder Bluff; Teleport: Orgrimmar
```

<br>

### Portal — Alliance

**Normal:** Stormwind. **Shift:** Ironforge. **Ctrl:** Darnassus. Opens a portal for your group. Requires the corresponding learned spell and a Rune of Portals.

```text
#showtooltip
/cast [mod:ctrl] Portal: Darnassus; [mod:shift] Portal: Ironforge; Portal: Stormwind
```

<br>

### Portal — Horde

**Normal:** Orgrimmar. **Shift:** Thunder Bluff. **Ctrl:** Undercity. Opens a portal for your group. Requires the corresponding learned spell and a Rune of Portals.

```text
#showtooltip
/cast [mod:ctrl] Portal: Undercity; [mod:shift] Portal: Thunder Bluff; Portal: Orgrimmar
```

<br>

### Emergency Blink

Interrupt your current cast or channel to attempt Blink immediately. Normal cooldown and movement restrictions still apply; this does not cancel Ice Block.

```text
#showtooltip Blink
/stopcasting
/cast Blink
```

<br>

### Counterspell

Targets a hostile mouseover, then focus, then your current target.

```text
#showtooltip Counterspell
/stopcasting
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Counterspell
```

<br>

### Evocation

Repeated presses preserve an existing channel. Move to cancel intentionally.

```text
#showtooltip Evocation
/cast [nochanneling] Evocation
```

<br>

### Ice Block

Normal press casts; Shift cancels without immediately recasting.

```text
#showtooltip Ice Block
/stopcasting
/cancelaura [mod:shift] Ice Block
/stopmacro [mod:shift]
/cast !Ice Block
```

<br>

### Polymorph

Hostile mouseover → hostile focus → current enemy. Your selected target stays unchanged.

```text
#showtooltip Polymorph
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Polymorph
```

<br>

### Blizzard — cursor placement

Aim at the ground under your cursor and press to start channeling Blizzard there. The macro skips the targeting reticle. Range and line of sight still apply.

```text
#showtooltip Blizzard
/cast [@cursor] Blizzard
```

<br>

### Frostbolt / Rank 1 slow

**Normal:** highest learned Frostbolt rank. **Alt:** Rank 1 for its shorter cast. Use your localized rank text. Frost Blast was removed in the [November 2 development notes](https://us.forums.blizzard.com/en/wow/t/2360696).

```text
#showtooltip
/cast [mod:alt] Frostbolt(Rank 1); Frostbolt
```

<br>

### Remove Lesser Curse

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Remove Lesser Curse
/cast [@mouseover,help,nodead][help,nodead][@player] Remove Lesser Curse
```

---

<br>
<br>

<a id="paladin"></a>

## 🔨 Paladin

**WoW Forever changes:** **Seals are no longer consumed by Judgements.** Holy Strike deals melee Holy damage. Judgement with Seal of Fury active taunts the enemy. These mechanics are documented in the [Paladin deep dive](https://news.blizzard.com/en-us/article/24302099/world-of-warcraft-forever-class-deep-dives-paladin).

Focus: support targeting, deliberate bubble cancellation and seal control.

<br>

### Divine Shield

Normal press preserves the bubble; Shift cancels it deliberately.

```text
#showtooltip Divine Shield
/stopcasting
/cancelaura [mod:shift] Divine Shield
/stopmacro [mod:shift]
/cast Divine Shield
```

<br>

### Cleanse

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Cleanse
/cast [@mouseover,help,nodead][help,nodead][@player] Cleanse
```

<br>

### Blessing of Freedom

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Blessing of Freedom
/cast [@mouseover,help,nodead][help,nodead][@player] Blessing of Freedom
```

<br>

### Blessing of Protection

Choose the recipient deliberately: protection can make enemies switch to another target.

```text
#showtooltip Blessing of Protection
/cast [@mouseover,help,nodead][help,nodead][@player] Blessing of Protection
```

<br>

### Holy Light

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Holy Light
/cast [@mouseover,help,nodead][help,nodead][@player] Holy Light
```

<br>

### Flash of Light

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Flash of Light
/cast [@mouseover,help,nodead][help,nodead][@player] Flash of Light
```

<br>

### Lay on Hands

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Lay on Hands
/cast [@mouseover,help,nodead][help,nodead][@player] Lay on Hands
```

<br>

### Hammer of Justice

Hostile living mouseover → hostile living focus → current enemy, without changing your selected target. Range, cooldown and stun immunity still apply.

```text
#showtooltip Hammer of Justice
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Hammer of Justice
```

<br>

### Holy Strike

Starts melee auto-attacks even when the ability cannot fire yet. Choose a valid enemy first.

```text
#showtooltip Holy Strike
/startattack [harm,nodead]
/cast [harm,nodead] Holy Strike
```

<br>

### Light's Vigil: focus support

Requires the Holy talent. Cast on a living friendly focus, otherwise a living friendly target. No enemy fallback: [Blizzard made Light's Vigil friendly-only](https://us.forums.blizzard.com/en/wow/t/2360696).

```text
#showtooltip Light's Vigil
/cast [@focus,help,nodead][help,nodead] Light's Vigil
```

<br>

### Holy Shock

Heal a friendly mouseover or target, damage your current living enemy, or heal yourself if neither is available. Requires its talent. The December 7 hotfix increased base healing by 20%. [Blizzard hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip Holy Shock
/cast [@mouseover,help,nodead][help,nodead][harm,nodead][@player] Holy Shock
```

<br>

### Seal of Fury / Seal of Righteousness — weapon choice

**One-handed weapon:** Seal of Fury. **Two-handed weapon:** Seal of Righteousness. Press after changing weapons to apply the matching seal; equipment changes do not cast it automatically. Learn both seals and localize the equipment-type names for your client. Use Judgement separately, since it does not consume your seal.

```text
#showtooltip
/cast [worn:One-Hand] Seal of Fury; [worn:Two-Hand] Seal of Righteousness
```

<br>

### Seal choice — group / solo

Press in a party or raid to cast Seal of Fury. Press while solo to cast Seal of the Crusader. You can replace either spell name with any seal you have learned.

```text
#showtooltip
/cast [group] Seal of Fury; Seal of the Crusader
```

<br>

### Seal of Fury / Shift Seal of Justice

**Normal:** Seal of Fury. **Shift:** Seal of Justice.

I typically use this when soloing harder content, such as dungeons with enemy healers or other spellcasters. Hammer of Justice has a one-minute cooldown without talents, so switching to Seal of Justice gives my melee attacks a chance to stun enemies for two seconds and interrupt their casts while Hammer of Justice is on cooldown. The stun is chance-based and requires a susceptible target.

```text
#showtooltip
/cast [mod:shift] Seal of Justice; Seal of Fury
```

<br>

### Seal of Fury taunt setup

First apply Seal of Fury with Shift. After the GCD, release Shift and judge the enemy. This taunts only while Seal of Fury is active. The December 7 tuning changed damage and absorption, and the taunt still uses Judgement. [Blizzard hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip
/cast [mod:shift] Seal of Fury; [@mouseover,harm,nodead][harm,nodead] Judgement
```

<br>

### Divine Favor / Holy Light

Requires Divine Favor. If cooldown/GCD rules prevent the heal on the same press, press again.

```text
#showtooltip Holy Light
/cast Divine Favor
/cast [@mouseover,help,nodead][help,nodead][@player] Holy Light
```

---

<br>
<br>

<a id="priest"></a>

## ✨ Priest

**WoW Forever changes:** Holy Binding replaced Binding Heal and works through Flash Heal. Prayer of Mending and Penance require their talents. Shadow Word: Death targets enemies. [Blizzard development notes](https://us.forums.blizzard.com/en/wow/t/2360696/9) and [Priest ability guide](https://www.wowhead.com/forever/guide/classes/priest/holy/healer-abilities).

Focus: mouseover support, enemy utility and channel protection. The healing macros share a familiar target priority so you can use the spells you know. The Wand macro is in the Universal section.

<br>

### Flash Heal

Friendly mouseover → friendly target → self, without changing your selected target. With Holy Binding, healing another player also heals you for half as much.

```text
#showtooltip Flash Heal
/cast [@mouseover,help,nodead][help,nodead][@player] Flash Heal
```

<br>

### Smite / Flash Heal — target-based

Smite on a living enemy. Otherwise, heal your living friendly target or yourself. This version uses your selected target.

```text
#showtooltip
/cast [harm,nodead] Smite; [help,nodead][@player] Flash Heal
```

<br>

### Holy Fire / Smite / Flash Heal — modifiers

**Ctrl:** Holy Fire on a living enemy. **Shift:** Smite on a living enemy. **No modifier:** Flash Heal using normal targeting and auto-self-cast settings. Ctrl takes priority when Ctrl and Shift are held together. Alt alone does nothing; ensure modified key bindings do not intercept the macro.

```text
#showtooltip
/cast [mod:ctrl,harm,nodead] Holy Fire; [mod:shift,nomod:ctrl,harm,nodead] Smite; [nomod] Flash Heal
```

<br>

### Greater Heal

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Greater Heal
/cast [@mouseover,help,nodead][help,nodead][@player] Greater Heal
```

<br>

### Power Word: Shield

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Power Word: Shield
/cast [@mouseover,help,nodead][help,nodead][@player] Power Word: Shield
```

<br>

### Prayer of Mending

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Prayer of Mending
/cast [@mouseover,help,nodead][help,nodead][@player] Prayer of Mending
```

<br>

### Renew

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Renew
/cast [@mouseover,help,nodead][help,nodead][@player] Renew
```

<br>

### Abolish Disease

Friendly living mouseover → friendly living target → self. Before learning Abolish Disease, replace its name in both lines with Cure Disease.

```text
#showtooltip Abolish Disease
/cast [@mouseover,help,nodead][help,nodead][@player] Abolish Disease
```

<br>

### Dispel Magic

Friendly mouseover → friendly focus → friendly target → self. This version is for defensive dispels.

```text
#showtooltip Dispel Magic
/cast [@mouseover,help,nodead][@focus,help,nodead][help,nodead][@player] Dispel Magic
```

<br>

### Power Infusion

Requires the Power Infusion talent.

```text
#showtooltip Power Infusion
/cast [@mouseover,help,nodead][help,nodead][@player] Power Infusion
```

<br>

### Prayer of Healing

Targets the chosen ally's party; it is not automatically a whole-raid heal.

```text
#showtooltip Prayer of Healing
/cast [@mouseover,help,nodead][help,nodead][@player] Prayer of Healing
```

<br>

### Mind Flay

Does not interrupt an existing channel when pressed again.

```text
#showtooltip Mind Flay
/cast [nochanneling] Mind Flay
```

<br>

### Shadowform

Repeated presses preserve the active form or attack instead of toggling it off.

```text
#showtooltip Shadowform
/cast !Shadowform
```

<br>

### Shadow Word: Death

Targets an enemy. If the spell hits without killing it, the backlash deals 30% of your maximum health and can kill you. Breaking incoming crowd control depends on timing. [Blizzard development notes](https://us.forums.blizzard.com/en/wow/t/2360696/9).

```text
#showtooltip Shadow Word: Death
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Shadow Word: Death
```

<br>

### Shadow Word: Pain

Hostile mouseover → hostile focus → current enemy. Your selected target stays unchanged.

```text
#showtooltip Shadow Word: Pain
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Shadow Word: Pain
```

<br>

### Silence

Hostile mouseover → hostile focus → current enemy. Your selected target stays unchanged.

```text
#showtooltip Silence
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Silence
```

<br>

### Fear Ward

Friendly mouseover → friendly target → self, without changing your selected target. Fear Ward preserves Shadowform after the November 9 fix. [Blizzard hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip Fear Ward
/cast [@mouseover,help,nodead][help,nodead][@player] Fear Ward
```

<br>

### Penance

Requires Penance. Friendly mouseover wins; otherwise heals a friendly target or damages an enemy.

```text
#showtooltip Penance
/cast [nochanneling,@mouseover,help,nodead][nochanneling,help,nodead][nochanneling,harm,nodead] Penance
```

---

<br>
<br>

<a id="rogue"></a>

## 🗡️ Rogue

**WoW Forever changes:** Ordinary Stealth requires you to be out of combat. Choose talent cooldowns that match your build.

Focus: stealth-safe attacks, control and poison application. Use normal buttons for Adrenaline Rush and Blade Flurry.

<br>

### Backstab

Starts melee auto-attacks even when the ability cannot fire yet. Choose a valid enemy first.

```text
#showtooltip Backstab
/startattack [nostealth,harm,nodead]
/cast Backstab
```

<br>

### Sinister Strike

Starts melee auto-attacks even when the ability cannot fire yet. Choose a valid enemy first.

```text
#showtooltip Sinister Strike
/startattack [nostealth,harm,nodead]
/cast Sinister Strike
```

<br>

### Sinister Strike / Shank — optional alternative

**Normal:** Sinister Strike. **Shift:** Shank. Both require a living enemy and are disabled while stealthed to preserve your opener. Learn Shank and equip an off-hand weapon. Time it when you have room for its Energy return. Preparation now correctly resets Shank after the December 3 fix. [Blizzard hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip
/startattack [nostealth,harm,nodead]
/cast [nostealth,mod:shift,harm,nodead] Shank; [nostealth,nomod:shift,harm,nodead] Sinister Strike
```

<br>

### Backstab — dagger swap template

Equip your main-hand dagger, then attempt Backstab on your current enemy. Replace YOUR DAGGER with the exact item name. A combat weapon swap can require another press. Backstab still requires you to be behind the target.

```text
#showtooltip Backstab
/equipslot 16 YOUR DAGGER
/cast [harm,nodead] Backstab
```

<br>

### Sinister Strike — weapon swap template

Equip your usual main-hand weapon after a dagger opener, then attempt Sinister Strike. Replace YOUR MAIN-HAND WEAPON with the exact item name. A combat weapon swap can require another press. Use the Riposte alternative below for a dedicated Riposte modifier.

```text
#showtooltip Sinister Strike
/equipslot 16 YOUR MAIN-HAND WEAPON
/cast [harm,nodead] Sinister Strike
```

<br>

### Blind

Hostile mouseover → hostile focus → current enemy. Your selected target stays unchanged.

```text
#showtooltip Blind
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Blind
```

<br>

### Stealth / Cheap Shot

Enter stealth out of combat, then press again as needed. Not an in-combat stealth bypass.

```text
#showtooltip Cheap Shot
/dismount
/cast [nocombat,nostealth] !Stealth
/cast [stealth,harm,nodead] Cheap Shot
```

<br>

### Vanish

Use an opener separately once stealth is available; no guaranteed automatic escape or success announcement.

```text
#showtooltip Vanish
/stopattack
/cast Vanish
```

<br>

### Stealth / Vanish

Out of combat, enter or preserve Stealth. In combat, stop auto-attacking and attempt Vanish. Use the dedicated Vanish button above when you want Vanish outside combat.

```text
#showtooltip [combat] Vanish; Stealth
/stopattack
/cast [combat] Vanish; [nostealth] Stealth
```

<br>

### Kick

Ignores friendly mouseover and focus units when choosing an enemy.

```text
#showtooltip Kick
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Kick
```

<br>

### Distract — cursor / manual placement

**Normal:** place Distract at the ground under your cursor immediately. **Shift:** open the targeting reticle so you can aim before clicking. Keep your cursor over the intended ground location; normal spell restrictions still apply. Test cursor placement in your client before relying on it.

```text
#showtooltip Distract
/cast [mod:shift] Distract; [@cursor] Distract
```

<br>

### Pick Pocket

While stealthed, try a hostile living mouseover first, then your current enemy. Your selected target stays unchanged.

```text
#showtooltip Pick Pocket
/cast [stealth,@mouseover,harm,nodead][stealth,harm,nodead] Pick Pocket
```

<br>

### Pick Pocket — auto-target

Use while stealthed. Clears your target, selects a nearby enemy and attempts Pick Pocket. The second attempt uses the same target if it is still a living enemy. The macro leaves the acquired target selected.

```text
#showtooltip Pick Pocket
/cleartarget
/targetenemy [noharm] [dead]
/cast [harm,nodead] Pick Pocket
/targetenemy [noharm] [dead]
/cast [harm,nodead] Pick Pocket
```

<br>

### Pick Pocket / stealth opener

Use while stealthed and in range of a pickpocketable enemy. Attempts Pick Pocket before Cheap Shot. Replace **Cheap Shot** in the tooltip and cast line with **Garrote**, **Ambush**, or **Backstab** to use another attack. Weapon and position requirements still apply.

```text
#showtooltip Cheap Shot
/cast Pick Pocket
/cast Cheap Shot
```

Enable Auto Loot. The macro does not wait for looting to finish, so test it in-game; use a standalone Pick Pocket button if loot is missed. Do not add `/startattack` before the opener. [Player reports on opener and looting timing](https://eu.forums.blizzard.com/en/wow/t/pick-pocket-macro/91846).

<br>

### Pick Pocket / Ambush — dagger swap template

While stealthed, equip your main-hand dagger, attempt Pick Pocket, then attempt Ambush. Replace YOUR DAGGER with its exact item name. Ambush still requires you to be behind the target. The same Auto Loot and looting timing notes above apply.

```text
#showtooltip Ambush
/equipslot [stealth] 16 YOUR DAGGER
/cast [stealth,harm,nodead] Pick Pocket
/cast [stealth,harm,nodead] Ambush
```

<br>

### Poison application — item template

Replace each poison with the exact item and rank in your bags. **Normal:** Instant. **Shift:** Crippling. **Ctrl:** Mind-Numbing. **Alt:** Wound. Left-click the action-bar button or use its keybind for the main hand. Right-click for the off hand. Confirm any replacement dialog manually.

```text
#showtooltip
/use [mod:shift] Crippling Poison; [mod:ctrl] Mind-Numbing Poison; [mod:alt] Wound Poison; Instant Poison
/use [btn:2] 17; 16
```

<br>

### Sharpening stone / weightstone — item template

**Normal:** sharpening stone. **Shift:** weightstone. Left-click the action-bar button for the main hand or right-click for the off hand. Use exact item names and match the stone to the weapon type. Confirm any replacement dialog manually.

```text
#showtooltip
/use [mod:shift] Rough Weightstone; Rough Sharpening Stone
/use [btn:2] 17; 16
```

<br>

### Riposte / Sinister Strike — optional alternative

Use this instead of the plain Sinister Strike macro if you have Riposte. Shift chooses Riposte; an unavailable Riposte does not fall through to Sinister Strike.

```text
#showtooltip
/startattack [nostealth,harm,nodead]
/cast [mod:shift] Riposte; Sinister Strike
```

<br>

### Sap

While stealthed, target a hostile living mouseover, hostile living focus, or your current enemy. Sap preserves Stealth in Forever. [Blizzard hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip Sap
/cast [stealth,@mouseover,harm,nodead][stealth,@focus,harm,nodead][stealth,harm,nodead] Sap
```

<br>

### Sap — auto-target and clear

Use while stealthed. Clears your current target, selects a nearby enemy, attempts Sap, then clears the selection even if Sap fails. This can select NPCs as well as players. Normal Sap restrictions apply.

```text
#showtooltip Sap
/cleartarget
/targetenemy
/cast Sap
/cleartarget
```

<br>

### Sap — enemy player

Stops melee auto-attacks and enters Stealth if needed while out of combat. Clears your current target and tries to select an enemy player before attempting Sap. Sap still requires an eligible target outside combat.

```text
#showtooltip Sap
/stopattack
/cast [nocombat,nostealth] Stealth
/cleartarget
/targetenemyplayer
/cast [stealth,harm,nodead] Sap
```

<br>

### Stealth toggle

Normal press enters/preserves Stealth; Shift leaves it.

```text
#showtooltip Stealth
/cancelaura [mod:shift] Stealth
/stopmacro [mod:shift]
/cast [nocombat] !Stealth
```

<br>

### Riposte

Attempts Riposte on a hostile living mouseover or your current enemy. Requires the Riposte talent and a recent parry.

```text
#showtooltip Riposte
/cast [@mouseover,harm,nodead][harm,nodead] Riposte
```

<br>

### Feint

Reduces threat on a hostile living mouseover or your current enemy. Your selected target stays unchanged.

```text
#showtooltip Feint
/cast [@mouseover,harm,nodead][harm,nodead] Feint
```

<br>

### Mouseover Gouge

Control a hostile mouseover, otherwise your current enemy. Facing and range requirements still apply.

```text
#showtooltip Gouge
/cast [@mouseover,harm,nodead][harm,nodead] Gouge
```

<br>

### Gouge / Blind into bandage — item template

**Normal:** Gouge your current enemy. **Shift:** Blind your current enemy. Both stop auto-attacks. Once the control lands, release Shift and hold Ctrl to bandage yourself. Replace Heavy Wool Bandage with the exact item name in your bags. Incoming damage can interrupt the bandage.

```text
#showtooltip [mod:ctrl] Heavy Wool Bandage; [mod:shift] Blind; Gouge
/stopattack [nomod:ctrl]
/cast [mod:shift,nomod:ctrl,harm,nodead] Blind; [nomod:ctrl,harm,nodead] Gouge
/use [mod:ctrl,@player] Heavy Wool Bandage
```

---

<br>
<br>

<a id="shaman"></a>

## ⚡ Shaman

**WoW Forever changes:** Call spells summon configured totem sets, while Totemic Recall removes active totems. See the [Shaman deep dive](https://news.blizzard.com/en-us/article/24302097/world-of-warcraft-forever-class-deep-dives-mage-and-shaman).

Focus: totem-set selection, totem movement, interrupts and mouseover healing.

<br>

### Totem sets

**Normal:** Elements. **Shift:** Spirits. **Ctrl:** Ancestors. Configure each unlocked set in the totem UI first. Let the cast finish. An unlearned set does not fall back to another one.

```text
#showtooltip
/cast [mod:ctrl] Call of the Ancestors; [mod:shift] Call of the Spirits; Call of the Elements
```

<br>

### Totemic Call / Totemic Recall

**Normal:** Move your active totems to your feet with Totemic Call, called Totemic Projection in beta. **Shift:** Dismiss your totems and recover part of their Mana cost with Totemic Recall. [Forever Shaman spellbook](https://www.wowhead.com/forever/changes/spellbook/shaman/call-of-the-ancestors).

```text
#showtooltip
/cast [mod:shift] Totemic Recall; Totemic Call
```

<br>

### Chain Heal

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Chain Heal
/cast [@mouseover,help,nodead][help,nodead][@player] Chain Heal
```

<br>

### Healing Wave

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Healing Wave
/cast [@mouseover,help,nodead][help,nodead][@player] Healing Wave
```

<br>

### Lesser Healing Wave

Friendly mouseover → friendly target → self, without changing your selected target.

```text
#showtooltip Lesser Healing Wave
/cast [@mouseover,help,nodead][help,nodead][@player] Lesser Healing Wave
```

<br>

### Earth Shock interrupt

Check your learned Earth Shock rank's tooltip for its interrupt effect and shared shock cooldown.

```text
#showtooltip Earth Shock
/stopcasting
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Earth Shock
```

<br>

### Nature's Swiftness / Healing Wave

Requires the talent; another press may be needed if the current GCD prevents the heal.

```text
#showtooltip Healing Wave
/stopcasting
/cast Nature's Swiftness
/cast [@mouseover,help,nodead][help,nodead][@player] Healing Wave
```

<br>

### Cure Poison / Cure Disease

**Normal:** Cure Poison. **Shift:** Cure Disease. Both select a friendly living mouseover, then a friendly living target, then self. Choose the dispel type yourself; the macro does not inspect debuffs or switch spells when there is nothing to remove.

```text
#showtooltip
/cast [mod:shift,@mouseover,help,nodead][mod:shift,help,nodead][mod:shift,@player] Cure Disease; [@mouseover,help,nodead][help,nodead][@player] Cure Poison
```

<br>

### Purge

Dispels a hostile mouseover, otherwise your current enemy.

```text
#showtooltip Purge
/cast [@mouseover,harm,nodead][harm,nodead] Purge
```

<br>

### Riptide

Requires the Restoration talent. Riptide provides healing over time, without an initial heal, under the [November 2 changes](https://us.forums.blizzard.com/en/wow/t/2360696).

```text
#showtooltip Riptide
/cast [@mouseover,help,nodead][help,nodead][@player] Riptide
```

---

<br>
<br>

<a id="warlock"></a>

## 🔥 Warlock

**WoW Forever changes:** Banes and utility Curses are separate choices; use the learned Bane names. See [Warlock changes](https://news.blizzard.com/en-gb/article/24310968/world-of-warcraft-forever-class-deep-dives-rogue-and-warlock).

Focus: crowd control, pet utility and applying damage without changing targets. Use normal buttons for Rain of Fire and Voidwalker Sacrifice; use [shared pet positioning](#pet-positioning) to park your demon or recall it.

<br>

### Banish

Hostile mouseover → hostile focus → current enemy. Your selected target stays unchanged.

```text
#showtooltip Banish
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Banish
```

<br>

### Corruption

Hostile mouseover → hostile focus → current enemy. Your selected target stays unchanged.

```text
#showtooltip Corruption
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Corruption
```

<br>

### Corruption / pet attack

Sends your demon to attack your current living enemy and attempts Corruption on the same target. Use this when you want to pull with your pet. The pet can attack even if Corruption fails.

```text
#showtooltip Corruption
/petattack [harm,nodead]
/cast [harm,nodead] Corruption
```

<br>

### Fear

Hostile mouseover → hostile focus → current enemy. Your selected target stays unchanged.

```text
#showtooltip Fear
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Fear
```

<br>

### Drain Life

Does not interrupt an existing channel when pressed again.

```text
#showtooltip Drain Life
/cast [nochanneling] Drain Life
```

<br>

### Wrack

Requires the Affliction talent. Apply Corruption, Siphon Life and Bane of Agony first. Wrack speeds up their ticks on the target while you channel. Repeated presses preserve the current channel. [November 10 rework](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip Wrack
/cast [nochanneling,harm,nodead] Wrack
```

<br>

### Health Funnel

Channels healing into your living demon at the cost of your own health. Repeated presses preserve your current channel. The December 8 hotfix increased Health Funnel healing by 25%. [Blizzard hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip Health Funnel
/cast [nochanneling,@pet,exists,nodead] Health Funnel
```

<br>

### Fel Domination / summon

Attempts Fel Domination in combat before summoning a Voidwalker. Out of combat, it summons normally and saves the cooldown. Remove the Fel Domination line if you lack the Demonology talent. To summon another learned demon, change both summon lines. Normal summoning requirements still apply.

```text
#showtooltip Summon Voidwalker
/cast [combat] Fel Domination
/cast Summon Voidwalker
```

<br>

### Devour Magic — defensive dispel

Requires a living Felhunter with Devour Magic. **Shift:** dispel yourself. Otherwise friendly living mouseover → friendly living target → self. This template is for defensive dispels. Disable Devour Magic autocast on the pet bar if you want to reserve its cooldown for manual use; insert the learned rank if your client requires it.

```text
#showtooltip Devour Magic
/cast [mod:shift,@player][@mouseover,help,nodead][help,nodead][@player] Devour Magic
```

<br>

### Spell Lock

Requires an active Felhunter with Spell Lock learned. Disable its autocast in the pet UI if saving it for manual interrupts.

```text
#showtooltip Spell Lock
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Spell Lock
```

<br>

### Shadow Bolt

Cast at a hostile mouseover without changing targets; otherwise use your current enemy.

```text
#showtooltip Shadow Bolt
/cast [@mouseover,harm,nodead][harm,nodead] Shadow Bolt
```

<br>

### Soulstone — item template

Create the stone separately. Uses it on a living friendly mouseover, then a living friendly target, then yourself. Replace Major Soulstone with the exact item name in your bags.

```text
#showtooltip
/use [@mouseover,help,nodead][help,nodead][@player] Major Soulstone
```

<br>

### Seduction

Requires a Succubus or Incubus with Seduction. Stops your auto-attacks and recalls the demon before attempting crowd control. Existing damage over time can still break it. [Forever pet spell reference](https://wowforevercompass.com/macros/warlock/).

```text
#showtooltip Seduction
/stopattack
/petpassive
/petfollow
/cast [@mouseover,harm,nodead][@focus,harm,nodead][harm,nodead] Seduction
```

<br>

### Demon ability — shared key

**Imp:** Fire Shield on your living friendly target or yourself. **Voidwalker:** Sacrifice, which consumes the demon for a shield. **Felhunter:** Spell Lock on your current enemy. **Succubus or Incubus:** Seduction on your current enemy. Use the dedicated Spell Lock or Seduction buttons for mouseover or focus targeting.

```text
#showtooltip
/cast [pet:Imp,help,nodead][pet:Imp,@player] Fire Shield; [pet:Voidwalker] Sacrifice; [pet:Felhunter,harm,nodead] Spell Lock; [pet:Succubus/Incubus,harm,nodead] Seduction
```

<br>

### Bane of Agony

Apply to a hostile mouseover, otherwise your current enemy.

```text
#showtooltip Bane of Agony
/cast [@mouseover,harm,nodead][harm,nodead] Bane of Agony
```

<br>

### Curse of the Elements

Bane and utility Curse are separate choices; do not automatically alternate them with a castsequence.

```text
#showtooltip Curse of the Elements
/cast [@mouseover,harm,nodead][harm,nodead] Curse of the Elements
```

---

<br>
<br>

<a id="warrior"></a>

## ⚔️ Warrior

**WoW Forever changes:** **Vanguard allows Charge in Defensive Stance**; it does not remove Charge's out-of-combat requirement. **Thunder Clap works in Battle or Defensive Stance.** Tactical Mastery is learned at level 14 and retains up to 10 Rage when changing stances, with additional retention from Improved Tactical Mastery. See [Blizzard's Warrior changes](https://news.blizzard.com/en-us/article/24301514/world-of-warcraft-forever-class-deep-dives-priest-and-warrior).

Focus: preserving valid stances, deliberate stance setup and tank utility. Use normal buttons for shouts, Bloodrage and Thunder Clap. Stance setup macros can require another press and can discard Rage above your retention limit. Use your own equipment names.

**Stance reference:** 1 = Battle, 2 = Defensive, 3 = Berserker. Vanguard changes Charge; it does not make every Battle Stance ability usable in Defensive Stance. The remaining stance requirements below are retained intentionally.

| Ability                                                | Usable stance(s)                                        |
| ------------------------------------------------------ | ------------------------------------------------------- |
| Charge                                                 | Battle; also Defensive with Vanguard                    |
| Overpower, Mocking Blow, Sweeping Strikes, Retaliation | Battle                                                  |
| Disarm, Revenge, Taunt, Shield Block, Shield Wall      | Defensive; shield abilities also require a shield       |
| Intercept, Berserker Rage, Whirlwind, Pummel           | Berserker                                               |
| Hamstring, Execute                                     | Battle or Berserker                                     |
| Rend, Thunder Clap, Shield Bash                        | Battle or Defensive; Shield Bash also requires a shield |

Reviewed November 30, 2026 against [Forever Warrior ability guidance](https://www.icy-veins.com/wow-forever/arms-warrior-melee-dps-pve-rotation-cooldowns-abilities), [Hamstring](https://www.wowhead.com/forever/spell=1715/hamstring), [Rend](https://www.wowhead.com/forever/spell=772/rend) and the Blizzard changes above. Check your learned spell's tooltip after talent or game updates.

<br>

### Victory Rush

Starts melee auto-attacks against your current living enemy and attempts Victory Rush. Its qualifying-kill requirement, cooldown and melee range still apply. Keep this on a dedicated button to choose when to use the heal; pressing it while Victory Rush is unavailable still starts auto-attacking.

```text
#showtooltip Victory Rush
/startattack [harm,nodead]
/cast [harm,nodead] Victory Rush
```

<br>

### Bloodthirst

Starts melee auto-attacks and attempts Bloodthirst against your current enemy. Bloodthirst itself grants movement speed in Forever. Use Victory Rush for the heal after a qualifying kill. [Blizzard's Warrior changes](https://news.blizzard.com/en-us/article/24301514/world-of-warcraft-forever-class-deep-dives-priest-and-warrior).

```text
#showtooltip Bloodthirst
/startattack [harm,nodead]
/cast Bloodthirst
```

<br>

### Cleave

Starts melee auto-attacks even when the ability cannot fire yet. Choose a valid enemy first.

```text
#showtooltip Cleave
/startattack [harm,nodead]
/cast Cleave
```

<br>

### Heroic Strike

Starts melee auto-attacks even when the ability cannot fire yet. Choose a valid enemy first.

```text
#showtooltip Heroic Strike
/startattack [harm,nodead]
/cast Heroic Strike
```

<br>

### Cleave / Shift Execute

Hold Shift to attempt Execute on your current target before the macro selects an enemy. With no target or a dead target, it picks a nearby enemy, then starts auto-attacks and queues Cleave. Holding Shift still attempts to queue Cleave. The `!` keeps repeated presses from toggling off a queued Cleave.

```text
#showtooltip
/cast [mod:shift] Execute
/targetenemy [noexists][dead]
/startattack
/cast !Cleave
```

<br>

### Heroic Strike / Shift Cleave

Starts melee auto-attacks and queues Heroic Strike for your next swing. Hold Shift to queue Cleave instead.

```text
#showtooltip
/startattack
/cast [nomod:shift] Heroic Strike; Cleave
```

<br>

### Mortal Strike

Starts melee auto-attacks even when the ability cannot fire yet. Choose a valid enemy first.

```text
#showtooltip Mortal Strike
/startattack [harm,nodead]
/cast Mortal Strike
```

<br>

### Sunder Armor

Starts melee auto-attacks even when the ability cannot fire yet. Choose a valid enemy first.

```text
#showtooltip Sunder Armor
/startattack [harm,nodead]
/cast Sunder Armor
```

<br>

### Battle / Defensive Stance toggle

Switches from Battle to Defensive Stance; from any other stance it selects Battle Stance. A stance change can affect Rage and does not cast a follow-up attack.

```text
#showtooltip
/cast [stance:1] Defensive Stance; Battle Stance
```

<br>

### Charge — preserve your chosen stance

Hostile living mouseover → current enemy. Select Battle Stance first without Vanguard; with Vanguard, stay in Battle or Defensive Stance. This macro deliberately does not force Battle Stance, so it preserves Defensive Stance when your talent allows it. Charge still requires you to be out of combat and at a valid distance; Vanguard is not an in-combat Charge talent.

**Vanguard spellbook fix:** If `/cast Charge` fails in Defensive Stance despite having Vanguard, delete the spell name after the conditions and Shift-click Charge from your spellbook to insert the correct learned entry. Method documents a hidden-rank issue with this talent; refresh the entry after changing talents if needed. [Method's Vanguard macro guidance](https://www.method.gg/wow-forever/class-guides/protection-warrior/interface-addons-and-macros).

```text
#showtooltip Charge
/cast [@mouseover,harm,nodead][harm,nodead] Charge
```

<br>

### Overpower

Prepares the required stance, then attempts the ability. Press again after the stance change if needed.

```text
#showtooltip Overpower
/cast [nostance:1] Battle Stance
/cast Overpower
```

<br>

### Disarm

Prepares Defensive Stance, then attempts Disarm on a hostile living mouseover or your current enemy without changing targets. Press again after the stance change if needed. Range, Rage and disarm immunity still apply.

```text
#showtooltip Disarm
/cast [nostance:2] Defensive Stance
/cast [stance:2,@mouseover,harm,nodead][stance:2,harm,nodead] Disarm
```

<br>

### Intercept

Prepares the required stance, then attempts the ability. Press again after the stance change if needed.

```text
#showtooltip Intercept
/cast [nostance:3] Berserker Stance
/cast Intercept
```

<br>

### Berserker Rage

Prepares Berserker Stance, then attempts the ability. Press again after the stance change if needed. The November 13 hotfix restored Berserker Rage's ability to remove Sap. [Blizzard hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

```text
#showtooltip Berserker Rage
/cast [nostance:3] Berserker Stance
/cast Berserker Rage
```

<br>

### Mocking Blow

Prepares the required stance, then attempts the ability. Press again after the stance change if needed.

```text
#showtooltip Mocking Blow
/cast [nostance:1] Battle Stance
/cast Mocking Blow
```

<br>

### Revenge

Prepares the required stance, then attempts the ability. Press again after the stance change if needed.

```text
#showtooltip Revenge
/cast [nostance:2] Defensive Stance
/cast Revenge
```

<br>

### One-button macro (Shield Slam / Shield Block / Revenge)

Requires the Shield Slam talent and an equipped shield. Starts melee auto-attacks, switches to Defensive Stance if needed, then attempts Shield Block. Press again after switching if needed. The sequence starts with Shield Slam and advances to Revenge after Shield Slam succeeds. If it stalls while waiting for Revenge, pause for two seconds before pressing again to reset to Shield Slam. Keep direct buttons available if the sequence stalls or Shield Block uses Rage you need for another ability.

```text
#showtooltip Shield Slam
/startattack
/cast [nostance:2] Defensive Stance
/cast Shield Block
/castsequence reset=2 Shield Slam, Revenge
```

<br>

### One-button macro (Demoralizing Shout, Thunder Clap)

Starts melee auto-attacks and casts Demoralizing Shout first. The sequence fits up to seven Thunder Claps into the shout's duration if you cast them as soon as they are ready. Use Battle or Defensive Stance for Thunder Clap. Hold Shift while pressing the macro or leave combat to reset the sequence to Demoralizing Shout.

```text
#showtooltip
/startattack
/castsequence reset=combat/shift Demoralizing Shout, Thunder Clap, Thunder Clap, Thunder Clap, Thunder Clap, Thunder Clap, Thunder Clap, Thunder Clap
```

<br>

### Whirlwind

Prepares the required stance, then attempts the ability. Press again after the stance change if needed.

```text
#showtooltip Whirlwind
/cast [nostance:3] Berserker Stance
/cast Whirlwind
```

<br>

### Sweeping Strikes

Prepares the required stance, then attempts the ability. Press again after the stance change if needed.

```text
#showtooltip Sweeping Strikes
/cast [nostance:1] Battle Stance
/cast Sweeping Strikes
```

<br>

### Retaliation

Prepares the required stance, then attempts the ability. Press again after the stance change if needed.

```text
#showtooltip Retaliation
/cast [nostance:1] Battle Stance
/cast Retaliation
```

<br>

### Hamstring

Usable in Battle or Berserker Stance. Preserve either valid stance; from Defensive, switch to Battle before slowing your current enemy. This also works before you learn Berserker Stance. Another press may be needed after switching.

```text
#showtooltip Hamstring
/cast [stance:2] Battle Stance
/cast [harm,nodead] Hamstring
```

<br>

### Execute

Usable in Battle or Berserker Stance. Preserve either valid stance; from Defensive, switch to Battle. This also works before you learn Berserker Stance. Execute still requires its normal target-health and Rage conditions; another press may be needed after switching.

```text
#showtooltip Execute
/cast [stance:2] Battle Stance
/cast [harm,nodead] Execute
```

<br>

### Rend

Usable in Battle or Defensive Stance. Preserve either valid stance; switch from Berserker to Battle only when needed, then apply Rend.

```text
#showtooltip Rend
/cast [stance:3] Battle Stance
/cast [harm,nodead] Rend
```

<br>

### Pummel / stance setup

A stance change can delay the interrupt. Prepare the stance ahead of time when possible.

```text
#showtooltip Pummel
/cast [nostance:3] Berserker Stance
/cast [stance:3,@focus,harm,nodead][stance:3,harm,nodead] Pummel
```

<br>

### Sword and shield setup — template

Replace both placeholders. Equip the one-handed weapon first. Then use the shield ability after setup is complete.

```text
/equipslot 16 YOUR ONE-HANDED WEAPON
/equipslot 17 YOUR SHIELD
/cast Defensive Stance
```

<br>

### Two-handed weapon — template

Replace the placeholder with an item you own and can equip.

```text
/equipslot 16 YOUR TWO-HANDED WEAPON
```

<br>

### Shield Block / Shield Wall

**Normal:** Shield Block. **Shift:** Shield Wall. Requires Defensive Stance and an equipped shield. Keep Shield Wall on its own key instead if you prefer a dedicated emergency button.

```text
#showtooltip
/cast [stance:2,mod:shift] Shield Wall; [stance:2] Shield Block
```

<br>

### Shield Bash

Requires a shield. Prepare it before an interrupt is needed. Pummel is the alternative for a Berserker Stance setup.

```text
#showtooltip Shield Bash
/cast [stance:1/2,@mouseover,harm,nodead][stance:1/2,harm,nodead] Shield Bash
```

<br>

### Shield Bash / Pummel

Uses Shield Bash in Battle or Defensive Stance and Pummel in Berserker Stance. Equip a shield for Shield Bash and select the enemy you want to interrupt.

```text
#showtooltip
/cast [stance:1/2] Shield Bash; Pummel
```

<br>

### Intimidating Shout

Select the intended target first; the macro does not acquire a nearby enemy automatically.

```text
#showtooltip Intimidating Shout
/stopattack
/cast [harm,nodead] Intimidating Shout
```

<br>

### Mouseover Taunt

In Defensive Stance, taunt a hostile mouseover or your current enemy.

```text
#showtooltip Taunt
/cast [stance:2,@mouseover,harm,nodead][stance:2,harm,nodead] Taunt
```

---

<br>
<br>

<a id="universal"></a>

## 🧰 Universal

Templates using a class spell work only for that class. Replace item/player placeholders before use. Trinket swaps are out-of-combat preparation, not automatic PvE/PvP detection.

<br>

### Ranged weapon: automatic attack selection

No need to replace your ranged ability when you change weapon types: this button selects the matching attack. Choose the question-mark macro icon so `#showtooltip` updates the icon and tooltip with your equipped weapon type. Great for **⚔️ Warriors** and **🗡️ Rogues**!

Requires the corresponding weapon skill, an equipped ranged weapon and ammunition where applicable. Spell names and equipment-type names must match your client language.

```text
#showtooltip
/cast [worn:Bows] Shoot Bow; [worn:Crossbows] Shoot Crossbow; [worn:Guns] Shoot Gun; [worn:Thrown] Throw
```

<br>

### Wand

Starts shooting with an equipped wand. Repeated presses keep Shoot active.

```text
#showtooltip Shoot
/cast !Shoot
```

<br>

### Auto-attack — acquire an enemy

Clears a dead or friendly target, selects a nearby enemy if needed, and starts melee auto-attacks. While stealthed, all three commands are skipped to preserve your opener.

```text
#showtooltip 16
/cleartarget [nostealth,dead][nostealth,help]
/targetenemy [nostealth,noexists]
/startattack [nostealth,harm,nodead]
```

<br>

### Engineering grenade — cursor placement

Aim at the ground under your cursor and press to use the grenade there. Replace Iron Grenade in both lines with the exact item name in your bags. The item's cast time and range still apply. Test cursor placement with your chosen item.

```text
#showtooltip Iron Grenade
/use [@cursor] Iron Grenade
```

<br>

### Set / clear focus

Normal press sets mouseover or target; Shift only clears.

```text
/clearfocus [mod:shift]
/stopmacro [mod:shift]
/focus [@mouseover,exists][exists]
```

<br>

### Assist focus

Set your tank or caller as focus first. This changes your selected target.

```text
/assist [@focus,exists]
```

<br>

<a id="pet-positioning"></a>

### Pet positioning / recall — all pet classes

For Hunters, Warlocks and other characters with a controllable pet. **Normal:** put the pet on Passive and open a ground reticle; click where it should move. **Shift:** recall it instead. Useful for moving a pet away from patrols or hazards without sending it to attack. Temporary guardians without pet commands cannot use this.

```text
/stopmacro [nopet][@pet,dead]
/petpassive
/petfollow [mod:shift]
/stopmacro [mod:shift]
/petmoveto
```

The pet remains Passive; give an explicit attack command or restore your preferred pet behavior afterward. Click the destination yourself. See [Gladius Gaming's Forever pet-control examples](https://mobalytics.gg/wow-forever/classes/forever-solo-hunter-gladius-gaming).

<br>

### Emergency pet recall

For pet classes; does not cancel existing damage-over-time effects.

```text
/petpassive
/petfollow
```

<br>

### Deliberate trinket choice

Normal press uses slot 13; Shift uses slot 14. Shared cooldowns still apply.

```text
#showtooltip
/use [mod:shift] 14; 13
```

<br>

### Trinket equipment — template

Replace both placeholders with trinkets you own. Equip them out of combat.

```text
/stopmacro [combat]
/equipslot 13 YOUR FIRST TRINKET
/equipslot 14 YOUR SECOND TRINKET
```

<br>

### Stop casting / attacking

A deliberate stop button; pets require the recall macro above.

```text
/stopcasting
/stopattack
```

<br>

### Food / drink — item templates

**Normal:** eat. **Shift:** drink. Replace both names with supplies in your bags. This chooses one item per press; use each separately if you need both.

```text
#showtooltip
/stopmacro [combat]
/use [mod:shift] YOUR DRINK; YOUR FOOD
```

<br>

### Mouseover bandage / Shift self — item template

Replace YOUR BANDAGE with one you can use. **Shift** forces self; otherwise mouseover → friendly target → self. Damage interrupts bandaging.

```text
#showtooltip
/use [mod:shift,@player][@mouseover,help,nodead][help,nodead][@player] YOUR BANDAGE
```

<br>

### First Aid — item template

**Normal:** bandage yourself. **Shift:** use Anti-Venom on yourself. **Ctrl:** use a poultice for disease. **Alt:** use a tourniquet for bleeds. Poultices and tourniquets require you to be out of combat. Replace the examples with exact item names and check the effect level each item can remove. [Forever First Aid guide](https://wowforeverinfo.com/guides/first-aid/).

```text
#showtooltip
/use [mod:shift,@player] Anti-Venom; [mod:ctrl,nocombat,@player] Simple Poultice; [mod:alt,nocombat,@player] Woolen Tourniquet; [nomod,@player] Heavy Wool Bandage
```

<br>

### Consumables — item template

**Normal:** elixir. **Shift:** food. **Ctrl:** scroll. **Alt:** a second elixir. Replace each example with the exact item name in your bags. Each press selects one item.

```text
#showtooltip
/use [mod:shift] Seasoned Wolf Kabob; [mod:ctrl] Scroll of Agility; [mod:alt] Minor Troll's Blood Elixir; Elixir of Minor Agility
```

<br>

### Ready check

For group leaders or assistants preparing a pull. This asks the group whether they are ready; it does not start combat.

```text
/readycheck
```

<br>

### Camera zoom limit

Sets the maximum zoom-out factor to 4.0. Press once, then scroll out to use the extra range. The effective limit can vary by client.

```text
/console cameraDistanceMaxZoomFactor 4.0
```

<br>

### Dual spec toggle — untested

Unlock Secondary Talents first. Use out of combat to switch between your primary and secondary talent groups. This uses Forever's specialization API and still needs in-game testing. If the swap fails, switch from the Talents window.

```text
/stopmacro [combat]
/run local i=C_SpecializationInfo.GetActiveSpecGroup(); if i==1 or i==2 then C_SpecializationInfo.SetActiveSpecGroup(3-i) end
```

<br>

### Auctioneer targeting

Put this macro on your action bar. Replace `Auctioneer Jaxon` with the name of the auctioneer you want to target.

```text
/tar Auctioneer Jaxon
```

In **Options → Keybindings**, bind **Interact with Target** to a separate key. WoW requires a separate input to open the Auction House. On my bank alt, I use **1** to target the auctioneer and **F** to interact.

**Alliance tip:** Stand by the mailbox outside the Stormwind Auction House. From a spot within range of Jaxon, press **1**, then **F** to open the Auction House. You can click the mailbox from the same spot.

<br>

### Follow focus

Set a friendly player as focus first. Following does not avoid terrain or hazards and is not unattended travel.

```text
/follow [@focus,help,nodead]
```

<br>

### Cancel Blessing of Protection

Cancels the protection on yourself so you can resume restricted attacks. Use deliberately: you immediately lose its protection.

```text
/cancelaura Blessing of Protection
```

<br>

---

<br>

<a id="professions-and-camping"></a>

## ⛺ Professions and camping

Use macros for equipment changes, lure application and deliberate tracking choices. Open crafting professions from their normal buttons, and drag usable camp-feature items directly onto your bar. Replace uppercase placeholders with your actual item names and recheck the 255-character limit after substitution.

These fishing templates use a pole in main-hand slot 16. Test equipping, restoring your off-hand and applying a lure before relying on them. They do not automate catches, gathering, crafting or resting.

<br>

### Fishing: equip pole / restore combat gear

**Normal:** equip your fishing pole and cast Fishing. **Shift:** stop fishing and restore a saved equipment set named `Combat`. Create that set with your normal weapons and off-hand before using the macro; only include other slots if you want those restored too.

Replace `YOUR FISHING POLE` with its exact bag name. Repeated normal presses preserve an active Fishing channel. If equipping delays the cast, press again. Click the bobber yourself; Shift restores gear only when out of combat.

```text
#showtooltip Fishing
/stopmacro [combat]
/stopcasting [mod:shift]
/equipset [mod:shift] Combat
/stopmacro [mod:shift][channeling]
/equipslot 16 YOUR FISHING POLE
/cast Fishing
```

<br>

### Herb / mineral tracking

**Normal:** Find Herbs. **Shift:** Find Minerals. Useful if you have both gathering professions; otherwise use your profession's normal tracking button. This selects tracking explicitly, without relying on cast-sequence state.

```text
#showtooltip
/cast [mod:shift] Find Minerals; Find Herbs
```

<br>

### Fishing lure: equip pole and apply

Replace both placeholders with your pole and lure item names. Use between catches: finish any cast first; the macro stops while you are channeling, equips the pole, then applies the lure to main-hand slot **16**. If the equipment change has not completed, press again.

`Fishing Pole` is the English equipment type, not the name of your specific pole. Adjust it for your client language. Let the lure application finish, confirm any replacement prompt yourself, then use the Fishing macro. It does not detect whether a lure is already active.

```text
#showtooltip
/stopmacro [combat][channeling]
/equipslot 16 YOUR FISHING POLE
/stopmacro [noequipped:Fishing Pole]
/use YOUR FISHING LURE
/use 16
```

<br>

### Camping basics

A Basic Campfire supports three camp features, with one contribution per player. Sit or craft nearby for at least one minute to receive feature benefits. Features share a one-hour cooldown and can overlap with class buffs, so coordinate before placing one. [Blizzard camping guide](https://news.blizzard.com/en-us/article/24301516/gather-around-the-campfire-in-world-of-warcraft-forever).

<br>

### Campfire / rest — item template

**Normal:** use a Basic Campfire Kit from your bags and choose where to place it. After placement finishes, **Shift:** sit beside the fire. For an upgraded kit, replace the item name in both lines. Stay near the completed campfire for its benefits. [Blizzard camping guide](https://news.blizzard.com/en-us/article/24301516/gather-around-the-campfire-in-world-of-warcraft-forever).

```text
#showtooltip Basic Campfire Kit
/stopmacro [combat]
/use [nomod:shift] Basic Campfire Kit
/stopmacro [nomod:shift]
/sit
```

<br>

**Camp items:** Drag the item onto your bar and use it beside an existing campfire; meet its profession requirements and complete placement manually. Useful choices include a **Reagent Bot** for reagent purchases, a **Camp Tent** for rested experience and a **Mana Well** for mana regeneration; check buff overlap and the item tooltip. [Blizzard camping guide](https://news.blizzard.com/en-us/article/24301516/gather-around-the-campfire-in-world-of-warcraft-forever).

**Macro reference:** [Forever player fishing example on Blizzard forums](https://us.forums.blizzard.com/en/wow/t/wow-forever-controller-alpha-feedback-leveling-dungeons-suggestions-macros/2388507) uses equipment sets and the `Fishing Pole` equipment condition. This is a player report, not official macro certification; the templates above still need in-game testing.

**Camp hotfixes:** Tanning Rack requires Leatherworking 125. Journeyman Campfire Kit requires Cooking 90 to place. Fishing Rack supplies lures to the group, and Cozy Sleeping Bag requires you to dismount before sleeping. [Blizzard launch hotfixes](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026).

---

<br>
<br>
<br>

<a id="sources"></a>

## 📚 Sources

These sources document game behavior; they do not certify every macro here.

<br>

### Live updates and profession guidance

- [Blizzard Forever hotfix log through December 9](https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-9-2026) covers launch fixes and the December class, item and pet updates.
- [Client build history](https://theforeverera.com/en/builds/) tracks the spell and talent data for build 1.60.1.71346 and earlier builds.
- [Talents Forever spellbook exports](https://talentsforever.com/) provide the English class spell names used in the compatibility check.
- [Camping and profession camp features — October 21](https://news.blizzard.com/en-us/article/24301516/gather-around-the-campfire-in-world-of-warcraft-forever): camp setup, resting, feature limits and buff overlap.

<br>

### Additional macro reading

- [Wowhead: Beginner's guide to writing macros in WoW Forever](https://www.wowhead.com/forever/guide/beginners-guide-to-writing-macros-in-wow-forever-34950)
- [Warcraft Wiki: Making a macro](https://warcraft.wiki.gg/wiki/Making_a_macro)
- [Wowpedia: Macro commands](https://wowpedia.fandom.com/wiki/Macro_commands)
- [Macros: Essential Information — Blizzard forums](https://us.forums.blizzard.com/en/wow/t/macros-essential-information/21139) — community-authored, general WoW guidance, not a Forever-specific certification.
- [Player-authored pet autocast examples on Blizzard forums](https://us.forums.blizzard.com/en/wow/t/macros-condensing-your-physical-keys/16422) — reference for `/petautocaston` and `/petautocastoff`; older examples are not a Forever compatibility guarantee.

<br>

### Class design references

- [Hunter and Druid](https://news.blizzard.com/en-us/article/24301515/world-of-warcraft-forever-class-deep-dives-hunter-and-druid)
- [Priest and Warrior](https://news.blizzard.com/en-us/article/24301514/world-of-warcraft-forever-class-deep-dives-priest-and-warrior)
- [Mage and Shaman](https://news.blizzard.com/en-us/article/24302097/world-of-warcraft-forever-class-deep-dives-mage-and-shaman)
- [Paladin](https://news.blizzard.com/en-us/article/24302099/world-of-warcraft-forever-class-deep-dives-paladin)
- [Rogue and Warlock](https://news.blizzard.com/en-gb/article/24310968/world-of-warcraft-forever-class-deep-dives-rogue-and-warlock)
- [Official development notes, updated November 2](https://us.forums.blizzard.com/en/wow/t/2360696)

---

<br>
<br><br>
<br>

<a id="buy-me-a-coffee"></a>

## ☕ Buy me a coffee

If you like my content and would like to show your appreciation, feel free to [buy me a coffee](https://buymeacoffee.com/eightyfive).
