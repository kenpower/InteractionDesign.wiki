# Lab: Cognitive Load & Information Design in Console Displays
 
## Module: HCI / Interaction Design
 
**Duration:** 2 hours
**Tools:** C++ compiler (g++ or Visual Studio), terminal/console
**Prerequisites:** Basic C++ (variables, arrays, `cout`, `setw`, loops, functions)
 
---
 
## Learning Outcomes
 
By the end of this lab you will be able to:
 
1. Identify information overload and poor layout in a text-based interface using HCI principles (Miller's Law, chunking, Gestalt proximity, visual hierarchy).
2. Critique a user interface against established usability heuristics (Nielsen #8: Aesthetic and minimalist design).
3. Redesign a console display by applying chunking, alignment, grouping, and progressive disclosure.
4. Conduct a simple peer usability test and interpret the results.
 
---
 
## Background Reading (10 minutes)
 
Before you begin, make sure you understand these concepts. Your lecture notes cover them in detail — here is a brief refresher.
 
**Miller's Law (7 ± 2):** Working memory can hold roughly 5–9 items at once. When a display presents more than this without structure, users struggle to find what they need.
 
**Chunking:** Grouping related items together so they are perceived as a single unit. A phone number written as `087 123 4567` is three chunks; written as `0871234567` it is ten items competing for attention.
 
**Gestalt Principle of Proximity:** Items placed close together are perceived as belonging together. Whitespace between groups creates implicit boundaries without needing borders or labels.
 
**Visual Hierarchy:** The order in which the eye is drawn to elements. In a console display, hierarchy is created through positioning (top = most important), whitespace, alignment, separators, and capitalisation.
 
**Progressive Disclosure:** Show only what is needed at the current moment. Detail is available on demand rather than dumped all at once.
 
**Nielsen's Heuristic #8 — Aesthetic and Minimalist Design:** Every extra unit of information competes with the relevant information and reduces its relative visibility.
 
---
 
## Part 1: The Messy Dashboard (30 minutes)
 
### The Scenario
 
You are working on a top-down survival game. During development, a programmer threw together a debug dashboard to display the game state each frame. It works — every value is correct — but it is painful to read. Your job is to identify what is wrong and fix it.
 
### Step 1 — Get the Code Running
 
Create a new file called `messy_dashboard.cpp` and paste the following code. Compile and run it.
 
```cpp
#include <iostream>
#include <string>
using namespace std;
 
int main() {
    // --- Game State (do not change these values) ---
    string playerName = "Skylar";
    int health = 73;
    int maxHealth = 100;
    int mana = 22;
    int maxMana = 50;
    int stamina = 88;
    int maxStamina = 100;
    int level = 14;
    int xp = 4832;
    int xpToNext = 6000;
    int gold = 587;
    int arrows = 23;
    int potions = 5;
    int keys = 2;
    float posX = 134.7f;
    float posY = 87.2f;
    string currentZone = "Darkhollow Caverns";
    string weather = "Rain";
    int temperature = 8;
    int enemies = 4;
    int allies = 1;
    string questName = "The Lost Amulet";
    string questObjective = "Find the amulet in the northern chamber";
    int questProgress = 3;
    int questTotal = 5;
    int fps = 62;
    int ping = 34;
    int memoryMB = 487;
    string difficulty = "Hard";
    int playTimeMinutes = 187;
    int deaths = 12;
    int kills = 241;
    int damageDealt = 18432;
    int damageTaken = 9210;
    string weapon = "Elven Longbow";
    int weaponDamage = 42;
    string armour = "Chainmail";
    int armourDefence = 18;
 
    // --- The Messy Dashboard ---
    cout << "player:" << playerName << " hp:" << health << "/" << maxHealth
         << " mana:" << mana << "/" << maxMana << " stam:" << stamina << "/"
         << maxStamina << " LVL " << level << " xp:" << xp << "/" << xpToNext
         << " gold:" << gold << " arrows:" << arrows << " potions:" << potions
         << " keys:" << keys << endl;
    cout << "pos:(" << posX << "," << posY << ") zone:" << currentZone
         << " weather:" << weather << " temp:" << temperature << "C"
         << " enemies:" << enemies << " allies:" << allies << endl;
    cout << "QUEST: " << questName << " -- " << questObjective << " ("
         << questProgress << "/" << questTotal << ")" << endl;
    cout << "fps=" << fps << " ping=" << ping << "ms mem=" << memoryMB
         << "MB difficulty:" << difficulty << " playtime:"
         << playTimeMinutes << "min deaths:" << deaths << " kills:" << kills
         << " dmgout:" << damageDealt << " dmgin:" << damageTaken << endl;
    cout << "weapon:" << weapon << "(dmg:" << weaponDamage << ") armour:"
         << armour << "(def:" << armourDefence << ")" << endl;
 
    return 0;
}
```
 
### Step 2 — Record Your First Impressions
 
Without changing anything, look at the output and try to answer these questions **as fast as you can**. Time yourself or ask a classmate to time you.
 
1. How much mana does the player have left?
2. What is the current quest objective?
3. What is the player's armour defence value?
4. How many enemies are nearby?
5. What is the current FPS?
 
Write down how long it took you and how many times you had to re-scan the output. You will compare this with your redesigned version later.
 
### Step 3 — Critique the Dashboard
 
In your own words, list **at least 6 specific problems** with this dashboard. For each problem, name the HCI principle it violates. Use this table format in your lab report:
 
| # | Problem | HCI Principle Violated |
|---|---------|----------------------|
| 1 | Everything is on a few long lines with no grouping | Gestalt proximity, chunking |
| 2 | ... | ... |
 
Here are some prompts to guide your thinking (you are not limited to these):
 
- How many distinct pieces of information are shown? Count them.
- Are related items grouped together?
- Is there any visual hierarchy — can you tell what is most vs. least important?
- Is all of this information equally urgent during gameplay?
- Are labels clear and consistent?
- Is alignment used to aid scanning?
 
---
 
## Part 2: Redesign (40 minutes)
 
### Step 4 — Plan Your Redesign on Paper First
 
Before writing code, sketch your improved dashboard on paper or in a text file. Decide:
 
1. **What groups exist?** (e.g., "player vitals", "inventory", "quest", "world", "performance", "combat stats", "equipment"). Give each group a name.
2. **What is the priority order?** During active gameplay, what does the player need to see at a glance vs. what is secondary or debug-only?
3. **What could be hidden by default?** Consider progressive disclosure — perhaps detailed combat stats or system performance are shown only on demand.
4. **How will you create visual hierarchy?** Consider: section headers, blank lines between groups, consistent alignment with `setw()`, separator lines (`---` or `===`), capitalisation for headings.
 
Write a brief justification (2–3 sentences) for each design decision you make. You will include these in your report.
 
### Step 5 — Implement Your Redesign
 
Create a new file called `clean_dashboard.cpp`. Use the **same game state variables** — do not change any values. Change only how the information is displayed.
 
You may use any of these C++ formatting tools:
 
```cpp
#include <iostream>
#include <iomanip>   // for setw(), left, right, setfill()
#include <string>
using namespace std;
 
// Useful formatting examples:
cout << setw(20) << left << "Health:" << health << "/" << maxHealth << endl;
cout << string(40, '-') << endl;   // prints a line of 40 dashes
cout << setfill('.') << setw(20) << left << "Gold" << gold << endl;
```
 
**Requirements for your redesign:**
 
- All original data must still be accessible (but not necessarily all visible by default).
- Related information must be visually grouped.
- There must be a clear visual hierarchy (most important information is prominent).
- Labels must be clear, consistent, and properly aligned.
- You must use at least one instance of progressive disclosure (e.g., "Press D for detailed combat stats").
 
**Bonus challenge:** Implement an interactive version using a loop and `cin` where the user can press keys to show/hide different sections.
 
### Formatting Tips
 
Here are some patterns you might find useful:
 
```cpp
// Section header
void printHeader(const string& title) {
    cout << endl;
    cout << "=== " << title << " ===" << endl;
}
 
// A labelled bar (e.g., for health)
void printBar(const string& label, int current, int max, int barWidth = 20) {
    int filled = (current * barWidth) / max;
    cout << setw(10) << left << label;
    cout << "[";
    for (int i = 0; i < barWidth; i++) {
        cout << (i < filled ? "#" : ".");
    }
    cout << "] " << current << "/" << max << endl;
}
 
// Two-column key-value layout
void printStat(const string& label, const string& value) {
    cout << "  " << setw(18) << left << label << value << endl;
}
```
 
---
 
## Part 3: Peer Usability Test (30 minutes)
 
### Step 6 — Prepare Your Test
 
You will test **both** the original messy dashboard and your redesign with a classmate. Prepare the following:
 
1. **Five lookup tasks** — write 5 questions that require finding a specific value in the dashboard. Use the same 5 questions from Step 2 so you can compare directly.
2. **A recording sheet** — create a simple table to record:
   - Which version was shown (messy or clean)
   - Time to answer each question (in seconds)
   - Whether the answer was correct
   - Any comments the tester makes
 
### Step 7 — Run the Test
 
Pair up with a classmate. You will each test the other's redesign.
 
**Protocol:**
 
1. Show your partner the **messy** dashboard output first. Ask them the 5 questions one at a time. Record time and correctness for each.
2. Clear the screen. Show your partner **your redesigned** dashboard. Ask the same 5 questions. Record time and correctness.
3. After both rounds, ask your partner: *"Which version did you prefer and why?"* Write down their answer.
4. Swap roles — now you are the tester for their redesign.
 
**Important:** Do not explain your redesign before the test. Let the layout speak for itself — that is the point.
 
### Step 8 — Analyse Your Results
 
In your lab report, include:
 
1. A table comparing average lookup time and error count for the messy vs. clean version.
2. A brief analysis (4–6 sentences): Did your redesign improve performance? Which questions showed the biggest improvement and why? Did your tester's qualitative feedback align with the quantitative data?
3. One thing you would change about your redesign based on the test results.
 
---
 
## Deliverables
 
Submit the following:
 
1. **`messy_dashboard.cpp`** — the original code, unmodified.
2. **`clean_dashboard.cpp`** — your redesigned version.
3. **Lab report** (PDF or Word, max 4 pages) containing:
   - Your critique table from Step 3 (at least 6 problems with HCI principles).
   - Your paper sketch or plan from Step 4 with design justifications.
   - Your peer test results table and analysis from Step 8.
   - A short reflection (3–5 sentences): What is the single most important thing you learned about information design from this lab?
 
---
 
## Marking Rubric
 
| Criterion | Excellent (A) | Good (B) | Adequate (C) | Needs Work (D/F) |
|-----------|--------------|----------|--------------|-------------------|
| **Critique** (20%) | 6+ problems identified with accurate HCI principle mapping | 4–5 problems, mostly correct principles | 3 problems, some vague principle links | Fewer than 3, or no principles cited |
| **Redesign quality** (30%) | Clear grouping, hierarchy, alignment, progressive disclosure; well-formatted code | Good grouping and alignment; minor issues | Some improvement over original; inconsistent formatting | Minimal change from original |
| **Design justification** (15%) | Every decision linked to a specific HCI principle with clear reasoning | Most decisions justified | Some justification but vague | No justification provided |
| **Peer test execution** (15%) | Complete data for both versions; clear protocol followed | Minor gaps in data | Incomplete data or unclear protocol | Test not conducted |
| **Analysis & reflection** (20%) | Insightful comparison; identifies specific improvements; honest reflection on limitations | Reasonable comparison with some insight | Basic comparison; surface-level reflection | No meaningful analysis |
 
---
 
## Further Reading
 
- Norman, D. (2013). *The Design of Everyday Things*, Chapter 1 — The Psychopathology of Everyday Things.
- Nielsen, J. (1994). *10 Usability Heuristics for User Interface Design* — especially #8 (Aesthetic and minimalist design) and #1 (Visibility of system status).
- Few, S. (2006). *Information Dashboard Design* — Chapter 3 on common mistakes in dashboard design.
- Ware, C. (2012). *Information Visualization: Perception for Design* — Chapter 5 on preattentive processing.
 