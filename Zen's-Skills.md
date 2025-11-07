<img width="500" height="500" alt="skills" src="https://github.com/user-attachments/assets/d598556f-82dd-478a-bf58-f1bfe84c7baa" />

# What Is This?

This mod adds a simple skill perk tree to the game.

It's inspired by Terje's Syberia and Skills mods. The main difference with my mod is I wanted a lightweight skills mod which doesn't influence PVP as much.

If you want a proper full-on MMO style experience, check out Terje's mods - if you just want a reason for players to invest in their characters over the long-term and feel a sense of progression without changing core gameplay much, check my mod out.

The skill perks in my mod are mainly basic survival perks - such as getting an extra log from trees, having a longer lasting heat buff, being able to track animals etc.

The perk rewards are fully customizable in the JSON config.

It comes fully translated with stringtables but I used ChatGPT so they might be bad - feel free to repack and modify the text for non-English servers.

I did my best to ensure the code is robust and _should_ be compatible with most mods out there, but no guarantees can be made due to the complexities of multiple mods overriding core vanilla functions.

It's definitely compatible with Expansion and Terje's Medicine mod as I run those on my server currently.

# Installation Instructions

Install this mod like any other mod - copy it into your server folder and add it to your mods list. Make sure to copy the .bikey into your server keys if you're not using a server management tool like OmegaManager which does that automatically.

This mod must be run on both client and server.

I don't think a wipe is technically required to run this mod, but it is recommended as it does affect persistent storage of some minor items like fruit and predator meat for example. It stores all player data in a separate database so it should not cause any major issues if you don't wipe - but if you choose not to wipe, make sure to have a backup of your storage folder just in case it does corrupt something important as an unexpected side-effect.

There is an optional types.xml file in the mod folder for adding some basic items related to skills (EXP boost injector, skill books etc).

_NOTE: This mod is not included in my ZenModPack as I figure this is a niche mod not many servers will use. So if you use my modpack, you'll need to add this mod separately._

# JSON Files

There are a few JSON config files included in this mod. They can be found in `profiles/Zenarchist/Skills`

ZenSkillsConfig.json:
Handles broad mod config such as skill perk rewards and EXP boost injector effect timer and multiplier etc.

ZenSkillsEXP.json:
Handles EXP rewards for actions in-game. The mod comes with a long list of pre-configured action rewards. For 99% of actions the reward is for the action name or recipe name.

ZenSkillsHighscoresDB.json:
Handles the highscores (optional - can be turned off in ZenSkillsConfig.json)

Analytics Folder:
Contains some basic analytics on how EXP for each skill is being rewarded on average across server sessions, gives admins an idea of which skills might need nerfing/buffing in terms of EXP rewards to keep progression balanced across all skills.

PlayerDB Folder:
Contains the player database. Don't touch this unless you need to override a player's skills for whatever reason.

Full JSON guides are provided below.

# Repack

You can repack this mod if you like, and do anything else you want with it for that matter. Just keep in mind my future updates won't be applied so make sure to check back for new versions if you notice any bugs.

# Learn Modding

Want to learn how to make your own mods? Check out my guides on YouTube: https://www.youtube.com/@Zenarchist

# Bug Reports

Report any bugs on my GitHub bug tracker: [[text](https://github.com/ZenarchistCode/ZenModPack/issues)](https://github.com/ZenarchistCode/ZenModPack/issues)

# Buy Me A Coffee

All my mods are free and open source, but it takes an enormous amount of time to put some of these mods together. If I've helped you out, please consider helping me buy my next coffee! I don't expect it, but I very much appreciate it.

https://buymeacoffee.com/zenarchist

Enjoy

# ZenSkillsConfig.json Guide:

```{
    "CONFIG_VERSION": "1",
    "ServerConfig": {
        "DebugJumpEXP": 500, // How much EXP to randomly reward a player when they jump in-game in debug mode
        "AutoSaveTimerSecs": 900, // Timer for saving player DB (player-specific and triggered upon login to stagger file writes)
        "BaseHandDrillKitSuccess": 0.4000000059604645, // Base chance to succeed with hand drill fire kit if no hand drill kit perks active
        "EnableAnalytics": 1, // Turns on/off the analytics dumps
        "EnableDatabaseCache": 1, // Don't touch this - this is for internal testing. Won't break anything but recommended to leave on unless your server has 100+ players coming and going in a session and you run into RAM problems
        "I_AM_USING_MAPLINK": 0 // Turn this on if you're using ZenMapLink - compatibility PBOs are included in ZenMapLink's folder
    },
    "SharedConfig": {
        "DebugMode": 0, // Turn on/off debug mode: LEAVE OFF ON YOUR LIVE SERVER! This will allow any player to gain EXP etc and print tons of logs
        "ShowExpHudOnLeft": 0, // By default the EXP perks and gained progress bar display on the right of screen - set this to 1 to move it to left
        "AllowHighscores": 1, // Enable/disable highscores feature
        "AllowResetPerks": 1, // Enable/disable allowing players to reset their perks from within the Skill GUI (if disabled, they either can never reset them, or they need a Perk Reset Injector)
        "EXP_InjectorBoostMulti": 2.0, // EXP boost from the EXP boost injector
        "EXP_InjectorBoostTime": 1800.0, // How long the boost lasts in seconds (injectors stack - so if you spawn a lot of them, maybe make this number lower)
        "PercentOfExpLostOnDeath": 0.05000000074505806 // How much % of all EXP is lost when player respawns
    },
    "SkillDefs": { // List of the default skill configs
        "survival": {
            "DisplayName": "#STR_ZenSkills_Name_Survival",
            "Description": "#STR_ZenSkills_Desc_Survival",
            "StartingEXP": 0, // EXP on a fresh character
            "EXP_Per_Perk": 1000, // EXP required to unlock each perk
            "EXP_Perk_Modifier": 0.009999999776482582, // How much EXP gain is reduced per perk unlocked (to slow progression at higher levels)
            "EXP_Refund_Modifier": 0.5, // How much EXP is refunded when reset from within the skill GUI (0-1 - 0.5 = 50%)
            "MaxAllowedPerks": 20, // Max allowed perks unlocked in any given skill at any given time (20 means the player will have 10 perks they can never unlock and must choose wisely)
            "Perks": {
                "4_1": { // 4_1 means "top row, first perk". 4_2 means "top row, second perk" and so on.
                    "DisplayName": "#STR_ZenSkills_Perk_Survival_Name9",
                    "Description": "#STR_ZenSkills_Perk_Survival_Desc9",
                    "RewardSymbol": "%", // Reward symbol in the text on GUI
                    "MinPerksRequiredFromPrevTier": 1, // Minimum perks required unlocked on lower tier before this tier unlocks - 1 means the player must have at least 1 level 3 perk unlocked before level 4 will be enabled
                    "Rewards": [
                        5.0, // Each unlock tier's reward - every skill perk has 3 tiers. This setting means 5%, 10%, 15% based on tier unlocked.
                        10.0,
                        15.0
                    ]
                },
                "4_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Survival_Name10",
                    "Description": "#STR_ZenSkills_Perk_Survival_Desc10",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        5.0,
                        10.0,
                        15.0
                    ]
                },
                "3_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Survival_Name6",
                    "Description": "#STR_ZenSkills_Perk_Survival_Desc6",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        20.0,
                        40.0,
                        60.0
                    ]
                },
                "3_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Survival_Name7",
                    "Description": "#STR_ZenSkills_Perk_Survival_Desc7",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        60.0,
                        80.0,
                        100.0
                    ]
                },
                "3_3": {
                    "DisplayName": "#STR_ZenSkills_Perk_Survival_Name8",
                    "Description": "#STR_ZenSkills_Perk_Survival_Desc8",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "2_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Survival_Name4",
                    "Description": "#STR_ZenSkills_Perk_Survival_Desc4",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "2_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Survival_Name5",
                    "Description": "#STR_ZenSkills_Perk_Survival_Desc5",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        15.0,
                        20.0
                    ]
                },
                "1_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Survival_Name1",
                    "Description": "#STR_ZenSkills_Perk_Survival_Desc1",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        5.0,
                        10.0,
                        15.0
                    ]
                },
                "1_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Survival_Name2",
                    "Description": "#STR_ZenSkills_Perk_Survival_Desc2",
                    "RewardSymbol": "",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        1.0,
                        2.0,
                        3.0
                    ]
                },
                "1_3": {
                    "DisplayName": "#STR_ZenSkills_Perk_Survival_Name3",
                    "Description": "#STR_ZenSkills_Perk_Survival_Desc3",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                }
            }
        },
        "hunting": {
            "DisplayName": "#STR_ZenSkills_Name_Hunting",
            "Description": "#STR_ZenSkills_Desc_Hunting",
            "StartingEXP": 0,
            "EXP_Per_Perk": 1000,
            "EXP_Perk_Modifier": 0.009999999776482582,
            "EXP_Refund_Modifier": 0.5,
            "MaxAllowedPerks": 20,
            "Perks": {
                "4_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Hunting_Name9",
                    "Description": "#STR_ZenSkills_Perk_Hunting_Desc9",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        20.0,
                        40.0,
                        60.0
                    ]
                },
                "4_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Hunting_Name10",
                    "Description": "#STR_ZenSkills_Perk_Hunting_Desc10",
                    "RewardSymbol": "m",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        100.0,
                        200.0,
                        300.0
                    ]
                },
                "3_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Hunting_Name6",
                    "Description": "#STR_ZenSkills_Perk_Hunting_Desc6",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        20.0,
                        40.0,
                        60.0
                    ]
                },
                "3_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Hunting_Name7",
                    "Description": "#STR_ZenSkills_Perk_Hunting_Desc7",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "3_3": {
                    "DisplayName": "#STR_ZenSkills_Perk_Hunting_Name8",
                    "Description": "#STR_ZenSkills_Perk_Hunting_Desc8",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "2_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Hunting_Name4",
                    "Description": "#STR_ZenSkills_Perk_Hunting_Desc4",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "2_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Hunting_Name5",
                    "Description": "#STR_ZenSkills_Perk_Hunting_Desc5",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "1_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Hunting_Name1",
                    "Description": "#STR_ZenSkills_Perk_Hunting_Desc1",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        5.0,
                        10.0,
                        15.0
                    ]
                },
                "1_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Hunting_Name2",
                    "Description": "#STR_ZenSkills_Perk_Hunting_Desc2",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "1_3": {
                    "DisplayName": "#STR_ZenSkills_Perk_Hunting_Name3",
                    "Description": "#STR_ZenSkills_Perk_Hunting_Desc3",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                }
            }
        },
        "gathering": {
            "DisplayName": "#STR_ZenSkills_Name_Gathering",
            "Description": "#STR_ZenSkills_Desc_Gathering",
            "StartingEXP": 0,
            "EXP_Per_Perk": 1000,
            "EXP_Perk_Modifier": 0.009999999776482582,
            "EXP_Refund_Modifier": 0.5,
            "MaxAllowedPerks": 20,
            "Perks": {
                "4_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Gathering_Name9",
                    "Description": "#STR_ZenSkills_Perk_Gathering_Desc9",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        25.0,
                        50.0,
                        90.0
                    ]
                },
                "4_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Gathering_Name10",
                    "Description": "#STR_ZenSkills_Perk_Gathering_Desc10",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        20.0,
                        40.0,
                        60.0
                    ]
                },
                "3_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Gathering_Name6",
                    "Description": "#STR_ZenSkills_Perk_Gathering_Desc6",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        20.0,
                        40.0,
                        60.0
                    ]
                },
                "3_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Gathering_Name7",
                    "Description": "#STR_ZenSkills_Perk_Gathering_Desc7",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "3_3": {
                    "DisplayName": "#STR_ZenSkills_Perk_Gathering_Name8",
                    "Description": "#STR_ZenSkills_Perk_Gathering_Desc8",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "2_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Gathering_Name4",
                    "Description": "#STR_ZenSkills_Perk_Gathering_Desc4",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        20.0,
                        40.0,
                        60.0
                    ]
                },
                "2_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Gathering_Name5",
                    "Description": "#STR_ZenSkills_Perk_Gathering_Desc5",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "1_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Gathering_Name1",
                    "Description": "#STR_ZenSkills_Perk_Gathering_Desc1",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        5.0,
                        10.0,
                        15.0
                    ]
                },
                "1_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Gathering_Name2",
                    "Description": "#STR_ZenSkills_Perk_Gathering_Desc2",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "1_3": {
                    "DisplayName": "#STR_ZenSkills_Perk_Gathering_Name3",
                    "Description": "#STR_ZenSkills_Perk_Gathering_Desc3",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                }
            }
        },
        "crafting": {
            "DisplayName": "#STR_ZenSkills_Name_Crafting",
            "Description": "#STR_ZenSkills_Desc_Crafting",
            "StartingEXP": 0,
            "EXP_Per_Perk": 1000,
            "EXP_Perk_Modifier": 0.009999999776482582,
            "EXP_Refund_Modifier": 0.5,
            "MaxAllowedPerks": 20,
            "Perks": {
                "4_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Crafting_Name9",
                    "Description": "#STR_ZenSkills_Perk_Crafting_Desc9",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "4_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Crafting_Name10",
                    "Description": "#STR_ZenSkills_Perk_Crafting_Desc10",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "3_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Crafting_Name6",
                    "Description": "#STR_ZenSkills_Perk_Crafting_Desc6",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        5.0,
                        10.0,
                        15.0
                    ]
                },
                "3_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Crafting_Name7",
                    "Description": "#STR_ZenSkills_Perk_Crafting_Desc7",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "3_3": {
                    "DisplayName": "#STR_ZenSkills_Perk_Crafting_Name8",
                    "Description": "#STR_ZenSkills_Perk_Crafting_Desc8",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "2_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Crafting_Name4",
                    "Description": "#STR_ZenSkills_Perk_Crafting_Desc4",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        5.0,
                        10.0,
                        15.0
                    ]
                },
                "2_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Crafting_Name5",
                    "Description": "#STR_ZenSkills_Perk_Crafting_Desc5",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "1_1": {
                    "DisplayName": "#STR_ZenSkills_Perk_Crafting_Name1",
                    "Description": "#STR_ZenSkills_Perk_Crafting_Desc1",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        5.0,
                        10.0,
                        15.0
                    ]
                },
                "1_2": {
                    "DisplayName": "#STR_ZenSkills_Perk_Crafting_Name2",
                    "Description": "#STR_ZenSkills_Perk_Crafting_Desc2",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                },
                "1_3": {
                    "DisplayName": "#STR_ZenSkills_Perk_Crafting_Name3",
                    "Description": "#STR_ZenSkills_Perk_Crafting_Desc3",
                    "RewardSymbol": "%",
                    "MinPerksRequiredFromPrevTier": 1,
                    "Rewards": [
                        10.0,
                        20.0,
                        30.0
                    ]
                }
            }
        }
    },
    "Analytics_AvgTotalExpGainedPerSession": {} // Don't touch this - for internal use of mod.
}```