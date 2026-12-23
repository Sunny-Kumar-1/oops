# Python OOP & Git Learning Sandbox

Compact practice repository exploring **Python Object-Oriented Programming (OOP)** concepts and basic **Git workflows**.

## Overview

Contains a menu-driven interactive CLI class (`chater` in `oops_proj.py`) demonstrating encapsulation of user state across sign-up, sign-in, posting, and messaging flows, alongside general OOP practice scripts (`oops.py`, `rough.py`).

## Program Flow (`oops_proj.py`)

```text
chater()
 └── menu()
      ├── 1 -> signup()    (stores username & password on instance)
      ├── 2 -> signin()    (verifies credentials, flips loggedin = True)
      ├── 3 -> my_post()   (requires login)
      ├── 4 -> my_msg()    (prompts receiver & message when logged in)
      └── 5 -> exit()
```

> **Note:** In `oops_proj.py`, `counting += 1` inside `__init__` references a local variable instead of the class attribute `chater.counting += 1`, and `self.loggedin` starts as `"false"` (string) rather than boolean `False`. Fixing those is a quick follow-up improvement.

## Repository Structure

```text
oops/
├── oops_proj.py    # Interactive CLI chat menu class (chater)
├── oops.py         # Core OOP practice exercises
├── rough.py        # Scratchpad experiments
├── .gitignore
└── README.md
```

## How to Run

```bash
git clone https://github.com/Sunny-Kumar-1/oops.git
cd oops
python oops_proj.py
```

---
<sub>Built by [Sunny Kumar](https://github.com/Sunny-Kumar-1) · Portfolio: [sunny-kumar-1.github.io](https://sunny-kumar-1.github.io)</sub>
