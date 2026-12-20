<img width="1360" height="768" alt="DEUS EX MACHINA V5 cover" src="assets/covers/DEUS%20EX%20MACHINA%20V5%20cover.png" />


# DEUS EX MACHINA V5

DEUS EX MACHINA (DEM) is a prompt preset for [SillyTavern](https://github.com/SillyTavern/SillyTavern), Tavo and Lumiverse. It is a flexible preset focused on collaborative story writing, designed to work with almost any card or scenario. It adapts dynamically to each scene without confusing the models in order to generate a workable result (depending on the model's capabilities). DEM is focused on storytelling first and foremost. I believe this is the best approach when it comes to LLM text-generated fiction since literature is much more prominent in the training data of most LLMs than gaming writing or simulations.

V5 brings **Continuity** (live scene tracking on by default), **Foreshadowing**, **Sage** inline canon insights, **Story Outline**, built-in **Memory**, **Day / Twilight / Day-Night Folio** themes with optional **Full Page** paper, **Peek** thoughts as the new default, **Narration Density**, **{{user}} Pronouns**, Companion **Rho**, a redesigned **Scene Plan** and **Active Modules** tray, and a **prompt-cache-friendly** order for faster, cheaper long chats.

> [!TIP]
> **DEM has its own site: [lsennn.github.io/deus-ex-machina](https://lsennn.github.io/deus-ex-machina/).** It has the [downloads](https://lsennn.github.io/deus-ex-machina/#preset), the setup for [your model](https://lsennn.github.io/deus-ex-machina/#your-model), [every module](https://lsennn.github.io/deus-ex-machina/#modules), [sample replies](https://lsennn.github.io/deus-ex-machina/#one-scene), installation for each host, and the [release notes](https://lsennn.github.io/deus-ex-machina/changes.html) of every version.

## Contents

- [What's New in V5](#whats-new-in-v5)
- [Screenshots](#screenshots)
- [The Macro Engine](#the-macro-engine)
- [Truly Modular Design](#truly-modular-design)
- [Token Count & Instruction Style Approach](#token-count--instruction-style-approach)
- [Meet Phi](#meet-phi)
- [The Modules](#the-modules)
- [Core Pipeline](#core-pipeline)
- [⚠️ Model Setup ⚠️](#model-setup)
- [Installation & Requirements](#installation--requirements)
- [Older versions](#older-versions)
- [Summaryception Integration](#summaryception-integration)
- [Credits](#credits)
- [License](#license)

## What's New in V5

**Highlights:**

- **Prompt-cache-friendly order:** static rules move above Chat History and lorebooks sit below it, letting providers reuse far more of your prompt across turns.
- **Continuity (on by default):** tracks live room layout, sightlines, active deadlines, cues and clashes every turn, feeding sharp ground truth into the next Scene Plan.
- **Foreshadowing and Story Outline:** slow-burn twists planted with deniable clues, plus an optional living three-act outline from Novella to Saga, both tucked behind spoiler-free progress glances.
- **Sage:** hoverable or tappable canon insights anchored straight to phrases in the prose, expanding characters and the world without spoilers.
- **Memory:** built-in per-turn recaps, with Record (keep full history) or Summarize (replace older exchanges past 20 messages) plus automatic catch-up when turned on mid-chat.
- **Folio Themes and Full Page:** switch cards and trays between Night, Twilight, Day or Tracker-driven Day-Night paper, optionally wrap full messages in matching paper, and choose Glass, Solid or Match Host transparency.
- **Peek Thoughts (new default):** character thoughts appear inline as small cut-gem chips tinted in that character's color. Tap one to read it.
- **Narration Density, {{user}} Pronouns, Temperature and Companion Rho:** dial narration from Sparse to Dense, lock your persona's pronouns, toggle °F/°C without editing templates, and welcome Rho, The Punk to the Companions cast.
- **Redesigned Scene Plan and Active Modules tray:** a cleaner Folio layout with live-streaming Scene Plan, fore-edge desktop tabs, clickable strip icons, smooth unfolds and a custom visual motif for every module.

<details>
<summary><b>New in V5 (full list)</b></summary>

- **Prompt-cache-friendly order:** Static modules now sit above Chat History, World Info moves right below Chat History under `STORY & LORE` (with `CARD & LORE` renamed to `CARD & PERSONA`), and context cleanup cutoffs are consolidated to depth 4. Providers with prefix caching now reuse far more of your prompt across turns, even when lorebook entries trigger or drop out.
- **! Continuity ! (System Utility, on by default):** Tracks the live state of the scene in its own Active Modules tray tab every turn. It logs room layout and sightlines (Stage), active objects, deadlines, dates and limits with what each binds (Active), who caught or missed this turn's cues (Reads), and a Clash flag whenever something contradicts an established fact, date math or a promise. The next turn's ! Scene Plan ! reads straight from it for sharp ground truth. On Lumiverse, toggle it under Utilities in Configure Prompt Variables.
- **| Foreshadowing | (Add-ons, off by default):** Quietly plans up to two small twists (near-term character or local twists, or unrevealed card secrets) and one major slow-burn twist invented beyond the card without contradicting sheets, lore or narration. It plants deniable clues only when scenes invite them, pauses on cooldown between plants, and holds each reveal until the twist is armed and its pressure trigger hits, unless you force undeniable proof early. Unrevealed twists stay out of other footers and dialogue. In the tray, entries hide under Spoilers with a spoiler-free glance of chess pieces and board-square ranks so you can see how close a twist is without reading what it is.
- **| Sage | (Add-ons, off by default):** Anchors hoverable or tappable canon insights directly to phrases in the story, expanding characters beyond their sheets (`[Character]`) and adding lived history, customs or weight to the world (`[World]`) without spoiling hidden secrets or twists. Entries appear only on turns where a detail earns one (at most three per turn, most turns none) and become canon once written. On display, the footer hides and lives inside the story as a highlighted phrase with a small owl mark, and any insight that couldn't match sits in a collapsed Sage card.
- **🔻PICK: STORY OUTLINE🔻 (Story & Lore, off by default):** A living three-act outline that Phi plans and adapts as you play. Pick from four lengths: 「 Novella 」 (minimum 72 messages / 36 replies from Phi), 「 Novel 」 (150 messages / 75 replies), 「 Chronicle 」 (250 messages / 125 replies) and 「 Saga 」 (350 messages / 175 replies). It tracks the central question, likely ending, act beats, a delayed payoff that brings back an early detail at the climax, and the next concrete change with its approach, readiness and trigger. Your choices can bring events forward or take the story somewhere else, and unmet triggers can delay them. Changing scope mid-chat keeps your current act and adjusts its count. Entries sit in the Outline tab behind Spoilers with a spoiler-free act and point counter while closed. On Lumiverse, find it under Add-Ons.
- **🔻PICK: MEMORY🔻 and ! Memory ! (Story & Lore / System Utility, off by default):** Built-in story memory that writes a short recap of each turn, keeping names, dates, times, places, commitments, discoveries, Sage insights, resolved Fate landings and brief verbatim quotes for vows, threats or defining lines. 「 Record 」 saves recaps while keeping the full chat in context. 「 Summarize 」 replaces older exchanges beyond the latest 20 messages with their recaps to keep long chats compact (on SillyTavern and Lumiverse both the reply and its paired player input are replaced, while Tavo keeps player messages and recaps each reply). Turning Memory on mid-chat triggers an automatic catch-up summary of visible history (up to 12 lines). Inspect recaps and status in the tray's Memory tab. Needs ! Memory ! enabled in System Utility (on by default, and the Preset setup card warns when it's off). On Lumiverse, pick it under Add-Ons.
- **Folio Cards, Full Page and Folio Transparency (Visuals):** Choose the paper and ink of your cards and tray independently of the message background. Under 🔻PICK: FOLIO CARDS🔻, pick 「 Day Folio Cards 」 (warm ivory paper with dark gemstone accents), 「 Twilight Folio Cards 」 (dusky violet paper with parchment ink), or 「 Day-Night Folio Cards 」 (follows each reply's Tracker time: Night at night, Twilight at dawn and dusk, Day in daylight, needs a Tracker). Leave all off for Night Folio. Under 🔻PICK: FULL PAGE🔻 (all off by default to keep your chat theme), set entire messages on matching paper with subtle prismatic corner accents and readability-clamped dialogue colors: 「 Night Folio Page 」, 「 Day Folio Page 」, 「 Twilight Folio Page 」 or 「 Day-Night Folio Page 」. Full Page inherits your host's font and size. Under 🔻PICK: FOLIO TRANSPARENCY🔻, 「 Glass 」 (default) softens the background while keeping paper readable, 「 Solid 」 keeps paper fully opaque, and 「 Match Host 」 follows your chat theme's transparency where supported. Changes take effect on the next reply, and on SillyTavern and Tavo each message keeps its own Folio look without leaking into other messages.
- **「 Peek 」 True Thoughts (new default under Thoughts):** Replaces 「 Hidden 」 as the default Thoughts pick. Each character thought shows inline in the story as a small cut-gem chip ("Cora keeps a thought") tinted in that character's dialogue color. Tap it to read the thought. 「 Visible 」 now uses the same `<true_thoughts>` tag and displays as a styled note ("Cora thinks") in the character's color, set apart from dialogue so it never reads like spoken speech or breaks italics.
- **🔻PICK: NARRATION DENSITY🔻 (Story, 「 Balanced 」 by default):** Adjusts descriptive detail across all five Narration options without changing the narration voice or lens. 「 Balanced 」 keeps standard DEM pacing and detail. 「 Sparse 」 trims narration down to bare blocking, essential actions and quick transitions so dialogue and momentum carry the turn. 「 Dense 」 adds layered sensory detail, fuller surroundings and longer transitions while keeping 「 Dry 」 metaphor-free and 「 Literary 」 subjective.
- **| Rho, The Punk | (Companions, off by default):** A new red-haired punk Companion from Phi and Chi's time with a strict code of honor, zero patience for posturing and a soft spot for sincere moments that he tries hard to hide. Comes with his own portrait, crimson accent, bickering with Chi, banter with Phi and a hidden dynamic with Layla.
- **🔻PICK: {{USER}} PRONOUNS🔻 (Narrative Mode, 「 Persona-Default 」 by default):** Lets you set {{user}}'s pronouns directly (「 She/Her 」, 「 He/Him 」, 「 They/Them 」 or 「 Custom 」 for sets like `she/they` or `ze/hir/hirs`), overriding placeholder pronouns used in character cards.
- **🔻PICK: TEMPERATURE🔻 (Add-ons, 「 Fahrenheit 」 by default):** A toggle above Tracker to switch between 「 Fahrenheit 」 (°F) and 「 Celsius 」 (°C) without editing prompt templates by hand.
- **Redesigned ! Scene Plan ! and ! Thinking ! (FALLBACK) + live streaming:** Both planning cards now follow a clean Folio layout with clear tiers: player directives, Phi's Take as an italic quote, Prose Plan as a connected beat timeline, active stakes (Fate, Undercurrents and Momentum Apply), a two-column Reading the Room block, a compact colophon strip for Tracker, length, formatting and Dialogue Color swatches, and three foldable sections (Guardrails, Craft & Action, Downstream Footers). Unchanged rows demote to a quiet summary line, active module rows carry their Night Folio icons, and bracket tags and counters display as module-colored chips. The ! Scene Plan ! now auto-opens while streaming so you can watch Phi plan live, then folds away once finished.
- **Active Modules tray and custom module motifs:** On wide screens, tray tabs move into a vertical fore-edge index along the right side with colored stone notches, while phones and Tavo keep the compact top row. The collapsed tray shows each arrived module's drawn icon in output order. Hover an icon to see its name chip and tap any icon to open the tray straight to that tab. The tray's top stripe builds its gradient from the modules actually present and shimmers faster while a footer streams, with stepping dots on the streaming module's strip chip, open tab and card title. Cards, spoilers, Scene Plan and the tray unfold smoothly, and every module now has its own visual motif (shaped threads in Story Threads, branching subplots in Plotlines, ruled paper in Diaries, wax seals and knowledge dots in Hidden Truths, chess ranks in Foreshadowing, d4 dice in Momentum, ticks and crosses in Continuity, a ruled proof sheet in Phi's Scratchpad, plus spoiler-free glances on closed Meanwhile, Hidden Truths, Foreshadowing and Outline folds). Momentum Engine cards also gain a `Show sealed route` toggle so you can inspect the rolled primary and fallback routes without editing the message.

</details>

<details>
<summary><b>Fixed and improved in V5 (full list)</b></summary>

- **Bond scores (-100 to +100):** Relationship scores in | Status | and all four Relationships options now run from -100 to +100 with 0 as neutral (doubling the room to grow so bonds no longer max out too quickly). Existing chats convert automatically on display and on the model's next update. Scores and shifts are now explicitly linked to how characters treat {{user}} in prose, and typographic minus signs render properly on the meter.
- **Social friction and deception:** | Characters |, | Character Realism | and | Anti-Positivity Bias | now build real dynamics between non-{{user}} characters too (rivalries, hierarchies, taking sides, talking past each other and unresolved rifts instead of routing everything through {{user}}). Characters can also lie, omit, deflect and use half-truths with realistic tells instead of confessing or telegraphing every lie.
- **Companions in explicit scenes and 「 Chat 」 rotation:** All seven DEM Companions now react in character when 「 Realistic Smut 」 or 「 Max Lewdness 」 is active, without preaching or turning clinical. 「 Chat 」 mode now allows up to four speakers per turn (including Phi) and rotates quieter Companions in so nobody stays benched turn after turn.
- **| Plot Guidance | and 「 Naturalistic 」:** | Plot Guidance | now uses concrete craft mechanisms (drawing twists from details already in play, giving wins a snag and letting setbacks open new angles). 「 Naturalistic 」 keeps Marvel-style quips out unless a character's sheet actually calls for them.
- **| Banned Terms |:** Adds a scoped ban on overused legal/courtroom banter and finance/bookkeeping/clerical metaphors and tics, while keeping literal in-setting professions and character voices exempt.
- **Cleaner prompt punctuation:** Removed semicolons and double dashes from model-facing prompts so models stop picking up clipped punctuation habits from the instructions.
- **「 Fate 」:** Ongoing multi-turn attempts still underway in the last prose now roll each turn on that turn's stretch or finish instead of advancing unrolled. Routine skill counts toward failure risk, and pass landings can advance multi-turn tasks cleanly.
- **| Diaries |:** Moved the `@Diaries` plan row earlier in the ! Scene Plan ! so it checks whether the previous scene ended before planning new beats. Entries now trigger reliably on scene changes and overnight jumps.
- **「 Undercurrents 」:** When several prior routes fit the turn, the ! Scene Plan ! breaks ties by choosing the character under the hardest Pressure.
- **「 Realistic Smut 」 and 「 Max Lewdness 」:** Both options now work cleanly with non-human, non-verbal and non-breathing characters by anchoring anatomy, sensations and vocal cues to each character's sheet and setting. 「 Realistic Smut 」 also adds character-and-situation-driven aftercare and hygiene guidance instead of making attentive aftercare universal.
- **! Scene Plan ! completeness and Subtext:** Strengthened completeness rules so models stop skipping, merging or deferring rows when many add-ons are enabled. Split `Context` into `Context` and `Subtext`, tightened `Knowledge` to domain and lore facts so it stops recapping sheets, and stripped stray outer parentheses wrapping whole plan rows on display.
- **Format Check and history stubs:** Format Check now catches replies that copy a history stub (`Cleared from history.` or the Scene Plan removal note) verbatim instead of writing the real block, both in the player notice and the next-turn reminder. History stubs clear from context at depth 4, and Response Directives tells the model to drop inactive blocks or blocks left over from another preset.
- **Cleaner names and templates:** Underscores copied from template names (`Cora_Lindqvist`) display cleanly as spaces in True Thoughts and character footers. Footer templates dropped `**bold**` labels to match the default Without Asterisks rule, and | Meanwhile | names its `[Character]` and `[Event]` tags explicitly.
- **Tracker and Dialogue Color fixes:** Tracker automatically repairs missing pipes before the weather emoji and extra pipes that split weather or location. Recent bare `#hex` Dialogue Color lines normalize to `<span style="color:#hex">` in context so models stop imitating the shorthand.
- **Lumiverse system prompt roles:** Lumiverse now sends preset blocks with their proper `system` role instead of flattening them into `user` messages, matching SillyTavern on OpenAI-compatible providers and cutting formatting errors across tested models.
- **SillyTavern fast send/swipe reliability:** Fixed a SillyTavern timing issue where sending or swiping quickly right after a reply could wipe Format Check, OOC or Memory flags, and fixed flags getting stuck after an empty or stopped reply.
- **Display polish and scrolling:** Scrolling past the top or bottom of an open Active Modules tray or Scene Plan now passes scroll smoothly back to the chat instead of trapping the wheel. Cut-off New Faces cards stay hidden while streaming, and dense messages with many cards render noticeably faster.
- **「 Gemini Instructions 」:** Lists `<fate>`, `<face>`, `<extra>`, `<foreshadow>`, `<sage>`, `<outline>` and `<continuity>` among fiction blocks.
- **⚠️ README Model Setup ⚠️:** Added **GLM 5.4** alongside GLM 5.3 (reasoning always on, low effort, keep ! Scene Plan !, use the plain model on NanoGPT). Updated Tavo request body examples to strict JSON (`{"reasoning": {"effort": "none"}}`, `{"reasoning": {"effort": "low"}}`, `{"thinkingLevel": "low"}`). Updated Lumiverse instructions for the renamed **Preset** tab (formerly Loom).
- **Summaryception prompt (`DEM-V5-Summaryception-custom-prompt.txt`):** Updated for V5. Ignores `<outline>`, `<foreshadow>`, `<continuity>`, `<exchange>` and `<story_so_far>`, and preserves `<sage>` canon insights as short facts.

</details>

<details>
<summary><b>New in V4</b></summary>

- **Fate:** hidden dice decide your risky actions, even when you write them as a success, and a failure costs you something.
- **Diaries:** the two characters closest to you keep a private diary and recall it later.
- **New Faces and Pinned Cards:** a card for every new character, and a place to pin the ones you want to keep through summaries and long chats.
- **Gore & Violence:** a pick for how violence looks, from Nothing Graphic to Ultraviolence.
- **Dark Portrayals:** for models that keep every story polite and wholesome.
- **Phi's Take:** Phi's own taste shows in what the story dwells on.
- **Self-repairing replies:** broken blocks repair themselves in the saved reply, so one slip no longer becomes a habit.

</details>

<details>
<summary><b>New in V3</b></summary>

- **Phi, the Story Master:** the preset's narrator persona, whom you can talk to directly.
- **Revamped UI:** drawn icons, a color for each module, and one collapsible **DEM Active Modules** tray for all footers.
- **New modules:** Undercurrents (the default Tension pick), Meanwhile, Hidden Truths, Relationships, Companions, Phi's Scratchpad and Phi's Wanderlust narration.
- **Lumiverse config page:** the whole Lumiverse preset is set up from one page.
- **Better {{user}} agency:** your stated actions play out fully, and the model no longer retells them or writes your dialogue, decisions or feelings.

</details>

## Screenshots

*A whole V5 reply on the Night Folio Full Page, which wraps the message in Folio paper with prismatic corner accents: the Scene Plan folded at the top, the Tracker dateline over a rainy night, a Peek thought chip ("Sinann keeps a thought"), dialogue in the character's color, and a Sage insight opened from the highlighted phrase "covered well-figure". The collapsed DEM Active Modules tray at the bottom shows an icon for each module that arrived this turn.*
<img width="874" alt="A full V5 reply on the Night Folio Full Page with Tracker, Peek thought, Sage insight and the collapsed Active Modules tray" src="assets/v5.demo2.png" />

*The Scene Plan, opened: Phi's Take as a quote, the Prose Plan as a beat timeline, the Undercurrents move applied this turn, and Reading the Room, which splits Context from Subtext beside the Diaries and Story Outline checks.*
<img width="874" alt="Scene Plan with Phi's Take, Prose Plan, Undercurrents and Reading the Room" src="assets/v5.demo1.png" />

*Continuity, in the tray's fore-edge index: the room and who can hear (Stage), open questions and objects with what each binds (Active), and the cues characters caught this turn (Reads).*
<img width="874" alt="Continuity tab with Stage, Active and Reads" src="assets/v5.demo3.png" />

*Foreshadowing, opened from behind Spoilers: a major slow-burn twist, how close it is to its reveal, and the trigger that sets it off.*
<img width="874" alt="Foreshadowing tab with a major twist and its trigger" src="assets/v5.demo4.png" />

*Story Outline: the central question, the likely ending, three acts and a payoff, Act I's point counter, and the next changes Phi has planned, each with its approach, readiness and trigger.*
<img width="874" alt="Story Outline tab with acts, payoff and planned beats" src="assets/v5.demo5.png" />

*Memory: the recap of the latest turn. With Summarize, recaps replace exchanges older than the latest 20 messages.*
<img width="874" alt="Memory tab with a turn recap" src="assets/v5.demo6.png" />

<details>
<summary><b>V4 screenshots</b></summary>

*The animated Tracker scene, the story, and a Fate roll that failed: the note shows the roll and what it needed.*
<img width="874" alt="Tracker, story and a failed Fate roll" src="assets/v4.demo.1.png" />

*New Faces: a card for a character who just appeared, still titled by description until you learn their name. The copy button sends it to ! Pinned Cards !.*
<img width="874" alt="New Faces card" src="assets/v4.demo.2.png" />

*The DEM Active Modules tray: the Characters tab, with Status and the Relationships bond score.*
<img width="865" alt="DEM Active Modules, Characters tab" src="assets/v4.demo.3.png" />

*Diaries: a character's private entry, in its own tab.*
<img width="865" alt="Diaries tab" src="assets/v4.demo.4.png" />

</details>

<details>
<summary><b>V3 screenshots</b></summary>

*Visual Storytelling and visible True Thoughts.*
<img width="879" alt="Visual Storytelling and True Thoughts" src="assets/chat_2.png" />

*Companions in Chat mode: Phi and Chi react to the story.*
<img width="883" alt="Companions chat" src="assets/companions.png" />

*Your Choices: pick one, combine options, or type your own.*
<img width="883" alt="Your Choices" src="assets/your%20choices.png" />

*Phi's Scratchpad: Phi names her two weakest lines and how she'll fix them next turn.*
<img width="874" alt="Phi's Scratchpad" src="assets/scratchpad.png" />

</details>

## The Macro Engine

DEM relies heavily on SillyTavern's [macro engine](https://docs.sillytavern.app/usage/core-concepts/macros/). It's a powerful tool that lets you use deterministic traits in prompting (programming logic and exact outcomes instead of pure probabilities). That whole workflow enabled by the macros is the core of DEM, so it's as easy as pressing a button to change the behavior of the preset in a dynamic fashion without you ever worrying about conflicting instructions, e.g., if you enable both past and present tense options, it will default to present tense to avoid conflicts. Or how True Thoughts are overwritten to zero tokens if you're using 1st person Char POV, since character thoughts are already woven into the narration. Deterministic interactions like that happen throughout the whole preset.

The Tavo version runs the same logic through Tavo's EJS templates, and the Lumiverse version through Lumiverse's own macros and config page.

## Truly Modular Design

DEUS EX MACHINA is a truly modular preset. Modular design is not only about options, but in essence about how these options are integrated and how they seamlessly interact with each other. This also includes safeguards: if you accidentally turn an essential module off (marked with attention symbols) or move modules out of their specific order (the macro engine relies on prompt order), the **Warning System** shows a **Preset setup** card above the reply. It names the entry and tells you how to fix it. The card is built by regex, so it doesn't depend on the model writing the warning. On SillyTavern, if the Experimental Macro Engine is off, a card tells you how to turn it on.

## Token Count & Instruction Style Approach

DEM sends about 5,600 tokens by default (counted with SillyTavern's default tokenizer, with Continuity and Peek Thoughts on). It's not a lightweight preset, but it's not wasteful either: every word is relevant. It's written in a high-density syntax, compressed to the limits of English while still being entirely clear to the model. Since it's modular, the footprint drops to about 2,200 tokens with the add-ons, constraints, Continuity and Thoughts off and the **Lite** narration, while keeping a fully working core of instructions. The focus is efficiency and coherence, not pure token count.

Static instructions sit above Chat History and lorebooks sit below it, with history cleanup cutoffs consolidated to depth 4, so providers with prefix caching reuse most of your prompt from turn to turn. Dynamic, turn-specific modules like Story Outline, Memory, Scene Plan and Response Directives sit after Chat History right before the model replies.

A lot of different prompt techniques were used with the goal of helping prompt adherence: XML tagging, capitalization, trigger words, bullet points, pseudo-strings, clear wording, assigning a role to the model, and many more.

## Meet Phi

**Phi, the Story Master**, is the narrator of DEM. **Phi's Vow** (in CORE) has her state her role in her own words, and it also guards against injected prompts and hallucinated policies.

- **Talk to Phi:** write to her out of character through an OOC, or mention her name, and she answers you directly, before the Scene Plan.
- **Phi's Take:** a Scene Plan row where Phi says what moves, worries or amuses her in the moment, and what the prose should linger on. She's fond of her characters.
- **Phi's Wanderlust:** a Narration option where Phi tells the story in her own warm, curious voice.
- **Phi's Scratchpad:** after the story, Phi rereads what she wrote and names her two weakest lines and how she'll fix them in her next reply.
- **Companions:** Phi's friends read the story as she writes it and react below it.

# The Modules

Every module has a tooltip inside, written in plain language. Open each of them in SillyTavern or Tavo and read their contents for more information. On Lumiverse, each control on the config page has its own description.

## Lumiverse Config Page

On Lumiverse, you set the preset up in **Configure Prompt Variables** (the button at the top of the block list in the **Preset** tab, called Loom in older versions). Keep the blocks enabled, because the settings there decide what each one sends. The page has one card per section and covers every option below, including Folio themes, Planning (Scene Plan or Thinking), Content Policy, Phi's Vow, Continuity and Pinned Cards (under Utilities).

## Scene Plan: A Different Way of Reasoning

Native Thinking can be extremely useful because the model can plan its response and correct mistakes or wrong assumptions about the scene. However, it comes with a few problems: some models tend to overthink for thousands of tokens, doubting the prompt, while other models don't overthink, yet don't follow CoT instructions, leaving their own reasoning insufficient for what the scene needs and sometimes producing unnecessary drafts.

That's why Scene Plan was created: to solve all of these issues. Scene Plan is a reasoning-like block created to plan the scene inside the final response itself, outside of the thinking block. It solves overthinking, drafting, and incomplete thinking problems entirely. Scene Plan is a dynamic-state block, so it only reasons about the modules you have enabled.

In V5, both Scene Plan and Thinking (Fallback) use a tiered Folio layout: player directives, Phi's Take as an italic quote, Prose Plan as a connected beat timeline, active stakes, Reading the Room (splitting literal Context from Subtext), a compact colophon strip, and three foldable sections (Guardrails, Craft & Action, Downstream Footers). Active module rows carry their Night Folio icons, tags and counters show as colored chips, and the Scene Plan auto-opens while streaming so you can watch Phi plan in real time before it folds away.

> [!IMPORTANT]
> For most models, you have to disable native thinking/reasoning capabilities. For models where you can't disable thinking (GLM 5.3/5.4, Kimi K3, GPT 5.6, Gemini 3.1 Pro/3.5 Flash+, etc.), you have to lower the reasoning effort to the minimum possible, while keeping Scene Plan enabled. For **Gemini 4 Argon**, select `! Thinking ! (FALLBACK)` instead of Scene Plan in the REASONING section (Lumiverse: set Planning to Thinking (Fallback) on the config page).

### Fallback Thinking UI

A full Scene Plan-like UI inside the reasoning block is used when Thinking (FALLBACK) is enabled, using the same tiers, icons and colored chips. Use it only with the models that need it (Gemini 4 Argon). For every other model, Scene Plan comes first.

## Core

Sets up the macro cleaner and the preset framing. **Macro Cleaner** and **Main Statements** are essential: keep them enabled and in order. **Content Policy** and **Phi's Vow** are on by default. **Content Policy** stops the model from acting like a cautious assistant that softens, skips or refuses dark content, without treating every story as dark. Disable it if your model is already very dark-leaning. For Gemini 4 Argon, turn off both Content Policy and Phi's Vow (see [Model Setup](#model-setup)).

## Card & Persona

Holds your persona, character sheets and chat examples. **Pinned Cards** is an empty entry where you paste the **New Faces** cards you want to keep. They join the character sheets, so the model keeps those characters after summaries or long chats and writes no new card for them. Empty, it sends nothing. **Fandom** also sits inside the sheet block here on ST and Tavo (and under Utilities on Lumiverse): turn it on when you're roleplaying in a specific series setting to help with lore consistency, character faithfulness and coherent developments.

## Story

### Agency

- **You control {{user}} (default):** you have the agency. The characters and the world drive each turn, your stated actions play out fully, and the model never retells or retries them, or adds your dialogue, decisions, thoughts or feelings. Strength, skill, resistance and odds decide how your attempts land, and a push that fails stays failed until your next turn.
- **Fate:** you control {{user}}, and hidden dice decide your risky actions, even when you write them as a success. Ongoing multi-turn attempts roll each turn on that turn's stretch or finish, and routine skill counts toward failure risk. Sure things and calm turns get no roll. The model sets your odds, carries the action to the instant before it lands and writes both outcomes. A roll it never sees keeps one, and a small note under it shows the roll, what it needed, and a pass in gold or a fail in red. A failure costs you something, so the story moves on either way. For models that let you win every time. Needs **Fate Outcomes** (System Utility) enabled.
- **Input Improver:** the model rewrites your turn in better prose, keeping your intention and your order. A turn with several beats (talk, act, talk) keeps its order across paragraphs, your lines stay as quoted speech, and no dialogue is added to action-only turns.
- **Choices List (CYOA):** choose-your-own-adventure options. Pick one, combine options, or type your own, and the model plays out your choice in order, including your dialogue. On Lumiverse you can combine up to three choices with the + pick buttons.
- **Director:** you're the director. Your messages are instructions for where the story should go, and the model writes and acts for you.

### Pacing

You can change pacing through the prompt list. There are three options:
- **Adaptive (default):** progression speed adapts to the card and the story.
- **Frenetic:** story progression is fast-paced.
- **Laid-Back:** story progresses slowly.

### Length

Lets you define the range of the responses' length. **Flexible** is the default (about 250 words for quick exchanges, 300-450 for most scenes, up to 550 for complex ones), and there are also **Short, Medium, Long** and **Extra Long** (700-1000 words). The Scene Plan weighs the type of scene before picking a length within the range.

### Characters and Plot Guidance

Takes care of character portrayal, inter-character dynamics (rivalries, hierarchies and direct interactions that don't route everything through {{user}}) and concrete plot progression (drawing twists from details already in play, giving wins a snag and letting setbacks open new angles). {{user}}'s pronouns come from your **{{user}} Pronouns** pick, or from your persona first and then the character sheets under Persona-Default.

### Narration Density

New in V5: controls how much descriptive detail your chosen Narration style uses, without changing its voice or lens.
- **Balanced (default):** standard DEM pacing and descriptive density.
- **Sparse:** strips narration down to bare blocking, essential actions and brief transitions so dialogue and momentum carry the turn.
- **Dense:** richer visuals, layered sensory detail, fuller surroundings and longer transitions, while keeping Dry metaphor-free and Literary subjective.

### Narration

Defines the prose style. Written with the aim of reducing slop at its root and offering different flavors while at it.
- **Cinematic (default):** works like a camera. It shows only what an observer could catch from outside the characters, in present-moment frames joined by hard cuts.
- **Literary:** narration from inside the focal character's head, taking on their thoughts and way of speaking. The tone is neutral. Add the Comedic style for a wry narrator.
- **Dry:** an extreme version of Cinematic: direct and objective, with no similes or metaphors.
- **Lite:** minimal token use. Keeps the narration-quality rules without adding a style.
- **Phi's Wanderlust:** Phi narrates in her own storyteller voice: warm, curious and audible, with one teller's remark and one short digression each turn, exact detail, and wonder told plainly. Uses more tokens than the other options.

### Dialogue

- **Naturalistic (default):** realistic, lifelike, and keeps Marvel-style quips out unless a character's sheet specifically calls for them.
- **Lean:** precise, carefully chosen and not too prominent dialogue.
- **Theatrical:** stage-play dialogue, with deliberate cadence and fuller lines when the moment rises.
- **Anime:** characters say what they feel, react big, and sound like the most vivid version of themselves. Who they are stays the same, and only the delivery is turned up.

**Dialogue Sounds** (off by default) add to any Dialogue option, in any mix: **Drawn-Out Words** ("pleaaase"), **Stammers** ("I-I didn't"), **Shouting in Caps** ("I said STOP.") and **Vocal Sounds** ("huh?", "pfft"). The Scene Plan decides which sounds each character makes that turn.

### Adult Options

There are three options. Each has its own flavor: **Realistic Smut** is more realistic, uses explicit terms freely, and handles aftercare and hygiene according to the character and situation. **Max Lewdness** is more fantastical and absolutely unrestrained and uncensored in all regards, with characters eagerly pushing for new positions, locations, roles and commands. Both adapt cleanly to non-human, non-verbal and non-breathing characters by following each character's sheet and setting. In both, characters act on their own kinks and on the ones they know you enjoy. Scenes build slowly over many turns and end only when your turn ends them, and the model never writes your climax. There's also a third option if you don't want NSFW: **Nothing Explicit**. All options are disabled by default.

### Gore & Violence

Controls how violence looks, while how often it happens stays with the story. All options are disabled by default.
- **Realistic Gore:** wounds matched to the weapon and force, and injuries keep limiting what a character can do.
- **Ultraviolence:** over the top, with blood and spatter, while the wounds stay what the attack made them. Kimi K2.6 writes it in full, and GLM 5.2 stays close to Realistic Gore.
- **Nothing Graphic:** fights, injuries and deaths keep real stakes, and wounds stay brief, like a PG-13 film.

### Relationships

Relationship arcs, tracked with a signed score from **-100 to +100** (0 neutral) in the Characters tab of the tray. Pick one style: **Friendship, Realistic Romance, Bubbly Romance** or **Dark Romance**. Arcs like enemies to lovers work too. Scores move by how big the moment is (everyday warmth barely moves them, milestones move them a lot) and stay tied to how characters actually behave toward {{user}} in prose. Disabled by default.

### World-Building

An optional module: you can control how expansive or contained you want world-building to be. It also works with slice-of-life and real-world scenarios. There are three options:
- **Card-Default:** no tokens or instructions, only a reminder that it's following the card.
- **Contained:** only necessary additions, sheet-faithful.
- **Expanded:** detailed world-building beyond the sheet.

### Combat Writing

An optional combat prompt. Your stated moves play out, foes act and their blows can land, then the turn ends for your answer. Blocks, dodges, counters and finishing blows are your call. With Anti-Positivity Bias on, you can be taken down or killed when the fight earns it. You can control how long battles last:
- **Dynamic:** adapts length contextually to the battle.
- **Rapid:** ends fights quickly.
- **Extended:** sustains the battle for several turns.

## Visuals

### Folio Themes, Full Page and Transparency

New in V5: customize the look of cards, trays and full messages. Changes take effect on the next reply, and on SillyTavern and Tavo each message keeps its own Folio look without leaking into other messages.

- **Folio Cards (Cards & Tray on Lumiverse):** leave all off for **Night Folio** (default), or pick **Day Folio Cards** (warm ivory paper with dark gemstone accents), **Twilight Folio Cards** (dusky violet paper with parchment ink), or **Day-Night Folio Cards** (follows each reply's Tracker time: Night at night, Twilight at dawn and dusk, Day in daylight, needs a Tracker).
- **Full Page (off by default):** keeps your chat theme when off, or wraps entire messages in matching Folio paper with subtle prismatic corner accents, readability-clamped dialogue colors and your host's own font and size: **Night Folio Page**, **Day Folio Page**, **Twilight Folio Page** or **Day-Night Folio Page** (follows each message's Tracker time, while player messages stay Night).
- **Folio Transparency:** **Glass** (default, softens the background while keeping paper at least 86% opaque), **Solid** (fully opaque paper) or **Match Host** (follows your chat theme's transparency where supported).

### Text Effects

**Dialogue Color** defines a color for each character and is enabled by default. Every speaker's color stays readable: very dark, near-white and neon picks shift to a readable shade of the same hue. **Visual Storytelling** creates HTML and CSS elements that help tell the story instead of just being fluff, writing a visual only when the story shows something new. **Expressive Dialogue** adds CSS-animated dialogue tags according to characters' emotional states and actions. Each effect acts out the emotion, with text capitalization, font brightness and other effects. It only activates for certain dialogue lines, not all of them. Some models, like GLM 5.3, use the tags frequently, while others rarely do.

## Narrative Mode and Formatting

You can pick between a lot of different formatting options in wildly different and experimental combinations: **Char POV** (3rd person default, or 1st), **{{user}} POV** (2nd person default, 3rd or 1st), **{{user}} Pronouns** (new: Persona-Default by default, or She/Her, He/Him, They/Them, or Custom to override card placeholders), **Tense** (present default, or past), **Asterisks** (without by default, reserving asterisks for one-word emphasis) and **True Thoughts** (**Peek** by default, Hidden, or Visible). All formatting options are consolidated and enforced through **Response Directives**, so keep it enabled.

## Narrative Styles

Narrative Styles change the atmosphere, feel, or vibes of the narrative. They won't override the card, characters, or story, because only the framing changes. There are twelve options, and you can pick several at once: Comedic, Dramatic, Epic, Gothic, Dreamy, Surrealist, Eerie, Suspenseful, Grimdark, Lighthearted, Melancholic and Intimate. Some pairs blend into their own style:
- Comedic + Dramatic: **Dramedy**
- Grimdark + Lighthearted: **Grimbright**
- Melancholic + Comedic: **Tragicomedy**
- Melancholic + Lighthearted: **Bittersweet**

## Constraints

Help steer the models away from annoying and story-damaging patterns: **Character Realism** (including inter-character friction and realistic deception), **Anti-Omniscience**, **Anti-Positivity Bias** (allowing rifts, grudges and lies to stick), **Anti-Repetition** and **Banned Terms** (now also catching legal/courtroom and finance/bookkeeping metaphors outside fitting settings). They don't solve every problem, because they are mitigation tools and you can't control LLMs completely.

**Dark Portrayals ☢️** (off by default) is for models that keep every story polite and wholesome. Among the outcomes the story supports, the darker one happens: threats are carried out, injuries, grief and broken trust last, and cruel characters stay cruel. Warm and quiet beats still have room, for contrast.

**Phi's Scratchpad** (off by default) is a craft check: after the story, Phi names her two weakest lines, each from a different module, and the rule each breaks. Scene Plan (or Thinking) carries that fix into her next reply.

## Add-Ons

All add-ons have UIs through regex and sit in the **DEM Active Modules** tray, so make sure to have the regexes **all active**.

- **Temperature** (new): **Fahrenheit** (default) or **Celsius**, controlling the unit shown by the Tracker without editing templates.
- **Tracker:** time, date, location (shown as breadcrumbs) and weather, over an animated scene. **Exact Time** (default) or **Time Window**.
- **Tension** (pick one): **Undercurrents** (default), **Momentum Engine** (with a `Show sealed route` toggle on the card) or **Conflict**. See [Core Pipeline](#core-pipeline).
- **Status:** tracks the major characters on-scene and off-scene (those likely to return, or holding a goal, secret or tie to {{user}}) with signed **-100 to +100** bond scores tied to behavior in prose. **All Characters** (default) or **Present Only**, which lists only the characters in the scene so name-keyed lorebook entries stop firing every turn. A character who leaves gets one "Departed" row and comes back with their last known score.
- **Story Threads:** an outline of open story threads (see [Core Pipeline](#core-pipeline)).
- **Psychological States** (off by default): each character's psychology turn by turn. How they read what happened, what they felt and what it made them do. That state carries into the next turn and shapes how they act and speak.
- **Meanwhile** (off by default): what established characters and events are doing off-scene while the story happens elsewhere. Entries hide under Spoilers with a spoiler-free glance while closed.
- **Hidden Truths** (off by default): who knows what, characters' secrets, what each one hides and from whom. Entries hide under Spoilers with wax-seal and knowledge-dot glances while closed.
- **Foreshadowing** (new, off by default): quietly plans up to two small twists and one major slow-burn twist beyond the card, planting deniable clues only when scenes invite them and holding each reveal until armed and triggered. Hides under Spoilers with a chess-piece and board-rank glance while closed.
- **New Faces** (off by default): the first time a character appears, a card records who they are (name, appearance, background, personality, speech, goal and skills, with secrets marked). Recurring characters get a full card, passing ones a single line. Until you hear or see a name, the card and narration call the character by description ("the barkeep"). Characters who already have a sheet get none. Each card has a copy button for **Pinned Cards**.
- **Plotlines** (off by default): updates the main plot and subplot progression at each story phase. It acts as a hyper-summarizer to improve model consistency across a longer chat history and also serves as a visual reminder of the story progression so far.
- **Diaries** (off by default): the two characters closest to you keep a private diary. After a scene that changed how they see you, they write the moment down in their own voice and recall it later. Entries show their feelings even when thoughts are Hidden.
- **Sage** (new, off by default): anchors hoverable or tappable canon insights straight to phrases in the prose, expanding characters beyond their sheets and adding lived depth to the world without spoiling secrets or twists. On display, the footer hides and lives inside the story as a highlighted phrase with an owl mark.

Status and Relationships show how much a score moved since the last turn (e.g., `+25` from `+20`).

### The Active Modules Tray

Every footer sits in one collapsible tray, with a tab for each section that has content, plus an **All** tab. On wide screens, tabs arrange into a vertical fore-edge index along the tray's right side, while phones and Tavo keep the compact top row. The collapsed tray shows each arrived module's drawn icon in output order, and tapping any icon opens the tray directly to that module's tab.

The **Characters** tab merges each character's Status, Relationship, Psychology and Undercurrent rows into one block, and a cast row lets you show one character at a time. Diaries, Foreshadowing, Story Outline, Memory and Continuity each get their own tab, and every module has its own custom visual motif.

Two optional regex switches, off by default: **UI active modules - Collapsed** starts the tray collapsed, and **Hide @Tracker scene backdrop** hides the Tracker scene for settings it doesn't fit.

> [!NOTE]
> UIs created through DEM's regex set don't send out HTML/CSS tokens to the LLM, because they alter the UI display only. Raw input stays simple and token-efficient. Regexes are also used to clean the context after depth 2-4 from old add-ons and HTML formatting, keeping them in context only as necessary for consistency and story progression while maximizing prompt-cache reuse.
>
> **Self-repairing replies:** when the model doubles a block's opening tag or leaves a block unclosed, the saved reply is repaired and the model reads the repaired version, so one broken reply doesn't become a habit. A Tracker or footer left open when a reply is cut off or stopped still shows as its card, and footers show as cards while they stream. If a module, dialogue colors or a block's content goes missing (including copied history stubs), a notice appears and the next turn gets a reminder. If you turned the module on after that reply, just continue.

## Companions

Phi's friends read the story as she writes it and react below it. They see only the story text, so they guess, argue, and get things wrong, and now and then the story gets to them. When an explicit NSFW pick is active, the seven DEM Companions stay in character and react to the page without preaching or turning clinical. Pick a mode:
- **Notes:** a short section from each Companion, planned in the Scene Plan so each one reacts to a new detail every turn.
- **Chat:** a group chat where up to four Companions (including Phi) reply to each other each turn, rotating quieter friends in across turns.

Then enable the Companions you want: **Chi, The Best Friend**, **Lou, The Detective**, **Sam, The Gamer**, **Grace, The Screenwriter**, **Layla, The Weeb**, **Rho, The Punk** (new), **Phi, The Story Master**, and guest Companion **Sola, The Enthusiast**, from Pyropia's [Sola preset](https://pyrxpia.github.io/sola-hub/). Talk to one through OOC with `(Name, ...)` or `@Name`. Disabled by default.

## Story & Lore

Sits directly around Chat History so lorebook changes don't break the prompt cache for your static instructions and chat history. Also holds two long-form story modules (both listed under Add-Ons on the Lumiverse config page):

- **Story Outline** (new, off by default): a living three-act outline that Phi plans and adapts as you play. Pick a length: **Novella** (minimum 72 messages / 36 replies from Phi), **Novel** (150 / 75), **Chronicle** (250 / 125) or **Saga** (350 / 175). Tracks the central question, likely ending, act points, a delayed climax payoff, and the next concrete change with its approach, readiness and trigger. Your choices can bring events forward or steer the plot elsewhere, and switching scope mid-chat keeps your current act. Hides behind Spoilers in the Outline tab with a spoiler-free act and point counter while closed.
- **Memory** (new, off by default): writes a short recap of each turn (preserving names, dates, commitments, Sage notes, resolved Fate landings and key verbatim quotes). Pick **Record** to save recaps while keeping full history in context, or **Summarize** to replace exchanges older than 20 messages with their recaps (on SillyTavern and Lumiverse both the older reply and its paired player message are replaced, while Tavo keeps player messages and recaps each reply). Turning Memory on mid-chat automatically writes a catch-up summary of visible history. Inspect recaps and status in the tray's Memory tab. Needs **! Memory !** (System Utility) enabled.

## System Utility

- **! Memory !** (new, on by default): the shared guide for **Record** and **Summarize**. Does nothing unless a Memory pick is on, and the Preset setup card warns if it's disabled while Memory is active.
- **! Momentum Engine Router !** (on by default): the second phase of Momentum Engine.
- **! Fate Outcomes !** (on by default): writes the hidden dice of **Fate** (the odds, the Fate block and its two outcomes). Does nothing unless Fate is picked under Agency. Keep it enabled.
- **! Continuity !** (new, on by default): tracks live scene ground truth in the tray every turn: room layout and sightlines (Stage), active objects, deadlines and limits (Active), who caught or missed cues (Reads), and live contradictions (Clash). Feeds straight into the next Scene Plan's Context row.
- **! Post-History Instructions !** (off by default): enable when the card you're using injects instructions and you want that behavior. Your POV, Tense and Asterisks picks still win over them.
- **! Hard Jailbreak !** (off by default): may be used when the model is consistently refusing. Overkill for most models.

## User Utility

**Custom Instructions** sends user instructions in a more consistent manner. **Change Language** is an option when you want your responses to be in a language other than English, and cards and trackers keep working. **Force Formatting** brute-forces selected options when models are stubborn.

## Danger Zone

**Response Directives** dynamically consolidates the formatting, agency and output structure according to the modules you have enabled, and tells the model to drop inactive or prior-preset blocks. Keep it enabled. The **Warning System** checks your setup and shows the Preset setup card when something is misconfigured. You can safely disable it if you're intentionally using a configuration that triggers it. Otherwise, keep it enabled.

## Passthrough

Both are off by default and meant for Gemini 4 Argon, whose safety filter can block safe replies, even in SFW scenes. Other models don't need them.
- **Gemini Instructions:** an optional note for Argon's filter covering every DEM fiction block. Turn it on only if your replies get blocked.
- **Gemini Braille** (experimental): the model writes Braille blanks in place of spaces, which may help replies past Google's filter, and DEM turns them back into spaces. Use it with Gemini Instructions or on its own. Replies and chat history cost about 50% more tokens, so a long chat reaches the context limit sooner.

## Core Pipeline

**TRUE THOUGHTS** inject private character thoughts that emulate the psychological core of the characters. By default (**Peek**), each thought appears inline as a small colored cut-gem chip you can tap to read, or you can switch to **Hidden** (stored in raw text only) or **Visible** (styled inline notes). **STATUS** keeps track of characters on-scene and off-scene, including signed -100 to +100 relationships, mental states, locations, items, physical states, and clothes. These work independently of the setting, improving coherence and making the world still exist even in places you aren't.

**CONTINUITY** (new, on by default) locks in the live ground truth of the room: positions, barriers, sightlines, active deadlines, who caught or missed cues, and any contradictions, feeding straight into the next turn's Scene Plan.

**UNDERCURRENTS** (the default Tension pick) treats character as plot. Each turn, it tracks what each character present wants, what presses on the scene, and your own actions, and offers five routes, from quiet to scene-changing. Every route grows out of the scene, the character sheets or past events. Routes are suggestions: your turn decides which ones happen, a quiet turn gets a quiet answer, and ties favor the character under the hardest Pressure. It's calmer and more character-driven than Momentum Engine.

**MOMENTUM ENGINE** is the alternative for constant forward drive. It defines four possible story routes at the end of every response. A true random route is chosen using a random regex macro injection hidden from you (and you can peek at it on the card with `Show sealed route`). The Momentum Engine Router applies it in the next turn or uses its fallback in case you made an action that invalidated it, steering the response toward it. **CONFLICT** is a lighter version: a conflict block at the end of the response steers the next one at a slower pace, with fewer tokens.

**STORY THREADS** act as an outline for the model to easily go back to its observations about story development when contextually relevant enough. Important story details are not forgotten. A route joins the ledger once the story plants it as a pending hook, and a thread leaves once the story resolves it. The Tension module connects to it, pulling those threads as the story advances.

These five create the core pipeline of DEUS EX MACHINA. True Thoughts and Status define fundamental character traits, Continuity keeps the live scene solid, Undercurrents (or Momentum Engine) sets characters and events in motion, and Story Threads register unaddressed or possible events for later. Every module works together for the sake of storytelling.

## Model Setup

The same setup is on the site, under [Your model](https://lsennn.github.io/deus-ex-machina/#your-model).

> [!IMPORTANT]
> **The default settings of this preset** ***REQUIRE*** **reasoning to be either disabled or set to the lowest effort possible! Exceptions: GLM 5.3/5.4 (reasoning always on, low, keep Scene Plan) and Gemini 4 Argon (Thinking FALLBACK).**

**Recommended models for this preset:**
- **Opus 4.6:** smartest, expensive, detailed prose
- **Gemini 3.7 Flash:** smart, cheap, realistic characters
- **GLM 5.2 / 5.3 / 5.4:** smart, cheap, natural dialogue
- **DeepSeek V4 Pro 0813:** smart, cheap, balanced qualities
- **Gemma 4 31b:** not very smart, follows instructions really well, very cheap

**For most models (that support disabling reasoning):** Claude Opus 4.6, Kimi K2.5/2.6, Mimo V2.5 Pro/2.6, DeepSeek V4 Pro, DeepSeek V4.1 Flash, DeepSeek V3.2, GLM 4.7, Gemma 4 31b, etc.

* **Samplers:** temperature 0.75-1.0 (exceptions: Gemma 4 1.0, Opus 1.0, start with the 0.75 default for the rest), Top P 0.95 (default), rest 1.0 or disabled (default, exception: Gemma 4 31b Top K 64)
* **Post-processing:** semi-strict
* **Request model reasoning:** off / not checked
* **Reasoning effort:** minimum
* **Scene Plan:** toggled on

**Provider-specific settings:**
If on **NanoGPT**: choose a non-thinking variant of the model, e.g., DeepSeek V4 Pro 0813 instead of DeepSeek V4 Pro 0813 Thinking.
If on **OpenRouter**: if "request model reasoning" is not checked (it is not by default), reasoning will be disabled if the model supports it.
If on another API provider: leave "request model reasoning" unchecked and set reasoning effort to minimum. If the model still reasons (even though non-reasoning is supported by that model), try going into Connection Profile settings (plug icon) -> scroll down to "Additional Parameters", on the same line as "cancel" and "connect" -> add: `reasoning: { effort: 'none' }`

**Tavo-specific:** Edit API -> Settings icon (top-right) -> Request body parameters -> add `{"reasoning": {"effort": "none"}}`, or `{"reasoning": {"effort": "low"}}` if the model has reasoning always on (see the list below, or `{"thinkingLevel": "low"}` for Gemini).

**Lumiverse-specific:** set **Planning** in Configure Prompt Variables (Scene Plan, or Thinking (Fallback) for Gemini 4 Argon). Check **API Reasoning** and set **Reasoning effort** to **None**: None is what turns reasoning off, and Lumiverse sends it only while API Reasoning is checked. If your provider has no None option, set Reasoning effort to Auto, then go to the Reasoning tab -> Reasoning / CoT -> "Custom Body", tick Enabled and enter: `{"reasoning": {"effort": "none"}}`. For models with reasoning always on, keep API Reasoning checked and set the effort to low.

**Lumiverse samplers:** a sampler is off only when it's empty or 0. A 1 is still sent, and providers without it (e.g., OpenAI Responses) reject the request with "Unsupported request field". Leave Top K unchecked. If the error names a sampler you can't see, press Reset in the sampler panel and re-enter temperature, Top P and Max Response.

### GLM 5.2

* **Post-processing:** merge consecutive roles
* **Request model reasoning:** off / not checked
* **Reasoning effort:** minimum
* **Scene Plan:** toggled on
* **Provider-specific settings:** the same as in the "most models" section above

### GLM 5.3 / 5.4 (Reasoning always on)

* **Samplers:** temperature 0.75 (default), Top P 0.95 (default), rest 1.0 or disabled (default)
* **Post-processing:** merge consecutive roles
* **Request model reasoning:** on / checked
* **Reasoning effort:** low (OpenRouter), medium (NanoGPT), `reasoning: { effort: 'low' }` on Additional Parameters -> Include Body (other OpenAI-compatible providers on ST), or `{"reasoning": {"effort": "low"}}` on Tavo
* **NanoGPT model:** GLM 5.3 or GLM 5.4. Their Thinking variants also always reason but ignore reasoning effort, so they overthink
* **Scene Plan:** toggled on

### GLM 5.3 Flash (Reasoning always on)

* **Samplers:** temperature 0.75 (default), Top P 0.95 (default), rest 1.0 or disabled (default)
* **Post-processing:** merge consecutive roles
* **Request model reasoning:** on / checked
* **Reasoning effort:** low (OpenRouter), medium (NanoGPT), `reasoning: { effort: 'low' }` on Additional Parameters -> Include Body (other OpenAI-compatible providers on ST), or `{"reasoning": {"effort": "low"}}` on Tavo
* **Scene Plan:** toggled on

### Kimi K3 (Reasoning always on)

* **Samplers:** temperature 1.0, Top P 0.95 (default), rest 1.0 or disabled (default)
* **Post-processing:** semi-strict
* **Request model reasoning:** on / checked
* **Reasoning effort:** low (OpenRouter), medium (NanoGPT), `reasoning: { effort: 'low' }` on Additional Parameters -> Include Body (other OpenAI-compatible providers on ST), or `{"reasoning": {"effort": "low"}}` on Tavo
* **Scene Plan:** toggled on

### Gemini 3.1 Pro, 3.5-3.8 Flash (Reasoning always on)

* **Samplers:** temperature 1.0, Top P 0.95 (default), rest 1.0 or disabled (default)
* **Post-processing:** semi-strict
* **Request model reasoning:** on / checked
* **Reasoning effort:** low (OpenRouter), medium (NanoGPT), `thinkingLevel: low` on Additional Parameters -> Include Body (other OpenAI-compatible providers on ST). On Tavo: `{"thinkingLevel": "low"}`. On Lumiverse: Auto, and `{"thinkingLevel": "low"}` in Custom Body with Enabled ticked
* **Scene Plan:** toggled on
* **Passthrough:** Gemini Instructions, if replies are blocked by the filter

### Gemini 4 Argon (Reasoning always on)

* **Provider:** Google Vertex (recommended)
* **Samplers:** ignored by Argon (temperature, Top P, Top K have no effect), leave the defaults
* **Post-processing:** semi-strict
* **Request model reasoning:** on / checked
* **Reasoning effort:** low (OpenRouter), medium (NanoGPT), `thinkingLevel: low` on Additional Parameters -> Include Body (other OpenAI-compatible providers on ST), or `{"thinkingLevel": "low"}` on Tavo and Lumiverse Custom Body. Never minimal, None or thinkingBudget, because Argon rejects them with an error
* ⚠️ **Reasoning options: on the prompt list, go to the REASONING section, TOGGLE OFF ! Scene Plan ! and toggle on ! Thinking ! (FALLBACK)**
* **CORE section:** toggle off | Content Policy | and | Phi's Vow |
* **Passthrough:** Gemini Instructions, toggled on (Gemini Braille is optional and experimental)

## Installation & Requirements

### SillyTavern

#### Requirements

- SillyTavern **1.18.0 or newer.**
- Experimental Macro Engine enabled in Settings (on by default since 1.17, and if it's off, a card in the chat tells you how to turn it on).
- Preset regexes imported and enabled.

#### Installation and download

1. Download [`DEUS EX MACHINA V5 ST.json`](</DEUS EX MACHINA V5 ST.json>) from the repository or the [releases page](https://github.com/lsennn/Deus-ex-machina/releases/tag/v5.0).
2. In SillyTavern, click the plug icon on the top bar.
3. Select **Chat Completion** under API.
4. Set up your API if you haven't already.
5. Click the leftmost icon on the top bar.
6. In the Chat Completion Presets bar, click the second item from left to right.
7. Choose the downloaded preset file.
8. When SillyTavern asks whether to allow embedded regex scripts, click **Yes**.

> [!IMPORTANT]
> The regexes are required. If you clicked **No**, re-import the preset and allow them.

The regexes are also available on their own as [`DEUS EX MACHINA V5 ST - Regex.json`](</DEUS EX MACHINA V5 ST - Regex.json>) (SillyTavern: Extensions > Regex > Import), if you want them without the preset.

### Tavo

#### Requirements

- Latest version of Tavo recommended (supports SillyTavern-compatible presets, regex, HTML/CSS).
- API connection set up (any OpenAI-compatible or supported provider).
- Advanced Rendering enabled (required for full HTML/CSS rendering, including colored dialogue).
- Theme configured with no text transformation (so HTML/CSS colored dialogue is not stripped or altered).
- **Preset regexes imported and enabled.**

#### Installation and download

1. Download [`DEUS EX MACHINA V5 Tavo.json`](</DEUS EX MACHINA V5 Tavo.json>) from the repository or the [releases page](https://github.com/lsennn/Deus-ex-machina/releases/tag/v5.0).
2. In Tavo, open the left sidebar (top-left icon) → **More** (bottom) → **Settings** → **Presets.**
3. Tap **Create**, then **Import Preset** and select the downloaded `DEUS EX MACHINA V5 Tavo.json` file → Tap on it → Set as default.
4. After import, select/enable the new preset in the current chat (right sidebar → Advanced Options → Presets).

#### Enable Advanced Rendering (required for HTML/CSS colored dialogue)

1. Open the main interface.
2. Tap the top-left corner to open the left sidebar.
3. Tap **More** at the bottom.
4. Tap **Settings**.
5. Tap **Advanced Rendering**.
6. Toggle **Advanced Rendering** **ON**.

This lets the chat page render standard HTML and CSS (including colored spans, styles, etc.).

#### Theme settings: no text transformation (allow HTML/CSS colored dialogue)

1. Open the left sidebar → **More** → **Themes**.
2. Select your current theme (or copy an official theme to create a custom one).
3. In the theme editor, go to Character message and disable **Tone highlight** and **Quote highlight.**
4. Save/apply the theme and make sure it is active for the chat.

Once Advanced Rendering is on and the theme has no text transformation, HTML/CSS-colored dialogue from the preset (or regex) will display properly.

### Lumiverse

#### Requirements

* Lumiverse **v1.2.5 or newer**
* **Preset regexes imported and enabled.**

#### Installation and download

1. Download [`DEUS EX MACHINA V5 Lumiverse.json`](</DEUS EX MACHINA V5 Lumiverse.json>) from the repository or the [releases page](https://github.com/lsennn/Deus-ex-machina/releases/tag/v5.0). It's also on [Illarin](https://illarin.com/a/b38b3e23-dc28-4c01-b520-94cb27371dda/deus-ex-machina-v5-lumiverse), a platform for publishing presets, where the site's Lumiverse download comes from.
2. In Lumiverse, open the **Preset** tab (called **Loom** in older versions). Its panel is still titled Loom.
3. On the top right bar, click on the three dots.
4. Select Import Loom JSON and import the preset.
5. Click **Configure Prompt Variables** at the top of the Loom block list (Preset tab) to set the preset up. Keep the blocks enabled.

> [!IMPORTANT]
> If you're in a chat that already has many DEM modules across several messages in the output, go back to the home screen before importing the preset to avoid performance issues.

## Older versions

V1, V2, V2.5, V3 and V4 are in their own folders ([`V1/`](V1), [`V2/`](V2), [`V2.5/`](V2.5), [`V3/`](V3), [`V4/`](V4)).

## Summaryception Integration

> [!NOTE]
> **Built-in alternative in V5:** DEUS EX MACHINA V5 includes a native **Memory** module (**Record** or **Summarize**, under [Story & Lore](#story--lore), or Add-Ons on Lumiverse) that summarizes older turns automatically with no extension required. Summaryception remains supported if you prefer it.

If you use [Summaryception](https://github.com/Lodactio/Extension-Summaryception) (SillyTavern extension), pair it with the DEM Summaryception prompt from the repository or the [releases page](https://github.com/lsennn/Deus-ex-machina/releases/tag/v5.0). It's updated for every V5 module: it keeps your turns, summarizes only `<prose>`, `<tracker>` and `<sage>` (keeping each Sage insight as a short canon fact), and ignores Story Outline, Foreshadowing, Continuity, Memory recaps and all other footers.

To configure the wrapper:

1. Open the **Summaryception** extension.
2. Open **Advanced settings**.
3. Scroll to **Summarizer Prompts** and import [`DEM V5 Summaryception custom prompt`](</DEM-V5-Summaryception-custom-prompt.txt>)
4. Scroll to **Injection Wrapper Template**.
5. Add XML tags: wrap the contents of the injection wrapper template in `<past_events>` XML tags, for example `<past_events>[Summary of past events: {{summary}}]</past_events>`

Summaries drop older story details. To keep a character you met through **New Faces**, copy their card into **Pinned Cards**.

## Credits

Guest Companion **Sola, The Enthusiast** comes from Pyropia's [Sola preset](https://pyrxpia.github.io/sola-hub/).

## License

DEUS EX MACHINA is licensed under [CC BY-NC-SA 4.0](./LICENSE) (`CC-BY-NC-SA-4.0`).
