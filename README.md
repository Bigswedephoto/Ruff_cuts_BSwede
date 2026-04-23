# Ruff Cuts Brand Engine

A structured, platform-independent brand infrastructure designed for **Ruff Cuts Mobile Grooming**. This system provides a "Source of Truth" for AI agents, allowing for the autonomous generation of marketing content, visual style guides, and client communications that maintain a consistent, low-stress brand voice.

## 📁 System Architecture

The system is organized into a modular directory structure:

* **/brand-dna**: The core identity, color palettes, and "Dana Voice" guidelines.
* **/content-engine**: Categorized Instagram captions and professional email templates.
* **/visual-guides**: Blueprints for photography, iconography, and lookbook layouts.
* **/archive-system**: Strategy for managing data and "before & after" assets.

## 🛠 Required Markdown Files

To initialize the system, ensure the following files are present in your workspace:

1.  **`ruff_cuts_DNA.md`**: The brand's foundational philosophy ("Patience over Speed") and visual anchors.
2.  **`marketing_templates.md`**: A library of 10 Instagram captions and 3 email templates, scrubbed of geographic markers.
3.  **`lookbook_specs.md`**: Technical specifications for building a professional lookbook in Google Slides.
4.  **`ruff_cuts_AGENT_PROMPT.txt`**: A distilled system prompt to ground local LLMs (Ollama, Claude, etc.) in the brand identity.

## 🚀 How to Run the System

### 1. Initialize the Knowledge Base
Point your AI agent (Claude Code, Antigravity, or local LLM) to the `/brand-dna/ruff_cuts_DNA.md` file. This ensures the AI understands the "Patience over Speed" philosophy before generating any content.

### 2. Generate Social Media Content
Use the following prompt format with your local LLM:
> *"Using the 'Real Outcome' pillar in `marketing_templates.md` and the 'Dana Voice' in `ruff_cuts_DNA.md`, write a post about a [Breed] who was nervous about the dryer but eventually settled."*

### 3. Build the Lookbook
1. Open **Google Slides**.
2. Go to **File > Page Setup > Custom** and set dimensions to **16:9**.
3. Use the **`lookbook_specs.md`** file to guide your layout choices, ensuring you follow the "Ghosting" logo rule and "Spacious" visual anchors.

### 4. Execute Client Communications
When a groom is finished, use the templates in **`marketing_templates.md`**. 
* Use **Template 1** for standard check-ins.
* Use **Template 2** for sessions where the dog was significantly stressed, ensuring the tone remains transparent and honest.

## 🧠 Technical Implementation (Claude Code / Agents)
If you are using **Claude Code** or a similar agentic IDE, you can automate the maintenance of this system:
* **To update the brand:** *"Update `ruff_cuts_DNA.md` to include [New Rule] and update all templates to reflect this."*
* **To batch content:** *"Generate a month of 'Logistics' posts based on the existing templates, ensuring a low-friction CTA in every post."*

---
**Core Brand Principle:** *Patience over Speed. We document the nervous system, not just the fur.*
