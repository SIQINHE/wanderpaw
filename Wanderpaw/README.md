# 🐾 Wanderpaw

**A desktop pet that travels the world while you study, and makes sure you go to bed.**

Built in one night during end-of-semester week at the University of Edinburgh, with Claude.

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/c4f94d17-d7ec-4e3b-9c1f-8ff4e4b18b1d" />


## Why

Exam season at Edinburgh looks the same for everyone: we know what we need to do, we put it off, and then we pull an all-nighter. Most focus apps run on guilt (the streak you can't lose, the owl that's disappointed in you), and that just makes us more tired.

Wanderpaw is a gentler companion. It helps you **take the first step**, **keep taking small steps**, and **go to sleep**.

## How it works

1. **Pick a companion.** Choose a hand-drawn cat, dog, bunny or hamster.
2. **Write down the thing you're avoiding.** Claude breaks it into 25-minute steps, and the first one is small enough to start right now.
3. **Make the plan yours.** Double-click a step to edit it, add your own, or delete one (with undo).
4. **Focus.** Your pet puts on its glasses and reads quietly beside you.
5. **Every finished step gets a small, warm reward.** A paw stamp, ⚡ energy, and a happy nod.
6. **Energy buys tickets.** 🚌 a bus to Edinburgh Castle (about 1h of focus), 🚂 a train to the Highlands (about 2h), ✈️ a flight to China, Japan or the USA (about 4h).
7. **Your pet travels and sends a postcard.** Each country is drawn in its own style: British charm, Chinese ink wash, Japanese ukiyo-e, American retro poster. The back of each postcard records what *you* actually got done while your pet was away.

## The pet lives on your desktop

| State | What you see | Click it |
|---|---|---|
| 😊 Idle | Sits on its cushion, eyes follow your cursor, now and then yawns or lies down | Click and it snuggles up, flops down, hops or stretches · stroke it with your mouse and it purrs · double-click opens the planner · drag to move |
| 📖 Focusing | Reads beside you with tiny glasses | "Shh, we're focusing 🤫" |
| 🧳 Travelling | Empty bed and an AWAY sign | Shows where it is: "📍 Mount Fuji. Keep going too!" |
| 🌙 After 11pm | Curled up asleep | It just rolls over. *"You should sleep too."* |
| ☀️ Morning | Stretches and greets you | Today's destination and your first step |

<img width="1450" height="300" alt="image" src="https://github.com/user-attachments/assets/015ffa1c-db35-4c79-86ba-ce1467ca2ce7" />


When installed as an app from the Claude desktop app, Wanderpaw becomes a small transparent window that floats above your other apps, and it sends a desktop notification when your pet comes home or says good morning.

## Design choices

- **A gentle nudge, not a punishment.** A missed day costs nothing; your pet just waits by its suitcase. 🔥 streaks count days with at least one focus session, and 🌙 moons count nights you stopped before 11pm. Resting counts.
- **It wants you to sleep.** After 11pm no trains run. You can still start an urgent session, but your pet asks first whether it really can't wait until tomorrow.
- **A tool first, a game second.** No shop, no outfits, nothing to fiddle with. The rich artwork appears only when you earn a postcard.
- **Private.** Everything is stored in your own browser.

<img width="1440" height="860" alt="image" src="https://github.com/user-attachments/assets/3307ddda-df29-4567-959a-7a0894091c7a" />


## Built with Claude

- **Claude.ai chat:** shaping the idea (the "a pet that makes you sleep" angle came from a conversation about why most productivity pets rely on guilt), the game design, and all of the code.
- **Artifacts:** Wanderpaw is published as a Claude artifact. In that version, the "Break it down" button calls Claude directly through the artifact's `sample` capability to turn a goal into small steps, with no API key needed. The `desktop` capability turns it into a floating desktop pet with notifications.
- On GitHub Pages, the same file runs without Claude and uses a built-in step template.

## Run it

It's a single `index.html` file with no build step.

- **Online:** open the GitHub Pages link for this repo.
- **Locally:** download `index.html` and open it in a browser.
- **Demo mode:** press **Shift + D**, or add `#demo` to the URL. Shortcuts: Shift+F fast time, Shift+N night, Shift+M morning, Shift+E +50 energy (they keep working when the bar is hidden). *Fast time* shrinks 25 minutes to 6 seconds and trips to 9 seconds; *Night* and *Morning* switch the time of day; *+50 ⚡* adds energy.
- > **Browser note:** Wanderpaw uses modern CSS. Please open it in an up-to-date browser (Chrome / Edge 123+, Safari 17.5+, Firefox 120+). In older browsers the colours may not load correctly.

## What's next

- **Bring your own pet:** upload a photo of your cat or dog and it becomes your travel buddy
- AI-written postcards for any city
- Phone push notifications for the morning greeting
- Study-group trips where friends' focus time fuels one shared journey
- More countries, each in its own art style

---
Made with ♥ (and an early night) in Edinburgh.

© 2026 Siqin He. All rights reserved.
