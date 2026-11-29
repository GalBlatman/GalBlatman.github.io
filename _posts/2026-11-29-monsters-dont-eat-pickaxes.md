---
title: "Monsters don't eat pickaxes"
description: "Two games, four papers, and the problem of deciding what is worth exploring next. Includes a small game you can play."
tags: [reading]
date: 2026-11-29 10:00:00 -0800
---

What are we looking for when we explore something unfamiliar?

I recently read a paper by Aly Lidayan and colleagues in PNAS in which the researchers let children, adults, and AI agents play a simplified version of Minecraft without telling them what to accomplish. They were interested in three possible reasons why people explore. We might enjoy encountering something new, we might want to understand how things work, or we might want to become better at controlling what happens around us.

The authors call the third one empowerment. Making a pickaxe, for example, lets you collect materials you couldn't collect before.

{% include pickaxe-chart.html %}

The researchers found that the variety of situations players encountered eventually leveled off, while their ability to influence the environment continued to increase. They suggest that novelty might be more important early in exploration and control more important later. It's difficult to tell whether players actively sought that control or simply acquired it as they got further into the game, but I like the distinction.

Reading this, I was reminded of James March's 1991 paper on exploration and exploitation. Companies need to spend some of their resources experimenting with new ideas, developing products, and acquiring new capabilities (exploration). They also need to make use of what they already know how to do (exploitation). March's argument was that both are necessary, but they compete for the same resources.

Daniel Levinthal and Daniel Schliesmann recently added an interesting complication. Finding something promising and figuring out whether it really is promising are different problems. Sometimes a company benefits from trying more things. Sometimes it benefits from sticking with what it's doing long enough to understand whether it works.

All of this made me wonder how we decide what is worth exploring next.

## What do monsters eat?

Let's try a little experiment. You have 40 turns to learn about the eating habits of four monsters. You can spend those turns however you like.

{% include feed-the-monsters.html %}

This game is adapted from a 2021 experiment by Alexandr Ten and colleagues in *Nature Communications*. Their participants had 250 free-choice turns with four families of monsters. Three had eating habits that could be learned. The fourth behaved randomly.

By my count from the authors' public data, nine people spent all 250 turns on that fourth family.

The researchers were interested in how people decide what to explore. They found that people paid attention to whether they were getting better at an activity. Being bad at something wasn't necessarily a reason to move on if they were making progress.

They also found that participants instructed to learn all four families spent about 37% of their turns on the random family, compared with 23% among those given no such instruction. But they were also considerably better at learning the other three.

{% include monsters-paired-chart.html %}

Think about this alongside Levinthal and Schliesmann's findings. Sticking with a difficult but learnable monster might be exactly the right thing to do. The difficulty is telling it apart from the fourth monster.

Knowing how much effort to devote to a problem requires knowing something about the problem that the effort itself is supposed to reveal.

## Back to the pickaxe

The game in Lidayan's study has something Ten's game lacks: resources that are out of reach until you make the right tool. A pickaxe changes your ability to mine coal. No tool is going to make the fourth monster's eating habits predictable.

When a company struggles to make money from a new business, should it give it more time, look for opportunities elsewhere, or develop capabilities that might make the business profitable? Poor performance alone tells us relatively little about which of these decisions makes sense.

I face a similar problem in research. When I repeatedly fail to find evidence of a relationship, I need to distinguish between a relationship that is difficult to detect, one that doesn't exist, and one that my current data cannot adequately capture. Each calls for a different response.

What I find interesting about reading these papers together is that deciding what to explore next involves assessing both the potential of an opportunity and our current ability to pursue it.

The fourth monster will still eat at random tomorrow. The coal might be worth coming back to.

---

### References

Levinthal, D. A., & Schliesmann, D. (2025). Cautious exploitation: Learning and search in problems of evaluation and discovery. *Organization Science, 36*(2), 903–917. [https://doi.org/10.1287/orsc.2023.17538](https://doi.org/10.1287/orsc.2023.17538)

Lidayan, A., Du, Y., Kosoy, E., Rufova, M., Abbeel, P., & Gopnik, A. (2026). Intrinsically motivated humans and agents in open-world exploration. *Proceedings of the National Academy of Sciences, 123*(45), e2612366123. [https://doi.org/10.1073/pnas.2612366123](https://doi.org/10.1073/pnas.2612366123) Data: [https://github.com/alyd/humans_in_crafter_data](https://github.com/alyd/humans_in_crafter_data)

March, J. G. (1991). Exploration and exploitation in organizational learning. *Organization Science, 2*(1), 71–87. [https://doi.org/10.1287/orsc.2.1.71](https://doi.org/10.1287/orsc.2.1.71)

Ten, A., Kaushik, P., Oudeyer, P.-Y., & Gottlieb, J. (2021). Humans monitor learning progress in curiosity-driven exploration. *Nature Communications, 12*, 5972. [https://doi.org/10.1038/s41467-021-26196-w](https://doi.org/10.1038/s41467-021-26196-w) Data and code: [https://doi.org/10.5281/zenodo.5179939](https://doi.org/10.5281/zenodo.5179939)
