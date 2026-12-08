<p align="center">
  <img src="assets/orion.png" width="128" alt="Orion, a pixel robot with headphones">
</p>

<h1 align="center">Orion</h1>

<p align="center">
  <b>A voice-first, agentic personal assistant that runs my college life, and texts me first.</b><br>
  Android app + laptop web app · a team of AI agents · free to run
</p>

<p align="center">
  <a href="https://pranavvjay.github.io/Orion-showcase/"><b>Live showcase</b></a> ·
  <a href="https://pranavvjay.github.io/Orion-showcase/privacy.html">Privacy policy</a>
</p>

---

Orion is my own AI assistant. I talk to it (or type), and it plans my day, rings me every morning
with a briefing, tracks my goals, money, food, steps and college email, follows the news I care
about, and starts conversations on its own like a friend would. It lives on my phone and laptop,
with its brain running on my laptop, entirely on free tiers.

> The source code is private. This repo holds the public showcase page and the privacy policy
> (needed for Google sign-in).

## Meet her

Orion's face is a little pixel robot whose mood follows my day: proud at 10k steps, sleepy late
at night, worried when I'm over budget. She pushes a headphone cup off to listen when I talk,
copies whatever is on my timetable (music notes at guitar time, a bandana on runs, specs and a
book while I study), and in free time plays her handheld, checks a pocket watch or glares at a bee.

<p align="center">
  <img src="assets/moods.png" width="600" alt="Twelve pixel-art faces of Orion: calm, happy, proud, sleepy, listening, talking, guitar time, on a run, studying, gaming, time check, a bee">
</p>

## What it does

| | |
|---|---|
| **Talks like a friend** | Natural voice conversations on phone and laptop; short spoken replies; keeps the chat going |
| **Texts you first** | A friendly check-in once a day that follows up on what I told it, plus nudges when something matters |
| **Calls** | Rings my phone like a real call: morning briefing, evening recap, or "call me at 4 about the lab report" |
| **Daily calls & repeats** | "Call me every day at 9", "remind me every Monday": calls and reminders that repeat on their own |
| **Calendar & to-dos** | Google Calendar and Tasks by voice; changes show live in the real calendar app |
| **Study planner** | Give it a syllabus and a deadline: it splits the topics around my timetable and books every session |
| **Goals & streaks** | Habits with weekly targets, check-ins, streaks and an evening recap |
| **Money** | Logs payments from bank emails, sorts needs vs wants, asks what each one was for |
| **Food** | Snap a plate: dishes, portions, calories and protein, using the real mess menu |
| **Steps & runs** | Reads my watch and Strava runs via Health Connect; cheers 10k days and compares runs |
| **College mail** | Sorts deadlines, class changes, events and exams; "track hackathons in my mail" pings me on new ones |
| **News & web** | Follows stories I care about, reads any link I share, searches the web for live answers |
| **Slides** | Upload lecture slides and it walks me through them out loud |
| **Memory** | Remembers routines, people and preferences across devices |
| **Attendance (VTOP)** | I log in once in the app; it reads my attendance, says how many classes I can miss, and warns me before 75% |
| **Location reminders** | "Remind me to call mom when I leave the hostel": reminders that go off when I arrive at or leave a place |
| **Exam prep** | Tracks a syllabus to the exam: done and left, the pace I need, and what to revise today |
| **Desk body** | An ESP32 desk robot in a 3D-printed shell: OLED eyes show her mood and flash the time, my next class, steps and spending; I talk to her from the app's Hardware tab and she answers out loud; she says Orion's check-ins (focus mode pauses her), and if she gets knocked over she asks for help and pings my phone |

## The desk body

Orion also lives on my desk: an ESP32 robot in a 3D-printed shell. Her eyes show her mood, she
flashes the time, my next class, steps and spending, says Orion's check-ins out loud, and I talk to
her from the app's Hardware tab. No soldering: jumper wires, a mini breadboard, tape and zip ties.

| Before: wired on the desk | After: in her shell |
|---|---|
| ![The screen and parts wired to a mini breadboard on the desk](assets/hardware/1-wired.jpg) | ![Orion's finished desk body: orange pixel face, white shell, black headphones, smiling pixel eyes](assets/hardware/5-after.jpg) |

<details><summary>More build photos</summary>

| Parts beside the empty shell | Inside her shell | Face on, still open |
|---|---|---|
| ![All the parts wired up next to the empty 3D-printed shell](assets/hardware/2-parts.jpg) | ![Inside the shell: breadboard, tilt sensor and wiring](assets/hardware/3-inside.jpg) | ![Her printed face on with glowing pixel eyes, the shell still open](assets/hardware/4-face.jpg) |

</details>

## How it's built

A small team of agents instead of one big prompt: a router decides which skills a message needs, so
the main agent only sees a handful of tools; background agents work on their own schedules.

```mermaid
flowchart LR
  U([Me: voice or text]) --> R[Router agent<br/>picks the skill areas]
  R --> O[Orion main agent<br/>LangGraph, tools]
  O <--> T[(Tools: calendar, tasks, goals,<br/>money, food, mail, web, fitness, memory)]
  O --> A[App: replies, voice,<br/>screens, the pixel robot]
  subgraph Background agents
    N[Nudge agent<br/>texts me first]
    M[Mail agent<br/>sorts college email]
    F[Finance agent<br/>logs payments]
    P[Planner agent<br/>study plans]
    B[Briefing agent<br/>morning call]
    H[Fitness agent<br/>steps & runs]
    Me[Memory agent<br/>saves lasting facts]
  end
  N & M & F & B & H -->|push, calls| A
```

## Stack

| Layer | Tech |
|---|---|
| Brain | Groq (open-weight LLMs, Whisper), LangGraph agents with tool calling, a rate-limit-aware fallback chain |
| Backend | Python, FastAPI, SQLite, local embeddings (fastembed) for memory |
| Integrations | Google Calendar, Tasks and Gmail APIs; Health Connect; Google News |
| App | Expo / React Native (Android + web), custom Kotlin module (calls, picture-in-picture, Clock app) |
| Look | Hand-made pixel art and pixel effects (pixelfx), Silkscreen / Pixelify Sans / Nunito |
| Hardware | ESP32, OLED, I2S mic + amp, MPU6050 sensor, OpenSCAD-designed 3D-printed body; she holds a request open to the server over Tailscale Funnel so it can reach her instantly |
| Plumbing | Expo push + Firebase, over-the-air updates, Tailscale to reach the laptop from anywhere |
| Cost | Free: every service runs on a free tier |

## Privacy

Orion only ever runs for me. My data stays on my own laptop; Google data is used only to show it back
to me. Details: [privacy policy](https://pranavvjay.github.io/Orion-showcase/privacy.html).

---

<p align="center"><sub>Built by <a href="https://github.com/Pranavvjay">Pranav</a> · a personal project, still growing</sub></p>
