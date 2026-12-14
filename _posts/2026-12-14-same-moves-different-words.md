---
title: "Same moves, different words"
description: "I outlined five of my posts and most of them had the same shape. Rewording would not have fixed it."
tags: [tools]
date: 2026-12-14
---

Most advice on spotting AI writing is about words. Watch for "delve." Count the em dashes. I keep a list like that for my own posts, and it helps.

But when I looked at five of my recent posts, I noticed a pattern that had little to do with the words I used. I looked at how each post opens, how I introduce the sources, and how I end it.

| Post | Opens with | Sources come in as | Ends with |
|---|---|---|---|
| Learning the implicits | A belief to challenge | Evidence | A takeaway |
| What is worth saying after AI? | How I found the paper | A reading diary | An image |
| What would businesses have to do differently? | A personal situation | A reading diary | A takeaway |
| Monsters don't eat pickaxes | A question, then how I found the paper | A reading diary | A takeaway, then an image |
| The redundant line | Two SQL queries | Evidence | Something you can do |

Three of the five posts take you through my reading in the order I did it. Three end by telling you what I took away. I hadn't noticed it while working on any of these posts. I draft with AI tools and then rewrite, so I can't tell how much of that pattern is mine and how much comes from the AI.

If you're curious about your own writing habits, try outlining five things you've written recently. Leave out the subjects, examples, and names of the people you've cited. Just write down what each paragraph does and compare the outlines.

## StoryScope

The idea for doing this comes from a paper by Jenna Russell and her colleagues. The researchers assembled a collection of 61,608 stories, with a human-written story and five AI-generated versions for each writing prompt. They wanted to see whether they could tell human from AI fiction without looking at the writing style.[^1]

They developed a way to describe how each story was built. Does it have subplots? When does the author reveal important information? How do characters make decisions? How does the story end?

These features alone told human from AI fiction almost as well as these features plus style.

In 77% of the AI stories, for example, the narrator explicitly comments on the theme. Human authors did that in 52% of their stories. The researchers also found that AI stories were more similar to one another in their narrative features than the human stories were.

You can see that in their data. I drew this from the feature file they published.

{% include same-moves-scatter.html %}

The paper is about fiction, and the researchers were trying to tell human writing from AI writing. They weren't asking what makes a story good. But their method seemed useful for examining my own writing. They made both the code and the feature definitions available on GitHub.[^2]

## A problem with a paragraph

The method also helps with something other than repetition.

In an early draft of *The redundant line*, I was trying to explain why Costco's relatively high wages might look inefficient to a competitor.[^3] The paragraph was difficult to follow, even though the individual sentences made sense.

Here's how the argument developed in the original paragraph:

1. Costco pays higher wages and has lower employee turnover.
2. A competitor looks at those wages and sees a cost to cut.
3. Higher wages pay off when combined with other operating choices.

And here's how I ended up writing it:

1. Costco pays higher wages and has lower employee turnover.
2. Lower turnover saves money on recruitment and training, and experienced employees can be more productive.
3. So why don't other retailers simply raise their wages?
4. They would also need to change how they operate.

In the first version, I'd moved on to the competitor before explaining why paying people more could benefit Costco. Once I explained that, the question about imitation followed naturally. I could have rewritten the original paragraph ten times without fixing the problem.

## EssayScope

I've built a small writing skill based on StoryScope's approach. There are two versions: [one for Claude](/assets/essay-moves/essay-moves-check.zip) and [one for ChatGPT](/assets/essay-moves/essayscope-v0.2.0.zip), which I call EssayScope. Some of the checks come from corrections I've made to my own drafts, including the Costco example.

The skill records things like where I first state my claim, how I introduce sources, and what I do with the examples I give. It then looks at whether I've made the same choices in recent posts.

It also checks whether my examples actually demonstrate what I'm arguing, and whether I've explained something before moving on to the next point. And it checks whether my claims go beyond what the sources support.

There's an obvious problem with turning all this into a set of writing rules. If I make every draft pass the same checks, I'll end up with another set of posts that look alike.

I don't want the tool to tell me that I've introduced my main claim too late, that I need to speak directly to the reader, or that I've used too many expressions of uncertainty. There may be good reasons for all those choices. I want the tool to help me see what I'm doing and decide whether it works.

I've used both versions while developing this post. To find out whether they actually help, I would need to compare drafts written with and without them and judge them without knowing which is which. I haven't done that yet.

[^1]: Jenna Russell, Rishanth Rajendhran, Chau Minh Pham, Mohit Iyyer, and John Wieting, "[StoryScope: Investigating Idiosyncrasies in AI Fiction](https://arxiv.org/abs/2604.03136)," arXiv:2604.03136, 2026. The narrative-only classifier retained over 97% of the classification performance achieved when stylistic features were also included.

[^2]: [StoryScope GitHub repository](https://github.com/jenna-russell/storyscope). The two skills adapt elements of the authors' methodology and do not use their fiction classifier.

[^3]: Gal Blatman, "[The redundant line](https://galblatman.com/blog/the-redundant-line/)," December 6, 2026.
