# Claude Code Instructions: Initialize "Ruff Cuts" Brand Engine

## Mission Overview
Execute the following tasks to build out the autonomous brand infrastructure for **Ruff Cuts Mobile Grooming**. This setup is designed to create a "source of truth" that local LLMs and agentic workflows can reference to maintain brand consistency.

---

## 1. Directory Structure Setup
Create the following folder hierarchy to organize the brand ecosystem:
- `/ruff-cuts-marketing`
    - `/brand-dna` (Identity and voice documentation)
    - `/content-engine` (Social media and email templates)
    - `/visual-guides` (Lookbook prompts and layout specs)
    - `/archive-system` (Data management and cataloging instructions)

---

## 2. File Generation: Brand DNA
Create a file at `/brand-dna/ruff_cuts_DNA.md`. Populate it with the established brand standards:
- **Philosophy:** "Patience over Speed."
- **Color Palette:** Patience Sage (#8A9A5B), Quiet Slate (#4A5D66), Van Steam (#E8EEF1), Cedar Bark (#9B7653).
- **"Dana Voice" Profile:** Observational, warm, professional, and honest. Focus on dog nervous system states over generic "cuteness."

---

## 3. File Generation: Content Engine
Create a file at `/content-engine/marketing_templates.md`.
- **Instagram Library:** Categorize the 10 provided captions into pillars: *Process/Low-Stress*, *Real Outcome*, *Logistics*, and *Trust*.
- **Email Suite:** Include the *Post-Groom Thank You*, *Apology/Recovery*, and *Detailed Booking Confirmation* templates.
- **Strict Constraint:** Ensure all text is **geographic-neutral**. Remove all mentions of specific cities, states, or neighborhoods.

---

## 4. File Generation: Visual Guidelines
Create a file at `/visual-guides/lookbook_specs.md`.
- **Visual Anchors:** Detail the 5 anchors: *Steady, Diffused, Unfiltered, Tactile, and Spacious*.
- **Layout Blueprints:** Outline the "Customer Spotlight" and "The First Five Minutes" spread designs.
- **Design Rules:** Include the "Ghosting" logo rule (60-80% opacity) and "Gentle Line" iconography style (open paths, rounded terminals).

---

## 5. System Prompt Construction
Create a file at `ruff_cuts_AGENT_PROMPT.txt`. This file must contain a distilled **System Identity** for future AI sessions. 
- **Identity:** Lead Brand Strategist for Ruff Cuts.
- **Guiding Principle:** Patience over Speed.
- **Voice Constraints:** No hype, no exclamation-heavy "sales" talk, calm tone.
- **Requirement:** Every generated output must end with a low-friction CTA (e.g., "Reply with your dog's name").

---

## 6. Verification & Finalization
- Provide a tree-style summary of the `/ruff-cuts-marketing` directory.
- Confirm that a global search has been performed to ensure **zero** geographic tags remain in the final assets.

---

## Technical Implementation Tips
- **Resource Management:** This task is optimized for high-performance local systems (e.g., M4 with 24GB Unified Memory).
- **Maintenance:** To update the brand later, use the command: `"Update /brand-dna/ruff_cuts_DNA.md to include [New Rule] and propagate that change to the templates."`
- **Tool Compatibility:** Maintain clean Markdown formatting to ensure compatibility with local tools like Ollama or Antigravity.
