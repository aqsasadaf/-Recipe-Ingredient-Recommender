# 🍽️ Recipe Ingredient Recommender

Given ingredients you have at home, find the best matching 
recipes from a database of 20,000+ real recipes.

## The Problem
You open your fridge, see tomato, beef, onion, and salt — 
what can you cook? Instead of searching recipe websites, 
this tool matches your ingredients against 20,000+ recipes 
and ranks them by how many ingredients you already have.

## Dataset
- Source: Epicurious Recipes (Kaggle)
- Size: 20,130 recipes
- Features: title, ingredients, directions, rating, 
  calories, fat, protein, sodium

## How It Works
1. Clean messy ingredient text (remove measurements, 
   quantities, cooking instructions)
2. User provides available ingredients
3. System checks each recipe for matching ingredients
4. Recipes ranked by match percentage
5. Results show what you have and what you need to buy

## Features
- Substring matching: "chicken" matches "chicken broth"
- Plural handling: "tomatoes" matches "tomato"
- Missing ingredient display for each recipe
- Filter by minimum ingredients and rating
- Calorie and rating display

## Example Output
🍽️ Recipe: Picadillo
⭐ Rating: 3.125 | 🔥 Calories: 462.0
✅ You have: tomato, beef, onion, salt (4/9 = 44%)
❌ You need: olive oil, garlic, cumin, pepper, green olives

## Skills Demonstrated
- Text processing / NLP basics (regex, string cleaning)
- Building a recommendation system from scratch
- Working with JSON data
- Data cleaning and handling messy real-world text
- Function design with multiple return values

## Tools
Python, pandas, regex (re), JSON

## How to Run
1. Download the notebook
2. Open in Jupyter or Kaggle
3. Modify `my_ingredients` list with your ingredients
4. Run all cells
