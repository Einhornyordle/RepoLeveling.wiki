The Skill Menu is your main hub for everything the mod provides. It is accessible via the Skills button which is always located in the top left corner of the game window on the game window  in the main menu, the multiplayer lobby screen and the escape menu in-game. The menu itself is split into two parts, the navigation to the sub-menus on the left and the content of the currently selected sub menu on the right. As of v0.3.0 the following sub-menus are available:

## Skills
![A picture of the Skill Menu](https://raw.githubusercontent.com/Einhornyordle/RepoLeveling/refs/heads/main/images/SkillMenu.png)
The skills menu is where all the available skills (upgrades) the mod has to offer are listed. This is also where you can spend your obtained skill points. To do so, just click the arrows next to the bar of one of the skills to add/remove a single skill point or click the bar to apply/remove multiple at once.

The skills themselves (currently) represent the player upgrades from the shop, therefore I won't go into detail on how they work and what they do. You can consult the [Repo Wiki](https://repo-2025horror.fandom.com/wiki/Purchased_Items) or your favorite search engine instead.

There is one special exception tho: The throw skill. While creating the mod and digging through the game's code, I found some unused code about a throw upgrade which increases the strength at which you can fling items. Have you ever grabbed a heavy item without strength upgrades which prevented you from moving it but once you let it go, it suddenly moved a bit with quite some force, potentially damaging it in the process? That's your throw strength, which can now be increased by investing skill points into the throw skill.
If you don't want the throw skill to be available, you can disable it via the config.

## Statistics
![A picture of the Statistics Overview](https://raw.githubusercontent.com/Einhornyordle/RepoLeveling/refs/heads/main/images/StatisticsOverview.png)
The statistics overview is where all the important statistics the mod tracks and utilizes are displayed.
* **Total Hauled**
  * Meaning: The total value of all items successfully hauled during all rounds played so far since Repo Leveling was installed.
  * Usage: This value is used to calculate your earned skill points. The higher the value, the more skill points will you have available
  * **Important note: This value will only be increased once you reach the game over state (Disposal Area in Singleplayer, Arena in Multiplayer)!** If you leave the round early, you will **not** gain any value at all! On the other hand, if you join a run that was already in progress (eg. when the host loaded a saved game), you will gain the full total haul value of the save, even if you weren't part of the first few levels.
* **Current Haul**
  * Meaning: The total value of all items successfully hauled during the current run only.
  * Usage: If you were to get a game over right now, this would be the exact value that is added to your Total Hauled value. Together with the Next SP in value, you can see if you already extracted enough valuables to gain the next skill point or not.
  * **Important note: This value will only be added to your Total Hauled value once you reach the game over state (Disposal Area in Singleplayer, Arena in Multiplayer)!** If you leave the round early, you will **not** gain any value at all! On the other hand, if you join a run that was already in progress (eg. when the host loaded a saved game), the current haul will update correctly and you will gain the full total haul value of the save, even if you weren't part of the first few levels.
* **Next SP in**
  * Meaning: The haul still needed to gain the next skill point.
  * Usage: Together with the Current Haul value, you can see if you already extracted enough valuables to gain the next skill point or not.
* **Total SP earned**
  * Meaning: The total (spent + unspent) SP you've earned so far.
  * Usage: Keep track of how many SP you've earned so far at a glance, without having to calculate the total yourself.
* **Available SP**
  * Meaning: The current amount of available/unspent SP.
  * Usage: Shows you how many SP are ready to be spent on skills right now. Updates live to reflect the changes made in the Skills part of the menu.

## Settings
![A picture of the Settings Menu](https://raw.githubusercontent.com/Einhornyordle/RepoLeveling/refs/heads/main/images/SettingsMenu.png)
The settings menu complements the config with helpful options that do not fit into a file. It currently provides the following functionalities:
* **Reset spent skill points**
  * A one-click way to recover all spent skill points, so you can redistribute them easily.
* **Reset Progress**
  * Resets your progress back to zero, as if you would have just installed the mod for the first time. **This decision is final and cannot be undone!**