---
title: "The redundant line"
description: "A practice whose value lives in the system around it looks like waste when you judge it alone."
tags: [reading]
date: 2026-12-06
---

Here are two SQL queries:

```
WHERE a = b AND b = c
```

```
WHERE a = b AND b = c AND a = c
```

Assuming we're dealing with integers, you don't really need `AND a = c` in the second query. If a equals b and b equals c, a has to equal c. Both queries return the same records.

There's a 2002 essay by Joel Spolsky about exactly this case. He points out that on some database systems, the second query runs a lot faster. So a programmer who deletes that last condition would be right about the logic and still end up with worse software.[^1]

The query accomplishes more than the programmer is evaluating it for.

Whether the extra condition helps depends on the database. Some engines use it to find the records faster. Others don't need it. So you can't tell what the line is worth just by reading it. You have to know what it runs on.

You can make a similar mistake looking at Costco's payroll. In 2006, Wayne Cascio compared Costco's employment practices with those of Sam's Club. Costco paid considerably higher wages but also had lower employee turnover and higher productivity.[^2] Although individual employees cost more, Costco benefited from having experienced workers and spending less on recruiting and training their replacements. A competitor looking at Costco's wage bill alone would miss these benefits.

But why wouldn't every retailer simply raise its wages? Zeynep Ton has examined this question extensively. Higher wages pay off when the company also changes how the work is done, so people can be more productive.[^3] Without those changes, a retailer might end up with a higher wage bill and little else. Paying people more is easy to imitate. Building a business in which paying people more makes economic sense is much harder.

## Other reasons something looks pointless

The value of a practice can be hard to see when it depends on other things the company does. But there are other reasons a practice can look pointless.

Sometimes the practice prevents a problem you no longer see. Spolsky made this point about old software two years before the SQL essay. Old code is full of odd-looking lines, and many of them are fixes for bugs someone ran into years ago. The bugs don't show up anymore, so the fixes look pointless.[^4]

Joseph Henrich tells a similar story about food. Some communities prepare cassava with a long, tedious process. The process reduces the levels of compounds that can release cyanide, though many of the people doing it don't understand the chemistry. If you skip a step, the food might taste fine. The harm can take years to show.[^5]

Sometimes the practice does a job you aren't looking at. Kevin Simler imagines a company that hires the mayor's nephew.[^6] The nephew isn't good at his job, and anyone can see that. What you can't see from outside is that employing him keeps the mayor happy, and that's worth a lot to the company.

And sometimes the practice really is pointless. Dan Luu describes an office where two people had been feuding for a decade.[^7] People told him things had gotten better: the two could now sometimes be in the same room. They were the managers of the office's only two teams. Everyone there had gotten used to it, and a newcomer who found it strange was simply right.

## What not to copy

Now think about a competitor trying to learn from a successful company. The natural move is to go through its practices one at a time and ask which ones are worth copying. That works for practices that pay off on their own. It doesn't work nearly as well for practices whose value depends on how they work together. Judged one at a time, some of these practices may look like waste, so the competitor skips them. Strategy researchers use the term causal ambiguity to describe the difficulty of knowing what makes a company successful.[^8] It's one reason a successful business can stay hard to copy.

Michael Porter made a related argument in 1996. Part of what makes a strategy hard to copy, he said, is how its activities fit together.[^9] So even a competitor that does see the fit may decide the whole system costs too much to reproduce.

The same blind spot can show up inside the company. Andrew King and Carl Zeithaml point out that what's hard for competitors to understand can be hard for the company's own managers to understand, too.[^10] Picture a new CEO at a company like Costco who sees the wage bill as just a cost. Cutting it would look like an easy win, but it could undermine some of the other things the company does well.

## Before you cut something

G. K. Chesterton said you should find out why a fence was built before you tear it down.[^11] I'd add a second question: what happens if you take it down today?

Write down what you expect to happen, looking beyond the immediate savings. What else in the business would have to change to make up for removing the practice? Would people start encountering problems they haven't had to deal with in years? Would someone lose a benefit you hadn't accounted for?

You may find that nothing else needs to change and nobody is worse off. But some consequences take years to show up, so it helps to know what to look for and when to expect it.

And if you're benchmarking a successful competitor, don't stop at the list of things it does well. Look at the list of things you've decided not to copy, especially the ones you're sure you could do better.

[^1]: Joel Spolsky, "[The Law of Leaky Abstractions](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/)," *Joel on Software*, November 11, 2002. The example concerns database engines of the time; modern query optimizers may infer the redundant condition themselves.
[^2]: Wayne F. Cascio, "Decency Means More than 'Always Low Prices': A Comparison of Costco to Wal-Mart's Sam's Club," *Academy of Management Perspectives* 20, no. 3 (2006): 26–37, [https://doi.org/10.5465/amp.2006.21903478](https://doi.org/10.5465/amp.2006.21903478).
[^3]: Zeynep Ton, *The Good Jobs Strategy: How the Smartest Companies Invest in Employees to Lower Costs and Boost Profits* (New Harvest, 2014).
[^4]: Joel Spolsky, "[Things You Should Never Do, Part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/)," *Joel on Software*, April 6, 2000.
[^5]: Joseph Henrich, *The Secret of Our Success: How Culture Is Driving Human Evolution, Domesticating Our Species, and Making Us Smarter* (Princeton University Press, 2015).
[^6]: Kevin Simler, "[Crony Beliefs](https://meltingasphalt.com/crony-beliefs/)," *Melting Asphalt*, 2016. Simler uses the example to explain why people hold beliefs that serve their social interests.
[^7]: Dan Luu, "[Normalization of Deviance](https://danluu.com/wat/)," 2015.
[^8]: Richard Reed and Robert J. DeFillippi, "Causal Ambiguity, Barriers to Imitation, and Sustainable Competitive Advantage," *Academy of Management Review* 15, no. 1 (1990): 88–102, [https://doi.org/10.5465/amr.1990.11591885](https://doi.org/10.5465/amr.1990.11591885).
[^9]: Michael E. Porter, "[What Is Strategy?](https://hbr.org/1996/11/what-is-strategy)," *Harvard Business Review* 74, no. 6 (1996): 61–78.
[^10]: Andrew W. King and Carl P. Zeithaml, "Competencies and Firm Performance: Examining the Causal Ambiguity Paradox," *Strategic Management Journal* 22, no. 1 (2001): 75–99.
[^11]: G. K. Chesterton, "The Drift from Domesticity," in *The Thing* (1929).
