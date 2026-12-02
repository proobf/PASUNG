# PASUNG-The-Shackled-Guilt
PASUNG: Behind the Shackle — A PS2-style retro psychological horror game set in 2003 Indonesia. Uncover a dark family secret over 7 haunting days in a rural Madiun village.  Tags / Topics yang disarankan:unity unity3d horror-game psychological-horror ps2-style low-poly indie-game indonesian-horror gamedev csharp


## PASUNG: Behind the Shackle (Di Balik Gembok)

> *"Some chains are forged from iron. Others are forged from guilt and silence."*

**PASUNG: Behind the Shackle** is a narrative-driven, first-person psychological horror game styled after early-2000s PS2 low-poly aesthetics. Set in **Indonesia in 2003**, the game explores the dark social stigma of *pasung* (physical restraint of individuals with mental health conditions), family trauma, and the haunting weight of regret.

---

##  Synopsis

**Arif**, a factory and administrative worker living away from home in Jakarta, receives an urgent phone call from his village head (*Pak RT*) in **Madiun, East Java**—his mother is critically ill. 

Returning to his quiet, fog-shrouded ancestral home after his mother's passing, Arif intends to clean up the house and settle family affairs over the course of **seven days**. However, upon discovering an empty, broken wooden stock (*pasung*) with dried bloodstains inside a locked backyard shack, routine chores spiral into a psychological nightmare. As the days pass, shifting furniture, muddy footprints, cryptic phone calls, and whispers behind the walls force Arif to confront a buried family secret he ran away from years ago.

---

## Key Features

* **Retro PS2 Low-Poly Aesthetic:** Crisp, nostalgic 3D visuals with low-resolution textures, moody atmospheric fog, and claustrophobic lighting inspired by classic early-2000s survival horror.
* **7-Day Psychological Progression:** Experience escalating environmental storytelling—from mundane household chores to disturbing auditory hallucinations, distorted rooms, and creeping paranoia.
* **Branching Prologue & Multiple Endings:**
  * Your initial decision in Jakarta alters the weather, atmosphere, and availability of early clues upon arriving in Madiun.
  * Uncover hidden documents, make crucial phone calls, and collect key memorabilia to unlock **3 distinct endings** (*Bad Ending*, *Half-Bad Ending*, and *True Ending*).
* **Authentic 2003 Indonesian Setting:** Detailed environments spanning a cramped Jakarta office, urban alleyways, a boarding room (*kontrakan*), a rural village cemetery, and a traditional Javanese house.

---

##  Game Progression & Level Flow

1. **Prologue (Jakarta, 2003):** Late-night office shift, City streets Arif's boarding room (*Kontrakan*).
2. **Arrival & Mourning (Madiun):** Ancestral home Village cemetery (*TPU*)  Walking back home at dusk.
3. **The 7-Day Cycle:**
   * **Day 1:** Unlocking the backyard shack & discovering the broken *pasung*.
   * **Day 2–3:** Household chores, muddy footprints, and hidden drawers behind the wardrobe.
   * **Day 4–5:** Uncovering medical records, childhood trauma, and physical apparitions.
   * **Day 6–7:** Exploring the attic, reading the hidden diary, and confronting the secret room behind the bedroom wall.

---

##  Tech Stack & Tools

* **Game Engine:** Unity
* **Level Design & Blockout:** Unity ProBuilder
* **3D Modeling & Texturing:** Blender
* **Audio:**  audacity

---

##  Repository Structure

```text
├── Assets/
│   ├── Scenes/          # Prologue, City, Cemetery, and Main House (Day 1-7)
│   ├── Scripts/         # Interaction, DayManager, Sanity, and EndingTracker
│   ├── Models/          # Low-poly environment & prop assets
│   ├── Textures/        # 256x256 / 512x512 retro textures
│   └── Audio/           # Ambience, SFX triggers, and voice/phone cues
├── Docs/                # Level blueprints, floor plans, and narrative flowcharts
└── README.md
