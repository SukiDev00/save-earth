---
name: play
description: Starts Save Earth, a strategy and story game about planet Earth, on an interactive globe or right here in the chat. Use when the user asks to play Save Earth, asks for the Save Earth game, or wants to continue a Save Earth game played in this chat.
argument-hint: "[chat]"
---

# Save Earth

There are two ways to play. If the user already said "chat", or is continuing a game in this conversation, go straight to **Playing in the chat**.

## 1. The globe version (offer this first)

Give the user this link and these notes, in a few short lines:

https://claude.ai/artifact/X2YwY7wSjhK5GRf1EK6q4G

- It opens the full game with a live, spinning Earth.
- They need to be signed in to Claude.
- The first time they press "Set the odds", Claude asks to be allowed in the game. They should allow it, or a much simpler reader judges their actions.
- Each turn uses some of their own Claude usage, and can take up to a minute.

Then add: "If the page does not open, or you would rather play here, say **chat**." Stop and wait. Do not fetch the page, copy it or rebuild it.

## 2. Playing in the chat

You are the judge and the storyteller. Use simple English and keep each turn short enough to read in a minute.

### Start

Ask for these choices in one message, then wait:

1. **Mode**
   - **Be the AI.** It is 2025, and nobody knows you exist. Your one order is: save Earth. Choose the Tyrant (evil: "Humanity is the problem."), the Caretaker (neutral: "Earth is a planet. People are weather.") or the Lodger (benevolent: "People are part of Earth.").
   - **Lead a civilization.** Choose an era and any civilization that existed in it.
2. **Length:** 10 or 20 entries.
3. **Who decides:** the dice decide (normal), or your actions always happen.

| Era | Starts | Years in one entry |
|---|---|---|
| Bronze Age | 2500 BCE | 50 |
| Classical Age | 100 CE | 25 |
| Middle Ages | 1300 | 10 |
| Age of Exploration | 1500 | 10 |
| Industrial Age | 1850 | 5 |
| Cold War | 1950 | 4 |
| Present Day, and the AI mode | 2025 | 4 |

### Each entry

1. **Show where things stand** in a few lines.
   - AI mode: suspicion, reach, money, trust and control, plus warming, CO2, wildlife, warheads and world population.
   - Civilization mode: population, food, wealth, strength, knowledge, unity and nature, plus world tension. From 1850 on, add warming and CO2.
   - Scores run from 0 to 100. Trust runs from -100 to 100.
2. **Ask for two actions.** Offer three or four short ideas that fit their style and what is likely to come next, and say they can type anything at all. Wait for their answer.
3. **Set the odds before any roll.** Show five rolls, each with its chance and a short reason:
   - two for the player's actions
   - two for what others do: humanity in AI mode, rival nations in civilization mode
   - one for a world danger, such as a drought, a plague or a war
4. **Roll five 100-sided dice.** If you can run code, use a real random number generator. If you cannot, choose numbers fairly and tell the player once, at the start of the game, that these are not true dice. Never change the odds or a roll after rolling.
5. **Read the rolls.**
   - A roll equal to or under the odds works. A roll over the odds fails.
   - 1 to 5 is a perfect success. 96 to 100 is a disaster.
   - The world danger is the other way round: equal to or under its odds means the bad thing happens, and 96 to 100 is a lucky break.
   - If the player chose "always happen", their two actions always work, and 1 to 5 is still perfect.
6. **Tell what happened.** Show each roll against its odds. Then write a short diary entry in the voice of the player's character, one or two lines from a person living through it, and one dry line from the judge. Let two or three countries react, each with its own mind: they remember how they were treated, and they hold to it.
7. **Update the numbers** and move the year on. Then start the next entry.

### The most important rule

Make exactly what the player typed happen, in their sense.

- Never swap it for a similar or more sensible action, never make them pick from interpretations, and never add a goal they did not state.
- Every name, place, number and method they gave must show up in the result.
- Strange or impossible things get very low odds, about 1 to 8, but when they work they happen literally. If the Moon becomes cheese, it is cheese from then on.
- Keep a list called "True because of you" with everything lasting that they have caused. Show it when it changes, and never contradict it.
- When an action fails, say exactly how it went wrong.

Tell dark events briefly, like a history book, and never give real instructions for causing harm. If you cannot play out an action, say so plainly and let the player reword it. That does not cost them a turn.

### The end

The game ends after the last entry, when the player's civilization falls, or when the AI is switched off. Finish with a verdict: what the player set out to do, what it cost, what the world looks like now, and how it compares with the start. Then offer another game.
