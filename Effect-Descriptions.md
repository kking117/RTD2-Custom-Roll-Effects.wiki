This list is a brief description of what all these rtd effects do.

# Bleeder

Name: rtd2_bleeder.sp
Type: Positive
Restrictions: None

Effects:
All damage you take is converted into bleeding (Exceptions are after burn and bleed damage).
Since bleeding does 9 damage per second getting hit by 90 damage will make you bleed for 10 seconds.
The bleeding isn't added it's stacked meaning you can have multiple layers of bleeding from being hurt several times.
This means you can shrug off a backstab by simply retrieving a health pack to cure the bleed.

Cvars:
rtd_bleeder_dmg_mult 2.0 - Damage multiplier before converting to a bleed

# Bloody

Name: rtd2_bloody.sp
Type: Positive
Restrictions: None

Effects:
Functionally the same as Bleeder but instead it applies to damage you inflict.

Cvars:
rtd_bloody_dmg_mult 2.0 - Damage multiplier before converting to a bleed

# Bloody Harvest

Name: rtd2_bloodharvest.sp
Type: Positive
Restrictions: Medics that have a tf_weapon_medigun equipped

Effects:
You're restricted to your Medi Gun.
You can now target enemy players.
When targeting enemy players you inflict damage to them instead of healing.
Damage dealt with the Medi Gun is given to the roller as healing (percentage based on various settings).
When targeting enemies you can still build up Ubercharge (The game does this by default, left it as is intentionally).
When Ubercharging enemies the life steal and damage rate changes (based on various settings).