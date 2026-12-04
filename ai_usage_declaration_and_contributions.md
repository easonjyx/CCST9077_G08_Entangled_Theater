# Artificial Intelligence (AI) Usage Declaration

**Course:** CCST 9077 — The Quantum Revolution: From Secret Codes to Black Holes  
**Project Title:** *The Entangled Theater* — Physical Tarot Deck & Interactive Web Companion Simulator  
**Group & Members:**  
Group 8  
Jin Yixuan 3036662268  
Yin Zihang 3036697823  
Zhang Jingtian 3036743000  

In accordance with the course policies on AI usage and academic integrity, we detail below which parts of the final work were created originally by group members and which parts were generated or assisted by AI tools. Complete, unedited original AI chat logs from all members have been submitted alongside this work.

---

## 1. AI Tools Used

1. **Antigravity (powered by Google Gemini):** Used by Yin Zihang, building upon the initial web version completed by teammates, to develop, debug, modify, and refactor the single-file interactive web companion (`the_entangled_theater_v2.4.html`), translate our Chinese prologue copy into English, and rewrite the interface explanatory text for each act according to our requirements.
2. **DeepSeek Harness:** Used by Zhang Jingtian to derive card art design requirements and AI image-generation prompts from the collaboratively designed card logic, as well as to assist with PDF formatting and layout.
3. **OpenArt (powered by GPT-6 Luna):** Used by Zhang Jingtian to generate the base artwork for the cards using prompts discussed with DeepSeek Harness, followed by adjustments to the original color schemes and pattern details. *Note: This AI platform does not provide a one-click chat export feature; the main conversation contents will be submitted as screenshots.*
4. **Google Gemini:** Used by Jin Yixuan during the early stage of the project. Building upon the "Entangled Theater" story setting, core CHSH Bell inequality game rules, and quantum-mechanism card framework, this tool assisted in generating the early interactive web prototype (`the_entangled_theater_v0.0.html`) and the initial A4 printable cut-out physical card PDF (`entangled_theater_cards_v0.pdf`), laying the prototype foundation for subsequent web expansion and copperplate engraving card art design by teammates.
5. **Antigravity (powered by Google Gemini):** Used by Jin Yixuan during the late-stage review, cross-media alignment, and final integration phase (starting from the `v1.1` webpage, `v1` physical card PDF, and `v1.0` demo video, and advancing to the final release based on teammates' iterated `v2.3` webpage and `v2` copperplate engraving cards). Specifically used to:
   - Upgrade the final single-file webpage `the_entangled_theater_v2.4.html` based on a personal scientific review checklist (unifying Act IV's name as *Tarot Table Resonator*, adding real-time CHSH value $S$ and statistical significance indicators in Act II, adding a disclaimer for the 10-round $52.6\%$ accidental violation rate in Act IV, unifying the global Sun/Moon amber-gold and crimson light-path color scheme, upgrading Act III's independent $0^\circ$/$45^\circ$ counters and 50-point blind-guess bar, and completing the layperson-friendly art and film guide in the playbill).
   - Reconstruct the final physical card deck `entangled_theater_cards_v3.pdf` while preserving teammates' 14 original copperplate illustrations (rebuilding the 12-o'clock $0^\circ$ clockwise vector Fate Wheel and distinguishing $\cos^2(\Delta\theta)$ from $\sin^2(\Delta\theta)$, adding translucent text backplates to all cards, distinguishing green/red question-type top bars and `Q1`/`Q2` labels for `R-01`–`R-04` with added $0^\circ$ polarization axis arrows, horizontally mirroring to correct the mirror tilt angles on `R-03`/`R-04`, drawing dedicated gold emblems for `E-01`–`E-06`, adding a $2.4\text{ mm}$ bleed margin to card backs, and adding 4 tabletop aid cards `A-01`–`A-04`).
   - Write a headless browser live-recording and video-compositing pipeline to produce 1080p bilingual Chinese/English demo videos (`Entangled_Theater_v2.0.mp4` through `v3.1.mp4` and `Entangled_Theater_v3.1_EN.mp4`).
   - Assist in generating version update logs for the webpage/cards/videos, the project `README.md`, and unedited raw conversation exports.
6. **Microsoft Edge TTS (Neural Text-to-Speech, invoked via `edge-tts`):** Used by Jin Yixuan when building the demo videos, calling the `zh-CN-XiaoxiaoNeural` (Chinese version `v3.1`) and `en-US-AriaNeural` (English version `v3.1_EN`) models to synthesize bilingual narration audio tracks from personally verified and proofread scripts (background ambient sound effects were procedurally synthesized via a Python audio script).

---

## 2. Breakdown of Human Original Work vs. AI-Assisted/Generated Work

### 1. Overall Project Concept, Physical Cards, and Pedagogical Design (`entangled_theater_cards_v3.pdf`)

- **Human Original Work:**  
  The overall world-building and theatrical metaphor of *The Entangled Theater* CHSH quantum game, the rule mechanics of the 44 physical Tarot cards, the mapping to the course's five core themes and film/art references (such as *The Prestige*, Dalí's melting clocks, *The Double Life of Véronique*, E91 eavesdropping, etc.), physical tabletop playtesting and revisions, as well as the documentation of each member's division of labor.

- **AI-Generated/Assisted Work:**  
  The PDF template for the physical cards was generated by AI, and the artistic elements were created through a combination of human design and AI illustration. Aside from the AI-generated imagery, the design concepts, layout, and color schemes were all completed manually by group members. After completing the web design, we integrated the webpage and card PDF files and sent them to AI for debugging potential issues and errors, and drafted a special disclaimer for this system as a pedagogical tool to ensure operational rigor.

---

## 3. List of Attached Complete AI Chat Logs

As required by the course, all original, unedited AI conversation logs have been packaged in the submission folder.

---

## Project Contribution Statement

- **Jin Yixuan (3036662268):** In *The Entangled Theater* project, I was primarily responsible for overall project coordination, schedule management, cross-media alignment, and quality control. During the initiation phase, I established the "Entangled Theater" story setting and the overarching framework translating core CHSH / Bell inequality rules into a science-communication work for non-specialist audiences, and coordinated the synergistic development and visual style unification across three media: the interactive web game, the printable physical Tarot deck, and the project demo video. Throughout development and iteration, I led multiple rounds of review and optimization decisions for the webpage (up to `v2.4`), physical cards (up to `v3`), and demo videos (up to `v3.1` bilingual editions). On the user-experience side, I drove bilingual switching, manual page-turning opening animations, visual integration between card faces and web controls, and the restructuring of the bilingual demo videos into a "gameplay experience first, scientific proof second" narrative. On the scientific rigor and detail-consistency side, I coordinated verification and fixes for key issues including the $\cos^2(\Delta\theta)$ vs. $\sin^2(\Delta\theta)$ scale contradiction on the Fate Wheel, $0^\circ$ coordinate alignment, `R-03`/`R-04` mirror tilt angles, Act III independent counters and blind-guess interaction, statistical rigor disclaimers and CHSH parameter $S$ display, global "Sun/Moon" light-path color unification, and layperson-accessible film and art background notes. In the final stage, I unified naming conventions and version update logs (*Update Records*) across all three media, and coordinated the preparation of course-compliance deliverables including the `README`, AI Usage Declaration, and complete chat logs, ensuring a high-quality, error-free, and on-time delivery.
- **Yin Zihang (3036697823):** Led the transformation and optimization of the demo webpage based on the initial version, wrote narration copy, and provided core diagram designs to make the CHSH quantum game intuitive and accessible for audiences with zero background. Completed multiple rounds of testing, physics verification, and interface streamlining to keep the web experience consistent with the card design.
- **Zhang Jingtian (3036743000):** Designed the card categories and art direction based on group discussions. Following the team's story setting for the pedagogical tool, used AI to design Gothic theater-style card faces to make the cards distinctive and visually engaging. Used AI-generated transparent-background assets to manually lay out and assemble the PDF.
