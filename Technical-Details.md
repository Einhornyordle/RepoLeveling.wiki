**Warning! This page contains spoilers!**

You might want to just play with the mod and see for yourself how it works. If that is the case, stop reading here and continue playing. If you do want to know all the details, feel free to continue.

# How does this mod work under the hood?

## Detailed explanation of the displayed statistics and game mechanics
The game tracks the total value of all items you've extracted during a run. This is even displayed in the unmodded game if you exit the game during a run and come back to it later. When the game asks you to choose a save, once you select a save file, it is shown on the right side as "Total Haul:":
![A picture of the save data displayed in the unmodded game](https://github.com/user-attachments/assets/4c5416c9-740f-4b05-b85b-45acb941c2c3)
With Repo Leveling installed, you can see this mid-round too, by opening the Skill Menu and looking at the **Current Haul** statistic.

Once you reach the "game over" state during a run, which is when everyone dies and the game loads you into the Disposal Area (Singleplayer) / Arena (Multiplayer), your **Current Haul** will be added to the **Total Hauled** statistic. The **Total Hauled** statistic therefore tracks the value of all successfully hauled items, across all completed runs (= runs where you went "game over") while Repo Leveling was installed.

The value of the **Total Hauled** statistic is then used to *dynamically calculate* your **Total SP earned**. What do I mean by that? Well, your earned skill points are never stored directly, but recalculated every time they're needed. This provides the advantage of being able to change the skill point gaining calculations and retroactively applying the changes to existing progress. Or in simpler terms: If the haul required for each skill point is reduced, your existing progression will be affected and you will instantly gain more skill points. If it gets more expensive, you will loose skill points.

The rest of the statistics are well enough explained on the Skill Menu page so I don't think I have to go into more details on them.

## Calculations
Now that we know what all the statistics mean, where they come from and how they affect with each other, lets take a quick look at the math and the reasoning behind it. There are two important formulas which power this mod:

To calculate **Total SP earned** the following formula is used:
$\left\lfloor\frac{-1 + \sqrt{1 + \frac{4 \times TotalHauled}{75}}}{2}\right\rfloor$

A much simpler calculation would be to calculate the haul needed for each skill point:
$75 \times NextSkillPoint \times (NextSkillPoint + 1)$

### How did I come up these calculations?
Repo Leveling should give you a sense of progression, lessen the frustration of loosing a run and starting over from scratch again by giving you a head-start for future runs. But at the same time, you shouldn't become too powerful too quickly, you're still supposed to earn it. With that in mind, I tried to figure out the important numbers and started to play around with them.

From all the upgrades available, we all know that strength is the most overpowered one. Once you have enough strength, you can fling the otherwise dangerous monsters around to more or less quickly get rid of them and earn additional money by selling the souls left behind. Currently, you need a total of of **13 strength upgrades to pick up every valuable and monster that exist in the unmodded game**, so I wanted to use this as the first important number used for balancing the mod. Out of _personal preference_, and the fact that it can be divided by 3 and 5, which helps a lot with the calculations, I went with **15** instead.

For the second number, I went with a simple one: **Playtime**. How much time should players spend to earn my target of 15 Skill points? Well, the first number that came to mind is **100 hours**. It's not much for "true hardcore gamers", it's a whole lot for casual gamers, it's a fine target milestone to work towards for me. And if you look at the games reviews on steam, right now there are 141.327 Reviews in total but only 386 with more than 100 hours on record. So, it seems that this is a worthy milestone for most of the playerbase.

Now I know that I want to earn 15 Skill Points over the course of 100 hours, how do I connect that? With the most important number of the mod: The **Total Hauled** statistic. I usually play with a small group of friends. We're not that good at the game, but we don't suck either. We play pretty casually, do a bit of trolling, make lots of mistakes and laugh about it. And based on this as my personal experience, and the lets plays I've seen, I think that's the way most people play. I do know that some players go above and beyond, analyzing every mechanic, optimizing strategies to speedrun level milestones, reach insane levels of 100+ and so on, but I think that is the minority and they wouldn't use a mod like this which makes the game easier in the first place. So, to get back on topic, I took some notes on our runs, looking at the playtimes and total hauls while playing a lightweight modpack (balancing purely around vanilla will completely throw the balance off in modded, which would cause this mod to be extremely overpowered) and using all the data to calculate the average haul per hour, rounded up nicely to a whole number and the result was about **180k/hour**.

Finally, I brought it all together: 180k/hour means after 100 hours we would have managed to extract about 18 million worth of valuables. So there we have it: After extracting 18 millions you will get 15 skill points, that's the base line for skill point generation. And with that in mind, I started trying out different functions, drawing graphs and looking at the results until I finally found the formulas above which checked out.

## The Skill Point Table
| Skill Points | Total Haul (in k) | Difference (in k) | Estimated Total Playtime (h) | Estimated Playtime Between Milestones (h) |
|--------------|-------------------|-------------------|------------------------------|-------------------------------------------|
| 1            | 150               | 150               | 0.83                         | 0.83                                      |
| 2            | 450               | 300               | 2.50                         | 1.67                                      |
| 3            | 900               | 450               | 5.00                         | 2.50                                      |
| 4            | 1500              | 600               | 8.33                         | 3.33                                      |
| 5            | 2250              | 750               | 12.50                        | 4.17                                      |
| 6            | 3150              | 900               | 17.50                        | 5.00                                      |
| 7            | 4200              | 1050              | 23.33                        | 5.83                                      |
| 8            | 5400              | 1200              | 30.00                        | 6.67                                      |
| 9            | 6750              | 1350              | 37.50                        | 7.50                                      |
| 10           | 8250              | 1500              | 45.83                        | 8.33                                      |
| 11           | 9900              | 1650              | 55.00                        | 9.17                                      |
| 12           | 11700             | 1800              | 65.00                        | 10.00                                     |
| 13           | 13650             | 1950              | 75.83                        | 10.83                                     |
| 14           | 15750             | 2100              | 87.50                        | 11.67                                     |
| 15           | 18000             | 2250              | 100.00                       | 12.50                                     |


As mentioned above, the target was to gain 15 skill points over about 100 hours of gameplay, in which you should be able to extract a total of about 18 million of valuables. The table shows the total haul required to gain a specific number of skill points. For example, to achieve a total of 5 skill points, you need to extract valuables with a total value of 2.25 million. The "Difference" column indicates how much additional value you need to extract between each skill point milestone. For instance, if you have extracted 1.5 million so far, you will have gained 4 skill points. To reach the 5th skill point, you will need to extract an additional 750 thousand in valuables. The Estimated Total Playtime shows how many hours are needed to gain how many skill points. For example, after 55 hours you should have gained around 12 skill points. Finally the Estimated Playtime Between Milestones shows how many hours you have to play to gain the next skill point. For example, if you have 3 skill points right now, you can expect to gain the next one in about 5 hours.

**Keep in mind that the playtime needed are my estimations based on my own experience with the game!** You might progress way quicker depending on your playstyle and mods installed, but it might also take you way longer to gain additional skill points.

## Desmos
I have created a [Desmos graph](https://www.desmos.com/calculator/eynveber6u) with calculation tables. With it you can easily calculate how many skill points you will get for a specific total haul or how much haul is needed to obtain a specific amount of skill points. It also includes the "TotalHaulRequirementMultiplier" configuration parameter so you can test how the setting changes the calculations and which value fits your playstyle best.