# DESCRIPTION

Dark BHS is a mod for S.T.A.L.K.E.R. Anomaly based on Grok's Body Health System Redux that introduces status effects from the Dark Souls series. The BHS part has been completely rewritten, using the factory pattern, which has slightly weakened the dependencies of the mod's parts from each other. The status effects part is a combination of S.T.A.L.K.E.R. and Dark Souls, and also introduces status damage from various factions.

BHS logical parts:
+ Damage engine has two implementations: original and advanced. The advanced damage engine includes body part protection, which simulates health based on various factors (armor, artifacts, medications, etc.). The original damage engine is implemented in the original mod.
+ The medical profile allows you to select a set of items that cure parts of the body.
+ Limbs damage effects are a mechanic for penalties for damaged limbs.
+ The graphical interface is extended and minimally connected to the rest of the mod.

Part of the status effects are implemented as follows:
+ Radiation is left unchanged.
+ Bleeding emulates Dark Souls behavior.
+ Poison mimics Dark Souls behavior.
+ Psy-damage is left unchanged.
+ Electroshock is a new effect that has a high dependency on the player's movement. The more the player moves, the more damage is dealt. Electroshock also has a discharge damage — at some point, a significant amount of damage will be dealt if the player does not take certain actions. This status effect is pure creativity. Similar implementations have not been noticed.
+ Damage from factions. The following factions are supported: Monolith — Toxic Damage; UNISG — Electrical Damage; Sin — Psy-damage.
+ The fire status effect destroys arms and legs, and also stops fire damage from being blocked.

The main advantage of the mod is its extensible architecture. The disadvantage is the complete incompatibility with existing BHS implementations.

The modification includes protection against parallel execution with another BHS implementation.

# COMPATIBILITY

Dark BHS is not compatible with the original version, nor any mods based on or using resources from Body Health System. If you try to install Dark BHS alongside the original mod, Dark BHS will refuse to run (there are some issues with the settings window — the mod will deactivate, but the settings window will remain active).

# DEPENDENCIES

[Modded exes](https://github.com/themrdemonized/xray-monolith) are required, preferably the latest version.

# BUILDING

Python (version 3.x.x or higher) is required to build. Run `build.py` to build the project into the fomod archive.

# CREDITS

Favkis_Nexerade, Grokitach, themrdemonized, reter, xcvb, mora145, nb79, RavenAscendant, ForeverButthurt, Sarapz, DeadEnvoy

# SUPPORT

![BANNER](.README/preview.png)

If you’d like to support me, you can find the details on my main GitHub page.
