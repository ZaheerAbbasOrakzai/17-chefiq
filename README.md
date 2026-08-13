# ChefIQ — AI Culinary Intelligence & Precision Meal Planning

![ChefIQ](thumbnail.jpg)

> A single-agent AI chef persona that generates 3 restaurant-quality recipe suggestions from your available ingredients — with step-by-step technique, macronutrient breakdown, wine pairing, and a Michelin-trained chef's tip per dish.

---

## Problem Statement

Meal planning apps give you recipes. They don't give you technique. Home cooks open the fridge, see a salmon fillet and some capers, Google "salmon recipe," and get a generic result that ignores what they actually have, how much time they have, and how to execute the dish properly.

## Solution

ChefIQ adopts the persona of **Chef Isabelle Moreau**, a Michelin-starred chef with 20 years of fine dining experience. Given your pantry and constraints, she proposes 3 recipes at varying difficulty levels with precise ingredient amounts, technique highlights (emulsification, deglazing, etc.), macros, wine pairings, and a chef's tip that elevates the dish.

---

## Architecture

```mermaid
graph LR
    A[Ingredients + Constraints] --> B[Chef Isabelle Moreau Persona]
    B --> C[GPT-4o-mini: temperature 0.5]
    C --> D[Structured JSON Response]
    D --> E[3 Recipes with varying difficulty]
    E --> F[CLI Display: ingredients / instructions / macros / pairing / tip]
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| LLM | GPT-4o-mini (temperature 0.5) |
| Output | Structured JSON with schema enforcement |
| Framework | LangChain (messages interface) |
| Language | Python 3.11+ |

---

## Features

- **Chef Persona** — Michelin-starred Chef Isabelle Moreau with 20 years of fine dining experience
- **3 Recipes at Varying Difficulty** — Easy / Medium / Hard
- **Technique Highlights** — identifies the key cooking technique per dish (emulsification, deglazing, confit, etc.)
- **Precise Ingredient Amounts** — not "some olive oil" but "2 tbsp extra-virgin olive oil, divided"
- **Macronutrient Breakdown** — calories, protein, carbs, fat per serving
- **Wine Pairing** — optional sommelier-style pairing per recipe
- **Chef's Tip** — a technique insight that bridges restaurant technique and home kitchen reality
- **Dietary & Time Constraints** — `--diet` and `--time` flags respected

---

## Installation

```bash
git clone https://github.com/your-username/17-chefiq
cd 17-chefiq
pip install -r requirements.txt
cp .env.example .env
# Add your OPENAI_API_KEY to .env
```

---

## Configuration

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | ✅ | OpenAI API key |

---

## Usage

```bash
# Default pantry (salmon, capers, crème fraîche, dill, lemon, baby potatoes)
python agent.py

# Custom ingredients
python agent.py --ingredients "eggplant, tahini, pomegranate molasses, sumac, flatbread"

# With dietary restriction and time limit
python agent.py --ingredients "tofu, miso, bok choy, sesame oil, ginger" --diet vegan --time 25

# More servings
python agent.py --ingredients "chicken thighs, preserved lemon, olives, saffron" --servings 6
```

---

## Example Output (excerpt)

```
🍽️  Crispy Salmon with Saffron Velouté & Herb Salad (French)
⏱️  Prep: 10 minutes | Cook: 15 minutes | Difficulty: Medium
👥 Serves: 2

📝 Ingredients:
  • Wild-caught salmon fillet, 180g, skin-on
  • Capers, 1 tbsp, rinsed and roughly chopped
  • Crème fraîche, 3 tbsp, room temperature
  • Dill, 2 tbsp, finely chopped
  • Lemon, 1, zested and juiced
  • Baby potatoes, 200g, halved and blanched

🔧 Technique: Pan-searing with basting

👨‍🍳 Instructions:
  1. Pat salmon dry — moisture is the enemy of a crispy crust. Season skin only with fleur de sel 5 minutes before cooking.
  2. ...

🥗 Nutrition: 480 cal | Protein: 42g | Carbs: 10g | Fat: 31g

🍷 Wine pairing: Burgundy Chardonnay (Meursault) or unoaked Chablis Premier Cru

💡 Chef Isabelle's tip: Press the salmon gently against the pan for the first 30 seconds to prevent the skin from curling. Once it releases naturally, the crust is forming.
```

---

## Limitations

- LLM knowledge cutoff applies (no real-time ingredient pricing or seasonal availability)
- Nutritional values are estimates, not lab-certified
- No substitution suggestions for missing pantry items (roadmap)

---

## Roadmap

- [ ] Ingredient substitution suggestions for missing items
- [ ] Pantry management (persistent ingredient tracking)
- [ ] Grocery list generation from selected recipe
- [ ] Seasonal and regional ingredient awareness

---

## License

MIT License — see [LICENSE](LICENSE)
