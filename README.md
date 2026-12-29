<h1 align="center">LoL Coach</h1>

<p align="center">A voice in your ear during League of Legends matches, based on the game you are actually playing.</p>

<p align="center"><img src="docs/images/demo.png" width="100%" alt="Lines the coach speaks in demo mode"></p>

The coach reads Riot's official Live Client Data API (`https://127.0.0.1:2999`) while you play: gold, items, CS, score, events and the game clock. It speaks Brazilian Portuguese. In the demo above it says things like *"Dragon in 30 seconds, bot priority and vision in the pit"* and *"Lee Sin and Syndra are missing, back off"*.

## What it calls out

| Topic | Calls |
|---|---|
| **Objectives** | Dragon, grubs, herald and baron, 60 and 30 seconds ahead, timed from the kills in your match |
| **Ganks** | An enemy laner or jungler whose CS stopped moving is probably on the way |
| **Waves** | Cannon waves, crash and reset when you have gold, and what to do after a kill |
| **Habits** | Regular reminders to check the minimap and the scoreboard |
| **Events** | Deaths, first blood, aces, inhibitors, and when your gold buys an item |

## Ask it something

Hold **F8**, or press Enter in the terminal, and ask out loud: *"should I buy this?"*. It takes a screenshot, adds the live game state and answers in one or two sentences. Screenshots are taken only when you ask.

## Setup

You need Python 3.12 and a DeepSeek API key. Speech recognition uses Google's free endpoint and the voice comes from Edge TTS, so it needs internet.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env    # then add DEEPSEEK_API_KEY
python coach.py
```

It waits for a match and starts talking when the game opens. If F8 does nothing while League has focus, run the terminal as administrator.

```powershell
python coach.py --demo    # hear the timers on a fast clock, no match needed
python test_game.py       # check the game logic
```

## How it is split

| File | Role |
|---|---|
| `game.py` | Reads the live data and decides what is worth saying. No audio, no network model |
| `voice.py` | Microphone, speech recognition and text to speech |
| `coach.py` | Main loop, hotkey, screenshot and the question to the model |

## Fair play

It reads the official client API and your own screen. It does not inject into the game, press keys for you or track enemy cooldowns. The API cannot see through fog of war, so gank warnings are a guess based on CS.

---

LoL Coach isn't endorsed by Riot Games. League of Legends is a trademark of Riot Games, Inc.
