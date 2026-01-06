# Enchanted Odyssey — Paragon Spells System

This branch (`paragonspells`) focuses on implementing a Paragon-inspired spell and ability system in **Unreal Engine** for the game *Enchanted Odyssey*.

The goal of this system is to create modular, reusable abilities similar to Paragon-style heroes, using Blueprints, animations, VFX, and gameplay logic that can be expanded as the project grows.

---

## 🎮 Project Overview

**Enchanted Odyssey** is a fantasy action game prototype developed in Unreal Engine.  
This branch is dedicated specifically to **character abilities and spells**, separate from core gameplay and level development.

The system is designed to support:
- Multiple hero characters
- Unique spell kits per character
- Scalable spell logic for future expansion

---

## ✨ Paragon-Style Ability System

Inspired by Paragon-era gameplay systems, each spell is designed with the following components:

- **Input-driven activation**
- **Animation playback**
- **Visual effects (Niagara / particle systems)**
- **Gameplay logic (damage, movement, status effects)**
- **Cooldowns and modular reuse**

Each ability is built using **Blueprints** to allow rapid iteration and clear visual logic.

---

## 🧩 System Structure

Abilities are structured to be:
- **Modular** – easy to reuse across characters
- **Expandable** – new spells can be added without rewriting core logic
- **Cleanly separated** – spell logic is isolated from unrelated systems

Typical elements include:
- Spell Blueprints
- Character Blueprint hooks
- Animation Montages
- VFX assets
- Event-driven logic

---

## 🛠️ Tools & Technologies

- **Unreal Engine**
- **Blueprint Visual Scripting**
- **Niagara VFX**
- **Animation Montages**
- **Git & GitHub (branch-based workflow)**

Generated Unreal Engine folders such as `DerivedDataCache`, `Intermediate`, and `Saved` are intentionally excluded from version control.

---

## 🌱 Branch Purpose

This branch exists to:
- Experiment safely with ability systems
- Develop and test Paragon-style spell mechanics
- Keep spell development isolated from `main` until stable

Once complete, this work can be merged back into `main`.

---

## 📌 Status

🚧 **In Progress**  
Additional spells, characters, and refinements will be added as development continues.

---

## 👤 Author

**Benjamin Farmer**  
Game Programming & Development  
Southern New Hampshire University
