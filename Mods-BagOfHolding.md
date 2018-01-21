# Bag of Holding

The mod adds the "Bag of Holding" spell which magicly enlarges container on the inside.

## Configuration

[[Configuration sample|https://github.com/ago1024/WurmServerModLauncher/blob/master/modules/mods/bagofholding/src/dist/bagofholding.config]]

* spellCost: Favor costs of the spell (default 30)
* spellDifficulty: Difficulty of the spell (default 20, same as courier=
* spellCooldown: Cooldown in milliseconds of the spell (default 300000, equals 5 minutes, same as courier)
* effectModifier: Determines how much larger the containers become (default 10)

  A value of 0 will multiply the original container volume with the spell power.
  Any other value will set a maximum factor by which to increase the volume for a 100 cast. A quadratic curve is used for casts below 100.  An ``effectModifier`` of 10 will give 2.5 times additional volume for a 50 cast and 10 times additional volume for a 100 cast.
* allowComponentItems: Apply the effect to components of an item it's cast on (e.g. Bulk container units) (default false)
