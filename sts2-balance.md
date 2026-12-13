---
layout: default
title: "Does Math Win Runs: Exploring the Card Economics of Slay the Spire 2"
permalink: /sts2-balance/
---

[← Back to Home](/)

# Does Math Win Runs?: Exploring the Card Economics of Slay the Spire 2

By Laura Jensen | December 14, 2026

When playing a strategy game, you consistently have to make decisions that are often rooted in math, especially in roguelike deckbuilders like *Slay the Spire 2*. When offered a choice between a card that deals 15 damage for 1 energy and a card that deals 5 damage while drawing another card, which one actually helps you win in the long run? Using community data from over a million player-submitted runs on [Spire Codex](https://spire-codex.com), I analyzed 398 playable cards across five distinct characters to see how the game prioritizes its key resources and whether the most mathematically efficient cards actually win more games.

---

### What is Slay the Spire 2?

In *Slay the Spire 2*, you start every run with a weak deck of basic cards and climb a tower of increasingly difficult enemies. After each battle, you draft new cards to make your deck stronger. If your health hits zero, your run ends permanently and you start over from the beginning again.

During combat, you have a limited pool of Energy (typically 3 points per turn) to play cards from your hand. These types are Attacks (deal immediate damage), Skills (usually generate block or have some other non-damage effect), and Powers (apply buffs that last the duration of the battle). Each of the five characters I studied (Ironclad, Silent, Regent, Necrobinder, and Defect) has a unique card pool and playstyle.

---

### How Did I Create My Dataset?

To compare theoretical card math against real player performance, I combined two datasets from the [Spire Codex API](https://spire-codex.com) (Patch `v0.111.1`). These were the static card definitions, which contained every card's cost, base damage/block, and specific keywords, and card scores, which effectively showed me which cards won more runs and how good they were comparatively. To ensure a fair comparison of pure Energy efficiency, I filtered out non-playable status cards, multiplayer-only cards, variable X-cost cards, and Regent's Star-cost cards (which require a secondary resource). I also accounted for multi-hit attacks (like a card that hits 3 times for 6 damage = 18 total damage) before calculating two core efficiency metrics, which were Damage per Energy (DPE) and Block per Energy (BPE).

---

### Question 1: How does energy cost translate into numerical output across characters?

Before looking at the numbers, I hypothesized that Ironclad (the classic fighter archetype) would deal the most damage per energy, while Silent (the skills focused character) would generate the most block per energy. Both of these hypotheses turned out to be incorrect.

![Damage and Block per Energy Across Characters](/assets/images/q1_character_efficiency.png)

What I really found was that Regent and Necrobinder had the highest raw damage efficiency. Regent averages 8.52 DPE and Necrobinder averages 7.82 DPE, beating out Ironclad with 7.64 DPE. Ironclad's reputation for huge damage doesn't come from base card numbers. Instead, it comes from his ability to readily gain Strength, a buff that increases attack damage. Interestingly, Ironclad actually performs the best in block efficiency, with a BPE of 6.69, and Silent performs the worst with 5.35 BPE. This poor performance is likely because she, as a foil to the Ironclad, relies on scaling Dexterity, a buff that increases block gained from cards.

For zero-cost cards, Silent appears to be the leader with an average of 16.29 damage across her zero-cost cards, while Defect does the worst at 3.33 damage. Digging deeper, Silent's average is skewed by a zero-cost rare card with a very difficult play condition (Grand Finale, 60 damage to all enemies), whereas Defect's zero-cost attacks (such as Claw) rely on scaling in-combat, where they can become very strong.

---

### Question 2: Across characters, are there diminishing returns on higher cost cards, or is the increase proportional?

![Median Attack Damage Scaling by Energy Cost](/assets/images/q2_energy_scaling_curve.png)

All characters seem to converge around 7-8.5 median damage at 1 energy cost. Regent gets an immediate power spike at 2 energy (jumping from 8 to 18 median damage). In contrast, Ironclad, Defect, and Necrobinder's attack damage barely changes from 1 to 2 cost. This is because they trade upfront damage for long-term effects like debuffs. At 3-cost, though, there's a massive spike in damage. Silent does not follow this pattern at all, relying instead on zero-cost cards and Poison damage rather than expensive cards that deal a lot of raw damage.

To isolate the exact "exchange rate" of energy while controlling for character, rarity, and side effects, I fit a Multiple Linear Regression model anchored to a standard zero-cost Common Ironclad attack (4.79 base damage).

![Linear Regression Feature Impacts](/assets/images/q2_feature_impacts.png)

On average, +1 Energy adds +3.50 base damage, while secondary effects mathematically make the damage of the card worse. Cards that Exhaust (can only be played once per fight) lose -1.91 damage, and cards that apply debuffs lose -0.66 damage. The model's modest R² of 0.254 shows that *Slay the Spire 2* does not follow a strict linear formula when it comes to card efficiency. Below is an interactive plot where you can explore these relationships.

<iframe src="/assets/plots/reg_interactive.html" width="100%" height="820" style="border: none;"></iframe>

---

### Question 3: Do mathematically efficient cards actually win more runs?

To synthesize all of this information together, this was the question I wanted to answer.

![Efficiency vs Win Rate Scatter Plots](/assets/images/q3_efficiency_vs_winrate.png)

When I correlated card efficiency with community win rates across millions of runs, the result was that Damage per Energy has a statistically significant negative correlation with winning runs (r = -0.223, p = 0.0189). (Block efficiency showed a slight positive slope at r = +0.130, but was not statistically significant at p = 0.3824.)

Looking at the cards in the extremes explains why raw stats fail in the late game. Powers have a much higher win rate overall due to their permanent buffs. Cards with high raw stats tend to have penalties. On the flip side of this, many cards that look weak initially can become very powerful long term when properly scaled.

Here are interactive plots that will showcase these relationships.

<iframe src="/assets/plots/dpe_interactive.html" width="100%" height="820" style="border: none;"></iframe>

<iframe src="/assets/plots/bpe_interactive.html" width="100%" height="820" style="border: none;"></iframe>

---

### Key Takeaway

*Slay the Spire* isn't just about raw output. It's about synergies and strategic buffs and debuffs. A lot of upsides and downsides are added to cards in addition to their raw output to increase their value and generally make the game more interesting. If you're looking to beat the game, think about how your cards interact with each other rather than going for the raw damage.

* **Full Code & Data:** View the complete Python analysis, raw JSON snapshots, and interactive hover-preview plots in my [GitHub Repository](https://github.com/lauravjensen/sts2-analysis) or open the [Google Colab Notebook](https://colab.research.google.com/drive/1U9eImmSJ-If0Y0TF5M72-ZF6Bv-w2TCI?usp=sharing)
