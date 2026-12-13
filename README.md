# AI-311 – Intro to Logic: Project

**Cairo University – Faculty of Computers and Artificial Intelligence**
**Course:** AI-311 – Intro to Logic (2026–2027)
**Due date:** December 18, 11:59 PM (no late submission)

This project solves two logic puzzles by representing them formally and letting
inference algorithms, not manual reasoning, derive the answers.

| | Puzzle 1 | Puzzle 2 |
|---|---|---|
| **Story** | The Cake Thief on Knights and Knaves Island | The Mahmoud Cousins at the Faculty |
| **Logic type** | Propositional Logic | First-Order Logic (FOL) |
| **Knowledge base file** | `prop.txt` (CNF, one clause per line) | `fol.txt` (FOL statements, no CNF) |
| **Inference** | Model Checking + Resolution Refutation | FOL inference (unification + derivation of new facts) |

---

## Repository Structure

```
.
├── README.md
├── prop.txt                  # Puzzle 1 knowledge base (facts, rules, CNF clauses)
├── fol.txt                   # Puzzle 2 knowledge base (facts and rules in FOL)
├── puzzle1.ipynb             # Puzzle 1: KB loading, inference, answers
└── 20242045_20242255_20242305_20242394_ID5_GroupNumber.ipynb   # Final merged notebook for submission
```

> The final notebook must be named `20242045_20242255_20242305_20242394_ID5_GroupNumber.ipynb`
> using the five members' real IDs and the group number.

---

## Puzzle 1 – Propositional Logic

### Story
Every inhabitant of the island is a **Knight** (always tells the truth) or a
**Knave** (always lies). Exactly one of five inhabitants (Omar, Salma, Youssef,
Laila, Nour) ate the cake, and that person is a Knave. Each inhabitant made one statement.

### Representation
Ten propositional variables, for x in {O, S, Y, L, N}:

- `K_x`: inhabitant x is a Knight (`~K_x` means x is a Knave)
- `C_x`: inhabitant x ate the cake

**Facts** (the five statements, F1–F5) and **Rules** (R1–R4) are listed
separately in `prop.txt` and in the code (`FACTS` and `RULES` dictionaries).

| ID | Type | Description |
|---|---|---|
| F1–F5 | Fact | The statements made by Omar, Salma, Youssef, Laila, Nour |
| R1 | Rule | Each inhabitant is a Knight or a Knave, not both (implicit in `K_x` / `~K_x`) |
| R2 | Rule | Exactly one inhabitant ate the cake |
| R3 | Rule | The cake eater is a Knave |
| R4 | Rule | A Knight's statement is true; a Knave's statement is false (`K_x ↔ S_x`) |

The knowledge base is converted to **CNF**: 29 clauses over 10 variables, stored
in `prop.txt` under `Final CNF Clauses:` and loaded into Python as a list of lists.

### Inference
1. **Model Checking:** enumerates all 2^10 = 1024 assignments and keeps those
   that satisfy every clause. The KB has exactly one model.
2. **Resolution Refutation:** proves `KB ⊨ q` by adding `¬q` and deriving the
   empty clause (with tautology removal and subsumption).
3. Both methods are compared on five queries and agree on all of them.

### Results

| Question | Answer |
|---|---|
| Who ate the cake? | **Youssef** |
| Is Omar telling the truth? | **No** (Omar is a Knave) |
| Is Laila a Knight? | **Yes** |
| Who are the Knaves? | **Omar and Youssef** |

---

## Puzzle 2 – First-Order Logic

### Story
The Mahmoud family, a robotics club with two projects (Chatbot and Drone), and
course registration for AI311.

### Representation
The knowledge base covers three parts, all written in FOL in `fol.txt`
(facts and rules clearly marked, no CNF conversion):

1. **Family rules:** `Father`, `Brother` (symmetric), and the paternal-uncle rule
   `Brother(x,y) ∧ Father(y,z) → PaternalUncle(x,z)`.
2. **Robotics club rules:** membership, projects, `Chatbot → Python`,
   `Drone → C++`, and `PaternalUncle(x,y) ∧ Member(y) → Sponsor(x)`.
3. **Registration rules:** prerequisites, passed courses, inheritance of
   prerequisites, eligibility to register for AI311, and academic advising.

### Inference
FOL inference using variables, substitutions and unification to derive new facts
from the facts and rules.

### Expected results
These follow from the puzzle statement and should be confirmed by the FOL engine's output:

| Question | Expected answer |
|---|---|
| Who are the sponsors of the club? | Hassan and Karim |
| Who knows Python? | Sara |
| Which students can register for AI311? | Ali |
| Is Ali eligible for academic advising? | Yes |

---

## How to Run

**Requirements:** Python 3 and Jupyter. No external logic libraries are used
(only the standard library, e.g. `itertools`, `pathlib`), as required by the assignment.

```bash
# 1. Clone the repository (members only)
git clone https://github.com/yasminsherif200/AI-311-Intro-to-Logic-Project.git
cd AI-311-Intro-to-Logic-Project

# 2. Open the notebook
jupyter notebook puzzle1.ipynb
```

Make sure `prop.txt` (and `fol.txt` for Puzzle 2) are in the **same folder** as the
notebook, then run **Kernel → Restart & Run All**. All answers appear in the cell outputs.

---

## Team and Task Distribution

| Member | Name | Responsibility |
|---|---|---|
| 1 | _(Ashraf Abd El-azeem / 20242045)_ | Puzzle 1: inference (Model Checking, Resolution), answering the four questions, testing |
| 2 | _(Mazen Soudy / 20242255)_ | Puzzle 1: propositional modeling, CNF conversion, `prop.txt`, KB in Python |
| 3 | _(Mahmoud Ebrahim / 20242305)_ | Puzzle 2: Family and Robotics Club KB in FOL |
| 4 | _(Menna Mahmoud / ID)_ | Puzzle 2: FOL inference engine, integration, final notebook |
| 5 | _(Yasmeen Sherif / 20242394)_ | Puzzle 2: Registration KB in FOL |


---

## Delivery Checklist

- [ ] Final notebook named `20242045_20242255_20242305_20242394_ID5_GroupNumber.ipynb`
- [ ] `prop.txt` and `fol.txt` included in the submission folder
- [ ] Logic type stated and all KB rules listed
- [ ] Facts and rules clearly identified in both text files and in the code
- [ ] All answers shown in cell outputs after a full run
- [ ] Every member understands all of the code
- [ ] Submitted on the platform before **Dec 18, 11:59 PM** (not by e-mail)

## Academic Integrity

This is a group assignment. Do **not** share the code outside the team.
Cheating (giving or taking code, including from the Internet) results in a zero grade.
Keep this repository **private** and add only the five team members as collaborators.
